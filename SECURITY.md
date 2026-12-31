# Security

Coil is experimental. CI checks Rattle proofs for the library and its test
harnesses. These proofs do not establish that each parser recognizes the
intended inputs or reports the correct error offset. The examples and the
README quick start skip proof checks.
Do not rely on coil for security decisions or use it to process untrusted
input in production.

Limit input sizes. `repeat` collects matches in a vector, and `or` may
scan the same input more than once.

Custom parsers must return byte counts and error offsets within the input
slice. For UTF-8 text, both must fall on character boundaries.

## Reporting a vulnerability

Do not disclose vulnerability details in a public issue or pull request.
On GitHub, open **Security** and select **Report a vulnerability**.
If that option is unavailable, ask for a private contact channel in a
public issue using **Request a private security contact**. Leave out all
details of the vulnerability.

## Private report template

Copy these headings into the private report. Remove credentials, personal
data and any other secrets from the example.

- **Summary** — What went wrong, and which component is affected?
- **Impact** — Who could be affected, and under what conditions?
- **Environment** — Which coil commit, Rattle revision and platform did you use?
- **Reproduction** — What minimal input and steps trigger the problem?
- **Result** — What did you expect, and what happened instead?
