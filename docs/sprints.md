# Sprints and tickets — XZ1 poplar / Omamobile

Board of record: [PedroPepeu/phone-omarchy](https://github.com/PedroPepeu/phone-omarchy) (created 2026-12-03, America/Recife).

This is the working backlog for the experimental port Pepeu chose. Compatibility and rollback remain in `device.md` and `rollback.md`. The high-level plan in `plan.md` points here.

**Chosen route:** USB-C only, no microSD. `fastboot boot` a mainline MSM8998 kernel + poplar DTB into RAM. Rootfs (Arch Linux ARM, reusing Omamobile's Hyprland + Omarchy userland) is served from the Omarchy PC over USB gadget networking (NFS root or nbd). The phone stays tethered. **UFS is never enabled** (mainline yoshino DT: probing without quirks can erase the bootloader — unrecoverable hard brick).

**Objectives (prefer upstream over a fork):**

- **A first:** support older non-A/B phones, starting with XZ1 (`poplar`). Manual bring-up; every step is written down as the installer spec.
- **B later:** a device-agnostic desktop installer (inspired by Henrik Klee's Omarchy A Rust/GPUI installer: connect, prepare storage, install), with per-device config files and A/B vs non-A/B strategies. Low-cost design work can run in parallel; full coding starts after poplar boots reliably.

Sprints are **two weeks**, scoped for work done alongside other projects. Dates follow the GitHub milestones (Sprint 0 starts 2026-12-07), not a contract. Pull unfinished tickets forward rather than stuffing a sprint. See [Estimates and capacity](#estimates-and-capacity) for day estimates and overload notes.

---

## GitHub setup

**Do not file personal prep tickets (backups, unlock, IMEI-adjacent work) on the upstream Omamobile repos.**

### Repos

| Repo | Role |
| --- | --- |
| [PedroPepeu/phone-omarchy](https://github.com/PedroPepeu/phone-omarchy) | **Planning / board of record.** Issues = tickets below, milestones = sprints, [Project 13](https://github.com/users/PedroPepeu/projects/13). Public. Holds notes, checklists, drafts, and weekly status; no Sony firmware, no TA dumps, no IMEI, no calibration. [AGENTS.md](../AGENTS.md) is the agent-rules file. |
| [PedroPepeu/omamobile](https://github.com/PedroPepeu/omamobile) branch [`sony-poplar-bringup`](https://github.com/PedroPepeu/omamobile/tree/sony-poplar-bringup) | **Working userspace fork** of derekross/omamobile. `device/poplar/` and related code land here first. Push only to this fork. |
| [PedroPepeu/linux-omamobile](https://github.com/PedroPepeu/linux-omamobile) branch [`sony-poplar-bringup`](https://github.com/PedroPepeu/linux-omamobile/tree/sony-poplar-bringup) | **Working kernel fork** of derekross/linux-omamobile. Device-tree and driver commits land here first. |
| [derekross/omamobile](https://github.com/derekross/omamobile) | Upstream userspace. Open a "working on sony-poplar" issue here when bring-up starts so work does not overlap ([docs/DEVICES.md](https://github.com/derekross/omamobile/blob/main/docs/DEVICES.md), [CONTRIBUTING.md](https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md) §5). The owner posts that issue themselves from [docs/upstream-issue-draft.md](upstream-issue-draft.md). PRs go here only after something has run on the phone, not as a long-lived divergence. |
| [derekross/linux-omamobile](https://github.com/derekross/linux-omamobile) | Upstream kernel (`omamobile` branch). One logical change per commit ([CONTRIBUTING.md](https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md) §6.2). |
| [derekross/omamobile-installer](https://github.com/derekross/omamobile-installer) | Upstream installer ("one core for the desktop app and the web flasher"). Objective B should extend this and [docs/INSTALL-EXPERIENCE-PLAN.md](https://github.com/derekross/omamobile/blob/main/docs/INSTALL-EXPERIENCE-PLAN.md), not start a third installer. |

Link planning issues to the fork branch (and later to upstream issues/PRs) in the ticket body. Project 13 has a **Work tree** field (`Planning` / `Fork` / `Upstream`; GitHub reserves the name Repo) for that split. The website still points at the Derek Ross repos; a later org rename is possible ([Omamobile rename note](https://omamobile.org/news/2026-11-23-a-new-name-omamobile/)).

Do not open upstream issues or pull requests unless the owner explicitly asks. Weekly status notes live in [docs/status/](status/TEMPLATE.md); a recurring STA ticket tracks them.

Laptop commands for Sprint 0's first tickets are in [docs/home-checklist.md](home-checklist.md).

### Labels (on the PedroPepeu repo)

Use exactly these five, plus GitHub's built-in state:

- `device-support` — poplar/yoshino bring-up (objective A)
- `installer` — installer design or code (objective B)
- `docs` — runbooks, notes, specs
- `upstream` — reading or contributing to Omamobile / linux-omamobile / omamobile-installer
- `risk` — can brick, wipe, or permanently lose DRM/warranty

Mark every ticket that unlocks, factory-resets, or writes phone storage as **destructive** in the title or first line, and apply `risk`.

### Milestones and board

- One **milestone per sprint** (`Sprint 0 — Prep and unlock`, `Sprint 1 — First RAM boot`, …).
- GitHub Project (board) columns: **Backlog** → **Ready** → **In progress** → **Blocked** → **Review** → **Done**.
- Only the current sprint's tickets sit in Ready / In progress. Everything else stays in Backlog, already assigned to a later milestone.
- Definition of done for a bring-up ticket: the acceptance criteria ran on this G8341, the result is in `device/poplar/NOTES.md` on the omamobile fork (draft already started) with date, kernel version, and [V]/[I] as Omamobile asks ([CONTRIBUTING.md](https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md) §1, §5.5).

### Ticket IDs

- `POP-xx` — poplar device work
- `UPS-xx` — upstream survey / process
- `INS-xx` — installer

When creating GitHub issues, put the ID in the title (`POP-03: Archive G8341 stock firmware`).

---

## Omamobile upstream (checked 2026-12-03)

Primary sources:

- https://omamobile.org/
- https://github.com/derekross/omamobile
- https://github.com/derekross/omamobile/blob/main/README.md
- https://github.com/derekross/omamobile/blob/main/LICENSE
- https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md
- https://github.com/derekross/omamobile/blob/main/docs/DEVICES.md
- https://github.com/derekross/omamobile/blob/main/docs/RELEASES.md
- https://github.com/derekross/linux-omamobile
- https://github.com/derekross/omamobile-installer

**License.** The main repo is **MIT** (Copyright 2026 Derek Ross and Omamobile contributors), except where a file's SPDX header says otherwise. Kernel patches and board dtbo source are **GPL-2.0**. Google's boot-control port stays **Apache-2.0**. Some packages are **GPL-3.0** as a whole (apps, keyboard layouts). PKGBUILDs derived from Arch may be **0BSD**. Every new file needs an SPDX header. Proprietary firmware and calibration are **never committed**; scripts extract them from the owner's own factory image on their machine.

**How to contribute.** Start with [CONTRIBUTING.md](https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md). AI helpers also read `AGENTS.md`. Open an issue before starting a new device so efforts do not overlap. Kernel: one commit per logical change, bindings then driver then DTS. PRs run `tools/pr-check` and `tests/all`; a device or kernel change also needs a `tools/phone-smoke` report from the phone it affects (no serials/MACs). Prefer patches that can go upstream (Linux, Mesa, Hyprland, Omarchy).

**Device-support structure (use this layout in tickets):**

| Path | What it is |
| --- | --- |
| `device/<codename>/device.conf` | Descriptor (`KEY=value`, no shell). Identity, DTB, `BOOT_METHOD`, `BOOT_IMAGES`, storage allowlists. Schema in `docs/RELEASES.md`. |
| `device/<codename>/NOTES.md`, `BRINGUP-M1.md`, `*-PLAN.md` | Evidence, newest first; one plan per subsystem. |
| `packages/omamobile-device-<codename>/` | Device userspace package. |
| `bin/omamobile`, `tools/build-rootfs`, `tools/install-phone`, `tools/install-guided` | Build, images, current CLI installer. |
| `docs/DEVICES.md`, `docs/ROADMAP.md`, `docs/INSTALL-EXPERIENCE-PLAN.md` | Matrix, roadmap, guided-install / desktop-app plan (M1 CLI, M3 desktop app, M4 web flasher). |
| `~/omamobile-kernel/linux` published as `derekross/linux-omamobile` | Kernel. |

**Safety model ([CONTRIBUTING.md](https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md) §3):** On A/B phones, Omamobile lives only on **slot B**; stock stays on slot A; only named `_b` boot images and `userdata` are written. There is already a **“Phones without A/B slots”** subsection: a single-slot phone can be supported, but the device's entry must exist first, only named boot partitions + `userdata` may be written, a full read-only backup is required before the first flash, and the storage guard must be in place **before UFS is enabled**. The first listed single-slot entry is Xiaomi Mi 8 (`dipper`): installer may write `boot` only.

**Bring-up methods already in the tree (prior art for poplar):**

- `BOOT_METHOD=ram-only` — e.g. `device/dipper/device.conf`: empty `BOOT_IMAGES` / `UFS_RW`, no persistent install.
- `BOOT_METHOD=android-v0` — e.g. `device/enchilada/device.conf`: `fastboot boot` a header-v0 image; flash/push/installer refuse this method until a §3.1 entry exists.
- Dipper already booted **NFS root** of a generic Arch Linux ARM test root over USB, RAM-only, **no UFS write** (`device/dipper/NOTES.md`, 2026-11-09/10; Omamobile PR #503 / `OMAMOBILE_NFSROOT`). Link-loss recovery was untested; the export was not an Omarchy rootfs.

**Implication for poplar:** during objective A, the descriptor should be `BOOT_METHOD=ram-only` (or a documented USB-root variant) and must **not** enable the UFS controller at all — the yoshino hard-brick warning is stricter than “mount read-only.” A later persistent install is out of scope until a proven UFS quirk exists. Do not propose flashing `boot` or `userdata` on poplar in early PRs.

---

## Estimates and capacity

Estimates are **focused working days** (half days allowed) for work done **part-time alongside other projects**. Assumed capacity is **5 focused days per 2-week sprint** (about 2.5 days/week; a tight band is 4–6). The point estimate is the expected effort; the range is best case–worst case. Kernel, display, and GPU bring-up can blow a sprint — those tickets say so in the range.

Sprint **windows match the GitHub milestones**: Sprint 0 starts **2026-12-07**, then two-week cadences through Sprint 11 (due 2027-05-24), in America/Recife. (Earlier draft windows started 2026-12-03; the board dates are the ones to use.) Each sprint ticket has a Start date and Target date on [the project](https://github.com/users/PedroPepeu/projects/13), sequenced by dependencies, so a Roadmap view can show them. Icebox items are estimated only roughly, or left empty if the scope is unknowable, and have no dates.

Do not move tickets between sprints without approval. If a sprint is over capacity, pull unfinished work forward or cut scope rather than stuffing more in.

### Recurring: weekly status (STA)

Each Thursday (America/Recife), write a note from [docs/status/TEMPLATE.md](status/TEMPLATE.md) into `docs/status/YYYY-MM-DD.md`, commit it on this repo, and comment on the standing **STA-01** issue with the link. The first note is [docs/status/2026-12-03.md](status/2026-12-03.md). Estimate about **0.25 day per week**; do not multiply that into the 55.5-day sprint-0–11 point total. Keep STA-01 open as the recurring ticket (no extra milestone required).


---

## Sprint 0 — Prep, unlock, and upstream map

**Window:** 2026-12-07 to 2026-12-20 (America/Recife; GitHub milestone due 2026-12-21).

**Goal:** The PC can talk to the phone; personal data and a G8341 stock firmware set are saved; a trim-area dump is attempted; the bootloader is unlocked only after that; Omamobile's real layout and an installer sketch are on paper. No Linux is booted yet.

`POP-01`–`POP-04` and `UPS-01`/`INS-01` can start immediately. `POP-05` is last and is the only unlock.

### POP-01 — Install PC toolchain

- **Labels:** `device-support`
- **Depends on:** none
- **Destructive:** no
- **Estimate:** 0.5 days (range 0.5–1). Board dates: 2026-12-07 → 2026-12-08
- **Description:** On the Omarchy PC, follow [docs/home-checklist.md](home-checklist.md): install `adb`, `fastboot` (`extra/android-tools`), a cable that actually enumerates the XZ1, udev rules only if permissions fail, and kernel-build dependencies (and optionally Docker, which Omamobile uses). Confirm the phone is visible in Android (`adb devices`) and, after a button test with the phone still locked, that fastboot is reachable (`fastboot devices`) without unlocking. The owner types phone-facing commands; the agent does not.
- **Acceptance:** From the PC, `adb devices` shows the G8341 while Android is up. Entering fastboot with Vol+ / Power (blue LED, per the pmOS wiki) and `fastboot getvar product` (or `getvar all` redacted) returns, then the phone reboots to Android. A short tools checklist is written in the notes.
### POP-02 — Back up personal data off the phone

- **Labels:** `docs`, `risk`
- **Depends on:** none (can run with POP-01)
- **Destructive:** no (but unlock later will wipe the phone)
- **Estimate:** 0.5 days (range 0.5–1.5). Board dates: 2026-12-07 → 2026-12-09. Time depends on how much personal data is on the phone.
- **Description:** Copy photos, messages, accounts and anything else needed off the G8341 to the PC or other storage. Unlock will factory-reset the device (Sony).
- **Acceptance:** Owner confirms a backup exists off the phone and is readable. A note records *what kinds* of data were saved, not secrets or account passwords.
### POP-03 — Archive G8341 stock firmware (Emma / XperiFirm)

- **Labels:** `docs`, `risk`
- **Depends on:** none (USB maybe useful; not required to start a download)
- **Destructive:** no, if this is download-and-archive only. **Do not flash.**
- **Estimate:** 1 days (range 0.5–2). Board dates: 2026-12-07 → 2026-12-11. XperiFirm dropped 2016-2017 devices; finding a complete G8341 set may take longer and can block unlock.
- **Description:** Save a complete **G8341** firmware set before unlock. Try Sony Flash Tool (Emma) if it still lists this unit, and XperiFirm only if G8341 still appears (Sony removed 2016–2017 devices from the public API in June 2026 — see `rollback.md`). Store it outside git, with a checksum list. If neither source offers G8341, stop and reassess rollback before POP-05.
- **Acceptance:** A full G8341 package is on the PC with SHA-256 sums, or a written finding that it is unavailable and POP-05 is blocked. No firmware is committed to git. No flash was performed.
### POP-04 — Trim-area dump with newflasher (dump only)

- **Labels:** `docs`, `risk`
- **Depends on:** POP-01
- **Destructive:** **caution — flash mode.** Intended to be a dump only (`Dump-trim-area` / newflasher's documented trim-area backup), **not a flash**. A mistake in the firmware directory can write the phone. DRM restore after unlock is unproven on 47.2.A.11.228; Sony says keys cannot be restored. See `rollback.md`.
- **Estimate:** 1 days (range 0.5–2). Board dates: 2026-12-09 → 2026-12-11. Dump-only, but flash mode is easy to misuse; budget extra caution, not speed.
- **Acceptance:** Flash mode was used; a trim-area dump is stored **offline**, outside git, with a checksum. The log says whether the dump completed and that **no firmware was flashed**. If the dump fails, the failure is recorded and the sprint can still continue, with DRM loss treated as permanent after unlock.
### POP-05 — Official Sony bootloader unlock

- **Labels:** `device-support`, `risk`
- **Depends on:** POP-02, POP-03 (POP-04 strongly recommended first)
- **Destructive:** **yes — factory reset, permanent unlock, DRM keys removed, official OTAs end, warranty may be voided** (Sony). Service menu already said Bootloader unlock allowed: Yes.
- **Estimate:** 0.5 days (range 0.5–1). Board dates: 2026-12-16 → 2026-12-18. The Sony unlock itself is short; it must wait until backups and firmware are done.
- **Description:** Enable OEM unlocking only when this ticket starts. Follow Sony's official process (`fastboot oem unlock 0x…`). Do not relock afterwards with a non-stock image. Do not share the IMEI in tickets, notes, or git.
- **Acceptance:** Phone completes unlock, boots stock Android as a wiped device, and `fastboot getvar unlocked` (or equivalent) shows unlocked. A note records the date and the Sony warnings accepted. IMEI is not written anywhere in the repo.
### UPS-01 — Record Omamobile contribution map in-repo

- **Labels:** `upstream`, `docs`
- **Depends on:** none
- **Destructive:** no
- **Estimate:** 1 days (range 0.5–1.5). Board dates: 2026-12-08 → 2026-12-11
- **Description:** Confirm (and keep a short local summary of) license, CONTRIBUTING rules, `device/<codename>/` + `device.conf`, ram-only / non-A/B policy, and which upstream repo each future PR should hit. This sprint file already holds the 2026-12-03 snapshot; refresh if upstream moved.
- **Acceptance:** A short `upstream.md` (or a section left in this file) lists the four repo URLs, license, “open an issue first,” `BOOT_METHOD=ram-only` / no UFS on poplar, and “prefer PR over fork.” No upstream issue is required to close this ticket.
### INS-01 — Sketch the installer (no coding)

- **Labels:** `installer`, `docs`
- **Depends on:** UPS-01
- **Destructive:** no
- **Estimate:** 1 days (range 0.5–2). Board dates: 2026-12-11 → 2026-12-16
- **Description:** Low-cost parallel work. Read `docs/INSTALL-EXPERIENCE-PLAN.md` and the `omamobile-installer` README. Sketch, in a page or two: host flow (connect, identify device, choose strategy, dry-run, apply), a `device.conf` extension for ram-only / USB-root / non-A/B / “UFS disabled,” and how this differs from Henrik Klee's Omarchy A installer (Apple storage split vs our `fastboot boot` + USB root). No UI code, no flashes.
- **Acceptance:** A design note exists that names the upstream docs it extends, lists open questions, and states that a poplar profile must write nothing to the phone except a RAM boot.

---
## Sprint 1 — First RAM boot

**Window:** 2026-12-21 to 2027-01-03 (due 2027-01-04).

**Goal:** A kernel with the poplar DTB, UFS still disabled, is built and `fastboot boot`'d. The phone either shows a console or fails in a documented way, then returns to Android by power cycle. Nothing is written to storage.

### POP-06 — Build mainline MSM8998 kernel + poplar DTB

- **Labels:** `device-support`
- **Depends on:** POP-01, UPS-01
- **Destructive:** no
- **Estimate:** 2 days (range 1–4). Board dates: 2026-12-21 → 2026-12-28. First MSM8998/poplar kernel build; defconfig or DTB surprises can stretch this. Confirm UFS stays disabled.
- **Description:** Choose a base (likely [msm8998-mainline/linux](https://github.com/msm8998-mainline/linux) and/or `linux-omamobile`, plus upstream `msm8998-sony-xperia-yoshino-poplar.dts`). Build `Image` and the poplar DTB. Decompile or otherwise **verify `&ufshc` / `&ufsphy` are disabled** in the DTB that will be booted. Discover the boot-image header the XZ1 bootloader accepts (possibly v0, like enchilada — confirm, do not assume).
- **Acceptance:** Reproducible build commands are in the notes. The built DTB is checked: UFS nodes disabled. Output artifacts are hashed. No image is flashed.
### POP-07a — Pack a ram-only boot image (UFS-disabled check)

- **Labels:** `device-support`, `risk`
- **Depends on:** POP-06
- **Repo:** Fork — [PedroPepeu/omamobile](https://github.com/PedroPepeu/omamobile) `sony-poplar-bringup` (and the linux fork if the image is packed there)
- **Destructive:** no (laptop only). **Do not `fastboot flash` or even `fastboot boot` in this ticket.**
- **Estimate:** 0.5 days (range 0.5–1.5). Board dates: 2026-12-28 → 2026-12-29
- **Description:** Pack kernel + the already-checked poplar DTB + a tiny initramfs (even a shell or panic-to-fastboot) as a `fastboot boot` image. Decompile the **exact** DTB that went into the image and record that `&ufshc` / `&ufsphy` (or equivalent) stay disabled, with the DTB and `boot.img` SHA-256 (artifacts stay off git). Follow `device/poplar/BRINGUP-M1.md` on the fork.
- **Acceptance:** A packed image exists off git, with hashes and a written UFS-disabled check of the DTB that was packed. No phone command was run.

### POP-07b — First `fastboot boot` attempt and log

- **Labels:** `device-support`, `risk`
- **Depends on:** POP-05, POP-07a
- **Repo:** Fork — notes go in `device/poplar/NOTES.md` on `sony-poplar-bringup`
- **Destructive:** no if only `fastboot boot` is used (RAM). **Do not `fastboot flash`.** Human checkpoint: the owner types the command.
- **Estimate:** 1.5 days (range 0.5–4). Board dates: 2026-12-29 → 2027-01-02. First RAM boot can still blow this sprint if the bootloader rejects the image or there is no early console. Combined with POP-07a this keeps the original 2-day point estimate (range 1–5).
- **Description:** After the recovery-path gate in `BRINGUP-M1.md`, `fastboot boot` the packed image. On failure, power-cycle back to Android. Record the exact command, the bootloader's response, and what the screen/LED did.
- **Acceptance:** At least one attempt is logged in the fork NOTES. Either: (a) the kernel clearly starts (banner, console, or equivalent), or (b) a failure is recorded with enough detail to change the image. The phone boots stock Android again after a power cycle. `fastboot flash` was not used. UFS was not enabled.
### POP-08 — Open an upstream “working on sony-poplar” issue

- **Labels:** `upstream`, `docs`
- **Depends on:** UPS-01 (better after POP-07b has a first result, even a failure)
- **Destructive:** no
- **Estimate:** 0.5 days (range 0.5–1). Board dates: 2027-01-02 → 2027-01-03
- **Description:** On `derekross/omamobile`, the **owner** posts the draft in [docs/upstream-issue-draft.md](upstream-issue-draft.md): bringing up `sony-poplar` (G8341), ram-only, USB-root, UFS never enabled, following CONTRIBUTING §3.1 / §5. An agent must not open that issue. Do not attach dumps, IMEI, or proprietary firmware.
- **Acceptance:** The issue URL is recorded on POP-08. It states ram-only / no UFS / no slot B.

---
## Sprint 2 — USB console and gadget networking

**Window:** 2027-01-04 to 2027-01-17 (due 2027-01-18).

**Goal:** While the kernel is in RAM, the PC has a serial (or equivalent) log and a USB network link, in the same spirit as Omamobile's CDC NCM + ACM bring-up.

### POP-09 — Serial console or persistent boot logs

- **Labels:** `device-support`, `docs`
- **Depends on:** POP-07b
- **Destructive:** no (`fastboot boot` only)
- **Estimate:** 2 days (range 1–4). Board dates: 2027-01-04 → 2027-01-11. USB ACM / pstore on yoshino is often fiddly; a silent boot with no log will stretch this.
- **Description:** Get a repeatable log: USB ACM gadget, pstore, or another method that does not need UFS. Save logs off the phone with identifiers redacted.
- **Acceptance:** A second RAM boot produces a saved kernel log that includes the kernel version and why the boot stopped or continued. Notes explain how to capture it.
### POP-10 — USB gadget networking (host ↔ phone)

- **Labels:** `device-support`
- **Depends on:** POP-07b
- **Destructive:** no
- **Estimate:** 2 days (range 1–5). Board dates: 2027-01-08 → 2027-01-15. CDC NCM gadget bring-up can blow the sprint if the DT or gadget config never enumerates a usable NIC.
- **Description:** Bring up a USB network gadget (prefer CDC NCM, as Omamobile does; their bring-up uses the phone at `172.16.42.1` — match if practical). The PC should ping the phone (or vice versa) while the kernel is in RAM.
- **Acceptance:** From the PC, the USB NIC appears and a ping (or equivalent) to the phone succeeds on a RAM boot. The setup commands are in the notes. No UFS.
### POP-11 — Start Omamobile-style poplar notes

- **Labels:** `docs`, `upstream`
- **Depends on:** POP-07b
- **Destructive:** no
- **Estimate:** 0.5 days (range 0.5–1). Board dates: 2027-01-14 → 2027-01-17
- **Description:** A draft `device/poplar/{device.conf,NOTES.md,BRINGUP-M1.md}` already exists on the omamobile fork (`sony-poplar-bringup`, 2026-12-03). This ticket is to fill it with evidence from the first RAM sessions (status line, [V]/[I], hashes, what failed), still following CONTRIBUTING §5.5. Do not invent a boot log.
- **Acceptance:** The fork files are updated from the first light (or documented failures). No secrets. They can be the basis of an upstream PR later.

---
## Sprint 3 — Rootfs over USB

**Window:** 2027-01-18 to 2027-01-31 (due 2027-02-01).

**Goal:** The RAM kernel mounts a root filesystem from the PC over the USB link and presents a login. Prefer NFS first (dipper already did this in Omamobile). nbd is a fallback if NFS is impractical.

### POP-12a — Host NFS/nbd export of a generic root

- **Labels:** `device-support`
- **Depends on:** POP-10, POP-09
- **Repo:** Planning notes here; export scripts/config may land on the omamobile fork
- **Destructive:** no (laptop / network only)
- **Estimate:** 1 day (range 0.5–2). Board dates: 2027-01-18 → 2027-01-21
- **Description:** On the Omarchy PC, serve a **generic aarch64 root** (BusyBox or plain Arch ARM), not full Omarchy, over NFS (preferred; dipper `OMAMOBILE_NFSROOT`) or nbd. Document the export, address plan, and how to start/stop it. No phone mount required yet.
- **Acceptance:** From the PC, the export is running and a test client (even the PC, or a documented showmount/nbd check) can see the tree. Commands are in the notes. Nothing was written on the phone.

### POP-12b — Phone mounts the network root and gets a shell

- **Labels:** `device-support`
- **Depends on:** POP-12a
- **Repo:** Fork — `device/poplar/` notes and any initramfs/cmdline changes
- **Destructive:** no
- **Estimate:** 1.5 days (range 1–4). Board dates: 2027-01-21 → 2027-01-25. Combined with POP-12a this keeps the original 2.5-day point estimate (range 1.5–6). Initramfs, cmdline, and USB-link stability can still blow the sprint.
- **Description:** After `fastboot boot`, the RAM image mounts the export from POP-12a as `/`. **Do not enable UFS** even read-only if that means probing the controller. Document cable-yank behaviour if tested; otherwise mark it untested (dipper left link-loss untested).
- **Acceptance:** The phone reaches a shell (local or SSH) whose `/` is the network root (proven with `findmnt` or equivalent). Power-cycle returns to Android. No partition on the phone was written.
### POP-13 — SSH into a minimal userspace

- **Labels:** `device-support`
- **Depends on:** POP-12b
- **Destructive:** no
- **Estimate:** 0.5 days (range 0.5–1.5). Board dates: 2027-01-25 → 2027-01-27
- **Description:** SSH from the PC to the phone over the USB network, with a host key generated for this experiment (do not commit private keys).
- **Acceptance:** `ssh` from the PC gets a prompt on the phone; `uname -r` matches the booted kernel. Commands to repeat this are in the notes.
### POP-14 — Serve an Omamobile / Arch Linux ARM userland

- **Labels:** `device-support`
- **Depends on:** POP-13
- **Destructive:** no
- **Estimate:** 1.5 days (range 1–3). Board dates: 2027-01-27 → 2027-01-31
- **Description:** Replace or complement the generic root with an aarch64 root built the Omamobile way (`tools/build-rootfs` or an Arch ARM bootstrap plus Omamobile packages), still over NFS/nbd. Hyprland may be installed but is **not** required to start yet.
- **Acceptance:** The phone boots the Omamobile/Arch root over USB to multi-user (or equivalent) and SSH works. A package list is recorded. The desktop can fail; the ticket still passes if the root is clearly Omamobile/Arch and not just BusyBox.

---
## Sprint 4 — Display and touch

**Window:** 2027-02-01 to 2027-02-14 (due 2027-02-15).

**Goal:** The 5.2" panel shows a console or framebuffer, and the Synaptics touch controller produces events. Still tethered, still no UFS.

### POP-15a — First visible output (simpledrm / console)

- **Labels:** `device-support`
- **Depends on:** POP-12b
- **Repo:** Fork — kernel/DTB on linux-omamobile `sony-poplar-bringup`; notes on the omamobile fork
- **Destructive:** no
- **Estimate:** 1.5 days (range 0.5–4). Board dates: 2027-02-01 → 2027-02-05
- **Description:** Get **anything** visible on the 5.2" panel: simpledrm, a continued splash, or a text console. Mainline yoshino DT is the starting point; do not assume maple's panel is identical. Evidence: photo or redacted capture plus kernel log.
- **Acceptance:** A RAM boot shows a visible console or test pattern on the XZ1 panel. Notes record the driver (even if it is only simpledrm), resolution if known, and that this is not yet a complete KMS/backlight story.

### POP-15b — Panel, modesetting, and backlight

- **Labels:** `device-support`
- **Depends on:** POP-15a
- **Repo:** Fork
- **Destructive:** no
- **Estimate:** 1.5 days (range 1–5). Board dates: 2027-02-05 → 2027-02-10. Combined with POP-15a this keeps the original 3-day point estimate (range 1.5–8). Panel/backlight work can still blow the sprint.
- **Description:** Move from "something is visible" to the actual panel driver / modesetting path and brightness control where the hardware supports it. Still RAM-only, still no UFS.
- **Acceptance:** Notes record the DRM driver, a mode (1080x1920 or whatever actually programmed), and backlight state (working, stuck, or not attempted). Gaps are listed; no unverified "display is done" claim.
### POP-16 — Touch input

- **Labels:** `device-support`
- **Depends on:** POP-15a (or POP-13 if evtest can run headless, but display helps)
- **Destructive:** no
- **Estimate:** 1.5 days (range 0.5–4). Board dates: 2027-02-10 → 2027-02-14. Touch may need firmware or DT work; easier once a display exists, but it can still slip.
- **Description:** Exercise the Synaptics RMI4 node already described in the mainline yoshino DTSI (`touchscreen@2c`). Record `evtest` (or equivalent) showing coordinates and press/release.
- **Acceptance:** A physical touch produces input events on the booted system. Axes or a short evtest excerpt (no extra identifiers) are in the notes.

---
## Sprint 5 — GPU and Hyprland

**Window:** 2027-02-15 to 2027-02-28 (due 2027-03-01).

**Goal:** Freedreno talks to the Adreno 540 and Hyprland runs on the panel. If the GPU never comes up, stop; do not fake a desktop on a broken GL stack.

### POP-17a — GPU firmware, clocks, and Freedreno probe

- **Labels:** `device-support`, `risk`
- **Depends on:** POP-15b, POP-14
- **Repo:** Fork
- **Destructive:** no, if firmware is copied only into the **network** root. Never commit vendor firmware. Never enable UFS to “just grab a blob” from a new kernel probe — extract firmware from a **stock** backup or a still-bootable Android image already on the PC, using a mapping like Omamobile's `tools/extract-vendor-firmware`.
- **Estimate:** 2 days (range 1–6). Board dates: 2027-02-15 → 2027-02-20
- **Description:** Load Adreno 540 firmware, get clocks and the GPU device to probe, and confirm a DRM/render node exists. Stop at a probed GPU; do not require a compositor yet.
- **Acceptance:** Notes show the firmware filenames used (not the blobs), a kernel probe or render-node path, and remaining gaps. If it fails, the log and a stop decision are recorded; POP-17b and POP-18 stay blocked.

### POP-17b — Mesa / Freedreno GL usable for a compositor

- **Labels:** `device-support`, `risk`
- **Depends on:** POP-17a
- **Repo:** Fork
- **Destructive:** no, with the same firmware rules as POP-17a.
- **Estimate:** 1.5 days (range 0.5–5). Board dates: 2027-02-20 → 2027-02-24. Combined with POP-17a this keeps the original 3.5-day point estimate (range 2–10). This remains the highest-risk pair in the plan; GPU/GL issues can consume multiple sprints. Stop rather than fake a desktop on a broken GL stack.
- **Description:** Run a simple GL/EGL or Freedreno smoke test (`eglinfo`, `vkcube`, or equivalent that actually uses the GPU — not only simpledrm).
- **Acceptance:** Notes show a successful GPU client on the render node. If it fails, the log and a stop decision are recorded; POP-18 stays blocked.
### POP-18 — Hyprland on the phone display

- **Labels:** `device-support`
- **Depends on:** POP-17b, POP-16
- **Destructive:** no
- **Estimate:** 1.5 days (range 0.5–3). Board dates: 2027-02-24 → 2027-02-28. Short if the GPU is actually working; blocked entirely if POP-17b misses.
- **Description:** Start a Hyprland session on the panel with touch. It can be ugly. It must use the working GPU/DRM path.
- **Acceptance:** Hyprland is visible on the XZ1 screen, a cursor or touch can move or focus a client (terminal or similar), and `Hyprland` is running on the expected DRM device. A short redacted photo or description is in the notes.

---
## Sprint 6 — Wi-Fi and Omarchy on a small screen

**Window:** 2027-03-01 to 2027-03-14 (due 2027-03-15).

**Goal:** Optional radio (Wi-Fi) and a usable Omarchy config for this 1080p handset. Telephony is out of scope.

### POP-19 — Wi-Fi (WCN3990)

- **Labels:** `device-support`, `risk`
- **Depends on:** POP-14
- **Destructive:** no, with the same firmware rules as POP-17a. The phone can stay USB-tethered as well.
- **Estimate:** 2.5 days (range 1–6). Board dates: 2027-03-01 → 2027-03-08. WCN3990 firmware and WLAN bring-up is uncertain; not a brick risk, but it can slip the sprint.
- **Description:** Bring up the mainline Bluetooth/Wi-Fi side already sketched in the yoshino DT (`qcom,wcn3990-bt` is present; Wi-Fi still needs a proven path). Associate with a test SSID if the driver works. Redact the SSID/MAC in published notes.
- **Acceptance:** Either `iw`/`IWD`/`NetworkManager` shows a scan or an association on the phone, with the driver and firmware names recorded, or a documented failure with logs. Blobs are not in git.
### POP-20 — Omarchy configs for touch and a 5.2" 1080p screen

- **Labels:** `device-support`, `docs`
- **Depends on:** POP-18
- **Destructive:** no
- **Estimate:** 1.5 days (range 1–3). Board dates: 2027-03-08 → 2027-03-14
- **Description:** Port or adapt Omarchy/Omamobile shell settings: scale, gaps, on-screen keyboard, lock/idle that do not assume a laptop or a modem. Prefer existing `packages/omamobile-shell` and `patches/omarchy/` over one-off hacks ([CONTRIBUTING.md](https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md) §1).
- **Acceptance:** A documented config (in the tracking repo or a device package draft) makes the session usable by touch: a terminal or app can be launched, text can be typed with an OSK, and UI scale is readable at arm's length. Gaps are listed.

---
## Sprint 7 — Stabilize and offer the port upstream

**Window:** 2027-03-15 to 2027-03-28 (due 2027-03-29).

**Goal:** A stranger could repeat the RAM-boot + USB-root path from a runbook. A first upstream PR describes poplar as ram-only, UFS disabled, with only verified features claimed. This closes the first cut of objective A and produces the installer spec source.

### POP-21 — Repeatable bring-up runbook (installer spec source)

- **Labels:** `docs`, `installer`, `device-support`
- **Depends on:** POP-14, POP-18
- **Destructive:** no
- **Estimate:** 2 days (range 1–3). Board dates: 2027-03-15 → 2027-03-20
- **Description:** Write a step-by-step runbook (commands, expect/pass, stop conditions, rollback = power-cycle to Android) covering tool install through Hyprland on USB root. This is the raw spec for INS-02.
- **Acceptance:** Following the runbook on this G8341, a second successful RAM boot to Hyprland is recorded (or deviations are patched into the runbook and the boot is retried). Every destructive or flash-mode step is flagged. UFS remains disabled.
### POP-22 — Upstream PR: `device/poplar/` + notes

- **Labels:** `upstream`, `device-support`, `docs`
- **Depends on:** POP-08, POP-11, POP-21
- **Destructive:** no (the PR must not add a flash path)
- **Estimate:** 1.5 days (range 1–3). Board dates: 2027-03-19 → 2027-03-25
- **Description:** PR to `derekross/omamobile`: `device/poplar/device.conf` (`BOOT_METHOD=ram-only`, no `BOOT_IMAGES` / no UFS writes), `NOTES.md`, `BRINGUP-M1.md`, only features actually verified on this G8341 ([CONTRIBUTING.md](https://github.com/derekross/omamobile/blob/main/CONTRIBUTING.md) §6.4). Run `tools/pr-check`. Do not claim a persistent install. Do not include firmware, IMEI, or TA data.
- **Acceptance:** PR opened (URL in the ticket). Descriptor refuses flashing. Matrix row, if added, matches the notes. Review comments are tracked; merging is nice-to-have, not required to close if the PR is complete and waiting.
### POP-23 — Upstream kernel patches (if any)

- **Labels:** `upstream`, `device-support`
- **Depends on:** POP-07b and whatever kernel work actually landed
- **Destructive:** no
- **Estimate:** 1.5 days (range 0.5–4). Board dates: 2027-03-22 → 2027-03-28. Unknown patch volume; a large kernel series will overflow this sprint.
- **Description:** If poplar needed kernel or DTS changes beyond mainline, send them to `linux-omamobile` (and aim at upstream Linux) as one-commit-per-change series. If mainline was enough, close this with a note that no extra patches were required.
- **Acceptance:** Either a kernel PR URL exists, or the notes say “vanilla/mainline DTB was enough” and point at the exact tree and commit.

---
## Installer sprints (objective B) — start after Sprint 7

Full coding begins only after poplar boots reliably (Hyprland over USB root, runbook exists). INS-01 may already be done.

## Sprint 8 — Spec and device-config schema

**Window:** 2027-03-29 to 2027-04-11 (due 2027-04-12).

**Goal:** A written installer spec and a schema for per-device configs that the existing Omamobile tools can grow into.

### INS-02 — Installer spec from the manual runbook

- **Labels:** `installer`, `docs`, `upstream`
- **Depends on:** INS-01, POP-21
- **Destructive:** no
- **Estimate:** 2 days (range 1–3). Board dates: 2027-03-29 → 2027-04-04
- **Description:** Turn POP-21 into a spec that extends [INSTALL-EXPERIENCE-PLAN.md](https://github.com/derekross/omamobile/blob/main/docs/INSTALL-EXPERIENCE-PLAN.md) (do not replace the Pixel slot-B path). Cover: preflight, unlock guidance (vendor-specific), ram-only USB-root vs A/B install vs future single-slot persist, dry-run, and what must never be written on a yoshino/poplar profile.
- **Acceptance:** Spec lists user-visible steps, failure/rollback, and a section “poplar / UFS-disabled / ram-only.” It cites the upstream plan it extends. Reviewable as a PR on `derekross/omamobile` docs or a draft in the tracking repo.
### INS-03 — Device config schema (A/B, non-A/B, ram-only, USB-root)

- **Labels:** `installer`, `docs`, `upstream`
- **Depends on:** INS-02, UPS-01
- **Destructive:** no
- **Estimate:** 2 days (range 1–4). Board dates: 2027-04-05 → 2027-04-11
- **Description:** Propose keys on top of `device.conf` / `docs/RELEASES.md`: `BOOT_METHOD`, storage strategy (`slot-b-userdata`, `single-slot`, `ram-only-usb-root`), `UFS_POLICY=disabled|guarded`, transport (NFS/nbd), and product/fastboot identity. Align with dipper (`ram-only`), enchilada (`android-v0`), and cheetah (slot B).
- **Acceptance:** A schema doc with examples for `poplar`, `dipper`, and `cheetah`. Invalid combos (e.g. poplar + enable UFS, ram-only + flash `boot`) are defined as errors.

---
## Sprint 9 — Transport and install strategies

**Window:** 2027-04-12 to 2027-04-25 (due 2027-04-26).

**Goal:** Host-side logic can talk to a phone in fastboot and choose a strategy without a GUI yet.

### INS-04 — Fastboot / USB transport

- **Labels:** `installer`, `upstream`
- **Depends on:** INS-03
- **Destructive:** no in tests if all runs are dry-run or `fastboot boot` on poplar
- **Estimate:** 2 days (range 1–3). Board dates: 2027-04-12 → 2027-04-16
- **Description:** Implement or extend the installer core (prefer `derekross/omamobile-installer` and `tools/install-phone`) to detect a device, read `device.conf`, and run a dry-run of the next actions. Reuse Omamobile's serial pin + typed-codename + allowlist pattern.
- **Acceptance:** Automated tests or a documented dry-run against a fake or real fastboot device print the planned commands and **exit 0 without writing**. A poplar profile's plan is `fastboot boot` + USB root only.
### INS-05 — Non-A/B strategy (including ram-only / USB-root)

- **Labels:** `installer`, `device-support`, `risk`, `upstream`
- **Depends on:** INS-04
- **Destructive:** a future persist path would be **yes**; the first version must ship **ram-only** for poplar and must refuse UFS and anonymous `fastboot flash`.
- **Estimate:** 2 days (range 1–4). Board dates: 2027-04-16 → 2027-04-22. Ram-only / USB-root strategy has to stay conservative (no UFS). Edge cases can stretch this.
- **Description:** Encode CONTRIBUTING §3.1 “Phones without A/B slots”: entry first, named partitions only, backup required before any flash. For poplar, the supported strategy is ram-only + USB-root until a *separate*, evidence-based UFS quirk ticket exists (not in this sprint).
- **Acceptance:** Tests: (1) poplar config → no flash commands; (2) a generic single-slot config without a §3.1-style entry → refuse to flash; (3) UFS-disabled devices → refuse any action that would probe/enable UFS.
### INS-06 — A/B strategy (reuse slot B)

- **Labels:** `installer`, `upstream`
- **Depends on:** INS-04
- **Destructive:** the real Pixel path **is** destructive to `userdata` (Omamobile already says installing erases userdata). Implementation should call or wrap existing `tools/install-phone`, not reimplement flashing in a second way. Do not test A/B flashes on the XZ1.
- **Estimate:** 1.5 days (range 1–3). Board dates: 2027-04-19 → 2027-04-25. Mostly reuse Omamobile's existing slot-B path.
- **Description:** Map INSTALL-EXPERIENCE-PLAN §4.6 (write slot B + userdata, stock stays on A) into the same config-driven core. No new bootloader writes.
- **Acceptance:** Dry-run for a cheetah-like descriptor shows the same partition list Omamobile already allows (`BOOT_IMAGES` on `_b` + `userdata`) and nothing else. No XZ1 A/B test is claimed.

---
## Sprint 10 — Desktop GUI

**Window:** 2027-04-26 to 2027-05-09 (due 2027-05-10).

**Goal:** A first desktop installer UI: connect, show the device, prepare (backup/firmware warnings), install or RAM-boot. Inspired by Henrik Klee's Omarchy A installer and by INSTALL-EXPERIENCE-PLAN M3.

### INS-07 — Desktop GUI (connect, prepare, install)

- **Labels:** `installer`, `upstream`
- **Depends on:** INS-05, INS-06, INS-02
- **Destructive:** the “Install” action may be **yes** for A/B devices; poplar's action must remain RAM-boot + attach USB root. The UI must show a dry-run and require an explicit confirm, with a visible destructive warning when anything will be wiped.
- **Estimate:** 5 days (range 3–10). Board dates: 2027-04-26 → 2027-05-09. A first desktop GUI can easily overflow one part-time sprint; this estimate is a thin first slice (connect, prepare, install/RAM-boot), not a polished app.
- **Description:** Implement or extend `derekross/omamobile-installer` (description: “one core for the desktop app and the web flasher”). Stack can follow that repo (if it already uses a GUI toolkit, use it; otherwise a Rust/GPUI experiment is acceptable only if upstream is open to it — check before betting the project on GPUI). Screens: detect device, show strategy (A/B vs non-A/B vs ram-only), checklist (backup, unlock), dry-run, confirm, progress, “how to get back.”
- **Acceptance:** On a desk test, the app detects a fake or real device, shows the correct strategy for poplar vs a Pixel-like profile, and a poplar “install” dry-run does not issue `fastboot flash`. Confirm copy mentions wipes where relevant. A short screencast or screenshot set is attached to the PR (no serials).

---
## Sprint 11 — Tests and release

**Window:** 2027-05-10 to 2027-05-23 (due 2027-05-24).

**Goal:** The installer is tested, documented, and offered upstream as a release-quality PR series.

### INS-08 — Installer tests

- **Labels:** `installer`, `upstream`
- **Depends on:** INS-04, INS-05, INS-06
- **Destructive:** no (tests must not flash real phones unless an explicit hardware job is opt-in)
- **Estimate:** 2 days (range 1–4). Board dates: 2027-05-10 → 2027-05-16
- **Description:** Automated tests for schema validation, dry-run output, refusal of UFS on poplar, refusal of flash on `ram-only`, and A/B allowlist. Hook into the repo's existing `tests/` if present.
- **Acceptance:** `tests` (or documented equivalent) fail if a ram-only profile would flash, or if an allowlist is bypassed. CI or a local command is recorded in the PR.
### INS-09 — Release docs and upstream PRs

- **Labels:** `installer`, `docs`, `upstream`
- **Depends on:** INS-07, INS-08, INS-02
- **Destructive:** no
- **Estimate:** 1.5 days (range 1–3). Board dates: 2027-05-17 → 2027-05-23
- **Description:** Finish docs (how to use, what each device profile does, how to add a phone). Open PRs against `omamobile-installer` and any `omamobile` docs/tools changes. No fork is kept as the primary line.
- **Acceptance:** PRs are open with test evidence and a changelog. Tracking-repo tickets link those URLs.

---
## Estimate summary

Capacity assumed: **5 focused days / sprint**. Totals use point estimates. Icebox days are not counted in sprint capacity.

| Sprint | Window | Tickets | Point total | vs 5-day capacity | Notes |
| --- | --- | --- | ---: | --- | --- |
| 0 | 2026-12-07 – 2026-12-20 | POP-01–05, UPS-01, INS-01 | 5.5 | Slightly over (+0.5) | Firmware hunt (POP-03) can slip unlock. If it does, finish INS-01 in Sprint 1 rather than rushing POP-05. |
| 1 | 2026-12-21 – 2027-01-03 | POP-06, 07a, 07b, 08 | 4.5 | Fits; high variance | Split of former POP-07: packing (07a) vs first `fastboot boot` (07b). 07b can still blow this sprint (range up to 4 days, original pair range 1–5). Holiday week. |
| 2 | 2027-01-04 – 2027-01-17 | POP-09–11 | 4.5 | Fits; high variance | Console and USB gadget (POP-09/10) can each stretch. |
| 3 | 2027-01-18 – 2027-01-31 | POP-12a, 12b, 13, 14 | 4.5 | Fits; high variance | Split of former POP-12: host export (12a) vs phone mount (12b). 12b is the risk; POP-13/14 collapse if it misses. |
| 4 | 2027-02-01 – 2027-02-14 | POP-15a, 15b, 16 | 4.5 | Tight; very high risk | Split of former POP-15: first visible output (15a) vs panel/modes/backlight (15b). Combined range still 1.5–8. Do not pull extra work in. |
| 5 | 2027-02-15 – 2027-02-28 | POP-17a, 17b, 18 | 5.0 | At capacity; very high risk | Split of former POP-17: probe/firmware (17a) vs Mesa/GL (17b). Combined range still 2–10, still the riskiest pair. Hyprland waits on 17b. |
| 6 | 2027-03-01 – 2027-03-14 | POP-19–20 | 4.0 | Fits | Wi-Fi (POP-19) has a wide range (1–6). |
| 7 | 2027-03-15 – 2027-03-28 | POP-21–23 | 5.0 | At capacity | If kernel patches (POP-23) are large, let the PR slip rather than compressing the runbook. |
| 8 | 2027-03-29 – 2027-04-11 | INS-02–03 | 4.0 | Fits | |
| 9 | 2027-04-12 – 2027-04-25 | INS-04–06 | 5.5 | Slightly over (+0.5) | INS-05 and INS-06 can run in parallel after INS-04. Prefer a thin reuse of Omamobile's slot-B path for INS-06, or start INS-04 at the end of Sprint 8 if the schema is ready. |
| 10 | 2027-04-26 – 2027-05-09 | INS-07 | 5.0 | At capacity; high overflow risk | One GUI ticket at 5 days (range 3–10). Treat it as a thin first slice; finish polish in Sprint 11 if needed. |
| 11 | 2027-05-10 – 2027-05-23 | INS-08–09 | 3.5 | Under (buffer) | Buffer for Sprint 10 overflow. Tests (INS-08) can start from Sprint 9 work even if the GUI is late. |
| **0–11** | | **planned tickets (splits of #1–#33)** | **55.5** | **60 days total capacity** | Point total unchanged after splitting POP-07, POP-12, POP-15, and POP-17 into smaller units. Weekly status (STA) is ~0.25 day/week of docs overhead and is **not** multiplied into this 55.5. Overall close to capacity, but uneven and risk-heavy in Sprints 4–5 and 10. |

Icebox rough totals (not scheduled): ICE-01 15 (8–30), ICE-02 8 (4–20), ICE-03 5 (2–12), ICE-04 5 (2–15), ICE-05 2 (1–5), ICE-06 3 (1–8), ICE-07 5 (2–15), ICE-08 8 (4–16), ICE-09 unknown / left empty, ICE-10 5 (2–10), ICE-11 1 (0.5–2), ICE-12 1.5 (1–3), ICE-13 2 (1–4). Icebox point total excluding ICE-09: **60.5 days** (corrected 2026-12-03; the listed point estimates sum to 60.5, not 65.5), with very wide ranges.

Suggested rebalancing (not applied — needs approval):

- **Sprint 0:** If POP-03 slips, keep unlock (POP-05) gated and let INS-01 finish in Sprint 1 (Sprint 1 has 0.5 days of slack on the point estimate, but also carries first-boot risk).
- **Sprint 9:** Start INS-04 late in Sprint 8 if INS-03 is done, or keep INS-06 to a thin wrapper around existing slot-B logic.
- **Sprints 4 and 5:** Do not add work. If display or GPU misses, pull the blocked follow-ons forward rather than stretching the window.
- **Sprint 10:** If the GUI overruns, use Sprint 11's 1.5-day buffer and ship a narrower connect/prepare/RAM-boot slice first.

---

## Out of scope until later (no tickets yet)

- Enabling UFS on yoshino, or any persistent install to internal storage
- Calls, SMS, modem, camera, Bluetooth audio, fingerprint
- Relocking the bootloader
- Treating Omamobile or postmarketOS as a one-click install on this phone
- Publishing firmware, TA dumps, or identifiers

If a UFS quirk is ever proven in mainline, that is a new `risk` epic with its own runbook, not a silent add-on to INS-05.

---

## Icebox

Ideas that are **not scheduled** in a sprint. Track them as issues with the `icebox` label and no milestone. Promote one into a sprint only after the current bring-up is stable, and never by silently enabling UFS.

### ICE-01 — Modem, calls, SMS, and mobile data

- **Estimate:** 15 days (range 8–30). Rough only. Telephony on mainline Sony is historically very hard and may not be feasible.

Telephony is unproven on poplar and was not even tested on the maple sibling preview; leave it until a desktop and USB-root boot are reliable.
### ICE-02 — Camera

- **Estimate:** 8 days (range 4–20). Rough only; no working poplar camera path yet.

Mainline yoshino has some camera regulator and CCI nodes, but there is no working poplar camera path yet.
### ICE-03 — Audio routing and tuning

- **Estimate:** 5 days (range 2–12). Rough only.

Speakers, earpiece, headphones, and volume/routing are unscheduled; maple had audio working unofficially, poplar does not.
### ICE-04 — Suspend and battery life

- **Estimate:** 5 days (range 2–15). Rough only; suspend/resume can be a long rabbit hole.

Idle, suspend/resume, and battery life on a tethered RAM-boot are not a current goal; measure later if a longer session exists.
### ICE-05 — Sensors

- **Estimate:** 2 days (range 1–5). Rough only.

IMU, hall sensor, proximity/ToF, and auto-rotate are out of scope for Sprints 0–11.
### ICE-06 — GPS / GNSS

- **Estimate:** 3 days (range 1–8). Rough only.

No scheduled work for a location fix; treat any NMEA or GNSS progress as opportunistic notes only.
### ICE-07 — Untethered rootfs (off USB, not UFS by default)

- **Estimate:** 5 days (range 2–15). Rough only. Path is unclear; must not default to internal UFS.

Later: move the system off a permanent USB cable (e.g. a safe non-UFS medium if one is proven). **Do not** put the rootfs on internal UFS unless upstream yoshino UFS quirks are proven safe. Enabling the UFS controller on poplar remains a hard-brick risk.
### ICE-08 — Other yoshino phones (maple, lilac)

- **Estimate:** 8 days (range 4–16). Rough only, after poplar itself is stable.

XZ Premium and XZ1 Compact share the platform; a poplar ram-only port could be a starting point, not a promise they will just work.
### ICE-09 — Other Sony / non-A/B devices

- **Estimate:** unknown (scope is open-ended; left empty on the board)

Generalize the non-A/B and ram-only installer path beyond poplar only after that path is documented and upstreamed.
### ICE-10 — Installer polish (updates, firmware archive, TA helper)

- **Estimate:** 5 days (range 2–10). Rough only, after INS-09.

Auto-updates, a helper to archive stock firmware, and a careful TA-backup helper (no blobs in git, no exploit steps) are follow-ons after INS-09.
### ICE-11 — Guardrail: never enable the UFS controller on poplar

- **Estimate:** 1 days (range 0.5–2). Standing guardrail (docs/tests/DT asserts), not a feature to enable UFS.

Standing safety rule, not a feature. Do not schedule a ticket to "just try UFS." A future UFS-quirk epic needs its own evidence and runbook; until then this item stays in the icebox as a reminder.
### ICE-12 — Omarchy theme switching on a touch screen

- **Estimate:** 1.5 days (range 1–3). Rough only, after POP-20.

Theme picker / system-wide themes on the 5.2" panel, after the basic touch desktop in POP-20 is usable.
### ICE-13 — On-screen keyboard and gestures

- **Estimate:** 2 days (range 1–4). Rough only, after POP-20.

Richer OSK, swipe/gesture navigation, and touch-first window management beyond the minimum in POP-20.
