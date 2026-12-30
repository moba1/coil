# coil

Compose byte parsers in Rattle. Each parser matches a prefix of an immutable
byte slice. Success returns a value and the number of bytes consumed.
Failure returns a zero-based byte offset relative to the supplied slice.

```rust
use coil::{byte, Parser};

let sign = byte(b'+').or(byte(b'-')).map(|b| b == b'-');
assert_eq!(sign.parse(b"-1"), Ok((true, 1)));
```

- `byte(b'x')` returns the matched byte. `tag(b"abc")` returns `()`.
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
