# Changelog

## v0.5.3 Beta — 2026-12-23

While you were away: Juno tells you what happened when you come back.

### New

- **While you were away.** When you come back, a short note lists what needs you, what did not finish and what finished. Each line opens the real chat, Code work or Mission.
- **Edit and send again.** Change a message you sent; the earlier version is kept.
- **Search inside every chat** from the main search, and open the message it found.
- **Save a chat** as a Markdown file.
- **Keyboard shortcuts** list (Ctrl+/).

### Better

- Settings is one window in plain words. Technical detail is behind Details.
- Each companion starts with everyday suggestions that suit it.
- The Mission form asks for your goal first.
- One word everywhere: companion.

### Fixed

- An everyday message no longer opens the Mission form over the reply.
- The sidebar button collapses the sidebar, and the narrow-window sidebar can be clicked.
- Code notices a newly installed Code worker without a restart.
- A failed update check shows when it ran.
- A chat that did not finish says why and offers Try again.
- An update that finished downloading before you closed Juno can now be installed.

### Distribution

- Windows 11 x64, unsigned installer.
- SHA-256: `9A07B01B285526C71C4D8B4302830492A5EA5D09BB70B9691529FFFEA7B40D6E`.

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
