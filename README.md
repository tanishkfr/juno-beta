# Juno v0.5.5 Beta — While you were away

Juno is a Windows desktop workspace for personal AI companions and coding work.
This repository is the public download and feedback channel for **Juno v0.5.5 Beta**.

**[Download Juno v0.5.5 Beta](https://github.com/tanishkfr/juno-beta/releases/tag/v0.5.5-rc.2)**

Windows 11 x64 · Public Beta · Unsigned installer

> The public release is titled **v0.5.5**. The installed application reports **`0.5.5-rc.2`**.
> This is not a stable general-availability release.

A new look, Code beside your chat, and a short note of what happened while you were away. Juno Cloud and usage analytics are gone; connected apps and phone access away from home now need your own setup. These notes cover what changed since 0.5.2.

## Two things that need you

- Connected apps such as Gmail and GitHub now need your own Composio key. The shared service they used before is gone. Add the key in Settings, Advanced, Keys & computer control.
- Using Juno from your phone away from home now needs Tailscale. Pairing over home Wi-Fi works as before.

## New

- **A new look.** Each companion has its own city along the top of the chat, with one message box and a simpler sidebar. A companion you make can have a city too.
- **Code beside your chat.** A chat and the Code work started from it read as one conversation, and the side panel shows changes and checks first.
- **A new Mission screen.** Your goal first, then what it may use, which approvals are still separate and what it costs.
- **While you were away.** When you come back, a short note lists what needs you, what did not finish and what finished. Each line opens the real chat, Code work or Mission.
- **Edit and send again.** Change a message you sent; the earlier version is kept.
- **Search inside every chat** from the main search, and open the message it found.
- **Save a chat** as a Markdown file.
- **Keyboard shortcuts** list (Ctrl+/).

## Removed

- Juno Cloud is gone: no sign-in, no Move to Cloud and no lending this computer. If you had signed in, Juno no longer contacts that account, lending stays off and nothing you saved is deleted. My Cloud, if it is in your list under Servers, stays there, and Juno now starts on this computer instead of opening it.
- Usage analytics is gone, including its switch in Settings.
- Juno is now English only. If you had picked another language it opens in English, and your chats, settings and keys stay as they were.

## Better

- Settings and the Computer screens are rebuilt to match the rest of Juno, with one set of text sizes and one button style.
- Missions speak in plain, friendly words. Permission, cost and failure are still spelled out exactly.
- Juno opens faster.
- Each companion starts with everyday suggestions that suit it.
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
| `juno-0.5.5-rc.2-setup.exe` | 154,282,619 B | `BDF02DEF1CEB19DDA623A14746524619FA777C456C6AC9D93FA2B585D53F835D` |

Also download `SHA256SUMS.txt` from the same release, then in PowerShell:

```powershell
Get-FileHash .\juno-0.5.5-rc.2-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected:

```text
BDF02DEF1CEB19DDA623A14746524619FA777C456C6AC9D93FA2B585D53F835D  juno-0.5.5-rc.2-setup.exe
45277D9663311844DB65B389C2883F89D20FDDA298D21A958D79BE71DC2F03F0  juno-0.5.5-rc.2-setup.exe.blockmap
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
- [Versioned v0.5.5 registry](support/v0.5.5-rc.2/known-issues.json)
- [All releases](https://github.com/tanishkfr/juno-beta/releases)
