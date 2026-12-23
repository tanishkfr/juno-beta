# Security and integrity â€” Juno v0.5.3 Beta

Version `0.5.3-rc.1` Â· Windows 11 x64 Â· Unsigned Â· Manual updates

## Signing status

**The Windows installer is unsigned.**

- Authenticode: `NotSigned`
- Publisher: no verified publisher identity
- SmartScreen: no publisher reputation; Windows may warn or block

This is an explicitly accepted limitation of the public beta. Do not describe the
installer as signed, trusted by SmartScreen, or publisher-verified.

## Official artifact

| File | Bytes | SHA-256 |
|---|---:|---|
| `juno-0.5.3-rc.1-setup.exe` | 156,002,342 | `8B46097B7BB6A582844A5E9C7880A84CFE28E25DB3D0C9183FE07BB59DE34EF3` |

Verify:

```powershell
Get-FileHash .\juno-0.5.3-rc.1-setup.exe -Algorithm SHA256
```

Download only from:

<https://github.com/tanishkfr/juno-beta/releases>

The release page is the only official source. Do not use third-party mirrors,
repacks or â€œfixedâ€ installers.

## What the checksum proves

SHA-256 proves that the file you downloaded is byte-for-byte the file named in the
release checksum. It does **not** prove who built it or that a publisher vouches
for it. The release page and the checksum file are hosted by the same publisher;
neither is a substitute for Authenticode.

## Windows security

- Do not disable Microsoft Defender, SmartScreen, Smart App Control, antivirus,
  firewall or any other Windows security control.
- If SmartScreen offers **More info â†’ Run anyway**, use it only after the checksum
  matches.
- If your organization blocks unsigned installers, stop. Do not attempt to bypass
  application control, WDAC, AppLocker or endpoint protection.
- Report the exact Windows message rather than working around a security block.

## Update behaviour

Juno 0.5.2 and later can update themselves from a signed feed once a release is announced there: Juno downloads it and installs it when you choose **Update & Restart**. Juno 0.5.1 and older cannot; install 0.5.3 by hand once.
The feed is verified with a public key built into the app before anything is downloaded, and the
installer's size and SHA-256 must match the signed record.

## Runtime and data handling

- The desktop server listens on loopback only. Remote access requires an explicit
  action and is not started by default.
- Provider credentials are stored through the Windows credential store and are
  write-only through the product UI.
- Optional browser, speech, Android and cloudflared assets are pinned by size and
  SHA-256 and verified before use.
- No API keys, OAuth tokens, private developer paths or `.env` files are packaged.
  The packaged tree is scanned for token shapes, private-key markers, development
  paths and test endpoints.
- The public distribution repository contains only release documentation and
  metadata. The application source remains private.
- Third-party licence and notice files ship in `resources/licenses/`, including
  the Apache-2.0 product licence, `NOTICE`, `THIRD-PARTY-NOTICES.md`,
  Electron/Chromium notices, and the licences for the bundled browser, CUA driver,
  Codex runtime, Boreal and speech components.

## Permission boundaries

Code and Mission work is authorized per task. File writes, commands and approvals
are scoped to what the task authorized; a read-only Code run fails validation if it
changed anything, and a Code change is staged for review before it is applied.
Ariadne verifies declared checks; it is not a general proof of every model claim.

## Reporting a vulnerability

Please report security problems privately. Do not open a public issue with exploit
details.

1. **Email `madebytanishk@gmail.com`** with:
   - the Juno version (`0.5.3-rc.1`) and Windows build;
   - the affected area (installer, local server, permissions, provider handling,
     update metadata, Code/Mission boundary);
   - reproduction steps and impact;
   - whether the issue is already public.
2. Alternatively use GitHubâ€™s private vulnerability reporting on this repository
   if it is enabled for your account.
3. **Never include** live API keys, tokens, cookies, credentials, personal data or
   private documents. Redact paths and screenshots.

What to expect: an acknowledgement when the report is reviewed, a request for a
minimal reproduction if needed, and credit if you want it. This is a public beta
with no guaranteed response time or bounty program.

Please do not test against other peopleâ€™s data, and do not run destructive tests
on work you cannot lose.
