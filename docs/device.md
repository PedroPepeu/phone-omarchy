# Sony Xperia XZ1 (G8341) — Linux / Omarchy compatibility notes

Researched 2026-12-03 (America/Recife). Every claim has a source URL. Where a live page could not be fetched, that is stated and an archived or alternative primary source is used. "Unknown" is used instead of guessing.

**IMEI is not recorded in these notes.**

## Identity

| Item | Value | Source |
| --- | --- | --- |
| Marketing name | Sony Xperia XZ1 | Device, and [postmarketOS device page](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)) (archived 2026-03-14, last edited 2026-02-19 14:00, timezone not stated) |
| Model | G8341 (single SIM) | User. Community mapping of poplar product numbers: G8341 (SS), G8342 (DS) at [sx.ix5.org Sony devices](https://sx.ix5.org/info/sony-devices/) (unofficial) |
| Codename | poplar (`sony-poplar` in postmarketOS; `sony,xperia-poplar` in mainline DT) | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)); [mainline `msm8998-sony-xperia-yoshino-poplar.dts`](https://raw.githubusercontent.com/torvalds/linux/master/arch/arm64/boot/dts/qcom/msm8998-sony-xperia-yoshino-poplar.dts) |
| Platform / SoC | Yoshino platform, Qualcomm Snapdragon 835 (`MSM8998`) | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)); [mainline yoshino DTSI](https://raw.githubusercontent.com/torvalds/linux/master/arch/arm64/boot/dts/qcom/msm8998-sony-xperia-yoshino.dtsi); [sx.ix5.org](https://sx.ix5.org/info/sony-devices/) |
| CPU | Octa-core (4x 2.45 GHz Kryo 280 + 4x 1.9 GHz Kryo 280) | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)) |
| GPU | Adreno 540 | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)) |
| Display | 1080x1920, 5.2" IPS LCD | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)) |
| Storage / RAM | 64 GB UFS, 4 GB RAM | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)) |
| Architecture | aarch64 | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)) |
| Stock OS on this unit | Android 9, build 47.2.A.11.228 | User. Sony still publishes an open-source archive covering XZ1 software in the 47.2.A series (older 47.2.A.4.41 / 47.2.A.4.45): [developer.sony.com](https://developer.sony.com/file/download/open-source-archive-for-47-2-a-4-41-and-47-2-a-4-45) |
| Shipped software (wiki) | Android 8.0 (Linux 4.4) | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)) |
| Released | 2017 | [pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar)) |
| Yoshino siblings | XZ Premium (maple), XZ1 Compact (lilac) | [mainline DT introduction](https://lore.kernel.org/r/20210909123733.367248-1-angelogioacchino.delregno@somainline.org); [sx.ix5.org](https://sx.ix5.org/info/sony-devices/) |

A/B slots: unofficial hardware notes say yoshino has "No A/B" and that poplar/lilac have a separate `/vendor` partition ([sx.ix5.org](https://sx.ix5.org/info/sony-devices/)). No Sony official A/B statement was found. This matters because Omamobile's install model writes only a second boot slot (see Omamobile below).

## 1. postmarketOS

### Live wiki access

The live page https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar) is protected by Anubis (proof-of-work bot check). WebFetch returned 403; curl received the Anubis challenge page, not the article. Official pmaports similarly moved to https://gitlab.postmarketos.org/postmarketOS/pmaports and redirected to a host also behind Anubis.

**What was used instead:** the Internet Archive snapshot https://web.archive.org/web/20260314020223id_/https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar) (captured 2026-03-14). The article footer in that snapshot says: last edited **19 February 2026, 14:00**, oldid **94026**, categories include **Not booting**. A 2025-11-11 snapshot of the same URL had the same "not booting" status (then oldid 77712, last edited 29 May 2025). The live page as of 2026-12-03 was not re-verified.

A later archive capture (2026-06-03) existed in the CDX index but the Wayback Machine returned HTTP 429 when fetched.

### Support category

The device page banner is: **"This device is marked as not booting."** Category: **Not booting**.

It is **not** in main, community, or testing as a booting port, based on this page. There is **no feature status table** (no USB net, display, touch, Wi-Fi, GPU, modem, etc. columns) on the page — only the hardware/software infobox, a short flash-mode note, and "Just your standard `pmbootstrap flasher` procedure."

### Kernel fields on the wiki (as written)

The infobox is internally inconsistent and is recorded as-is:

- **Mainline** (template text: "Instead of a Linux kernel fork, it is possible to run (Close to) Mainline"): **no**
- **pmOS kernel**: **mainline**

No kernel version number is given. There is no evidence on the page of a working boot. One listed owner note says "Future mainline target" (Marijn).

### Feature table (poplar, postmarketOS)

Because the port is marked **not booting**, every runtime feature on this device is **untested / not demonstrated** in the pmOS wiki. Do not read the hardware list (Adreno 540, UFS, etc.) as "works under Linux."

| Feature | pmOS wiki (poplar, edited 2026-02-19) |
| --- | --- |
| Support category | Not booting (not main / community / testing) |
| Kernel | Infobox: Mainline = no; pmOS kernel = "mainline" (unexplained; no version) |
| Display | No status row; unknown (device not booting) |
| Touch | No status row; unknown |
| GPU / Adreno 540 / freedreno | No status row; unknown |
| Wi-Fi | No status row; unknown |
| Bluetooth | No status row; unknown |
| Modem / calls / SMS / data | No status row; unknown |
| Audio | No status row; unknown |
| Camera | No status row; unknown |
| Battery / charging | No status row; unknown |
| Suspend | No status row; unknown |
| USB networking | No status row; unknown |
| Internal UFS storage | Hardware listed as 64 GB UFS; no working-status row. See hard-brick warning in mainline DT below. |

### pmaports packaging

A shallow clone of the **old** GitLab.com mirror https://gitlab.com/postmarketOS/pmaports.git (project states it has **moved**; `master` tip observed at commit `817ed870`, 2024-11-03) contained **no** `device-sony-poplar`, `device-sony-maple`, or `device-sony-lilac` packages. It did contain a shared testing kernel package `linux-postmarketos-qcom-msm8998` (pkgver 6.0, "Mainline Kernel fork for MSM8998 devices") used by OnePlus 5/5T, plus `soc-qcom-msm8998`. That mirror is stale relative to current official pmaports; current official tree could not be fetched (Anubis).

An unofficial 2026 maple preview patches a later official pmaports snapshot and adds `device-sony-maple` / `linux-sony-maple` there: [Boomerangz/sony-maple-preview](https://github.com/Boomerangz/sony-maple-preview). That is not an official postmarketOS release, and it targets maple (XZ Premium), not poplar.

## 2. Mainline Linux on yoshino (important, and not the same as a pmOS port)

Mainline Linux **does** contain a device tree for this phone:

- Common platform: [`msm8998-sony-xperia-yoshino.dtsi`](https://raw.githubusercontent.com/torvalds/linux/master/arch/arm64/boot/dts/qcom/msm8998-sony-xperia-yoshino.dtsi)
- Poplar board: [`msm8998-sony-xperia-yoshino-poplar.dts`](https://raw.githubusercontent.com/torvalds/linux/master/arch/arm64/boot/dts/qcom/msm8998-sony-xperia-yoshino-poplar.dts) — `model = "Sony Xperia XZ1"`, `compatible = "sony,xperia-poplar", "qcom,msm8998"`
- Introduced upstream in 2021: [lore.kernel.org](https://lore.kernel.org/r/20210909123733.367248-1-angelogioacchino.delregno@somainline.org) (SoMainline; "made to boot to a serial console")

DTSI nodes that are **present and enabled in the tree** (this is hardware description, **not** a tested feature report on a G8341):

- Touch: Synaptics RMI4 I2C (`syna,rmi4-i2c` at 0x2c), status okay
- Bluetooth: `qcom,wcn3990-bt`, status okay
- USB3: status okay, `dr_mode = "peripheral"` ("Force to peripheral until we have Type-C hooked up")
- microSD (`&sdhc2`): status okay
- Vibrator, volume/camera keys, hall sensor, various regulators, GPU supply comment: "Hack until we rig up the gpu consumer"

**Hard-brick warning (primary source, still in current mainline DTSI):**

> Disable UFS until card quirks are in to avoid unrecoverable hard-brick that would happen as soon as the UFS card gets probed as, without the required quirks, the bootloader will be erased right after card probe.

`&ufshc` and `&ufsphy` are `status = "disabled"`. Enabling internal UFS on a mainline/yoshino kernel without the required quirks is described as an **unrecoverable hard brick**.

### Closest working sibling port (not poplar)

[Boomerangz/sony-maple-preview](https://github.com/Boomerangz/sony-maple-preview) is an unofficial developer preview for **Xperia XZ Premium (maple)**, kernel based on [msm8998-mainline/linux `qcom-msm8998-6.18.y`](https://github.com/msm8998-mainline/linux/tree/qcom-msm8998-6.18.y). It is **not** an official UBports or postmarketOS release.

Documented constraints and results (maple, **G8142 only**; G8141 "not verified here"):

- **Do not enable UFS.** Port runs from **microSD**. Test with `fastboot boot`, not flashing.
- Ubuntu Touch 24.04 / Lomiri tested; an older Phosh build booted but was not retested with later changes.
- Tested working on that G8142: display/GPU, touch, Wi-Fi, charging, suspend/resume (rare hangs), CPU frequency scaling, speakers/earpiece/headphones, both cameras at current modes, basic sensors.
- Bluetooth controller and GNSS NMEA: interface-level only; pairing and an outdoor fix unverified.
- Voice calls, SMS, and cellular data: **not tested**.

This is evidence that **yoshino + MSM8998 mainline can work on a sibling**, not that poplar already has a usable port.

The older GitLab tree https://gitlab.com/msm8998-mainline/linux lists supported devices as OnePlus 5/5T, Xiaomi Mi 6, F(x)tec Pro¹ (2019 QX1000), and "Sony Xperia XZ Premium (**UNTESTED!**)". It does **not** list poplar. That GitLab default branch looked stale (Linux 6.1-rc3 era) relative to the GitHub `qcom-msm8998-6.18.y` branch used by the maple preview.

SoMainline docs page for the platform exists but is a stub: [docs.somainline.org — Sony MSM8998 (Yoshino)](https://docs.somainline.org/platform/msm8998/sony/).

## 3. Arch Linux ARM, Danctnix, Hyprland

| Option | Finding | Source |
| --- | --- | --- |
| Danctnix / Pine64-Arch | Arch Linux ARM for **PinePhone / PinePhone Pro / PineTab / PineTab 2**, not Sony / MSM8998 | [codeberg.org/DanctNIX/Pine64-Arch](https://codeberg.org/DanctNIX/Pine64-Arch) |
| Arch Linux ARM generic aarch64 + this device | No device-specific ALARM image or documented G8341/poplar port was found. Unknown whether a generic ALARM rootfs would boot on a poplar mainline kernel; not packaged. | No primary source found |
| pmOS kernel + Arch userland / chroot | No official poplar package path. In principle a working kernel/initramfs could host another userland; this was **not documented for poplar**. | — |
| Hyprland on pmOS / MSM8998 | No official postmarketOS Hyprland device page could be fetched (wiki blocked). Hyprland is a Wayland compositor and needs a working DRM/GPU stack; that stack has **not** been demonstrated on poplar. Closest GPU-on-yoshino evidence is the unofficial maple preview (Lomiri/Phosh, not Hyprland). | [Hyprland](https://hypr.land/) requires a working Wayland graphics device; maple GPU status: [sony-maple-preview README](https://github.com/Boomerangz/sony-maple-preview) |
| Omamobile (Arch + Hyprland + mainline) | See section 5. **Poplar is not a supported or wanted device** on the project device list as of this fetch. | [omamobile.org/devices](https://omamobile.org/devices/) |

## 4. Sony bootloader unlock

Official pages:

- Unlock: https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader
- How to: https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader/how-to-unlock-bootloader

**Eligibility of G8341:** Sony's unlock page includes **Xperia XZ1** in the device selector (`option value="xperia-xz1"`). The page does **not** name the SKU G8341 vs G8342. Eligibility is per unit, not merely per marketing name.

**Service menu check** (Sony, including in the Xperia XZ1 device blurb on that same unlock page):

1. Dial `*#*#7378423#*#*`
2. Service info > Configuration > Rooting Status
3. If **Bootloader unlock allowed** says **Yes**, continue. If it says **No**, or the status is **missing**, Sony says the device cannot be unlocked.

Sony: "It is only possible to unlock the bootloader for certain releases" (operator restrictions). A carrier-locked or otherwise restricted unit can show No.

XZ1-specific warning on Sony's unlock form: **"Camera stops working on certain software releases."** Also: "Device protection features will not work on this device while this setting [OEM unlocking] is turned on."

**What Sony says you lose (unlock page and how-to FAQ):**

- May void device and/or operator warranty; Sony repair may charge a significant fee because of modified software.
- Unlock triggers a **factory reset** (user data, settings, third-party apps).
- **DRM security keys are removed.** "Certain pre-loaded content on your device may also be inaccessible." On recent software, "the removal of DRM security keys may affect advanced camera functionality" (example given: noise reduction / low-light performance; Sony cites Xperia Z3 as an instance of the camera issue).
- Secure user data partition may become inaccessible.
- **No more official software upgrades** after unlock. Sony also advises against accepting OTAs after unlock.
- FAQ: **"Once you have unlocked the bootloader, you will not be able to revert the device back to a locked or original state or restore the DRM security keys."** You can still flash a generic Sony ROM with the Flash tool, but it will not receive automatic upgrades, and the bootloader stays unlocked.

Unlock itself uses an official code from Sony (IMEI/IDID/MEID entered on their page) and `fastboot oem unlock 0xUNLOCKCODE`. Dual-SIM units should use IMEI 1 (this unit is G8341 single SIM). Codes are rate-limited. This research does not record any IMEI.

**OEM unlocking** must be enabled first (Settings > About phone, tap Build number seven times; Developer options > OEM unlocking) — also in Sony's XZ1 blurb.

### TA / DRM backup, and Android 9 without root

- **Official:** Sony provides no TA/DRM backup or restore, and says DRM keys cannot be restored after unlock ([how-to FAQ](https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader/how-to-unlock-bootloader)).
- **newflasher** (community flasher, not Sony) documents an optional **trim-area dump** done from Sony flash mode, recommended before flashing, because the trim area holds per-device unique units (config, SIM lock, etc.). This is a PC-side flash-mode operation; it does not require Android root or an already-unlocked bootloader according to the tool's own man page: [newflasher.1](https://raw.githubusercontent.com/munjeni/newflasher/master/newflasher.1). Whether a dump taken on build 47.2.A.11.228 can restore camera DRM after unlock is **unknown** from sources verified here.
- Community write-ups exist about backing up yoshino DRM/TA with temporary elevated privileges on **specific older builds**. Those are exploit-based methods and are **not described here**. Whether any such method works on **Android 9 build 47.2.A.11.228 without already having root** is **unknown** from verified primary sources. There is **no official Sony tool** that backs up TA from Android 9 settings.

**Recommendation implied by Sony's own wording:** treat DRM/camera-quality loss as **permanent** if you unlock, unless you have independently confirmed a restorable backup.

Sony still lists XZ1 under **legacy Open Devices** (AOSP, not mainline Linux), with AOSP 11/10 (kernel 4.14) and Pie (kernel 4.9 yoshino) binaries: https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/supported-devices-legacy

## 5. Omamobile

Sources: https://omamobile.org/ , https://omamobile.org/devices/ , https://omamobile.org/news/2026-10-26-first-update/ , https://omamobile.org/news/2026-11-23-a-new-name-omamobile/

**What it is:** an independent community project (renamed from earlier names; "not an official Omarchy or Basecamp product") that runs **native Omarchy on phones: Arch Linux ARM, Hyprland, and Omarchy's own apps, on a mainline Linux kernel, with no Android underneath.**

**How it works:**

- Mainline kernel with project drivers in `linux-omamobile`.
- **Safety model:** "Installing writes only the phone's second boot slot and its user data. Stock Android stays on the other slot as your way back."
- Updates via `omarchy update`, with signed phone packages beside Omarchy's.

**Supported / in-progress devices (matrix on 2026-12-03 fetch):** Google Pixels (4 / 4 XL / 6 / 6 Pro / 7 / 7a / 7 Pro / Fold / 8 / 8a / 8 Pro / 9a), OnePlus 13, OnePlus 6, Lenovo Tab M10 FHD Plus. Wanted/WIP list also includes other Pixels, several OnePlus/Xiaomi/Samsung/Motorola phones, and PinePhone Pro. **No Sony device, no MSM8998/yoshino/poplar, no Xperia XZ1.**

**Could the approach be adapted to poplar?** Conceptually it is the same idea (mainline kernel + Arch + Hyprland + Omarchy packages). Practically:

- There is no Omamobile device package or kernel work for poplar.
- Omamobile's documented install safety model depends on **A/B slot B**. Yoshino is reported as **not A/B** ([sx.ix5.org](https://sx.ix5.org/info/sony-devices/)); if that is correct, the Omamobile installer model does not transfer as-is. The working yoshino preview uses **RAM boot + microSD**, with UFS left disabled.
- Adapting it would be a new port (kernel/device tree, storage plan that does not enable unquirked UFS, packages, touch shell), not an install of an existing image.

## 6. X post: iPhone 6 running Omarchy

Post: https://x.com/tcballard/status/2127403925703934443  
Fetched via X `get_posts_by_id`. Author: Tom Ballard (@tcballard). Created 2026-11-30 14:06:35 UTC (**11:06 AM America/Recife**). It quotes https://x.com/tcballard/status/2127294118082568425 (2026-11-30 06:50:15 UTC = **03:50 AM America/Recife**).

Post text (summary): iPhone 6 (dropped 2014-09-19; "12 years and a couple months old") is now running @Omarchy, with modern coding tools, "a life extension beyond what Apple thought was reasonable." The quoted post: "now running @omarchy Linux on an iPhone 6, iPad Mini 4, and XPS13 on the daily commute," with photos and a ~39s video. The later post has a short (~7s) vertical video. The posts themselves do **not** name the kernel, boot chain, or installer.

Independent official project pages identify the iPhone/iPad path:

- **Orchard Linux** — "the open platform that builds, boots and installs Linux on Apple's iPads and iPhones." Boot chains include palera1n and checkra1n into Pongo (and others by chip). Kernel and Mesa GPU drivers are Orchard's. Install can sit beside iOS (APFS resize) or run from RAM. https://orchardlinux.org/
- **Omarchy A** — "the Omarchy desktop on iPad and iPhone." Installer: connect over USB, split storage, install. Listed among devices that install today is **iPhone 6 (A8)**. https://orchardlinux.org/omamobile-a/ and https://orchardlinux.org/devices/
- @tcballard is listed as a tester for **iPad mini 4 Wi-Fi A8** on the Orchard devices page; iPhone 6 testers are listed as `amethyst-oak+2` (the post does not itself confirm he is one of those two extra testers, but he states he is running Omarchy on an iPhone 6).

This path is **Apple-specific** (DFU, checkm8/checkra1n/palera1n, Pongo/m1n1). It is **not** a method that applies to a Snapdragon Xperia. The existence of an iPhone 6 Omarchy desktop does not imply poplar is supported.

Per-feature status for iPhone 6 (GPU, touch, Wi-Fi, modem, etc.) was **not reliably extracted** from the devices table (the fetched page uses a color key, but values did not appear as text). Mesa 27.0.0.5 notes "many fixes for the A8, A9 and A10 GPUs" (Omarchy A 0.4.8, 2026-12-03): https://orchardlinux.org/news/ . Treat exact iPhone 6 feature ticks as **unknown** pending a readable matrix.

## Go / no-go (compatibility verdict)

**No-go as a ready daily-driver Omarchy / Hyprland phone.** There is no official postmarketOS booting port, no Omamobile port, no Danctnix/ALARM image, and no documented Hyprland-on-poplar stack.

**Conditional / experimental only**, and only after the prepare/rollback conditions in `rollback.md` and `plan.md` are met:

- The phone is a better *research* candidate than an iPhone 6 for *this* project only in the sense that Sony has an official unlock program and mainline already has a poplar DT — not because a desktop is ready to install.
- Closest technical route: official Sony unlock (if the service menu says Yes) → boot a yoshino/MSM8998 mainline kernel with the **poplar** DTB via `fastboot boot`, root filesystem on **microSD**, **UFS left disabled**, then later try a Wayland desktop (Hyprland only if GPU/DRM actually works). This is porting work, using the unofficial maple preview and msm8998-mainline as prior art — not an installer.
- Expect missing telephony and other phone features until proven. Internal storage must not be enabled in the unquirked mainline DT.
- Unlock is one-way for lock state and DRM keys (Sony). Warranty may be voided.

See `plan.md` for the staged plan and `rollback.md` for how (and how not) to get back to stock.
