# Moto Pad 60 Pro (`XT2571-1`) — Custom ColorOS 17 Vendor (`android_vendor_motorola_xt2571-1`)

Custom-built `vendor_a`, `vendor_dlkm_a`, `odm_a`, and partition configs (`fs_config` / `file_contexts`) for running **ColorOS 17** on the **Moto Pad 60 Pro (`XT2571-1`)** (`MT6897` / MediaTek Dimensity 8300).

### Compatible Devices
All three devices share the same hardware platform (rebranded regional variants) and are supported by this vendor:
- **Moto Pad 60 Pro** (`XT2571-1`)
- **Lenovo Idea Tab Pro** (`TB375FC`)
- **Lenovo Xiaoxin Pad Pro 12.7 (2025)** (`TB375FC`)

### Base Firmware Source
- **Base Device:** Moto Pad 60 Pro (`XT2571-1` / `TB375FC`, Global / `ROW` version)
- **Base Stock Version:** `XT2571-1_ROW_MOTO_USER_M21.814_V_ZUI_17.0.05.147_ST_251010` (`ZUI 17.0.05.147 ST`, Build ID `AP3A.240905.015`, Android 14 / SDK 34 vendor base, `Fri Oct 10 03:58:38 CST 2025`)

---

## What's Included

- **`vendor_a/`** — Custom-ported ColorOS 17 vendor tree:
  - **Fast Cold Boot `fstab`**
  - **Fingerprint & Biometrics** (`cryptoeng` / TEE / fingerprint HAL integration)
  - **Audio & Dolby Atmos:** `vaudio` + `audio_effects.xml` (`<apply effect="dap"/>` active on `music` stream)
  - **Display & SurfaceFlinger Tuning:** VRR (`60 ↔ 120 ↔ 144 Hz`) and SurfaceFlinger frame duration properties (`debug.sf.late.sf.duration`, `debug.sf.hwc.min.duration`, `max_frame_buffer_acquired_buffers=3`)
  - **Balanced MediaTek PowerHAL (`powerscntbl.xml`):** Tuned scroll & scene-transition CPU/uclamp floors
- **`vendor_dlkm_a/`** — Matching kernel modules
- **`odm_a/`** — Device ODM overlays & props
- **`config/`** — Exact `vendor_a_*`, `vendor_dlkm_a_*`, and `odm_a_*` `fs_config` and `file_contexts`

---

## How to Download & Use

1. Go to **[Releases](../../releases)** and download **`tb375fc_coloros17_custom_vendor_2026-12-18.zip`**.
2. Extract the zip file.
3. Copy `vendor_a`, `vendor_dlkm_a`, and `odm_a` into your port tree (e.g. `baseline_tree\`), and copy the `config\` files into your `tree\config\` folder.
4. Build/repack `super.img` with your OTA port kit (`lpmake` / `RUN_MONTHLY_PORT.cmd`).
