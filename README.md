# Juno v0.5.5 Beta — While you were away

Juno is a Windows desktop workspace for personal AI companions and coding work.
This repository is the public download and feedback channel for **Juno v0.5.5 Beta**.

**[Download Juno v0.5.5 Beta](https://github.com/tanishkfr/juno-beta/releases/tag/v0.5.5-rc.1)**

Windows 11 x64 · Public Beta · Unsigned installer

> The public release is titled **v0.5.5**. The installed application reports **`0.5.5-rc.1`**.
> This is not a stable general-availability release.

## New in v0.5.5

- **While you were away.** When you come back, a short note lists what needs you, what did not finish and what finished. Each line opens the real chat, Code work or Mission.
- **Edit and send again.** Change a message you sent; the earlier version is kept.
- **Search inside every chat** from the main search, and open the message it found.
- **Save a chat** as a Markdown file.
- **Keyboard shortcuts** list (Ctrl+/).

## Better

- One set of text sizes and one button style on every screen, with nothing important in tiny print.
- Missions speak in plain, friendly words. Permission, cost and failure are still spelled out exactly.
- Settings and the Computer screens are rebuilt to match the rest of Juno. Settings is one window in plain words, with technical detail behind Details, and Backups and Usage are part of it.
- Juno is now English only. If you had picked another language it opens in English, and your chats, settings and keys stay as they were.
- The Juno Cloud advert box is gone from Settings. The Cloud account page is still there.
- Juno opens a little faster.
- Each companion starts with everyday suggestions that suit it.
- The Mission form asks for your goal first. The rest is under More options.
- One name everywhere: companion, and New chat.

## Fixed

- An everyday message no longer opens the Mission form over the reply. A real software request gets a small suggestion you can dismiss.
- The sidebar button collapses the sidebar, and the buttons in the narrow-window sidebar can be clicked.
- Code notices a newly installed Code worker without a restart.
- A failed update check now shows when it ran.
- A chat that did not finish says why and offers Try again.
- An update that finished downloading before you closed Juno can now be installed.
- Juno no longer offers to ask Council for a plan after a run has ended.

## If you are coming from v0.5.1

v0.5.5 also includes what arrived in v0.5.2:

- Signed in-app updates: Juno can download an update and installs it when you choose Update & Restart.
- “Connected” means the provider was really reached.
- Connections & tools in Settings; an Attention inbox; internal team rooms.
- Code sessions and Missions survive restarts, and the Code worker is managed by Juno.

## Download and verify

| File | Size | SHA-256 |
|---|---:|---|
| `juno-0.5.5-rc.1-setup.exe` | 154,367,500 B | `5BE7020D19877F8D9FD37476DE9041E5A84711C6F5BE636B1CDB96AA0CD7F0C2` |

Also download `SHA256SUMS.txt` from the same release, then in PowerShell:

```powershell
Get-FileHash .\juno-0.5.5-rc.1-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected:

```text
5BE7020D19877F8D9FD37476DE9041E5A84711C6F5BE636B1CDB96AA0CD7F0C2  juno-0.5.5-rc.1-setup.exe
75412668B90BB8DCE52859919D0E101BB9980C062F79E8041A17D901AA551EE4  juno-0.5.5-rc.1-setup.exe.blockmap
```

The installer is **unsigned**. Windows may show Unknown Publisher or SmartScreen. Continue only
if the checksum matches. Do not disable Windows security protections.

## Requirements

- **Windows 11 x64**, the only qualified platform for this beta.
- **A provider account** for external models; account, network and quota are your responsibility.
- **Code work needs the OMP worker**, which you can install from Settings.
- **No administrator rights**: installation is per user.

## Updates and upgrading

Juno 0.5.2 and later can update themselves from a signed feed once a release is announced there: Juno downloads it and installs it when you choose **Update & Restart**. Juno 0.5.1 and older cannot; install 0.5.5 by hand once.

Updating from 0.5.2 inside the app: if you closed Juno after the update downloaded and **Update & Restart** says it could not continue, download the installer from the release page and run it. Your data stays.

Keep the previous installer and a backup in case you need to roll back. Close Juno, verify the checksum, run the installer, then reopen Juno. There is no in-place downgrade.

## Known issues and support

- [Known issues](KNOWN_ISSUES.md)
- [Installation and upgrade](INSTALL.md)
- [Privacy](PRIVACY.md)
- [Feedback](FEEDBACK.md)
- [Versioned v0.5.5 registry](support/v0.5.5-rc.1/known-issues.json)
- [All releases](https://github.com/tanishkfr/juno-beta/releases)
