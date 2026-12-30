# coil

Compose Rattle parsers over byte slices or UTF-8 strings. Each parser
Success returns the matched prefix length in bytes alongside the value.
Failure returns a zero-based byte offset relative to the supplied slice.

```rust
use coil::{byte, Parser};

let flag = byte(0x00).or(byte(0x01)).map(|b| b == 0x01);
assert_eq!(flag.parse(&[0x01, 0xff]), Ok((true, 1)));
```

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

let parser = char('猫').then(string("です"));
assert_eq!(parser.parse("猫です。"), Ok((('猫', "です"), 9)));
```

## Combining parsers

- `a.then(b)` keeps both values and adjusts offsets to the original input.
- `a.or(b)` takes the first success. Both failures report the furthest offset.
- `p.map(f)` changes the value. Keep callbacks pure because an enclosing
  parser can backtrack after the callback runs.
- `p.repeat(1)` collects one or more nonempty matches into a vector.
  A failed or empty match stops the loop without consuming that attempt.

For a full match, check that the consumed length equals the input length.
The library is experimental and has no checked proofs.
See [Contributing](CONTRIBUTING.md) for setup and [Security](SECURITY.md)
for limitations.
