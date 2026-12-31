# Contributing to coil

## Development

Use x86-64 Linux with AVX2. Install [mise](https://mise.jdx.dev/) and
the [Rattle toolchain for revision 3237c1496][rattle]. If you install
Rattle outside `~/.rattle`, set `RATTLE_HOME` to the directory containing
`bin/` and `toolchain/`.

Review [mise.toml](mise.toml), then run these commands from the
repository root. They install the same versions of hiss, prek and the
linters that CI uses.

```sh
mise trust
mise install --locked
```

## Running checks

Run `mise exec -- prek run --all-files` to run the full CI suite locally.
To check staged files automatically on commit, run
`mise exec -- prek install` once. Installing the Git hook is optional.

The library hook runs `mise exec -- hiss test -j 1` to check proofs before
running the tests. One job at a time limits peak memory use. For a faster
local build, run `mise exec -- hiss build --unproved`. To run the library
tests without checking proofs, use `mise exec -- hiss test --unproved`.

The [root configuration](prek.toml) covers shared checks and library tests.
Each example defines its own hooks. Run `mise exec -- prek list` to see
which checks apply to each project.

## Pull requests

Keep each commit focused on one change. Document user-visible changes
under **Unreleased** in the [changelog](CHANGELOG.md). Before merging,
make sure all [CI checks](.github/workflows/ci.yml) pass on the latest
commit.

## Contribution terms

Before submitting a pull request, read these terms and check the box in
the pull request template to confirm your agreement.

- You have the right to submit your contribution under these terms and
  have obtained any necessary permissions, including from your employer.
- You license your work under both the [MIT License](LICENSE-MIT) and the
  [Apache License, Version 2.0](LICENSE-APACHE). Recipients may choose either
  license. You retain any copyright you hold in your work.
- If you include third-party material, identify its source and license in
  the pull request, preserve required notices and confirm that its terms
  allow its inclusion in coil under this licensing arrangement.
- Where applicable law permits, you agree not to assert your moral rights
  in your work against coil maintainers, contributors or users. This
  commitment applies only to the extent necessary for them to exercise
  the rights granted under either license.

Recipients may move your work to another repository, incorporate it into
another project and redistribute it, with or without changes. They must
follow the terms of the license they choose, including any requirements
to preserve notices. These contribution terms grant no additional right
to relicense your work.

The project may move to a new repository or change maintainers, including
when an organization takes over from an individual. Such changes do not
affect your copyright or the licenses you have granted for your contributions.

## Organizing the code

Put parsers that read input directly in `src/primitive/`, grouped by input
type. Put parsers that combine other parsers in `src/combinator/`, grouped
by behavior. For example, `control/then.rt` sequences two parsers and
`transform/map.rt` converts a value.

Use parent modules to declare and re-export their children. Keep I/O
outside the parser. Prefer loops for input traversal and explain any
algorithm whose reasoning is hard to follow from the code.

Keep each type next to its implementations, including test doubles.
Place standalone constructors after the implementations and the test
module last. Define the methods for composing parsers on `Parser`.

## Documenting the API

Use `//!` to describe each module and `///` to document public items.
Explain what the parser matches, what it returns and where it reports
errors. Show a use case and any edge cases that might surprise callers.
Include a self-contained example that imports from `coil` and checks
the result.

## Writing tests

Keep unit tests in the implementation file. Import the type or function
under test through `super` and define any test doubles locally. Test
combinations of public APIs in the test module at the end of `src/lib.rt`.

Cover both parser behavior and input characteristics. For example, a
failed match inside a multi-scalar emoji can reveal whether a retry
starts at the correct byte. Check the unconsumed input as well as the
result. Test how loops handle empty matches.

Choose representative inputs and boundary values. Keep cases that
expose different failure modes even when they follow the same branch.
Avoid exhaustive scans in the default suite.

Give each test a short docstring explaining what it checks, why you chose
the inputs and how the expected result detects a bug. For example, swapping
two failure offsets tests whether branch order affects which error wins.
Explain how you calculated any nonobvious byte offsets.

Wrap literals, Unicode code points and expected values in backticks.
Keep the quotes and escapes used in the test, such as `"a\0b"`.

[rattle]: https://github.com/mikamika06/rattleup/releases/tag/rattle-3237c1496
