# Security Policy — `openwork`

## Supported Versions

Security fixes are applied directly to the default branch of `m4stanuj/openwork`.

| Version / Branch | Supported |
| --- | --- |
| Default branch (`main`) | Yes |
| Older snapshots | No |

## Scope & Operational Safety

- Control-plane endpoints and worker bridges should remain bound to localhost or authenticated tunnels unless explicitly hardened.
- Never commit session tokens or workspace credentials.

## Reporting a Vulnerability

Please **do not** open a public GitHub Issue for sensitive security vulnerabilities, exposed credentials, or exploit paths.

Instead, report privately to:

- **Email:** `m4stanuj@gmail.com`
- **Subject:** `[SECURITY] m4stanuj/openwork - <short summary>`

Include steps to reproduce, affected files/commit, and potential impact. You will receive an acknowledgement as soon as possible.
