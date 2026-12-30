# Security Policy

## Supported versions
Until the first stable release, security fixes are handled on the default development branch. After stable releases, the supported release window will be documented here.

## Reporting a vulnerability
**Do not open a public issue for an exploitable vulnerability.**

Use GitHub's private vulnerability reporting feature (Security tab → Report a vulnerability) if enabled. If private reporting is unavailable, contact a repository owner/maintainer privately through a verified GitHub contact and request a secure channel. Do not include secrets in the initial message.

Please include:
- A concise description and affected component/version.
- Impact and realistic attack prerequisites.
- Reproduction steps or a proof of concept that does not expose real user data.
- Any suggested mitigation.

## Response process
Maintainers will acknowledge reports, assess severity and affected versions, coordinate a fix, validate the fix, and publish an advisory/release when safe. Timelines depend on severity and reproducibility; no response-time guarantee is made yet.

## Disclosure
Please allow maintainers reasonable time to investigate and release a fix before public disclosure. Coordinated disclosure is preferred. Do not access, modify or retain data that is not yours.

## Security design
See [docs/SECURITY.md](docs/SECURITY.md) for the product threat model, secrets handling, process execution and privacy requirements.
