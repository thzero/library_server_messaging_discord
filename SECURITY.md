# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.19.x | Yes |
| Older | No |

Only the latest minor release receives security fixes. Upgrade before reporting.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it privately through [GitHub security advisories](https://github.com/thzero/library_server_messaging_discord/security/advisories/new). Include:

- the version of `@thzero/library_server_messaging_discord` affected
- a description of the problem and its impact
- steps or code to reproduce it

You should get an acknowledgment within 7 days. Once a fix is released the advisory is published with credit to the reporter, unless you ask otherwise.

## Deployment notes

- Treat the webhook URL as a secret. Anyone holding it can post to the channel.
- Do not pass a caller-supplied value as the `webhook` argument.
- Message text is sent as-is. Escape or strip `@everyone` and `@here` from user-provided content.
