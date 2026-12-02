# Security policy

## Supported versions

WOOPLI is in public beta. Only the **latest release** on the [Releases](../../releases) page gets security fixes —
please update before reporting (WOOPLI offers new versions itself from 0.1.424 on).

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Report it privately through GitHub instead:
**[Report a vulnerability](../../security/advisories/new)** (Security tab → *Report a vulnerability*).

Helpful to include:

- the WOOPLI version (Settings → Updates) and your Windows version;
- what an attacker could do and what they would need (a crafted file, a link, access to the computer, …);
- steps to reproduce, or a small file or link that shows the problem.

You will get an answer within a few days. Once a fix is released, the report can be made public, with credit to you
if you wish.

## Scope

In scope: WOOPLI itself — the installer, the in-app update, opening files and links, the AI and e-mail features,
and how WOOPLI stores your API keys and Google sign-in.

Out of scope: problems in third-party services WOOPLI talks to (OpenAI, Google, GitHub), and attacks that need full
control of your Windows account already.

## How WOOPLI keeps your data

- Your notes, settings and screenshots stay on your computer.
- API keys and the Google sign-in are kept in the Windows Credential Manager, not in plain files.
- Updates are downloaded from this repository's Releases only, and WOOPLI checks their SHA-256 before installing.
- WOOPLI sends GitHub nothing but its own version number when it checks for updates.
