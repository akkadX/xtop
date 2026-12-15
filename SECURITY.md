# Security policy

Xtop gives one person access to another person's computer, so we take security reports seriously and we are grateful for them.

## Reporting a vulnerability

**Please do not open a public issue or discussion for a security problem.**

- Email **[hi@xtopremote.com](mailto:hi@xtopremote.com)** with the subject `Security:` followed by a short title.
- Or use GitHub's private reporting: [Report a vulnerability](https://github.com/akkadX/xtop/security/advisories/new) (if it is enabled for this repository).

Please include:

- the Xtop version (Settings, About) and the operating system and its version,
- what an attacker can do and what they need (for example: same network, a known device number, a user who clicks something),
- steps to reproduce, and a proof of concept if you have one.

Do not include real device numbers, invite codes or other people's data. Do not test against devices you do not own or do not have permission to test.

## What happens next

| Step | Target time |
|---|---|
| We confirm we received your report | within 3 working days |
| First assessment (accepted, need more info, or out of scope) | within 10 working days |
| Fix released for confirmed high or critical issues | as fast as we can; we keep you informed |

We will credit you in the release notes if you wish. We do not run a paid bug bounty at this time.

## Scope

In scope:

- The Xtop apps for Windows, macOS, Linux and Android from this repository's [Releases](https://github.com/akkadX/xtop/releases) or [xtopremote.com](https://xtopremote.com/en/download)
- The helper console at [app.xtopremote.com](https://app.xtopremote.com/)
- The Xtop servers used for connecting and updates (`api.xtopremote.com`, `app.xtopremote.com`, `download.xtopremote.com`; versions up to 1.1.2 also use the older name `remote.akkadx.com`)
- The update mechanism (signed manifests, file verification)
- Password access, the sign-in screen option and nearby (local network) connections

Especially interesting: connecting or controlling without the owner's consent (or without the access password when password access is on), bypassing permissions chosen in the consent window, reading session content on the server or relay, forging updates, and leaking device numbers or invite codes.

Out of scope:

- Denial of service and volume-based attacks
- Social engineering of akkadX staff or users
- Reports from automated scanners without a demonstrated impact
- The SmartScreen warning on Windows downloads up to and including 1.1.9: they are not Authenticode-signed; this is known. From the next Windows release, the installer and the app are signed by the publisher "akkadX LLC" (Microsoft Artifact Signing), and a brand-new version may still show a SmartScreen notice in its first days

## Supported versions

Only the latest released version receives security fixes. Installed copies update themselves automatically.

## Known limitations we state openly

- The encryption keys are agreed through the signalling server. A check code shown on both screens, for the two people to compare, is planned but not built yet.
- Windows downloads up to and including 1.1.9 are not Authenticode-signed; from the next Windows release, the installer and the app are signed by "akkadX LLC". Updates are signed (Ed25519) and verified by the app on every version.

More: [Security and privacy](https://xtopremote.com/en/features/security/)
