# Device Tree for Motorola Edge 50 (`tank` / XT2407-2)

LineageOS 24.0 (Android 17) device configuration for the **Motorola Edge 50** (`tank`, Snapdragon 7 Gen 1 Accelerated Edition / SM7450-AB).

## Device Specifications

| Spec | Details |
| :--- | :--- |
| **SoC** | Qualcomm Snapdragon 7 Gen 1 Accelerated Edition (`SM7450`, `taro`/`diwali`) |
| **Display** | 6.7" pOLED, 1220 × 2712, 120 Hz (Tianma NT37706) |
| **Fingerprint** | Goodix optical UDFPS with hardware DRM LHBM |
| **Rear Cameras** | 50 MP IMX896 (OIS) + 10 MP S5K3K1 Telephoto (OIS) + 13 MP GC13A2 Ultrawide |
| **Front Camera** | 32 MP S5KJD1 |
| **Connectivity** | 5G, Dual SIM + eSIM, Wi-Fi 6E (`qca6750`), Bluetooth, NFC (`st21nfc`) |
| **Audio** | Stereo speakers (`aw882xx`) with tuned volume curves |
| **SELinux** | Enforcing |
| **OTA Updates** | Native streamed A/B OTA via GitHub Releases |

## What Works
- Boot, 120 Hz display, tuned auto-brightness curve, touch, Lineage Recovery (with touch)
- 5G / LTE / VoLTE / IMS, physical SIM + eSIM management
- Wi-Fi 6E, Bluetooth, NFC (`st21nfc`)
- Stereo speakers with recalibrated volume curves, microphone
- All 4 cameras (photo + 4K video recording)
- Goodix optical UDFPS fingerprint sensor (with DRM LHBM)
- Vibration (RichTap), sensors, 68W TurboPower wired charging with tuned thermal profiles
- Native A/B OTA updates (**Settings → System → Updater**)

## Known Issues
- Double-tap to wake (DT2W) is not yet implemented for Motorola's prebuilt `touchscreen_mmi` gesture interface.

---

## Fresh Installation Guide (Installing from Scratch)

> [!WARNING]
> Installing a custom ROM from scratch **erases all user data** on the device. Back up everything important before proceeding. Proceed at your own risk.

### Prerequisites
1. **Unlocked Bootloader:** Unlock the Motorola Edge 50 bootloader through Motorola's official unlock portal (enable **Developer Options → OEM Unlocking** and **USB Debugging** first).
2. **Updated Stock Firmware Base:** Make sure the device is running an up-to-date Motorola stock firmware (e.g. Android 15/16 `W1UW36H.76-48` or newer) before flashing, so the `bootloader`, `radio`/`modem`, and `dsp` partitions are current.
3. **PC Tools:** Install [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools) (`adb` and `fastboot`). On Windows, also install the official Motorola USB drivers.

### Step 1 — Download the Latest Release
Go to the [Releases](https://github.com/viquituKings/android_device_motorola_tank/releases/latest) page and download all files from the latest release into a single folder on your PC:
- `boot.img`
- `dtbo.img`
- `vendor_boot.img`
- `vbmeta.img`
- `recovery.img`
- `lineage-24.0-YYYYMMDD-UNOFFICIAL-tank.zip`
- `SHA256SUMS.txt` *(optional, recommended to verify integrity)*

*(Optional)* Verify checksums on Linux/macOS before flashing:
```bash
sha256sum -c SHA256SUMS.txt
```

> [!NOTE]
> Prebuilt releases already include **MindTheGapps 17.0** integrated into the ROM and are signed with `release-keys`. You do **not** need to flash a separate GApps package.

### Step 2 — Reboot into Bootloader (Fastboot) Mode
Connect the phone to your PC via USB and run:
```bash
adb reboot bootloader
```
*(Alternatively, power the phone off completely, then hold **Volume Down + Power** until the Fastboot screen appears.)*

Confirm that your PC detects the device:
```bash
fastboot devices
```

### Step 3 — Flash the Partition Images & Lineage Recovery
From the folder where you downloaded the release files, flash the images:
```bash
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash vbmeta vbmeta.img
fastboot flash recovery recovery.img
```

### Step 4 — Boot into Lineage Recovery
Use the **Volume** keys on the device to select **Recovery Mode** and press **Power** (or run `fastboot reboot recovery`).

### Step 5 — Format Data (Factory Reset)
In **Lineage Recovery**:
1. Tap **Factory reset**.
2. Tap **Format data/factory reset** → **Format data**.
3. Wait for the wipe to complete and return to the main Recovery screen.

### Step 6 — Sideload the ROM
1. In **Lineage Recovery**, tap **Apply update** → **Apply from ADB**.
2. On your PC, sideload the ROM zip (replace `YYYYMMDD` with the actual filename):
   ```bash
   adb sideload lineage-24.0-YYYYMMDD-UNOFFICIAL-tank.zip
   ```
3. Wait until installation completes. It is normal for the PC progress counter to stop at `47%` and report `Total xfer: 1.00x` or `2.00x` once finished — confirm on the phone screen that the step succeeded.

### Step 7 — Reboot into LineageOS
1. Return to the main Recovery screen and tap **Reboot system now**.
2. The first boot takes 1–3 minutes.

### Future Updates (OTA)
Once installed, future updates are delivered automatically via **Settings → System → Updater** (streamed A/B OTA, no data wipe needed).

---

## Building from Source

### Local Manifest (`lineage-24.0`)

Save as `.repo/local_manifests/tank.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <!-- Device & Kernel -->
  <project name="viquituKings/android_device_motorola_tank" path="device/motorola/tank" remote="github" revision="lineage-24.0" />
  <project name="viquituKings/android_device_motorola_sm7450-common" path="device/motorola/sm7450-common" remote="github" revision="lineage-24.0" />
  <project name="viquituKings/android_device_motorola_tank-kernel" path="device/motorola/tank-kernel" remote="github" revision="lineage-24.0" />
  <project name="LineageOS/android_hardware_motorola" path="hardware/motorola" remote="github" revision="lineage-24.0" />

  <!-- Proprietary Vendor Blobs -->
  <project name="viquituKings/proprietary_vendor_motorola_tank" path="vendor/motorola/tank" remote="github" revision="lineage-24.0" />
  <project name="viquituKings/proprietary_vendor_motorola_sm7450-common" path="vendor/motorola/sm7450-common" remote="github" revision="lineage-24.0" />
</manifest>
```

### Build Commands

```bash
source build/envsetup.sh
lunch lineage_tank-cp2a-user
m bacon
```

> **Note:** If you want MindTheGapps 17.0 integrated into the build, place it at `vendor/mindthegapps/mindthegapps.mk` (included automatically via `inherit-product-if-exists`). Otherwise, a clean Vanilla build is produced.

## Kernel Source (GPLv2)
Based on Motorola's official SM7450 (`tank`) kernel source (`MotorolaMobilityLLC/kernel-msm`).
