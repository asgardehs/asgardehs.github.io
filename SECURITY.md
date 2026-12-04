---
layout: page
title: Security Policy
description: How to report security vulnerabilities in Asgard EHS projects.
permalink: /security/
---

This policy applies to every public repository in the
[asgardehs GitHub organization](https://github.com/asgardehs).

## Reporting a Vulnerability

Email **[asgardehs@proton.me](mailto:asgardehs@proton.me)** with the word
**SECURITY** in the subject line. Do not open a public GitHub issue for
security reports — issues are world-readable from the moment they're filed.

For sensitive findings, encrypt your message with the project's PGP key.
The fingerprint is:

```text
90BE 008F 0C14 2BCA D74D  11AF 5657 F997 96F6 9674
```

Import it from a public keyserver:

```bash
gpg --recv-keys 5657F99796F69674
```

The full ASCII-armored public key is published at the [bottom of this
page](#public-key).

> **The project key has been rotated.** The previous key (fingerprint
> `B38E E5D8 26C3 2451 79EC  1191 A91B 7835 538F 03C3`) is revoked. Do not
> encrypt reports to it. If you have it in your keyring, import the
> current key above.

### What to Include

Reports are easier to triage when they include:

1. Your name and affiliation, if you'd like to be credited in the advisory.
2. The repository and version — a commit hash or release tag — where you
   found the issue.
3. A description of the vulnerability and its scope: who could exploit
   it, and under what conditions.
4. Steps to reproduce. We need to see the issue ourselves before we can
   fix it.
5. An attack scenario, if one isn't obvious from the reproduction steps.

## What Happens Next

Asgard EHS is a solo-maintained project. The [Code of Conduct already
acknowledges this](/code-of-conduct/#moderation), and the security
process inherits the same constraint. The targets below are commitments,
not guarantees — we will say so honestly if we miss them.

- **Acknowledgement within 7 days** of the report landing in our inbox.
- **Triage update within 48 hours of acknowledgement** describing whether
  we can reproduce the issue, the affected versions, and our intended
  response.
- **Ongoing updates** as we audit related code, prepare fixes, and
  schedule a coordinated disclosure.

If a report sits without acknowledgement past 7 days, please assume the
email did not arrive. Resend, or open a non-detail-leaking GitHub issue
asking us to check our inbox.

## Disclosure

We follow the [OWASP Vulnerability Disclosure Cheat
Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html)
as the reference for coordinated disclosure. The default posture is:

- Confirm and reproduce the issue privately.
- Audit related code paths for similar problems.
- Prepare patches across maintained release branches.
- Publish the fix and a security advisory at the same time, crediting
  the reporter unless they prefer to remain anonymous.
- Record the advisory in the [project changelog](/changelog/).

For vulnerabilities in third-party dependencies, please report to the
upstream maintainer. We will coordinate with upstream on issues that
affect Asgard EHS users.

## Scope

This policy covers code, configuration, and documentation in the public
Asgard EHS repositories. It does not cover:

- Third-party dependencies — report to the upstream project.
- Forks or derivative projects — report to that project's maintainer.
- Issues that require physical access to the user's machine. The
  applications are local-first by design; an attacker who already has
  the device has bypassed the threat model.

## Public Key

Fingerprint `90BE 008F 0C14 2BCA D74D  11AF 5657 F997 96F6 9674`:

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEap8ELRYJKwYBBAHaRw8BAQdAF/EUvybkuUcN12xzYv7AgrKDn72JiI0znVOi
SD5rbR60HUFkYW0gQmljayA8YWRhbS5iaWNrODZAcG0ubWU+iLQEExYKAF0WIQSQ
vgCPDBQrytdNEa9WV/mXlvaWdAUCap8ELRsUgAAAAAAEAA5tYW51MiwyLjUrMS4x
MiwyLDECGwMFCQll3NMFCwkIBwICIgIGFQoJCAsCBBYCAwECHgcCF4AACgkQVlf5
l5b2lnTZygD48xUyAFhS1QqRykXWasHOX29wDI43ZkakzR2X+O7caQEA2/A5QmWr
ngxOQ461A+VXwNHX4KAUaMLvOkjS+PB1tg20H0FkYW0gQmljayA8YXNnYXJkZWhz
QHByb3Rvbi5tZT6ItQQTFgoAXRYhBJC+AI8MFCvK100Rr1ZX+ZeW9pZ0BQJrEtcH
GxSAAAAAAAQADm1hbnUyLDIuNSsxLjEyLDIsMQIbAwUJCWXc0wULCQgHAgIiAgYV
CgkICwIEFgIDAQIeBwIXgAAKCRBWV/mXlvaWdGxwAP93CUqdSTie55GjCP+UrV3b
IxdW7Negb7AHzU0X/eHJVAD+KHiT/LF4bQ5ybFGOf68drjDzdI/aKtA/J4zZM+bU
ywq4OARqnwQtEgorBgEEAZdVAQUBAQdAN0IeQPKupEd70caMRs+6bU5whFlNOMCp
XeesVwafImgDAQgHiJoEGBYKAEIWIQSQvgCPDBQrytdNEa9WV/mXlvaWdAUCap8E
LRsUgAAAAAAEAA5tYW51MiwyLjUrMS4xMiwyLDECGwwFCQll3NMACgkQVlf5l5b2
lnTcVAD+IftmoleqKlwHxrFq2zWZG/8HRg5GunEcKfm0cMaxGYAA/0aecd0GN2PC
51DlQvjM5y2rCbztHYaIpWsYNnGHD3kO
=HlXn
-----END PGP PUBLIC KEY BLOCK-----
```

### Revoked key

The previous project key is revoked and must not be used:

```text
B38E E5D8 26C3 2451 79EC  1191 A91B 7835 538F 03C3
```

---

**Version 1.0.0.** Tracked semantically: major bumps for contact-info or
process changes that break expectations; minor for additions; patch for
typos. Material changes recorded in the [project changelog](/changelog/).
