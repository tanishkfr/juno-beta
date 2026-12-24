# Known issues and limitations — Juno v0.5.5 Beta

Release `0.5.5-rc.1` · 2026-12-24 · Windows 11 x64 · Unsigned

The same records are published as structured data at
[`support/v0.5.5-rc.1/known-issues.json`](support/v0.5.5-rc.1/known-issues.json). Older releases keep their own:
[v0.5.1](support/v0.5.1-rc.1/known-issues.json), [v0.5.0](support/v0.5.0-rc.1/known-issues.json),
[v0.4.2](support/v0.4.2/KNOWN_ISSUES.md). See [SECURITY.md](SECURITY.md) for security reports.

## Before you install

1. **`unsigned-installer`**: The Windows installer is not signed. Windows may show "Unknown Publisher" or a SmartScreen warning.
2. **`update-after-restart-0-5-2`**: Updating from 0.5.2 inside the app has one trap. If you closed Juno after the update downloaded, Update & Restart can say "The update could not continue", and Try again does not help. Download the installer from the release page and run it. Your data stays. 0.5.5 fixes this for later updates.
3. **`keep-backup-and-installer`**: Keep the previous installer and a backup in case you need to roll back.

## In the app

4. **`away-note-scope`**: While you were away covers chats, Code work and Missions since you were last here. Routines have no page of their own.
5. **`provider-access`**: AI providers need your own account, network access and quota.

## Not tested for this release candidate

6. **`live-runs-not-qualified`**: Real AI providers: chat, Code, Mission and Council runs used test stand-ins or were not run.
7. **`computer-input-not-exercised`**: Computer input (letting a companion use the mouse and keyboard) was not tested.
8. **`update-rehearsal-scope`**: An update from the real public feed was not tested. The update was rehearsed on this PC only, with test keys.
9. **`clean-vm-not-run`**: A clean or second PC and Windows 10 were not tested.
10. **`accessibility-walkthrough-partial`**: Screen readers and other assistive technology were not tested.
