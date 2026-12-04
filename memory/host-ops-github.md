---
name: host-ops-github
description: host-ops-test is published at github.com/cainiao524/HD2-Host-Operations (public); what is and isn't in it
metadata:
  type: reference
---

Published 2026-11-26 (test21): https://github.com/cainiao524/HD2-Host-Operations, public, prerelease v0.3.0-test21 with the zip.
Repo = src, build.py, hellforge-mod.json, README/TEST, a sanitized AGENTS.md (no 「和使用者合作」/memory/scratchpad sections, no C:\Users path), tests (incl. sync_code_test.c), tools/ (generator scripts copied from analysis/).
Deliberately NOT published: game.dll memory image, extracted game strings JSON, reference mod 0.2.0, build/dist, ImGui (README says to download v1.91.8 into third_party/).
The repo was built from a scratchpad staging copy, not from the project folder (the local AGENTS.md keeps its private notes). To update: clone it, copy changed files, re-sanitize AGENTS.md. Related: [[custom-mission-group-goal]]
