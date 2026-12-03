# Home checklist — Sprint 0, first tickets (Omarchy / Arch)

Commands below are for the **Omarchy PC** (Arch Linux). Run them as your
normal user unless a command starts with `sudo`. Times are local
(America/Recife).

The agent **must not** run `adb`, `fastboot`, `newflasher`, Emma, or any
unlock/flash command. Copy a command from here only when you are ready to
type it yourself.

Nothing in this file should be committed if it would contain an IMEI, a
serial, firmware, or a trim-area dump. Keep those files **outside** the
git repos (for example under `~/phone-omarchy-private/`).

**Unlock is not a step in this checklist.** Official Sony unlock is ticket
POP-05, after backups and a firmware archive, and it is destructive. A
short warning is at the end, not a command to run.

## 0. A private directory (not git)

```bash
mkdir -p ~/phone-omarchy-private/{firmware,backups,ta-dumps,logs}
# Confirm the planning repo will not see this tree
ls ~/phone-omarchy-private
```

Use that directory for firmware, personal backups, TA dumps, and raw
`fastboot` logs. The public repo is https://github.com/PedroPepeu/phone-omarchy
(local clone wherever you keep it). Device code, when you start it, lives
on branch `sony-poplar-bringup` of https://github.com/PedroPepeu/omamobile
and https://github.com/PedroPepeu/linux-omamobile.

---

## POP-01 — Install `adb` / `fastboot` (android-tools)

**Destructive:** no.

Arch's official Extra package [`android-tools`](https://archlinux.org/packages/extra/x86_64/android-tools/)
provides `adb` and `fastboot`.

```bash
sudo pacman -S --needed android-tools
adb version
fastboot --version
```

Plug the XZ1 in over a **data-capable** USB-C cable. On the phone, enable
USB debugging (and authorize the PC when Android asks). Then, **you** run:

```bash
adb devices
```

Expect one unauthorized or `device` line for this phone. If the list is
empty, try another cable or port first.

### udev rules, only if permissions fail

systemd already ships basic Android device rules. If `adb devices` is empty
or you see permission errors as a regular user, install Arch's
[`android-udev`](https://archlinux.org/packages/?q=android-udev) extra rules
and add yourself to the `adbusers` group (see
[ArchWiki: Android Debug Bridge](https://wiki.archlinux.org/title/Android_Debug_Bridge)):

```bash
sudo pacman -S --needed android-udev
sudo gpasswd -a "$USER" adbusers
```

Log out and back in (or reboot) so the group applies, unplug and replug the
phone, then run `adb devices` again.

### Fastboot, still locked, read-only

This only **reboots** the phone into the bootloader. It does not unlock or
flash. Confirm the key combo on this unit before relying on it (the
postmarketOS poplar page described Volume-up + Power, blue LED — treat that
as a community report until you have tried it). Official Sony docs also
cover entering fastboot as part of unlock, later.

When you are watching the phone:

```bash
# Optional, if already in Android with adb:
# adb reboot bootloader
fastboot devices
fastboot getvar product
# Then return to Android, for example:
fastboot reboot
```

Record the **product** string (and only that) in the notes. Do not copy a
serial or a full unredacted `getvar all` into git. After `fastboot reboot`,
Android should come back.

POP-01 is done when `adb devices` sees the G8341 in Android, `fastboot
devices` sees it in the bootloader, `getvar product` was recorded, and the
phone is back in Android.

---

## newflasher — build from the official source

Needed later for POP-04 (dump only). Install it now so you are not building
it in flash mode for the first time.

**Primary source:** [munjeni/newflasher](https://github.com/munjeni/newflasher)
(readme and `makefile`; current `version.h` is **61** as of the 2026-12-03
check). The official readme's native build is `gcc`, `make`, and
development files for `zlib` and `expat`. On Arch those headers ship in the
regular `zlib` and `expat` packages; `base-devel` provides `gcc` and `make`.

```bash
sudo pacman -S --needed base-devel zlib expat
git clone https://github.com/munjeni/newflasher.git ~/.local/share/newflasher
make -C ~/.local/share/newflasher
mkdir -p ~/bin
ln -sf ~/.local/share/newflasher/newflasher ~/bin/newflasher
# ensure ~/bin is on PATH, then:
newflasher --help || ~/.local/share/newflasher/newflasher
# Confirm it is the munjeni tree and a current version (expect 61 or later):
git -C ~/.local/share/newflasher remote -v
git -C ~/.local/share/newflasher log -1 --oneline
grep VERSION ~/.local/share/newflasher/version.h
```

**Destructive if misused.** Running `newflasher` **with no arguments**
inside a firmware directory flashes **everything** in that directory (the
official man page and readme are explicit). The only command this project
endorses at this stage is the documented dump-only form, on ticket POP-04,
with you at the keyboard:

```bash
# FLASH MODE, DUMP ONLY — do not run this until POP-04, and never from an agent.
# cd into an empty working directory, not a firmware tree you might flash.
# newflasher Dump-trim-area
```

`Dump-trim-area` writes `tadump/tadump_1.ta` and `tadump_2.ta` and exits
without flashing (readme). It still requires Sony **flash mode**, not
fastboot. Confirm the G8341 flash-mode key combo from a trusted write-up
*before* you enter it, and keep the output under
`~/phone-omarchy-private/ta-dumps/`, not in git. Sony says DRM keys cannot
be restored after unlock; treat a later camera/DRM recovery as unproven.

### AUR package (not the preferred path)

There is an AUR package `newflasher-git`. As of the 2026-12-03 research
pass it had last been updated **2024-04-29**, and it has historically
pointed at a stale or unofficial clone URL rather than
`https://github.com/munjeni/newflasher`. Prefer the official clone and
`make` above. If you still use the AUR package, inspect the PKGBUILD
**source URL and version** before installing, and do not run the binary
until those match munjeni's repository and a current release.

---

## POP-02 — Back up personal data off the phone

**Destructive:** the copy itself is not, but a later unlock **factory-resets**
the phone (Sony). Do this before any unlock thought.

Copy photos, messages, accounts, and anything you would miss to the PC or
other storage you control, for example:

```bash
# MTP, if the phone is in file-transfer mode and mounted under /run/user:
ls /run/user/$(id -u)/gvfs
# or, with USB debugging already authorized, a targeted pull of a folder
# you chose (adjust the paths; do not dump the whole device into git):
# adb pull /sdcard/DCIM ~/phone-omarchy-private/backups/DCIM
```

Use whatever method you already trust (Google backup, Syncthing, a manual
copy). Then confirm a file from the backup opens on the PC. In the planning
notes, record **kinds** of data saved (photos, app list, …), not passwords,
tokens, or identifiers.

POP-02 is done when you can say “the backup exists off the phone and I
opened a file from it.”

---

## POP-03 — Download / archive stock G8341 firmware

**Destructive if you flash. This ticket is download-and-archive only. Do
not flash.**

Save a complete **G8341** (this exact model, not G8342 or a Japanese
SKU) firmware set under `~/phone-omarchy-private/firmware/`, with SHA-256
sums, **outside git**.

### Official path: Sony Flash Tool (Emma)

Sony's documented tool is the [Flash tool for Xperia devices](https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/flash-tool)
(commonly called Emma). Download page:
https://developer.sony.com/file/download/download-the-flash-tool
(“compatible with most Windows computers”; regional exceptions are listed
on that page).

Whether Emma still offers a **G8341** package was **not verified** on
2026-12-03 (the download page does not list models). If you run Emma, use
it here only to **obtain and archive** a matching firmware set. Do not
flash. The tool is described by Sony as a beta, and flashing a generic
Sony ROM after an unlock still leaves the bootloader unlocked.

### Community downloader: XperiFirm (maybe no longer useful)

The official XperiFirm thread is
https://xdaforums.com/t/tool-xperifirm-xperia-firmware-downloader-v5-8-1.2834142/
(Igor Eisberg; that thread is the stated official source). In **June 2026**
the same thread said all **2016–2017** devices were removed from the public
firmware API. The XZ1 is a 2017 phone. **Do not assume XperiFirm can still
download G8341 firmware.** If it does not list the model, stop and write
that finding down. Random “FTF mirrors” are not the primary plan.

### After a download (still do not flash)

```bash
cd ~/phone-omarchy-private/firmware
# Example once a complete set is in a directory you trust:
# find G8341-… -type f -print0 | sort -z | xargs -0 sha256sum | tee SHA256SUMS
```

POP-03 is done when a full G8341 package is on the PC with checksums, **or**
you have a written finding that it is unavailable and POP-05 (unlock) is
blocked. No firmware is committed. No flash was performed.

---

## POP-04 (not casual) — trim-area dump only

Covered under newflasher above. Flash mode, human only, `newflasher
Dump-trim-area`, output kept private. Skip or stop if you are not sure you
are in dump-only mode.

---

## Official unlock — warning only, not a step to do now

**DESTRUCTIVE. Do not do this as part of this checklist.**

Sony's official process is ticket **POP-05**, and only after POP-02 and
POP-03 (and preferably POP-04) are done. Official pages:

- https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader
- https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader/how-to-unlock-bootloader

Sony states that an unlock factory-resets the phone, removes DRM keys,
cannot be returned to a locked or original state, ends official automatic
upgrades, and may void warranty. The command Sony documents is a
`fastboot oem unlock` with a token from their site — that is a **wipe**,
not a rehearsal. There is no “try it and relock.”

This checklist stops before that command on purpose.
