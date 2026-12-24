# Juno v0.5.5 Beta — While you were away

**Public beta · Windows 11 x64 · Version 0.5.5 · Unsigned installer**

A new look, Code beside your chat, and a short note of what happened while you were away. Juno Cloud and usage analytics are gone; connected apps and phone access away from home now need your own setup.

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


## Also new since v0.5.1 (from v0.5.2)

- Signed in-app updates: Juno can download an update and installs it when you choose Update & Restart.
- “Connected” means the provider was really reached.
- Connections & tools in Settings; an Attention inbox; internal team rooms.
- Code sessions and Missions survive restarts, and the Code worker is managed by Juno.

## Download

| File | Size |
|---|---:|
| `juno-0.5.5-rc.2-setup.exe` | 154,282,619 bytes (147.1 MiB) |

https://github.com/tanishkfr/juno-beta/releases/tag/v0.5.5-rc.2

## Verify before installing

```powershell
Get-FileHash .\juno-0.5.5-rc.2-setup.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Expected:

```text
BDF02DEF1CEB19DDA623A14746524619FA777C456C6AC9D93FA2B585D53F835D  juno-0.5.5-rc.2-setup.exe
45277D9663311844DB65B389C2883F89D20FDDA298D21A958D79BE71DC2F03F0  juno-0.5.5-rc.2-setup.exe.blockmap
```

## Updates

Juno 0.5.2 and later can update themselves from a signed feed once a release is announced there: Juno downloads it and installs it when you choose **Update & Restart**. Juno 0.5.1 and older cannot; install 0.5.5 by hand once.

## Upgrading

Updating from 0.5.2 inside the app: if you closed Juno after the update downloaded and **Update & Restart** says it could not continue, download the installer from the release page and run it. Your data stays.

Windows x64. Juno 0.5.2 upgrades in place. Keep the previous installer and a backup in case you need to roll back.

## Known issues

See [KNOWN_ISSUES.md](KNOWN_ISSUES.md).
