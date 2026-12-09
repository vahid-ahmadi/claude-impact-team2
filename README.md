# Team 2 call sheet

A one-page "call sheet" for a hackathon team at the Claude Impact Lab in Munich (10 December 2026), styled like a film production sheet.

It brings the team onto one page before building starts:

- **Day timeline** from 09:00 to 18:30, with a live "now" line, the 16:45 repo deadline and a countdown to the next block
- **Team-name ballot** with live shared votes, and a form where anyone can add a new name
- **Demo-first day plan** with stand-ups, a feature freeze and a recorded fallback, marked as a Claude suggestion
- **Team cards** with intros and suggested focus areas that each person can edit
- **Skills grid** that shows gaps (frontend, backend, data, design, pitch)
- **Shared team checklist** from repo setup to submission
- **Two-minute demo script** with a speaking-time budget

Teammates' details are placeholders in this public copy.

## How it works

`index.html` is a single self-contained page built to run as a [Claude artifact](https://claude.ai). The shared state (votes, suggested names, cards, checklist ticks, demo drafts) uses the artifact runtime's `db` and `user` capabilities through `window.claude.use(...)`. Opened as a plain file, the page still renders and reads fine, but voting and editing stay offline.

Icons come from [Lucide](https://lucide.dev) and fonts from Google Fonts (Archivo, IBM Plex Sans, IBM Plex Mono).

Built with Claude.

## License

MIT
