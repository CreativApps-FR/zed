---
id: m-0
title: "E10 — Visual fork"
---

## Description

**Goal:** panels and buttons in Zed for what tasks and the terminal already do,
in an optional fork that holds no logic.

**Rules:**
- every fork element has a fork-free equivalent (task or terminal output);
- the fork only renders the JSON a capability binary prints;
- the patch is one new crate plus a few lines in Zed;
- the fork lives in its own public repository (a GitHub fork of
  `zed-industries/zed`, branch `aosp`), never in zed-aosp: the Zed crates a
  panel links (`workspace`, …) are GPL-3.0-or-later while zed-aosp is Apache-2.0, the fork follows Zed's release cadence,
  and a separate repository cannot import zed-aosp's logic, only run its
  binaries; zed-aosp owns the JSON contract (E10-S01) and knows nothing of the fork.

**Scope:** device panel, status bar badge, Gen/Doctor buttons, source-set panel.

**Out of scope:** Cuttlefish panel; module tree panel; streaming updates.

**Gate:** SDV scope opened over SSH from macOS in the forked Zed.

**Limits:**

- Zed has no UI API for extensions (RFC https://github.com/zed-industries/zed/discussions/53403; `zed-industries/embedded_gpui` is experimental). If one lands, the panels move to an extension and the fork goes away.
