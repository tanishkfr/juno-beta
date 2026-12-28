# Privacy — Juno v0.5.5-rc.2 Beta

This page describes data handling for **Juno v0.5.5 Beta**, version `0.5.5-rc.2`. It is a plain
description of the beta implementation, not a legal privacy policy and not a substitute for your
AI provider's terms.

Juno is local-first, but not offline. It makes network requests when you use a provider, browser,
research, Code, connected apps or an optional download, and to check for updates.

Juno is built from another open-source project, OpenMausBot. Juno 0.5.5 no longer uses that
project's online services: its connected-apps relay, its account sign-in, its remote-access tunnel
and its analytics. The one thing still fetched from it is the browser engine download described
below. If you used 0.5.2, see [the correction](#a-correction-for-juno-052).

## What stays on your computer

Juno stores its data in:

```text
%APPDATA%\Juno        desktop state, logs, crash records, encrypted credentials
%USERPROFILE%\.juno   companions, conversations, memory, routines, Missions, Code work and files
```

These folders can contain private conversations, prompts, results, project paths and Code diffs.
Treat them as private data. The local server listens on loopback only; paired/remote flows are
desktop-scoped for this beta.

Since v0.5.1, local data routes require the desktop capability or a paired session, so another
Windows account on the same PC cannot read them. Health and static identity routes remain public.

While you were away keeps two small records on this PC: when you were last here and which chats
you have already seen. Nothing about it leaves your computer.

## What leaves your computer

### AI providers

When you send a message, the prompt and the context needed for that turn go to the provider you
selected. That can include conversation history, selected files or excerpts, Code workspace
content, tool results and system instructions. The provider handles that data under its own terms,
retention policy and billing. Juno does not proxy provider traffic through an owner-operated
service.

A connected provider may also be contacted when Juno starts, for example to list its models. AI
tools you install yourself, such as Claude Code or Codex, make their own requests under their own
terms.

### Connected apps

Connected apps such as Gmail, Slack and GitHub work only with your own Composio key. With a key
saved, Juno talks directly to [Composio](https://composio.dev): your sign-ins to those apps, and
the requests and results when a companion uses them, are handled by Composio under its terms and
your Composio account. Without a key none of this happens, and Juno tells you to add one.

Opening the list of apps loads their icons from Google's icon service (`google.com`,
`gstatic.com`), which can see which icons were asked for and your IP address. With a key, some
icons come from Composio.

### Optional downloads

Optional tools are downloaded when you choose to install them. The **browser engine** comes from
the GitHub releases of the original project
([milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot/releases)) and is checked
against a fixed fingerprint before it is used. The browser it drives, and other optional tools,
come from their own publishers.

### Phone and other devices

Phone access works over your home network, or over [Tailscale](https://tailscale.com) if you use
it. There is no sign-in and no relay run by Juno or the original project. Tailscale is a separate
service with its own terms.

### Code and Missions

Code runs through Juno's Code coordinator (Boreal) and the external OMP worker you installed.
Prompts, file excerpts and tool results needed for the run go to that worker's configured provider.
A Mission carries its authorized objective to the Code run.

### Tools and network access

If you authorize browser, research, computer or terminal tools, those tools can make network
requests and read or write files according to the permissions you granted. Those requests go to
the destinations involved, not to the Juno owner.

### Update metadata

Juno may request this public JSON file over HTTPS:

```text
https://tanishkfr.github.io/juno-update-feed/v2/beta/latest.juno.json
```

The request asks for release metadata only. It does not send conversations, account identifiers
or a Juno account identifier. GitHub Pages can see standard request information such as your IP
address and user agent. When a newer
release is announced there, Juno downloads the installer from GitHub and installs it only when
you choose Update & Restart. You can turn automatic checks off in Settings.

### Crash records and feedback

Juno keeps local crash and error records under `%APPDATA%\Juno\diagnostics`. Nothing is uploaded
automatically. Bug reports are prepared locally and opened in your own mail app; nothing is sent
until you press Send. Diagnostics are optional and allowlisted. See [FEEDBACK.md](../../FEEDBACK.md).

## Credentials

Provider keys and your Composio key are stored in Juno's desktop data folder using the operating system's encrypted
credential store (`credentials.bin`). The app reports whether a credential is configured but does
not display the value back. A copied profile is only usable by the same Windows user and machine
credential context. Do not share your profile folder or paste keys into a report.

Since v0.5.1, Juno moves an OpenAI-compatible provider key that v0.5.0 kept in plaintext configuration into
the encrypted credential store during upgrade.

## What Juno does not collect

Juno v0.5.5 has no product telemetry, analytics endpoint, advertising identifier or automatic
crash upload. It does not create a Juno account or require a cloud sign-in for the desktop app.
This does not cover providers, websites or the OMP worker you choose to use.

## A correction for Juno 0.5.2

The published 0.5.2 still used services run by the project Juno is built from, and this page did
not say so.

- **Connected apps.** At startup the installed app registered itself with that project's
  connected-apps relay. If you connected apps without your own Composio key, your app sign-ins,
  and the requests and results when those apps were used, went through that relay.
- **Account server.** At startup it contacted that project's account server
  (`accounts.openmausbot.com`), even if you had never signed in. If you signed in to use your phone
  away from home, it received your email address, computer name, system type, app version and an
  installation ID, and your phone could reach your computer through a tunnel at an address run by
  that project.
- **Analytics.** The "Usage analytics" switch showed as on, but nothing was sent at startup.
  Turning it off and on again started sending basic usage events, such as "app opened", to that
  project's analytics account (PostHog) until you closed the app.

Updating to 0.5.5 stops all of this. Sign-in tokens saved by 0.5.2 are left on your computer and
are not used. Updating does not delete anything those services already received.
