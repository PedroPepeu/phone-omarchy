# phone-omarchy

Experimental port of [Omamobile](https://omamobile.org/) (Arch Linux ARM, Hyprland, and [Omarchy](https://omarchy.org/) on a mainline kernel) to a **Sony Xperia XZ1** (model G8341, codename `poplar`, Snapdragon 835 / MSM8998, yoshino platform).

This is bring-up work, not a ready daily-driver image. The phone stays a secondary device.

## Objectives

- **A (first):** Support older phones that are **not A/B**, starting with XZ1 poplar. Do the port by hand, and write down every step as the installer spec.
- **B (later):** A device-agnostic desktop installer (inspired by Henrik Klee's Omarchy A installer for iPad/iPhone: connect, prepare storage, install), with per-device config files and A/B vs non-A/B strategies. Full coding starts after poplar boots reliably. Prefer extending upstream Omamobile tools rather than a long-lived fork.

## Route (USB-C only)

- `fastboot boot` a mainline MSM8998 kernel + poplar DTB **into RAM**. Do not flash a kernel during early bring-up.
- Serve the rootfs (Arch Linux ARM, reusing Omamobile's Hyprland + Omarchy userland) from an Omarchy PC over **USB gadget networking** (NFS root or nbd).
- The phone stays **tethered** while this is the route.
- **No microSD** in the chosen plan. **Never enable the UFS controller** on poplar.

## Safety rules

- **Never enable UFS** on poplar. The mainline yoshino device tree disables UFS because probing it without the required quirks can erase the bootloader — an unrecoverable hard brick.
- **Never commit** stock firmware, Trim Area / DRM dumps, IMEI or other identifiers, calibration, or vendor blobs. See `.gitignore`.
- Unlocking the bootloader is **destructive** (Sony: factory reset, DRM keys removed, official OTAs end, warranty may be voided) and is a flagged ticket, not a casual step. Save stock G8341 firmware first (`docs/rollback.md`).
- If a RAM boot fails, power-cycle back to Android. Do not `fastboot flash` to "fix" a bad experiment.

## Upstream first

Prefer pull requests to [derekross/omamobile](https://github.com/derekross/omamobile), [derekross/linux-omamobile](https://github.com/derekross/linux-omamobile), and [derekross/omamobile-installer](https://github.com/derekross/omamobile-installer). Open an issue on Omamobile before starting the device so work does not overlap. Do not file personal backup/unlock tickets on those repos.

A poplar contribution should start as `BOOT_METHOD=ram-only`, with no flash path and UFS left disabled.

## Docs and board

- [docs/sprints.md](docs/sprints.md) — sprints, tickets, icebox, and GitHub setup
- [docs/device.md](docs/device.md) — compatibility research and sources
- [docs/rollback.md](docs/rollback.md) — how (and how not) to get back to stock
- [docs/plan.md](docs/plan.md) — high-level plan and chosen route
- Issues and the **phone-omarchy** project board track the tickets

## License

Notes in this repository are for the porting project. Upstream Omamobile is MIT with SPDX exceptions (kernel patches GPL-2.0); follow their licenses when contributing there.
