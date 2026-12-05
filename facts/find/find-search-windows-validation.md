---
name: find-search-windows-validation
description: NOBAD Find: preserve search quality and measure Windows background cost before tuning the governor
type: open
date: 2026-12-05
---

The maintainer asked to improve or preserve Find’s search quality while reducing Windows background work.
Record progress in `docs/ai/work-journal.md` and `ROADMAP.md` in `nobad-studio/find`.

Compare recall and ranking on filename, content, meaning, and photo queries before changing ranking globally.
Use a whole-PC index for latency checks, with English and Hindi queries. Profile the Windows tray and indexing on
AC and battery before changing governor timing. Check that new files still appear promptly in search.
<the fact in a few lines; for decisions add **Why:** and **How to apply:**>
