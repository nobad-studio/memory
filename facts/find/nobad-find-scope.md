---
name: nobad-find-scope
description: NOBAD Find: private Windows file search in nobad-studio/find; latest 1.3.2 (2026-12-07); browser search is optional; activity timeline out of scope
type: decision
date: 2026-12-07
---

NOBAD Find is a private Windows desktop app in `nobad-studio/find`, released on the website. Releases through 0.8.5
remain in `nobad-studio/Nobad-VPN`; 0.9.0 onward are in its own repository. Latest: 1.3.2, published 2026-12-07.
The maintainer wants local files first, with clearly identified browser matches below them in both search windows.
It searches local files offline; optional browser search covers history, bookmarks, downloads and (if enabled) saved
login site names (user names where supported; Firefox: site only), never passwords or page contents. 1.2.0 adds measured PC-fit model suggestions, Quiet /
Balanced / Fast performance goals, more responsive indexing/search UI, and an About version sourced from the running
engine. Out of scope: activity timeline/usage history. See `docs/ai/ideas/nobad-find.md`.

**Why:** the maintainer asked to release it and list it everywhere.
**How to apply:** treat it like NOBAD VPN for releases (see find-releases-from-ci) and site listings.
