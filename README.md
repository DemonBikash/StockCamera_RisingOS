# HyperOS Stock Camera Port for RisingOS

- **Device:** Poco X6 Neo / Redmi Note 13 5G (`gold`)
- **Target ROM:** RisingOS (AOSP)
- **Version:** `v1.0-Clean`
- **Maintainer:** Bikash

## 📥 Download

👉 [**Download Latest Release (`v1.0-Clean`)**](https://github.com/DemonBikash/StockCamera_RisingOS/releases/latest)

---

## ✨ Changelog & Fixes

- Cleanly adapted HyperOS Stock Camera (`gold`) for RisingOS (AOSP).
- Fixed `libmialgoengine.so` crash via vendor library injection & `sphal` namespace rules (`public.libraries.txt`).
- Added boot-time `sepolicy.rule` permissions for `priv_app_36` and camera HAL services.
- Automated `ksud profile set` (`umount_modules=false`) and `package_cache` cleanup in `post-fs-data.sh`.
- Fixed 4-channel silent audio recording bug (`ro.vendor.audio.zoom.type=0`).

---

## ⚠️ Requirements & Installation

1. **Install Mountify / Hybrid Mount metamodule first and reboot once, then flash this module** in **KernelSU Next**.
2. After flashing, tap the **Action** button on Mountify and **Reboot** your device.
3. If needed, manually turn off *"Umount modules"* for Camera in KernelSU Next settings.

---

## 🐛 Known Bugs

- Built strictly for `gold` hardware; some advanced HyperOS-exclusive modes may have minor quirks on AOSP.
- Wide-angle camera is not working.
- Slow motion is not working.
- Night mode is not working.
- Macro mode is not working.
- Tint Shift is not working

---

## 🔧 Fixes / Troubleshooting

- If the camera crashes or force-closes after enabling any of the buggy modes above, **clear the Camera app data** and reopen it.

---
## 🙏 Credits

- **Asnalstan** — Original `gold` camera base creator
