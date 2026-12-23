# Known issues and limitations — Juno v0.5.3 Beta

Release `0.5.3-rc.1` · 2026-12-23 · Windows 11 x64 · Unsigned

The same records are published as structured data at
[`support/v0.5.3-rc.1/known-issues.json`](support/v0.5.3-rc.1/known-issues.json). Older releases keep their own:
[v0.5.1](support/v0.5.1-rc.1/known-issues.json), [v0.5.0](support/v0.5.0-rc.1/known-issues.json),
[v0.4.2](support/v0.4.2/KNOWN_ISSUES.md). See [SECURITY.md](SECURITY.md) for security reports.

## Open limitations

1. **`windows-11-x64-only`**: Windows 11 x64 is the only qualified platform. Windows 10, ARM64, 32-bit Windows, macOS and Linux are not qualified.
2. **`unsigned-installer`**: The Windows installer is unsigned. Windows may show Unknown Publisher or SmartScreen. The checksum proves integrity, not who built the file.
3. **`updates-from-0-5-1`**: Juno 0.5.1 and older cannot update themselves. Those builds have no trusted update key, so 0.5.3 is a one-time manual install for them.
4. **`update-rehearsal-scope`**: The 0.5.2 to 0.5.3 update was rehearsed with test copies. The rehearsal used test builds, a local feed and throwaway keys. The published 0.5.2 build updating from the real feed has not been run.
5. **`update-after-restart-0-5-2`**: Updating from 0.5.2 can fail if you closed Juno after the download. Update & Restart can say the update could not continue, and Try again does not help. 0.5.3 fixes this for later updates.
6. **`no-in-place-downgrade`**: There is no in-place downgrade. An older beta may not understand data a newer build wrote.
7. **`translations-not-proofread`**: Other languages have not been proofread. Wording in languages other than English was changed by a script.
8. **`away-note-scope`**: While you were away has limits. It covers chats, Code work and Missions since you were last here. Routines have no page of their own.
9. **`live-runs-not-qualified`**: Live model, Code, Mission and Council runs were not part of this qualification. This release was checked with local stand-in providers. Real Code, Mission and Council runs against a paid provider were not repeated.
10. **`computer-input-not-exercised`**: Computer mouse and keyboard control was not tested. Screen observation and input control are not claimed for this release.
11. **`provider-access`**: External providers require your own access. Accounts, subscriptions, network access and quota are controlled by the provider.
12. **`code-requires-omp`**: Code work needs the OMP worker runtime. Juno bundles its Code coordinator and verifier but not OMP. Install it from Settings and connect a provider it can use.
13. **`no-workspace-spend-cap`**: There is no enforceable workspace-wide spending cap. Per-task ceilings apply, but Juno cannot enforce a hard limit across every provider.
14. **`remote-paired-unqualified`**: Keep actions in the desktop app. A live paired-device run was not part of this qualification.
15. **`accessibility-walkthrough-partial`**: Screen-reader walkthrough is partial. A full NVDA or Narrator session was not completed.
16. **`clean-vm-not-run`**: No clean Windows 11 machine run. Install and first run were checked on the build PC with a separate test identity.

## Resolved in v0.5.3

- `mission-form-over-chat`: The Mission form could open over an everyday reply. A small dismissible suggestion now appears only for real software requests.
- `sidebar-not-collapsing`: The sidebar button did nothing or could not be clicked. Fixed for wide and narrow windows.
- `code-worker-needs-restart`: Code needed a restart after installing its worker. The running app now notices it.
- `update-check-time`: A failed update check said Not checked yet. It now shows when the check ran.
- `failed-chat-no-reason`: A chat that did not finish could show no reason. It now says why and offers Try again.
