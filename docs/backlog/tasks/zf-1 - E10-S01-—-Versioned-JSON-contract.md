---
id: ZF-1
title: E10-S01 — Versioned JSON contract
status: To Do
assignee: []
created_date: '2026-12-02T12:18:29Z'
labels:
  - E10-S01
milestone: m-0
dependencies: []
references:
  - E01-S19
  - E01-S20
  - E09-S01
type: story
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
As a zed-aosp maintainer, I want one versioned `--json` contract consumed by the
fork and the tasks, so that the fork never parses text nor computes anything.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 every JSON output (`aosp-device list`, `status`, `doctor`) carries a schema version; a test checks each entry has a fork-free task
<!-- AC:END -->
