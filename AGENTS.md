# Agent instructions — phone-omarchy

This is the **planning** repository for an experimental Sony Xperia XZ1
(`poplar`, G8341) port of Omamobile. It is not the userspace or kernel tree.

Grok Build (and other coding assistants) should load this file as the project
rules. Do not invent Cursor-only rule formats here.

## Law

When the work is Omamobile or linux-omamobile code, descriptors, runbooks, or
kernel patches, **upstream is law**. Read those documents before editing a
fork, and follow them exactly:

- https://github.com/derekross/omamobile/blob/main/AGENTS.md
- https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md

Related: `docs/DEVICES.md`, `docs/RELEASES.md`, and the kernel's
`coding-assistants.rst` when touching `linux-omamobile`.

If this file and upstream disagree on code style, tests, `device.conf`, or
evidence marks, **upstream wins**. This file only adds project-specific hard
rules and a map of where work lives.

## Hard rules

1. **Never enable UFS on poplar.** Do not set `UFS_RW`, do not turn on
   `&ufshc` or `&ufsphy` in a DTB, and do not probe, mount, or write internal
   storage from a bring-up kernel. Mainline yoshino disables those nodes
   because an unquirked probe can erase the bootloader (unrecoverable hard
   brick).
2. **Never commit IMEI, firmware, TA / trim-area dumps, calibration, vendor
   blobs, or boot/partition images.** Keep them off git (see `.gitignore`).
   Do not write an IMEI into issues, notes, or commit messages.
3. **Ask the human before every flash, unlock, or wipe**, and before any
   other step that can write the phone. Wait for an explicit yes.
4. **The agent never runs `fastboot`, `adb reboot`, `newflasher`, Emma, or
   any flash/unlock command on its own.** It may draft the exact command and
   the expected result. The owner types and watches phone-facing commands.
5. **Git trailers:** every agent-assisted commit gets a `Co-Authored-By`
   (or `Assisted-by`) trailer. **The agent never adds `Signed-off-by`.** The
   human signs off when a contribution requires it.

## Repo map

| Place | Role |
| --- | --- |
| **This repo** ([PedroPepeu/phone-omarchy](https://github.com/PedroPepeu/phone-omarchy)) | Planning: issues, Project 13, sprint notes, research, checklists, drafts. No device build artifacts. |
| [PedroPepeu/omamobile](https://github.com/PedroPepeu/omamobile) branch `sony-poplar-bringup` | Working fork of [derekross/omamobile](https://github.com/derekross/omamobile). `device/poplar/` and userspace work land here first. |
| [PedroPepeu/linux-omamobile](https://github.com/PedroPepeu/linux-omamobile) branch `sony-poplar-bringup` | Working fork of [derekross/linux-omamobile](https://github.com/derekross/linux-omamobile). Kernel / DTB work lands here first. |
| Upstream Derek Ross repos | The destination for a later PR, after something has actually run on this G8341. |

Do **not** open upstream issues or pull requests, and do not message
maintainers, unless the owner explicitly asks. A draft for the Omamobile
"working on sony-poplar" issue is in `docs/upstream-issue-draft.md` for the
owner to post themselves.

Work tree:

- Planning edits: this repository, branch `main`.
- Userspace / `device/poplar/`: the omamobile fork, branch `sony-poplar-bringup`.
- Kernel: the linux-omamobile fork, same branch name.
- Push only to PedroPepeu forks and to this planning repo. Never force-push
  upstream.

## How to work

- Follow Omamobile evidence marks: **[V]** verified against a cited source or
  a run on this phone, **[I]** inferred. Do not invent a boot log.
- Device files must match `device/dipper/` conventions for a ram-only,
  single-slot path: `BOOT_METHOD=ram-only`, empty `BOOT_IMAGES` and
  `UFS_RW`, SPDX headers, a `NOTES.md` and a gated runbook with a human
  checkpoint before every destructive or write-capable phone step.
- Run `tools/pr-check` in the omamobile fork before pushing that fork.
- Weekly status: add a note under `docs/status/` from `docs/status/TEMPLATE.md`.
- Sprint 0 laptop setup: `docs/home-checklist.md`.
- Board: [Project 13](https://github.com/users/PedroPepeu/projects/13). Keep
  the existing milestones and Status options (Backlog, Ready, In progress,
  Blocked, Review, Done). Prefer small, evidence-backed tickets. The project field **Work tree** marks whether a ticket is Planning, Fork, or Upstream work.
