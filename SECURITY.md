# Security policy

## Supported versions

| Version | Supported |
| ------- | --------- |
| 2.0.x   | Yes       |
| < 2.0   | No — never published to NuGet; the 1.x tags exist only as source history |

## Reporting a vulnerability

Please do not report security problems in public issues.

Use GitHub's private reporting instead: open the
[Security tab](https://github.com/mFurkanHiz/ResilientWorkerKit/security) of this repository
and choose **Report a vulnerability**. The report is visible only to the maintainer.

Include, if you can:

- the affected package (`ResilientWorkerKit`, `.Abstractions`, `.EntityFrameworkCore`,
  `.HealthChecks` or `.Http`) and version,
- what an attacker can do and under which conditions,
- steps or a small sample that shows the problem.

You can expect a first reply within 7 days. Once a fix is ready, a patched version is
published to NuGet and the advisory is made public with credit to the reporter, unless you
prefer to stay anonymous.
