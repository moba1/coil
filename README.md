# coil

Coil is a parser combinator library for Rattle. Build parsers for binary
data and UTF-8 text from small, reusable parts. Each match returns a
value and the number of bytes consumed.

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

[Set up the toolchain](CONTRIBUTING.md#development). From the root of
your `coil` checkout, create a project alongside it.

```sh
mise exec -- hiss -C .. new demo
```

Add this line under `[dependencies]` in `../demo/Hiss.toml`.

```toml
coil = { path = "../coil" }
```

Replace `../demo/src/main.rt` with the example above. Run it from the
`coil` directory so mise picks up the project’s tool versions.

```sh
mise exec -- hiss -C ../demo run --unproved
```

The program exits silently if both assertions pass. Coil is experimental.
This build skips formal verification.

[Examples](examples/README.md) · [User guide](docs/guide.md) ·
[Parser API](src/parser.rt) ·
[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

You may use coil under either the [MIT License](LICENSE-MIT) or the
[Apache License, Version 2.0](LICENSE-APACHE), at your option.
