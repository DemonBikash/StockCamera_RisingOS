# StockCamera_RisingOS
# HyperOS Stock Camera Port for RisingOS

- **Device:** Poco X6 Neo / Redmi Note 13 5G (`gold`)
- **Target ROM:** RisingOS (AOSP)
- **Version:** `v1.0-Clean`
- **Maintainer:** Bikash

---

## ✨ Changelog & Fixes

- Cleanly adapted HyperOS Stock Camera (`gold`) for RisingOS (AOSP).
- Fixed `libmialgoengine.so` crash via vendor library injection & `sphal` namespace rules (`public.libraries.txt`).
- Added boot-time `sepolicy.rule` permissions for `priv_app_36` and camera HAL services.
- Automated `ksud profile set` (`umount_modules=false`) and `package_cache` cleanup in `post-fs-data.sh`.
- Fixed 4-channel silent audio recording bug (`ro.vendor.audio.zoom.type=0`).

---

## ⚠️ Requirements & Installation

1. **Mountify / Hybrid Mount** metamodule is required on **KernelSU Next**.
2. Flash this module in KernelSU Next.
3. Tap the **Action** button on Mountify and **Reboot** your device.
4. If needed, manually turn off *"Umount modules"* for Camera in KernelSU Next settings.

---

## 🐛 Known Bugs

- Built strictly for `gold` hardware; some advanced HyperOS-exclusive modes may have minor quirks on AOSP.
- Wide-angle camera is not working.

---

## 🙏 Credits

- **Asnalstan** — Original `gold` camera base creator
