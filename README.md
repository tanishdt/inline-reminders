# Inline Reminders

A separate, standalone Obsidian plugin by Tanish Vijay (https://tanish.digital). It does not need Raw to Structured Thoughts, Telegram, n8n, or a server. It runs locally on Markdown notes.

Type `/reminder` at the end of a line, choose Set reminder, select a date/time, and save. Alternatively use `Set reminder for current line`. `Show inline reminders` opens the overdue/upcoming list with note links and Done. A reminder is stored as a Markdown comment `<!-- inline-reminder:2026-12-24T15:30:00.000Z -->`; notices appear while Obsidian is open, including on restart for overdue reminders.

For a disposable vault, copy `manifest.json` and `main.js` into `.obsidian/plugins/inline-reminders/` then enable in Obsidian community plugin settings. Native runtime testing is pending; the helpers have passed synthetic tests. No data is transmitted, no actual vault was accessed. Review the project source before installing. Attribution: Tanish Vijay, https://tanish.digital.
