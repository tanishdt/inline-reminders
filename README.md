# Inline Reminders

A separate, standalone Obsidian plugin by Tanish Vijay (https://tanish.digital). It does not need Raw to Structured Thoughts, Telegram, n8n, or a server. It runs locally on Markdown notes.

Type `/reminder` at the end of a line, choose Set reminder, select a date/time, and save. Alternatively use `Set reminder for current line`. `Show inline reminders` opens the overdue/upcoming list with note links and Done. A reminder is stored as a Markdown comment `<!-- inline-reminder:2026-12-24T15:30:00.000Z -->`; notices appear while Obsidian is open, including on restart for overdue reminders.

## Installation

**Latest stable release: [0.1.1](https://github.com/tanishdt/inline-reminders/releases/tag/0.1.1).** Requires Obsidian 1.5.0 or later.

- With [BRAT](https://github.com/TfTHacker/obsidian42-brat), run **BRAT: Add a beta plugin for testing**, paste `https://github.com/tanishdt/inline-reminders` and enable **Inline Reminders** under Community plugins.
- Or download `manifest.json` and `main.js` from the [latest release](https://github.com/tanishdt/inline-reminders/releases/latest), place both files directly in `.obsidian/plugins/inline-reminders/`, reload Obsidian and enable the plugin. No stylesheet is required.

Use a disposable vault first. Automated tests and a synthetic slash-command, date selection, saved reminder, overdue notification and Done workflow passed; native Obsidian runtime testing remains pending. Reminders are local to Obsidian, so they do not send notifications while the app is closed. No data is transmitted. Review the source before installing.

Attribution: Tanish Vijay, https://tanish.digital.
