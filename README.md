# Juno v0.5.3 Beta — While you were away

Juno is a Windows desktop workspace for personal AI companions and coding work.
This repository is the public download and feedback channel for **Juno v0.5.3 Beta**.

**[Download Juno v0.5.3 Beta](https://github.com/tanishkfr/juno-beta/releases/tag/v0.5.3-rc.1)**

Windows 11 x64 · Public Beta · Unsigned installer

> The public release is titled **v0.5.3**. The installed application reports **`0.5.3-rc.1`**.
> This is not a stable general-availability release.

## New in v0.5.3

- **While you were away.** When you come back, a short note lists what needs you, what did not finish and what finished. Each line opens the real chat, Code work or Mission.
- **Edit and send again.** Change a message you sent; the earlier version is kept.
- **Search inside every chat** from the main search, and open the message it found.
- **Save a chat** as a Markdown file.
- **Keyboard shortcuts** list (Ctrl+/).

## Better

- Settings is one window in plain words. Technical detail is behind Details.
- Each companion starts with everyday suggestions that suit it.
- The Mission form asks for your goal first.
- One word everywhere: companion.

## Fixed

- An everyday message no longer opens the Mission form over the reply.
- The sidebar button collapses the sidebar, and the narrow-window sidebar can be clicked.
- Code notices a newly installed Code worker without a restart.
- A failed update check shows when it ran.
- A chat that did not finish says why and offers Try again.
- An update that finished downloading before you closed Juno can now be installed.

## If you are coming from v0.5.1

v0.5.3 also includes what arrived in v0.5.2:

- Signed in-app updates: Juno can download an update and installs it when you choose Update & Restart.
- “Connected” means the provider was really reached.
- Connections & tools in Settings; an Attention inbox; internal team rooms.
- Code sessions and Missions survive restarts, and the Code worker is managed by Juno.

## Download and verify

| File | Size | SHA-256 |
|---|---:|---|
| `juno-0.5.3-rc.1-setup.exe` | 156,002,840 B | `9A07B01B285526C71C4D8B4302830492A5EA5D09BB70B9691529FFFEA7B40D6E` |

Also download `SHA256SUMS.txt` from the same release, then in PowerShell:

```powershell
Get-FileHash .\juno-0.5.3-rc.1-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected:

```text
9A07B01B285526C71C4D8B4302830492A5EA5D09BB70B9691529FFFEA7B40D6E  juno-0.5.3-rc.1-setup.exe
```

The installer is **unsigned**. Windows may show Unknown Publisher or SmartScreen. Continue only
if the checksum matches. Do not disable Windows security protections.

## Requirements

- **Windows 11 x64**, the only qualified platform for this beta.
- **A provider account** for external models; account, network and quota are your responsibility.
- **Code work needs the OMP worker**, which you can install from Settings.
- **No administrator rights**: installation is per user.

## Updates and upgrading

Juno 0.5.2 and later can update themselves from a signed feed once a release is announced there: Juno downloads it and installs it when you choose **Update & Restart**. Juno 0.5.1 and older cannot; install 0.5.3 by hand once.

Keep a backup if you want a way back, close Juno, verify the checksum, run the installer, then
reopen Juno. There is no in-place downgrade.

## Known issues and support

- [Known issues](KNOWN_ISSUES.md)
- [Installation and upgrade](INSTALL.md)
- [Privacy](PRIVACY.md)
- [Feedback](FEEDBACK.md)
- [Versioned v0.5.3 registry](support/v0.5.3-rc.1/known-issues.json)
- [All releases](https://github.com/tanishkfr/juno-beta/releases)
