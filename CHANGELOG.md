# Changelog

## Unreleased

### Added

- Match byte and literal prefixes with byte offsets on failure.
- Compose parsers with `then`, `or`, `map` and iterative `repeat`.
- Match UTF-8 scalars with `char` and borrow string prefixes with `string`.

### Changed

- Replace `tag` with `bytes`. Callers now receive the matched input slice
  instead of `()`.
- Implement `Parser<I>` with the input type your parser accepts. For UTF-8
  input, return byte offsets on character boundaries.
