# Parsing with coil

Start with the [runnable example](../README.md#quick-start).
Try each example separately. Put the `use` statement at module scope and
run the rest of the snippet inside `main`.

## Choose what to read

| To match | Start with | Input | Matched value |
| --- | --- | --- | --- |
| A marker byte | [`byte(0xff)`](../src/primitive/binary/byte.rt) | `&[u8]` | `u8` |
| A signature | [`bytes(&[0xff, 0x00])`](../src/primitive/binary/bytes.rt) | `&[u8]` | `&[u8]` |
| A delimiter | [`char(':')`](../src/primitive/text/char.rt) | `&str` | `char` |
| A keyword | [`string("get")`](../src/primitive/text/string.rt) | `&str` | `&str` |

Import [`Parser`](../src/parser.rt) to use the methods below. All parsers
in a chain must accept the same input type. Keep the input alive while
using slices returned by `bytes` or `string`.

## Count matches and bytes in UTF-8 text

A Rattle `char` is one Unicode scalar value. In `"e\u{301}"`, the letter and
the combining acute accent form one grapheme cluster, but `chars()` yields
two values. A parser can stop between them. Neither `char` nor `string`
normalizes the input, so the single scalar `'é'` does not match this spelling.

```rust
use coil::{char, string, Parser};

let input = "e\u{301}e\u{301}!";
assert_eq!(char('e').parse(input), Ok(('e', 1)));
assert_eq!(char('é').parse(input), Err(0));

let (matches, used) = string("e\u{301}").repeat(2).parse(input).unwrap();
assert_eq!(matches.len(), 2);
assert_eq!(used, 6);
assert_eq!(&input[used..], "!");
```

Each match consumes one byte for `e` and two for the accent. The two matches
span four scalars and six bytes. Use the byte count to slice the input.
On failure, the byte offset points to the start of the first differing
scalar or to the end of the input.

## Read a header and keep the payload

Suppose a packet begins with a two-byte signature and a one-byte flag.
Use `or` to accept either flag value and `map` to convert it to a Boolean.
Use `then` to read the fields in order. Destructure the pair to discard
the signature and keep the flag.

```rust
use coil::{byte, bytes, Parser};

let flag = byte(0x00).or(byte(0x01)).map(|b| b == 0x01);
let header = bytes(&[0xff, 0x00]).then(flag);
let packet = [0xff, 0x00, 0x01, 0x80];
let ((_, enabled), used) = header.parse(&packet).unwrap();
assert!(enabled);
assert_eq!(&packet[used..], &[0x80]);
assert_eq!(header.parse(&[0xff, 0x00, 0x02]), Err(2));
```

In the last assertion, the invalid flag `0x02` follows the two-byte
signature, so the parser reports `Err(2)`. The parser leaves the payload
untouched.

## Decide whether the whole input must match

A successful parse returns `Ok((value, used))`. To match the entire
input, check that `used == input.len()`. To continue parsing, pass
`&input[used..]` to the next parser.

```rust
use coil::{string, Parser};

let op = string("==").or(string("="));
let complete = "==";
assert_eq!(op.parse(complete), Ok(("==", complete.len())));

let input = "==x";
let (_, used) = op.parse(input).unwrap();
assert!(used < input.len());
assert_eq!(&input[used..], "x");
```

Order matters. Putting `"="` first would consume only one byte of `"=="`.
Once an alternative succeeds, a later failure cannot change that choice.

## Read repeated text and locate a missing delimiter

A record contains one or more animal names followed by a semicolon.
Each name occupies three UTF-8 bytes. The delimiter after two names
therefore starts at byte `6`.

```rust
use coil::{char, string, Parser};

let names = string("猫").or(string("犬")).repeat(1);
let record = names.then(char(';'));
let ((items, _), used) = record.parse("猫犬;").unwrap();
assert_eq!(items.len(), 2);
assert_eq!(used, 7);
assert_eq!(record.parse("猫犬!"), Err(6));
assert_eq!(record.parse(";"), Err(0));
```

Use `repeat(0)` if an empty list is valid. A failed or empty attempt ends
repetition. Only complete, nonempty matches count toward the byte total.
The vector stores borrowed names, so the original text must remain available.

## Implement a custom parser

See [the Parser trait](../src/parser.rt) for a custom parser example and
[the Input trait](../src/input.rt) for valid byte boundaries. The API
comments include failure cases and examples for each method.
