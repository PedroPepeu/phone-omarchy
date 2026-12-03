# Draft — upstream “working on sony-poplar” issue

**Do not post this automatically.** This is a draft for Pepeu to paste
into a new issue on [derekross/omamobile](https://github.com/derekross/omamobile)
when ready (planning ticket POP-08). Prefer waiting until there is at
least a first `fastboot boot` result, even a failure, as that ticket
already says.

Omamobile has no issue templates in the repository; this follows the shape
of existing port issues (for example the OnePlus 6 / enchilada write-up):
device facts, what is already done (read-only / local only), differences
from merged ports, a plan, and questions. No IMEI, no dumps, no firmware.

Suggested title:

```
Xperia XZ1 (poplar, MSM8998) port: stock facts, contributors welcome
```

---

## Proposed body

I have a Sony Xperia XZ1 (G8341) I can dedicate to this and I am starting a
`poplar` port. I could not find a Sony / yoshino / poplar row in
DEVICES.md, so I am opening this so efforts do not overlap.

**Device**
- Model: Sony Xperia XZ1, G8341 (single SIM), codename `poplar`, platform
  yoshino, SoC MSM8998 (Snapdragon 835)
- Mainline board DTS already exists:
  `arch/arm64/boot/dts/qcom/msm8998-sony-xperia-yoshino-poplar.dts`
  (`model = "Sony Xperia XZ1"`,
  `compatible = "sony,xperia-poplar", "qcom,msm8998"`)
- Display 1080x1920, 5.2" IPS; 64 GB UFS; 4 GB RAM (postmarketOS wiki;
  not re-measured here)
- Single-slot / no A/B: community notes say yoshino is not A/B; I have not
  yet confirmed with `fastboot getvar` on this unit
- USB-C only; this unit has no microSD slot, so I am not using an SD root
- This phone is on Android 9, build 47.2.A.11.228. It is a secondary device.

**Safety constraint (non-negotiable for this port)**
- Mainline `msm8998-sony-xperia-yoshino.dtsi` disables `&ufshc` and
  `&ufsphy` because probing UFS without the required quirks can erase the
  bootloader (unrecoverable hard brick). I will keep those nodes disabled
  and will not set `UFS_RW` or write internal storage.

**Done so far (no RAM boot yet)**
- [ ] `fastboot getvar product` and a recovery-path test on this unit
  (still to do; captures will stay off the repo)
- [x] Read the mainline DTS/DTSI, the postmarketOS poplar page (2026-03-14
  archive: listed as not booting), and dipper's ram-only / NFS-root prior
  art in this tree
- [x] Local draft only, in a personal fork, not a PR:
  `device/poplar/device.conf` with `BOOT_METHOD=ram-only`, empty
  `BOOT_IMAGES` and `UFS_RW`, plus `NOTES.md` and a gated `BRINGUP-M1.md`
  modeled on `device/dipper/`
- [ ] First `fastboot boot` of a kernel + poplar DTB (UFS still disabled).
  I will update this issue when that happens, success or failure

**How this differs from the merged ports**
- No A/B slot B to install into. I intend to stay on CONTRIBUTING §3.1's
  ram-only path, the same shape as `device/dipper/`: `fastboot boot` only,
  no flash, no installer, no persistent update path, until there is
  evidence that says otherwise.
- Rootfs plan is USB gadget networking (NFS or nbd) from a PC, like
  dipper's `OMAMOBILE_NFSROOT` test, because this phone has no microSD.
  UFS stays unprobed even for a "just mount it read-only" shortcut.
- Sibling evidence only: the unofficial maple (XZ Premium) preview boots
  MSM8998 from microSD with UFS left disabled and also prefers
  `fastboot boot`. That is not a poplar result.

**Plan**
1. [ ] Laptop toolchain, personal backup, archive a G8341 firmware set
   off git; unlock only after that, via Sony's official process
2. [ ] Build a mainline MSM8998 kernel + the poplar DTB; decompile the DTB
   and confirm UFS is still disabled before packing an image
3. [ ] RAM-only first light (`fastboot boot` only); power-cycle back to
   Android
4. [ ] Console or persistent log, USB gadget, then a generic network root
5. [ ] Display, touch, GPU, Hyprland — each with evidence, no unverified
   claims
6. [ ] If something actually works, a small PR for `device/poplar/` that
   claims only what was verified

**Questions for maintainers**
- Is a Sony / yoshino / poplar port already in progress somewhere I missed?
- For a single-slot phone whose UFS must not be probed at all, is
  `BOOT_METHOD=ram-only` plus a USB-network root the shape you want, or
  would you rather see a different descriptor later?
- I will not open a PR until first light is recorded. Happy to change the
  local draft to match review taste before that.

I am working with an AI coding assistant; I will follow AGENTS.md (human
sign-off, `Co-Authored-By` / `Assisted-by`, no AI `Signed-off-by`).

