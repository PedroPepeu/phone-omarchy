# Rollback plan — Sony Xperia XZ1 (G8341)

Researched 2026-12-03 (America/Recife). No IMEI is recorded here.

Goal: if Linux experimentation is attempted, know **before unlocking** what can and cannot be restored.

## What cannot be rolled back (Sony official)

From Sony's unlock FAQ, https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader/how-to-unlock-bootloader :

> Once you have unlocked the bootloader, you will not be able to revert the device back to a locked or original state or restore the DRM security keys.

You **can** flash a generic Sony ROM afterwards, but:

- the bootloader **stays unlocked**
- **DRM keys stay gone** (camera processing / pre-loaded DRM content may stay degraded or missing)
- the phone **will not receive automatic official software upgrades**

Unlock also **factory-resets** the device: https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/unlock-bootloader

Warranty: unlocking "may void the warranty of your device and/or any warranty from your operator"; Sony says a later warranty repair may incur a significant service fee.

## Check before anything destructive

1. Dial `*#*#7378423#*#*` → Service info → Configuration → Rooting Status. Proceed only if **Bootloader unlock allowed: Yes**. If No or missing, Sony says it cannot be unlocked. Same page as above (also restated in the Xperia XZ1 blurb on the unlock form).
2. Back up personal data off the phone (unlock wipes user data).
3. **Obtain and keep a complete stock G8341 firmware set locally** before unlocking. Do not assume you can re-download it later (see XperiFirm below).
4. Consider a trim-area dump with newflasher in Sony flash mode **before** unlock (community tool; see below). Treat camera/DRM recovery as **unproven** on this exact build; Sony says keys cannot be restored.

## Official Sony tools

### Flash tool (Emma)

Sony's documented restore path after an unlock is the **Flash tool for Xperia devices** (the download is the Xperia Flash Tool, commonly called Emma):

- https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/flash-tool
- Download: https://developer.sony.com/file/download/download-the-flash-tool (page title "Download the Xperia flash tool"; "compatible with most Windows computers"; regional distribution exceptions listed, including China, North Korea, Iran, Burma, Cuba, Sudan, and Syria)

Sony says this tool flashes Sony software on an **unlocked** Xperia, e.g. after a custom ROM, "to change to a standard Sony software." The phone **stays unlocked**, and warranty "may still be voided." **Only a limited number of phone models and software versions are supported**; Sony still describes the tool as a **beta**.

Whether Emma still offers a **G8341** service/firmware as of 2026-12-03 was **not verified** (the download page does not list models; the tool would have to be run against the phone). XZ1 remains on Sony's **legacy Open Devices** list: https://developer.sony.com/open-source/aosp-on-xperia-open-devices/get-started/supported-devices-legacy

### Xperia Companion

Whether Xperia Companion is still offered or has been discontinued could **not be verified** from Sony consumer sites: `www.sony.com` returned HTTP 403 / Access Denied, and `support.sonymobile.com` / `software.sonymobile.com` TLS failed from this environment. Sony's **unlock FAQ points to the Flash tool**, not Companion, for restoring a generic ROM after unlock.

Do not rely on Companion until its current installer and G8341 support are confirmed on a reachable official Sony page.

## Community firmware flash: XperiFirm + newflasher

Historically the community path to stock on XZ Premium and newer (XZ1 is in that generation) is:

1. Download the matching firmware with **XperiFirm**
2. Flash it with **newflasher** in Sony **flash mode** (not fastboot)

Sources:

- newflasher: https://github.com/munjeni/newflasher and man page https://raw.githubusercontent.com/munjeni/newflasher/master/newflasher.1  
  "Flash firmwares acquired through XperiFirm to Sony Xperia phones including and newer than the XZ Premium." Experimental; author accepts no responsibility for bricks. Everything in the firmware directory is flashed; remove files you do not want flashed. Optional recommended first step: **dump the trim area**.
- XperiFirm official thread (Igor Eisberg; "this thread is the only official source"; xperifirm.com / xperifirmtool.com were not authorized): https://xdaforums.com/t/tool-xperifirm-xperia-firmware-downloader-v5-8-1.2834142/

### Important: XperiFirm catalog as of June 2026

The official XperiFirm thread states:

> In June 2026, all 2016-2017 devices, as well as Xperia Z5 series (2015) were officially removed.

The XZ1 was released in **2017** ([pmOS wiki](https://wiki.postmarketos.org/wiki/Sony_Xperia_XZ1_(sony-poplar))). It is therefore in the class of devices Sony removed from that public firmware API. **Do not assume XperiFirm can still download G8341 firmware.** If a copy is not already saved, Emma (if it still lists the model) or another **already-possessed** official package is the remaining question — unknown until tried. Random third-party "FTF mirrors" are not recommended as a primary plan.

Flash only **G8341** firmware onto a G8341. Other XZ1 SKUs (G8342, Japanese SO-01K / SOV36 / 701SO, etc.) can use different signing keys; community reports of "Failed to verify cms" exist when the variant does not match. Identify the exact model and customization (service menu → Software info / Active Customization) before flashing.

## Linux-specific brick risk (separate from stock rollback)

Mainline yoshino device tree, still in current Linux:

https://raw.githubusercontent.com/torvalds/linux/master/arch/arm64/boot/dts/qcom/msm8998-sony-xperia-yoshino.dtsi

UFS is **disabled** with this warning: probing UFS **without the required quirks erases the bootloader and is an unrecoverable hard brick**. The unofficial maple preview repeats this and boots from **microSD**, recommending `fastboot boot` rather than flashing: https://github.com/Boomerangz/sony-maple-preview

If that brick happens, newflasher/Emma/Companion will not help, because the bootloader is gone. Hardware-level recovery is outside this plan and is not assured (newflasher's man page also warns that even a trim-area backup does not guarantee recovery from a hard brick).

**Rollback rule for any Linux test:** use RAM boot (`fastboot boot`) and microSD; do not enable UFS; do not flash an experimental kernel over the bootloader until a known-good stock firmware is already on hand and the RAM boot is proven.

## Practical rollback sequence (if the bootloader still works)

These are the high-level steps, not a command script:

1. Power off. Enter **Sony flash mode** (community/Sony Windows tools: typically Volume Down while connecting USB; confirm against the tool you are using — pmOS wiki documents Vol+ / Power for **fastboot**, which is a different mode).
2. Prefer **Sony Flash tool (Emma)** if it still lists this unit and a G8341 software package, because it is the path Sony documents after unlock.
3. Otherwise, if you already have a complete **G8341** firmware tree from XperiFirm (saved *before* the 2026 API removal, or still obtainable), use **newflasher** from that directory after removing any files you do not want written. Dump trim area first if you have not already.
4. After a successful flash, the phone should boot stock Android again, **still unlocked**, **without restored DRM keys**.
5. You still will not get official OTAs (Sony).

If flash mode does not work, the bootloader is damaged, or firmware for G8341 cannot be obtained, rollback may be impossible with the tools above.

## Prepare now (before any unlock)

- Confirm **Bootloader unlock allowed: Yes**.
- Confirm this is really **G8341**.
- Copy personal data off the device.
- Try to **save a full G8341 stock firmware** (Emma and/or XperiFirm if the model still appears). If neither offers G8341, **stop and reassess** — rollback is weak.
- Optional: newflasher trim-area dump in flash mode, stored offline.
- Accept Sony's permanent costs: unlocked state, lost DRM keys, possible camera quality loss ("Camera stops working on certain software releases" is also a Sony XZ1-specific unlock warning), no official OTAs, possible warranty void.
