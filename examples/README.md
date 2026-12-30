# Learning coil by example

Run these commands from the repository root after
[installing the toolchain](../CONTRIBUTING.md#development).
The example programs use assertions and exit silently on success.

## 1. Parse one operation

[calculator](calculator/src/main.rt) implements `Parser` for a decimal
integer. It uses `or` to select an operator and `then` to capture both
operands. Try changing `"6*7"` to `"6*7+1"`. The check for trailing input
rejects the second operation at byte `3`.

```sh
mise exec -- hiss -C examples/calculator run --unproved
```

## 2. Evaluate a chain of operations

[expressions](expressions/src/lib.rt) is a library. Its tests demonstrate
how `Term` handles multiplication and division before `evaluate` handles
addition and subtraction. For `2+3*4`, the right term yields `12` and the
sum is `14`. Each loop evaluates operators of equal precedence left to right.

```sh
mise exec -- hiss -C examples/expressions test --unproved
```

Both examples accept nonnegative decimal integers that fit in `i64`.
Results can be negative. Division truncates toward zero. Overflow and
division by zero return errors. Neither example accepts parentheses,
unary signs or whitespace.

## 3. Read a settings document

[settings](settings/src/main.rt) parses a small custom language. It uses
`map` to discard delimiters, borrows names and quoted text from the source,
and calls the second example to evaluate numeric values.

```text
# local settings
[server]
name="東京"
port=8000+2*40

[log]
enabled=true
```

```sh
mise exec -- hiss -C examples/settings run --unproved
mise exec -- hiss -C examples/settings test --unproved
```

Edit the input in `main` to try other documents. Each section has a unique
name and each key is unique within its section. Names contain ASCII letters,
digits or underscores. Values are quoted text without escapes, `true`,
`false` or expressions. Omit spaces around `=`. The parser skips empty lines and
lines that start with `#`.

The example checks that `port` evaluates to `8080`. Replace its value with
`3/0` to see an error on line `4` at byte `6`, the slash in `port=3/0`.
Line numbers start at one and byte offsets start at zero.
