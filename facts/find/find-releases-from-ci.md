---
name: find-releases-from-ci
description: NOBAD Find releases are CI-built and attested in nobad-studio/find; latest is 1.3.0 (2026-12-06); 0.8.5 and older stay in Nobad-VPN
type: decision
date: 2026-12-06
---

Tag `find-vX.Y.Z` on `main` of nobad-studio/find -> `.github/workflows/find-release.yml` builds on a clean runner,
attests the installer and publishes the GitHub Release with `--latest`. Latest: 1.3.0, published 2026-12-06.
Playbook: `docs/ai/playbooks/release-find.md` there. Releases 0.6.0 to 0.8.5 stay in nobad-studio/Nobad-VPN;
check them with `-R nobad-studio/Nobad-VPN`. The website's `releases/find/releases.json` is updated after release
by `scripts/publish_find_release.py`, which checks the published SHA-256 against GitHub's asset digest.

**Why:** same trust model as NOBAD VPN; attestations name the repo that built them, so old releases can't move.
**How to apply:** never publish manually; tag the merged version and let CI build, attest and publish it. Never
re-upload or move a published release.
