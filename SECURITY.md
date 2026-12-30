# Security

Coil is experimental. The current build skips proofs. Avoid relying on it
for security decisions or processing untrusted input in production.

Repetition allocates a vector and ordered alternatives may rescan input.
Bound input sizes and memory use. Custom parsers must return consumed lengths
and failure offsets within the supplied slice. For UTF-8 input, both must
fall on character boundaries.

## Reporting a vulnerability

Use GitHub's private **Report a vulnerability** option if available.
Otherwise, open an issue asking the maintainer for a private channel.
Keep reproduction details private until a fix is available.
Include the commit, toolchain version, minimal input and observed impact
in the private report.
