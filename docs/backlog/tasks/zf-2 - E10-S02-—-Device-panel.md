---
id: ZF-2
title: E10-S02 — Device panel
status: To Do
assignee: []
created_date: '2026-12-02T12:18:31Z'
labels:
  - E10-S02
milestone: m-0
dependencies: []
references:
  - >-
    verified 2026-11-06 — a panel runs a remote command with
    `RemoteClient::build_command(…
  - Interactive::No)` + local `.output()`
type: story
ordinal: 2000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
As a platform developer, I want a panel listing the server's devices with a
**Sync** button, so that I see and pick devices without a terminal.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 **Sync** runs `aosp-device list --json` on the remote host and renders the list
- [ ] #2 clicking a device sets it current (E09-S07)
- [ ] #3 the binary is called by absolute path (the remote command runs in a non-interactive shell)
<!-- AC:END -->
