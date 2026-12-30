# Changelog

## Unreleased

### Added

- Released coil under your choice of the MIT or Apache 2.0 license.
- Match binary data with `byte` and `bytes`, or UTF-8 text with `char` and
  `string`. Both `bytes` and `string` borrow the matched prefix from the input.
- Compose parsers with `then`, `or`, `repeat` and `map`.
- Try the [examples](examples/README.md) for integer arithmetic, operator
  precedence and configuration files.

### Changed

- `bytes` replaces `tag` and returns the matched slice instead of `()`.
- Custom parsers now implement `Parser<I>` for their input type. For UTF-8
  text, byte counts and error offsets must fall on character boundaries.
