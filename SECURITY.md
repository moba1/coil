# Security

Coil is experimental. The current build skips formal verification.
Do not rely on coil for security decisions or use it to process untrusted
input in production.

Limit input sizes. `repeat` collects matches in a vector, and `or` may
scan the same input more than once.

Custom parsers must return byte counts and error offsets within the input
slice. For UTF-8 text, both must fall on character boundaries.

## Reporting a vulnerability

Use GitHub's private **Report a vulnerability** option if available.
Otherwise, open an issue asking the maintainer for a private channel.
Keep reproduction details private until a fix is available.
In the private report, include the commit, toolchain version, the smallest
input that reproduces the problem and the impact you observed.
