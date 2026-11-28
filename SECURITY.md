# Security Policy

## Supported versions

Only the latest release gets security fixes.

## Reporting a vulnerability

Please report security issues privately, not in public issues:
use "Report a vulnerability" on the Security tab of this repository
(https://github.com/proars/MacResMon/security/advisories/new).

You can expect a reply within 7 days. If the issue is confirmed,
a fix is released as a new version and credited in the release notes
unless you prefer otherwise.

## Scope

MacResMon runs without sudo, reads sensors through the bundled macmon
and a few macOS tools (ps, pmset, ioreg, df, sysctl), and sends nothing
over the network. Releases are ad-hoc signed, not notarized; the SHA-256
of each MacResMon.dmg is listed in its release notes.
