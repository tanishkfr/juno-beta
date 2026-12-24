# Changelog

## v0.5.5 Beta — 2026-12-24

A new look, Code beside your chat, and a short note of what happened while you were away. Juno Cloud and usage analytics are gone; connected apps and phone access away from home now need your own setup.

### Two things that need you

- Connected apps such as Gmail and GitHub now need your own Composio key. The shared service they used before is gone. Add the key in Settings, Advanced, Keys & computer control.
- Using Juno from your phone away from home now needs Tailscale. Pairing over home Wi-Fi works as before.

### New

- **A new look.** Each companion has its own city along the top of the chat, with one message box and a simpler sidebar. A companion you make can have a city too.
- **Code beside your chat.** A chat and the Code work started from it read as one conversation, and the side panel shows changes and checks first.
- **A new Mission screen.** Your goal first, then what it may use, which approvals are still separate and what it costs.
- **While you were away.** When you come back, a short note lists what needs you, what did not finish and what finished. Each line opens the real chat, Code work or Mission.
- **Edit and send again.** Change a message you sent; the earlier version is kept.
- **Search inside every chat** from the main search, and open the message it found.
- **Save a chat** as a Markdown file.
- **Keyboard shortcuts** list (Ctrl+/).

### Removed

- Juno Cloud is gone: no sign-in, no Move to Cloud and no lending this computer. If you had signed in, Juno no longer contacts that account, lending stays off and nothing you saved is deleted. My Cloud, if it is in your list under Servers, stays there, and Juno now starts on this computer instead of opening it.
- Usage analytics is gone, including its switch in Settings.
- Juno is now English only. If you had picked another language it opens in English, and your chats, settings and keys stay as they were.

### Better

- Settings and the Computer screens are rebuilt to match the rest of Juno, with one set of text sizes and one button style.
- Missions speak in plain, friendly words. Permission, cost and failure are still spelled out exactly.
- Juno opens faster.
- Each companion starts with everyday suggestions that suit it.
- One name everywhere: companion, and New chat.

### Fixed

- An everyday message no longer opens the Mission form over the reply. A real software request gets a small suggestion you can dismiss.
- The sidebar button collapses the sidebar, and the buttons in the narrow-window sidebar can be clicked.
- Code notices a newly installed Code worker without a restart.
- A failed update check now shows when it ran.
- A chat that did not finish says why and offers Try again.
- An update that finished downloading before you closed Juno can now be installed.
- Juno no longer offers to ask Council for a plan after a run has ended.

### Distribution

- Windows 11 x64, unsigned installer.
- SHA-256: `BDF02DEF1CEB19DDA623A14746524619FA777C456C6AC9D93FA2B585D53F835D`.

## v0.5.2 Beta — 2026-11-20

- Signed in-app updates: Juno can download an update and installs it when you choose Update & Restart.
- “Connected” means the provider was really reached.
- Connections & tools in Settings; an Attention inbox; internal team rooms.
- Code sessions and Missions survive restarts, and the Code worker is managed by Juno.

## v0.5.1 Beta — 2026-11-16

A security and reliability maintenance release for the v0.5 public beta.

### Security

- Fixed isolation of local Juno data between separate Windows user accounts.
- Existing v0.5.0 users should upgrade manually.

### Reliability

- Fixed OpenCode managed installation and model discovery (`@opencode/cli` 2.x).
- Kept provider cards and model choices stable across restart.
- Fixed ChatGPT single-model save, restart state and quota-error classification.
- Rejected reasoning-only responses as final answers.
- Recovered safely from stale local conversation pointers.
- Added clean port-conflict fallback and restart-safe startup.

### Usability

- Clearer onboarding and provider setup states.
- Improved Settings, provider rows and companion selection.
- Smoother right-side workspace panel; spacing and accessibility corrections.

### Distribution

- Windows 11 x64, unsigned installer, manual updates.
- Signed update feed unchanged at `0.4.2-rc.3`; no in-app v0.5.1 announcement.
- SHA-256: `A4375A29888956BE688ADB1BC714A10D2F84B04BCB349676ABCA9B0CED3B09BF`.

## v0.5.0 Beta — 2026-11-15

Unified companion-first workspace, Code and Missions, provider setup, local-first storage and
optional runtime downloads. See the v0.5.0 release notes and support archive.
