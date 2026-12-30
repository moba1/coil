# Contributing

## Development

Use x86-64 Linux with AVX2. Install [hiss 0.1.1][hiss] and the
[3237c1496 toolchain][rattle]. Set `RATTLE_HOME` to the extracted directory
containing `bin/` and `toolchain/` if it lives outside `~/.rattle`.

For quick local feedback, you can run `hiss check` or `hiss test --unproved`
from the repository root.

## Pull requests

Wait until all [CI checks](.github/workflows/ci.yml) pass on the latest
commit before merging. If a check fails, review its log and address the
failure before merging.

## Design and tests

Place parsers that match input directly under `primitive/`, grouped by input
type. Place parsers that compose other parsers under `combinator/`, grouped
by how they combine them. For example, `combinator/control/then.rt` sequences
two parsers and `combinator/transform/map.rt` converts a result.
Parent modules declare and export their children.
Avoid forwarding layers.
Keep I/O outside parsing and prefer readable loops for input traversal.
Start each module with `//!` explaining its role. Use `///` on public items.
Describe what the parser accepts, what it returns, how it reports failures
and which edge cases affect callers. Include a standalone example with
imports from `coil` and assertions for the behavior being illustrated.
Reserve inline comments for algorithms that are difficult to follow.

Keep each type definition next to its implementations, including test doubles.
Put standalone constructors after the implementations and the test module
last. Combinator methods stay on the `Parser` trait.

Place unit tests in a test-only module at the end of the implementation.
Import the subject through `super` and keep test doubles local. Test public
API combinations in the test module at the end of `src/lib.rt`. Cover success,
failure offsets and unconsumed input. Test empty matches for any loop.

Give each test a short docstring. State the behavior under test, why the
chosen inputs distinguish it from a plausible failure, and what result
would expose that failure. Explain the selection method through the data.
For example, swapping two failure offsets tests whether branch order affects
which error wins. Derive nonobvious offsets from the input.

Wrap test literals, Unicode code points and expected values in backticks.
Keep the quotes and escapes used in the test, such as `"a\0b"`.

Select cases along two axes. Cover parser behavior such as retrying a failed
alternative, stopping a repetition and reporting offsets. Also cover data
properties such as UTF-8 width changes, combining marks and invisible controls.
Keep cases that expose distinct failure modes even when they follow the same
branch. Combine the axes where they interact, such as a failed match inside
a multi-scalar emoji followed by a retry. Use representative inputs and
boundary values to keep the default suite fast.

Keep each commit focused on one change. Record user-visible changes under
Unreleased in [the changelog](CHANGELOG.md).

[hiss]: https://github.com/mikamika06/hiss/releases/tag/v0.1.1
[rattle]: https://github.com/mikamika06/rattleup/releases/tag/rattle-3237c1496
