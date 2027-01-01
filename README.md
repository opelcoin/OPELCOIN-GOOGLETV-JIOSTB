# OPELCOIN-GOOGLETV-JIOSTB
Clean, debloated Original Google TV ROM for JioSTB (JHS / JMS series) | Widevine L1 intact
================================================================================
  OPELCOIN-GOOGLETV-JIOSTB-V3.1.1-STABLE
  Custom Stock-Based Google TV ROM for Jio Set-Top Box (JHS / JMS Series)
  README & COMPLETE STEP-BY-STEP FLASHING GUIDE
================================================================================

OVERVIEW
--------
OPELCOIN-GOOGLETV-JIOSTB-V3.1.1-STABLE converts a supported Jio Set-Top Box
(Amlogic S905X4, 32-bit armeabi-v7a, Android 11 / SDK 30, dynamic partitions,
slot _b — built and tested on JMSC200A and tested on JHS / JMS series STBs)
into a clean, factory-reset-proof Google TV experience with NO Jio bloatware.

* STABILITY NOTE: This ROM has been tested rigorously across factory resets,
  normal reboots, Google account sign-in, Play Store updates, Bluetooth pairing,
  and Quick Settings navigation. Still, ALWAYS verify your exact model/slot and
  ALWAYS take a full stock SLOT_A + SLOT_B backup before flashing anything.

* IMPORTANT LEGAL NOTE: Do not redistribute DRM keys, Netflix ESNs, MAC
  addresses, serial numbers, or personal userdata. This package contains zero
  personal data, logs, or device identifiers.


================================================================================
WHAT YOU GET (FEATURES & CLEANUP)
================================================================================
[x] Full Stock Google TV Experience
    - Google TV Home 1.0.574730900 (versionCode 366737, standalone Oct 31, 2023
      modern UI) with Google's original signing certificate intact.
    - Google Ambient Mode (com.google.android.backdrop/.Backdrop) set as the
      default screensaver.
    - SetupWraith-first onboarding after a factory reset (Wi-Fi -> Google Sign-in
      -> smooth handoff to Google TV Home).
    - All 29 required privapp permissions whitelisted (prevents Android 11's
      ro.control_privapp_permissions=enforce bootloop/black screen).
    - Pre-boot runtime default permissions (default-permissions-gtv.xml) for
      smooth Google account, profile, microphone, and Gboard setup.
    - Automatic best-available HDMI resolution selection (prefers TV EDID's '*'
      progressive mode; fallback 1080p60hz).

[x] No Jio Bloatware — Only Essential Remote Control Support Retained
    - REMOVED: Jio OS launcher/apps, JioCast, JioSimpleSetup, TR069, JioMrServer,
      Swalekh keyboard, com.jio.sdk (JioSDKService), com.jio.stb.jioservice
      (JioService), and all 3 Jio product overlays:
        * com.jio.overlay.common (+ removed from /system/etc/package_filter.xml)
        * com.jio.stb.bluetooth.profile.overlay
        * com.jio.stb.settings.provider.overlay
    - KEPT for remote control (2 core remote stacks):
        1. Physical Jio Bluetooth remote support: BTRemoteServer
           (com.jio.remote.btserver) + native hardware daemon jioservicenative
           (/system/bin/jioservicenative, libjionativeservice.so).
        2. Remote app / software remote support: AtvRemoteService
           (com.google.android.tv.remote.service — works with Google TV /
           Android TV remote apps and phone remote control setups).
      * Tip: After flashing, verify your Jio physical remote (D-pad, back,
        home, volume, mic) and your mobile remote app work properly.

[x] Permanent Quality-of-Life Fixes Baked Into /system
    - ADB stays enabled permanently (adb_enabled=1, TCP port 5555, developer
      options ON, unknown sources ON, ro.adb.secure=1 RSA authorization kept ON
      for security).
    - Built-in Home launcher lock: keeps the clean Google TV Home 1.0.574730900
      (Oct 31, 2023 UI) permanently in place across setup and reboots without
      affecting any other Google or user app.
    - Magisk v31.1 Manager pre-installed as a system app (survives factory
      resets! Only Magisk's Superuser allow-list clears on wipe; root itself
      comes from your Magisk-patched boot image).
    - Persistent USB OTG peripheral mode: stays enabled automatically even
      after a factory reset, so USB ADB and fastbootd remain accessible.
    - Quick Settings tiles work out of the box on Google TV Home:
        * Wi-Fi -> Network settings
        * Bluetooth -> Add Accessory / pairing screen
        * Accessibility -> Captions
        * Media Output -> Sound settings
    - Widevine L1 DRM remains intact (vendor, ODM, and DRM key partitions are
      NOT modified, so HD/4K streaming stays supported on compatible apps).


================================================================================
FILES & SHA-256 CHECKSUMS (OPELCOIN-GOOGLETV-JIOSTB-V3.1.1-STABLE)
================================================================================
All 5 image files MUST match sha256sums.txt before you flash!

  system_b.img      : fa3e53cdf8c202b6c64da8984e407dfb595b85894d3f98cf5be73ddf6b24d2ea
                      (1,094,713,344 bytes / 1044.00 MiB)
  product_b.img     : fd4267b8a8e25e34d2837be3b03e6626438e6f287da83cfb2c84d2fab3a537ff
                      (545,259,520 bytes / 520.00 MiB)
  system_ext_b.img  : c3d0d9cc87039459df2274895a4d40473dacb79534898b03c72e8da18700076c
                      (88,080,384 bytes / 84.00 MiB)
  logo.img          : f55c526874055acbc110977f85bbce27b40a254837cd2e8edc5305e1716917d8
                      (8,388,608 bytes / 8.00 MiB)
  odm_ext_b.img     : cf4753c00229ec9a06cd90d74aba78905b0c5847e2b79cf766828ffdc872cb91
                      (16,777,216 bytes / 16.00 MiB)


================================================================================
PREREQUISITES (CHECK EVERYTHING BEFORE STARTING)
================================================================================
1. HARDWARE
   - Supported JioSTB (JHS / JMS series — verify your model & active slot).
   - A GOOD-QUALITY USB-A TO USB-A DATA CABLE (not charge-only).
   - CRITICAL: Plug the USB-A to USB-A cable into the **BLACK USB port** on the
     JioSTB (NOT the blue USB 3.0 port!). Only the black port supports OTG
     slave mode (USB ADB / fastbootd).
   - Connect directly to a PC USB port (avoid unpowered USB hubs).
   - Stable Wi-Fi or Ethernet connection on the same network as your PC.

2. STB ACCESS (UNLOCK ADB FIRST)
   - ADB / USB Debugging enabled on the JioSTB.
   - If ADB is not unlocked yet, use:
     https://github.com/ilikechocopies/sideload-jiostb
   - Computer authorized ("Allow USB debugging" -> check "Always allow").

3. REQUIRED DOWNLOADS
   - sideload-jiostb (for unlocking ADB on JioSTB):
     https://github.com/ilikechocopies/sideload-jiostb
   - OpenJioSTB-Systemless toolkit (all 4 stages + Magisk +
     jio_bootloop_protector.zip):
     https://github.com/themayankraut/OpenJioSTB-Systemless
   - This ROM folder: OPELCOIN-GOOGLETV-JIOSTB-V3.1.1-STABLE
     (all 5 .img files + sha256sums.txt + BUILD_INFO.txt).
   - Android SDK Platform Tools (adb & fastboot):
     https://developer.android.com/tools/releases/platform-tools
     -> Extract to a simple path (e.g. C:\platform-tools\) and add that folder
        to your Windows PATH environment variable.
   - Google USB Driver for Windows (r13):
     https://dl.google.com/android/repository/usb_driver_r13-windows.zip
     -> Extract to C:\usb_driver_r13-windows\ (needed for fastbootd VID_18D1&PID_4EE0
        and ADB VID_18D1&PID_4EE7).

4. INSTALL GOOGLE USB DRIVER ON WINDOWS (IF NEEDED)
   - Plug the STB into the BLACK port (and later again when in fastbootd).
   - Open Device Manager -> right-click the unknown "Android" / "MSTB" device
     -> Update driver -> Browse my computer for drivers
     -> Let me pick from a list -> Have Disk...
     -> Select C:\usb_driver_r13-windows\usb_driver\android_winusb.inf
     -> Choose "Android Bootloader Interface" (for fastbootd) or
        "Android Composite ADB Interface" (for ADB).
   - Verify:
       adb version
       fastboot --version


================================================================================
STEP-BY-STEP INSTALLATION GUIDE
================================================================================

--------------------------------------------------------------------------------
STEP 1: VERIFY ADB CONNECTION & DEVICE DETAILS
--------------------------------------------------------------------------------
Open PowerShell or Command Prompt and run:

  adb devices -l
  adb shell getprop ro.product.model
  adb shell getprop ro.boot.slot_suffix
  adb shell getprop ro.build.display.id

Confirm:
- Your STB shows up as `device` (not `unauthorized` or `offline`).
- Active slot is `_b`! (This ROM is built for slot `_b`.)
  * If your active slot is `_a`, DO NOT blindly flash `_b` images or switch
    slots without first understanding your slot layout and backing up BOTH slots.


--------------------------------------------------------------------------------
STEP 2: RUN OpenJioSTB-Systemless (ALL 4 STAGES — MANDATORY!)
--------------------------------------------------------------------------------
Repo: https://github.com/themayankraut/OpenJioSTB-Systemless
1. Launch `start_toolkit.bat` inside `OpenJioSTB-Systemless`.
2. Complete **ALL 4 STAGES** in order — DO NOT skip any stage!
3. **MANDATORY**: Make sure `jio_bootloop_protector.zip` (Jio Bootloop Protector)
   is installed and active along with the Magisk-patched boot image and core
   modules (`jio_stb_core`, `jio_packageinstaller_fix`, etc.).
4. Reboot once, open Magisk, verify root works (`adb shell su -c id` returns
   `uid=0(root) context=u:r:magisk:s0`), and make sure **Shell** is granted
   Superuser in Magisk -> Superuser (and Settings -> Superuser Access =
   "Apps and ADB").


--------------------------------------------------------------------------------
STEP 3: MANDATORY FULL COMPLETE STOCK SLOT_A + SLOT_B BACKUP
--------------------------------------------------------------------------------
DO NOT SKIP THIS STEP! If anything ever goes wrong, having every stock image
from BOTH `slot_a` and `slot_b` lets you recover completely.

Create backup folders on a drive with plenty of free space (e.g. D:\STB Backup):
  mkdir "D:\STB Backup\slot_a"
  mkdir "D:\STB Backup\slot_b"
  mkdir "D:\STB Backup\partitions"

List all partitions on the STB:
  adb shell "su -c 'ls -la /dev/block/by-name/'"

Back up every partition in `slot_a` (all `*_a` partitions: boot_a, dtbo_a,
vbmeta_a, vbmeta_system_a, vendor_boot_a, odm_ext_a, logo_a if present, etc.)
and `slot_b` (all `*_b` partitions: boot_b, dtbo_b, vbmeta_b, vbmeta_system_b,
vendor_boot_b, odm_ext_b, logo_b if present, etc.), plus shared partitions
(`logo`, `env`, `misc`, `metadata`, `param`, `factory`, `dtbo`, etc.) AND the
logical dynamic partitions (`system_a`/`system_b`, `product_a`/`product_b`,
`system_ext_a`/`system_ext_b`, `vendor_a`/`vendor_b`, `odm_a`/`odm_b` — you
can skip `userdata` if you do not need personal app data).

Example backup command for a single partition (repeat for every partition):
  adb shell "su -c 'dd if=/dev/block/by-name/<PART> of=/data/local/tmp/<PART>.img bs=1048576'"
  adb pull /data/local/tmp/<PART>.img "D:\STB Backup\<folder>\<PART>.img"
  adb shell "su -c 'rm -f /data/local/tmp/<PART>.img'"

Note: For `super` (large ~2 GB+), either dump logical partitions individually
from `/dev/block/mapper/<name>` or pull `super` directly to a drive with >4 GB
free. Verify every backup file is non-zero size and save a `sha256sums.txt`.

Also keep these critical partitions PRIVATE (do NOT upload them anywhere):
- `env`, `factory`, `param`, `persist`, `metadata`, `userdata`, and any full
  `odm_ext` / `super` dump that contains your device's serial/MAC/ESN/tokens.


--------------------------------------------------------------------------------
STEP 4: VERIFY DOWNLOADED ROM CHECKSUMS (MANDATORY)
--------------------------------------------------------------------------------
In PowerShell, verify all 5 images match `sha256sums.txt`:

  cd "D:\Google TV ROM [PUBLIC]\OPELCOIN-GOOGLETV-JIOSTB-V3.1.1-STABLE"
  Get-Content .\sha256sums.txt
  Get-FileHash -Algorithm SHA256 .\system_b.img,.\product_b.img,.\system_ext_b.img,.\logo.img,.\odm_ext_b.img

If even ONE hash does not match, STOP and re-download the file!


--------------------------------------------------------------------------------
STEP 5: ENABLE USB OTG (IF `/sys/class/udc` IS EMPTY)
--------------------------------------------------------------------------------
Before rebooting to `fastbootd`, check that USB peripheral mode is enabled:

  adb shell ls /sys/class/udc

- If it prints `fdd00000.dwc2_a` -> USB OTG is already ON! Proceed to Step 6.
- If it prints nothing (empty) -> `otg_device=0` is set in `/dev/block/by-name/env`.
  fix it with root by replacing `otg_device=0` with `otg_device=1` in BOTH
  64 KB copies (at offsets `0x0` and `0x10000`), recalculating each copy's
  4-byte little-endian IEEE CRC32 header, writing back, verifying read-back
  CRC32, and rebooting. (Once this ROM is flashed, this is handled
  automatically after any future factory reset!)


--------------------------------------------------------------------------------
STEP 6: REBOOT INTO fastbootd (USERSPACE FASTBOOT)
--------------------------------------------------------------------------------
Make sure the USB-A to USB-A cable is plugged into the **BLACK USB port**.
Run:

  adb reboot fastboot

Wait ~10–15 seconds, then verify:

  fastboot devices
  fastboot getvar is-userspace
  fastboot getvar current-slot

Confirm:
- `fastboot devices` prints your serial followed by `fastboot` (NOT blank or
  `????????????`).
- `is-userspace: yes` (you MUST be in `fastbootd`, NOT U-Boot fastboot, to
  flash dynamic partitions like `system_b`, `product_b`, `system_ext_b`!).
- `current-slot: b`

* If `fastboot devices` is blank: check Google USB Driver in Device Manager,
  confirm the cable is in the BLACK port, or unplug and replug into a direct
  PC USB port.


--------------------------------------------------------------------------------
STEP 7: DISABLE dm-verity & FLASH ALL 5 IMAGES (SLOT _b)
--------------------------------------------------------------------------------
CRITICAL — DO NOT SKIP (prevents getting stuck on the boot logo!):
Because this ROM modifies `system_b`, `product_b`, `system_ext_b`, and
`odm_ext_b`, Android Verified Boot (`dm-verity`) MUST be disabled on BOTH
`vbmeta_b` and `vbmeta_system_b` first — otherwise the box will hang on the
boot logo! (Use **YOUR OWN** stock backed-up `vbmeta_b.img` and
`vbmeta_system_b.img` from Step 3!)

  fastboot --disable-verity --disable-verification flash vbmeta_b "D:\STB Backup\slot_b\vbmeta_b.img"
  fastboot --disable-verity --disable-verification flash vbmeta_system_b "D:\STB Backup\slot_b\vbmeta_system_b.img"

Confirm BOTH return `OKAY`, then flash all 5 ROM images in this exact order
(smaller partitions first to confirm the USB link is rock-solid before flashing
the large system images):

  cd "D:\Google TV ROM [PUBLIC]\OPELCOIN-GOOGLETV-JIOSTB-V3.1.1-STABLE"

  fastboot flash logo logo.img
  fastboot flash odm_ext_b odm_ext_b.img
  fastboot flash system_b system_b.img
  fastboot flash product_b product_b.img
  fastboot flash system_ext_b system_ext_b.img

Check that EVERY SINGLE command (both `vbmeta` commands + all 5 images)
reports `OKAY` with ZERO errors!
- If ANY command fails (e.g. USB error 31 or semaphore timeout 121):
  * DO NOT reboot yet!
  * Reseat or swap your USB-A to USB-A cable (direct PC port, no hub).
  * Retry the failed partition (you can also try adding `-S 64M` for smaller
    64 MB chunks: `fastboot -S 64M flash system_b system_b.img`).
  * Only reboot once ALL 5 partitions finish with `OKAY`!

When all 5 succeed:

  fastboot reboot

CRITICAL SAFETY RULES:
- NEVER run `fastboot flashing lock` (do NOT re-lock the bootloader!).
- NEVER run `fastboot set_active a` (stay on slot `_b`!).
- Do NOT try `fastboot erase userdata` — JMSC200A's fastbootd & U-Boot reject
  it. Wipe cleanly via Android Settings in Step 8 instead.


--------------------------------------------------------------------------------
STEP 8: FIRST BOOT & MANDATORY FACTORY RESET (NON-NEGOTIABLE!)
--------------------------------------------------------------------------------
1. Once the STB boots into Android:
2. **MANDATORY — NON-NEGOTIABLE**: Perform a clean factory reset from inside
   Android right after the first boot:
     Settings -> Device Preferences -> About -> Reset (Factory reset)
   This is REQUIRED to initialize all Google TV services cleanly, apply all
   default permissions, and give you a fresh, debloated, Original Google TV OS.
3. After the reset:
   - Wait ~5–6 seconds on first boot for the Google TV setup wizard to appear.
   - To pair your Jio TV Remote during setup: press and hold the **Back + Home**
     keys together for 1–2 seconds (repeat 3 times) — the remote will pair
     automatically.
   - Complete the clean Google TV setup (language -> Wi-Fi -> Google Sign-In)
     — it transitions smoothly into the clean Google TV Home (1.0.574730900).
   - On the first boot after a factory reset, USB OTG is also re-enabled
     automatically (active from the very next reboot onward).
4. Open the **Magisk** app (already pre-installed as a system app!) and grant
   Superuser to **Shell** again if you want root shell over ADB.


--------------------------------------------------------------------------------
STEP 9: POST-FLASH VERIFICATION CHECKLIST
--------------------------------------------------------------------------------
Run via ADB (USB or Wi-Fi `<STB_IP>:5555`):

  adb shell getprop ro.build.display.id
    -> Expected: OPELCOIN-GOOGLETV-JIOSTB-V3.1.1-STABLE

  adb shell getprop ro.boot.slot_suffix
    -> Expected: _b

  adb shell getprop ro.boot.verifiedbootstate
    -> Expected: orange

  adb shell getprop ro.boot.veritymode
    -> Expected: (empty)

  adb shell getprop ubootenv.var.otg_device
    -> Expected: 1

  adb shell dumpsys package com.google.android.apps.tv.launcherx
    -> Expected: versionCode=366737, versionName=1.0.574730900

  adb shell dumpsys package com.topjohnwu.magisk
    -> Expected: codePath=/system/app/Magisk, versionName=31.1

  adb shell settings get secure screensaver_components
    -> Expected: com.google.android.backdrop/.Backdrop

Manual checks on TV:
  [ ] Google TV Home Quick Settings tiles work:
        * Wi-Fi -> Network settings
        * Bluetooth -> Add Accessory / pairing screen
        * Accessibility -> Captions
        * Media Output -> Sound settings
  [ ] Physical Jio Bluetooth remote (navigation, Home, Back, Volume, Mic) works.
  [ ] Mobile remote app (Google TV / Android TV remote) connects & controls STB.
  [ ] HDMI resolution automatically matches best TV mode (or 1080p60hz fallback).
  [ ] Play Store, YouTube, Netflix, and Google Assistant work normally.
  [ ] Widevine L1 DRM is intact (confirmable via DRM Info app).


================================================================================
TROUBLESHOOTING
================================================================================
1. `fastboot devices` is blank / Device Manager shows yellow triangle:
   - Install Google USB Driver r13 (link in Prerequisites).
   - Confirm cable is plugged into the **BLACK USB port** on the STB.
   - Check `adb shell ls /sys/class/udc` — if empty, `otg_device=0` must be
     flipped to `1` in `/dev/block/by-name/env` first (Step 5).

2. Windows shows `Unknown USB Device (Device Descriptor Request Failed)`
   (`VID_0000&PID_0002` or `PID_0003`), or `fastboot` gives error `(31)` or `(121)`:
   - Unplug and firmly reseat both ends of the USB-A to USB-A cable.
   - Connect directly to a different PC USB port (no hubs).
   - Try a shorter/different USB-A to USB-A data cable.
   - Retry flashing with `-S 64M` for smaller chunks.

3. `fastboot erase userdata` fails ("Erasing failed" / "unrecognized command"):
   - Normal on JMSC200A. Boot into Android and reset via
     Settings -> Device Preferences -> About -> Reset (Factory reset).

4. `su` returns `Permission denied` or `inaccessible or not found`:
   - Open Magisk app -> Superuser -> toggle **Shell** ON.
   - Open Magisk -> Settings -> Superuser Access -> set to **Apps and ADB**.
   - Note: Factory resets clear `/data/adb/magisk.db`, so re-enable Shell once
     after resetting.

5. Stuck on boot logo after flashing:
   - Most common cause: `dm-verity` is still enabled on `vbmeta_b` and/or
     `vbmeta_system_b`.
   - Boot into `fastbootd` (use the rear reset pinhole if ADB isn't reachable),
     confirm `fastboot getvar current-slot`, and disable verity using **YOUR
     OWN** stock backed-up `vbmeta` images for your active slot:
       fastboot --disable-verity --disable-verification flash vbmeta_b "<BACKUP>\slot_b\vbmeta_b.img"
       fastboot --disable-verity --disable-verification flash vbmeta_system_b "<BACKUP>\slot_b\vbmeta_system_b.img"
       fastboot reboot
   - Expected after boot: `ro.boot.verifiedbootstate=orange` and
     `ro.boot.veritymode` empty.

6. Recovering if anything goes wrong:
   - Boot into `fastbootd` and flash your stock `slot_b` backups from Step 3
     (`system_b.img`, `product_b.img`, `system_ext_b.img`, `odm_ext_b.img`,
     `logo.img`).
   - Do NOT re-lock the bootloader or switch to slot `_a` unless deliberately
     restoring a verified complete stock slot `_a`.

================================================================================
Enjoy your clean, fast, bloat-free Google TV experience!
================================================================================
