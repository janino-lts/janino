# Security Policy

## Supported versions

| Version                               | Supported                                               |
|---------------------------------------|---------------------------------------------------------|
| Latest 3.1.x release                  | Yes                                                     |
| Older 3.1.x releases                  | No, please update to the latest 3.1.x release           |
| `master` (development line)           | Fixes are merged forward from 3.1.x                     |

Security fixes are released as a new 3.1.x release (see [Release lines](COMPATIBILITY.md#release-lines)). The 3.1.x
releases of this project can replace the releases of the original project (up to 3.1.12) without code changes, so
users of those versions should update to the latest 3.1.x release as well.

## Reporting a vulnerability

Please **do not** report security vulnerabilities in public issues, pull requests or discussions.

Report them privately through GitHub's private vulnerability reporting instead: go to the
[Security tab](https://github.com/janino-lts/janino/security) of this repository and click
**"Report a vulnerability"** (or open <https://github.com/janino-lts/janino/security/advisories/new> directly).

A helpful report contains:

- the affected Janino version(s) and the Java version(s);
- the compiler implementation (`janino` or `commons-compiler-jdk`) and, if used, the sandbox policy;
- a description of the impact;
- a minimal reproducer.

We aim to acknowledge a report within 7 days. We will keep you informed about the progress, agree on the disclosure
with you, and credit you in the advisory unless you prefer otherwise.

## Scope

Janino compiles Java source code and runs the resulting classes. Running the code that an application passes to
Janino is its purpose, so the fact that such code can do whatever Java code can do is **not** a vulnerability. If
the code comes from untrusted parties, the application has to restrict it, for example with a sandbox policy
([Restricting Untrusted Code with a Sandbox Policy](SANDBOX.md)).

Examples of issues that are in scope:

- code that uses an API that the configured sandbox policy does not permit, but is accepted anyway;
- code that escapes the restrictions of the security-manager-based `Sandbox` on JVMs that still support it;
- source code that makes Janino generate class files that behave differently from what the source code says, in a
  way that has a security impact.

Examples of issues that are out of scope:

- untrusted code that is compiled and run without a sandbox policy;
- the limitations that are documented in [section 6 of the sandbox documentation](SANDBOX.md#6-limitations), for
  example that the resource limits of a `SandboxExecutor` are best effort, or that an allowed API can do everything
  that it does internally;
- excessive CPU time or memory consumption while compiling untrusted source code, unless it is far out of proportion
  to the size of the input.
