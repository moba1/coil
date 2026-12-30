# coil

Build parsers for binary data and UTF-8 text in Rattle.

## Quick start

With [hiss and Rattle](CONTRIBUTING.md#development) installed, run
`hiss new demo` beside the `coil` checkout. Add this line under
`[dependencies]` in `demo/Hiss.toml`.

```toml
coil = { path = "../coil" }
```

Replace `demo/src/main.rt` with this example. It reads a command and leaves
the filename for the caller.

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

Run `hiss run --unproved` from `demo/`. Both assertions should pass.
Coil is experimental and builds without checked proofs.

[User guide](docs/guide.md) · [Parser API](src/parser.rt) ·
[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)
