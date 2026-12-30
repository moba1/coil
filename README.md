# coil

Coil is a parser combinator library for Rattle. Combine small parsers to
read binary headers or UTF-8 text, then use the byte count to find the
remaining input.

For example, this parser accepts `get` or `put` followed by a space and
leaves the filename for the caller.

```rust
#![dialect(Rust)]

use coil::{char, string, Parser};

fn main() {
    let command = string("get").or(string("put")).then(char(' '));
    let input = "get notes.txt";
    let ((verb, _), used) = command.parse(input).unwrap();

    assert_eq!(verb, "get");
    assert_eq!(&input[used..], "notes.txt");
}
```

## Quick start

With [hiss and Rattle](CONTRIBUTING.md#development) installed, run
`hiss new demo` beside the `coil` checkout. Add this line under
`[dependencies]` in `demo/Hiss.toml`.

```toml
coil = { path = "../coil" }
```

Copy the example into `demo/src/main.rt` and run `hiss run --unproved`
from `demo/`. Both assertions should pass. Coil is experimental and
builds without checked proofs.

[Examples](examples/README.md) · [User guide](docs/guide.md) ·
[Parser API](src/parser.rt) ·
[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)
