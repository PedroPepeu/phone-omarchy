# Plan — Omarchy-like Linux on Sony Xperia XZ1 (G8341 / poplar)

Researched 2026-12-03 (America/Recife). Details and citations live in `device.md` and `rollback.md`. **Sprints and tickets:** `sprints.md` / [PedroPepeu/phone-omarchy](https://github.com/PedroPepeu/phone-omarchy). No IMEI is recorded here.

## Status (2026-12-03)

- Compatibility: no ready Omarchy/pmOS/Omamobile image; experimental port chosen.
- Service menu: **Bootloader unlock allowed: Yes**.
- Route: USB-C only, no microSD. `fastboot boot` mainline MSM8998 + poplar DTB into RAM. Rootfs (Arch Linux ARM, Omamobile Hyprland + Omarchy userland) served from the Omarchy PC over USB gadget networking (NFS or nbd). Phone stays tethered. **UFS never enabled**.
- Objectives: (A) upstream Omamobile support for older non-A/B phones, starting with poplar; (B) a device-agnostic desktop installer later. A first; installer sketch in parallel; B coding after poplar boots reliably.
- Next work is **Sprint 0** in `sprints.md` (tools, backups, firmware, TA dump, then unlock).

## Verdict in one line

**No-go as a ready daily driver; experimental bring-up is a go**, after Sprint 0 prep. Unlock remains a later, destructive ticket — not done yet.

## The six steps

### 1. Identify the device and check compatibility — **done / in review**

Done in this research pass (2026-12-03). In review because the live postmarketOS wiki and official pmaports could not be fetched (Anubis bot check); findings use the 2026-03-14 wiki archive (article last edited 2026-02-19) and other primary sources. See `device.md`.

Summary already known:

- Phone: Sony Xperia XZ1, model G8341, codename poplar, Snapdragon 835 / MSM8998, yoshino, Android 9 build 47.2.A.11.228.
- postmarketOS: marked **not booting**; no feature table; no ready image.
- Mainline DT for poplar exists; UFS is disabled because probing it can **hard-brick**.
- Closest working sibling: unofficial maple (XZ Premium G8142) mainline/UT preview on microSD.
- Omamobile does not list any Sony/yoshino device. It is A/B slot-B by default, but CONTRIBUTING §3.1 already allows single-slot phones (dipper is the first entry). Poplar should start as `BOOT_METHOD=ram-only` with UFS disabled, not a slot-B install.
- Official Sony unlock lists Xperia XZ1; eligibility is the on-device "Bootloader unlock allowed" flag.
- The iPhone 6 Omarchy demo is Orchard / Omarchy A (Apple boot chain). It is not a method for this phone.

### 2. Go / no-go — **decided 2026-12-03: experimental go**

Daily driver remains a no-go. Pepeu chose the experimental port. Unlock is still not done; it is Sprint 0 ticket POP-05, after backups and firmware.

Reconsider as an **experiment** only if all of the following are acceptable:

- This is kernel/device bring-up, not an install of Omarchy.
- Internal storage must stay unused on unquirked mainline (RAM boot + USB root). Enabling UFS can permanently brick the phone.
- Calls, SMS, mobile data, camera, and even display/GPU/Wi-Fi are **unproven on poplar**.
- Unlock is permanent for lock state and DRM keys (Sony). Camera quality may drop. Warranty may be voided. Official OTAs stop.
- Stock firmware for G8341 may no longer be on Sony's public XperiFirm API (2016–2017 devices removed June 2026). If a firmware copy cannot be saved first, rollback is weak.

The service menu already says **Bootloader unlock allowed: Yes**. If that ever changed to No, this would be a hard stop.

### 3. Prepare — **next (Sprint 0 in sprints.md)**

Do this **before** requesting an unlock code:

1. Confirm model G8341 and **Bootloader unlock allowed: Yes** (`*#*#7378423#*#*` → Service info → Configuration → Rooting Status).
2. Back up personal data off the phone.
3. Save a complete **G8341** stock firmware locally (Sony Flash tool / Emma if it still lists the unit; XperiFirm only if the model is still offered — do not assume it is). If neither works, stop.
4. Optional: newflasher trim-area dump in flash mode; store it offline. Do not count on DRM/camera restore (Sony says keys cannot be restored).
5. Enable Developer options and USB debugging; do **not** toggle OEM unlocking until the rest of this list is done and the decision is final (Sony: camera can stop working on certain releases once this path is taken; unlock itself wipes the device).
6. ~~microSD~~ Not used. The chosen route serves the rootfs over USB from the PC. UFS stays disabled; do not substitute internal storage for the SD-card advice in older notes.

### 4. Unlock + boot a base OS (Sprint 0 unlock, then Sprints 1–3; destructive unlock only)

Only after step 3 and an explicit go:

- Official Sony unlock (unlock page + `fastboot oem unlock`), knowing it factory-resets and removes DRM keys: https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader
- There is **no** ready Linux image to flash. Do **not** start by overwriting boot or enabling UFS.
- First Linux tests: MSM8998 mainline kernel + **poplar** DTB, **`fastboot boot` a RAM image**, rootfs over **USB networking (NFS or nbd)** from the Omarchy PC, UFS left disabled. Maple/microSD remains prior art for the kernel, not the storage plan: https://github.com/Boomerangz/sony-maple-preview and upstream `msm8998-sony-xperia-yoshino-poplar.dts`. Omamobile dipper already did RAM-only NFS root of generic Arch ARM (`device/dipper/NOTES.md`).
- postmarketOS packaging for poplar does not exist as a booting port; at best this is new packaging work. Omamobile cannot be installed as-is.

### 5. Hyprland + Omarchy configs (Sprints 5–6; depends on GPU/DRM)

Only if a kernel actually boots to a working display **and** a real GPU/DRM Wayland device (not just a framebuffer hope):

- Hyprland needs that GPU/DRM path. It has not been demonstrated on poplar.
- Omarchy dotfiles can be copied onto an Arch (or Arch-like) userland after that, then adjusted for a 5.2" 1080p touch screen (scaling, on-screen keyboard, no assumption of a modem).
- Omamobile's phone shell is not a drop-in for this hardware.

If only a framebuffer console or broken GPU comes up, stop and do not spend time on Hyprland.

### 6. Troubleshoot / rollback (as needed)

- If a RAM boot fails: power-cycle back to Android; nothing should have been flashed.
- If a flashed experiment misbehaves but flash mode still works: restore stock G8341 firmware with Emma or newflasher (`rollback.md`). Bootloader stays unlocked; DRM keys stay gone.
- If UFS was enabled on an unquirked kernel and the bootloader is gone: treat as a possible **unrecoverable hard brick**. Software rollback tools will not apply.
- Keep notes of what actually worked on this G8341; do not assume maple/G8142 results.

## Recommended route (chosen)

Sprint 0 prep (firmware + TA dump + official Sony unlock) → mainline yoshino kernel + poplar DTB via `fastboot boot` → USB gadget net + logs → Arch/Omamobile rootfs over NFS or nbd → display, touch, GPU, Hyprland, then Wi-Fi and Omarchy touch configs → document every step → PR to Omamobile as `BOOT_METHOD=ram-only`, UFS disabled. Installer (objective B) is specified from that runbook and implemented after the port boots reliably. Details: `sprints.md`.

Not recommended: flashing random images, enabling UFS, expecting Omamobile or postmarketOS to install like a supported phone, or treating the iPhone 6 Orchard path as transferable.

## Route decision (2026-12-03)
USB-C only: fastboot boot mainline msm8998 kernel + poplar DTB into RAM; rootfs (Arch ARM, reusing Omamobile userland) served from the Omarchy PC over USB gadget networking (NFS root or nbd). Tethered during porting. UFS never enabled. Sprints and tickets live in `sprints.md` and on [PedroPepeu/phone-omarchy](https://github.com/PedroPepeu/phone-omarchy).
