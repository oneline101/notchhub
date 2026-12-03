# Security

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use GitHub's private reporting instead: **Security → Report a vulnerability** on this repository.

## How releases are protected

- Every release `.dmg` lists its SHA-256 in `appcast.json`.
- The in-app updater installs an update only if the checksum matches **and** the new app is signed with
  the same developer certificate as the installed one. Anything else is rejected.
- Updates are fetched over HTTPS only, with no cookies, cache or identifiers.

## Downloads

Only download NotchHub from this repository's
[Releases page](https://github.com/oneline101/notchhub/releases). Copies from anywhere else are not supported.
