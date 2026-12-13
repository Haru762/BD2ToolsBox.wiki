[[简体中文|安装与-Shizuku-配置]] | **English**

## Choosing the Right APK

Download the single-ABI `.apk` matching your device from [Releases](https://github.com/Haru762/BD2ToolsBox/releases):

* **`arm64-v8a`**: Android phones and tablets;
* **`x86_64`**: PC Android emulators (MuMu, LDPlayer, BlueStacks, etc.).

---

## Shizuku Setup & OEM System Notes

Android 11+ restricts standard apps from accessing `/Android/data/` game directories directly. BD2 ToolsBox uses [Shizuku](https://shizuku.rikka.app/) to index game bundles and atomically write converted files without Root (without Shizuku running, you can still browse, preview, and convert mods locally).

### Basic Pairing Steps
1. Install and open Shizuku;
2. Enable **Wireless debugging** under system **Developer options**, tap **Pair device with pairing code**, and enter the 6-digit code in the Shizuku notification;
3. Return to Shizuku, tap **Start**, and grant permission when prompted inside BD2 ToolsBox.

> Note: Wi-Fi is only required while starting the Shizuku service. Once running, switching back to mobile data will not interrupt Shizuku (restart Shizuku once after rebooting your device).

### Common OEM ROM Restrictions
* **Xiaomi / HyperOS**: Enable **USB debugging (Security settings)** in Developer options as well, otherwise Wireless Debugging will lack write privileges.
* **OPPO / ColorOS / OnePlus**: Turn on **Disable permission monitoring** at the bottom of Developer options. If in-app self-update installation is blocked, grant **Install unknown apps** permission when prompted.
* **Huawei / vivo / Aggressive Battery Savers**: Set both BD2 ToolsBox and Shizuku to **Unrestricted** battery usage if background conversions are interrupted.

---

## Initial File Index Build

On first install (or after a major game update), run **"Settings → Build File Index"** once (supports checkpoint resume).

* **Why it matters**: Standard character standing illustrations match via the built-in table, whereas **story cutscenes, dating scenes, event pack wallpapers**, and **newly added costumes** rely on scanning your local game directory for exact bundle mapping.
