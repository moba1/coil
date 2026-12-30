# coil

Coil matches prefixes of byte slices and UTF-8 strings in Rattle.
Import `Parser` to combine parsers and call `parse`. A match returns
`Ok((value, used))` with the number of bytes consumed. A mismatch returns
`Err(offset)` with a zero-based byte position in the supplied input.

## Try it with hiss

Place your project beside the `coil` checkout and add this entry under
`[dependencies]` in your `Hiss.toml`.

```toml
coil = { path = "../coil" }
```

These examples use `#![dialect(Rust)]`. Place the imports at module scope
and the statements inside a function. Coil currently requires an unproved
build. See [Contributing](CONTRIBUTING.md) for the toolchain setup.

## Read a binary flag

Accept either flag byte, convert it to a Boolean and leave the payload unread.

```rust
use coil::{byte, Parser};

let flag = byte(0x00).or(byte(0x01)).map(|b| b == 0x01);
assert_eq!(flag.parse(&[0x01, 0xff]), Ok((true, 1)));
```

## Choose a primitive

| Parser | Input | Output |
| --- | --- | --- |
| `byte(0xff)` | `&[u8]` | `u8` |
| `bytes(&[0xff, 0x00, 0x80])` | `&[u8]` | `&[u8]` |
| `char('猫')` | `&str` | `char` |
| `string("日本")` | `&str` | `&str` |

`bytes` and `string` borrow the matched prefix directly from the input.
`bytes` accepts arbitrary bytes, including invalid UTF-8 and embedded zeros.
`char` matches one Unicode scalar. String mismatches point to the start
of the first differing scalar or the end of a truncated input.
Matching preserves the exact scalar sequence without Unicode normalization.
A prefix can end before a combining mark, even within a displayed character.

```rust
use coil::{char, string, Parser};

let command = string("get").or(string("取得")).then(char(' '));
let input = "取得 key";
let ((name, _), used) = command.parse(input).unwrap();
assert_eq!(name, "取得");
assert_eq!(&input[used..], "key");
```

## Combine parsers

- `a.then(b)` keeps both values and adjusts offsets to the original input.
- `a.or(b)` takes the first success. If both fail, the
  furthest offset wins.
- `p.map(f)` changes the value. Keep callbacks pure because an enclosing
  parser can backtrack after the callback runs.
- `p.repeat(1)` collects one or more nonempty matches into a vector.
  A failed or empty match stops the loop without consuming that attempt.

## Check the whole input

For a complete match, require `used == input.len()` on success.
A prefix match can leave data behind. Put longer alternatives first when
they share a prefix. A later failure does not retry an earlier choice.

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

See the [parser methods](src/parser.rt) for examples of each operation,
including how to implement a custom parser.

The library is experimental and has no checked proofs.
See [Contributing](CONTRIBUTING.md) for setup and [Security](SECURITY.md)
for limitations.
