[[简体中文|常见问题排查]] | **English**

> Jump to: [Scanning & Archives](#en-scan) · [Shizuku & Installation](#en-shizuku) · [Preview & Quality](#en-preview) · [APK, Coupons & Bugs](#en-misc)

<a id="en-scan"></a>
## 1. Mod Scanning & Archives

### 1. `.rar` / `.7z` files do not appear, or renaming them to `.zip` flags "Invalid Mod"
BD2 ToolsBox directly reads **plain folders** and **standard `.zip` archives** only. Extract `.rar`, `.7z`, split archives, or password-protected archives into a normal folder before placing them in your mod directory (renaming the file extension does not change the archive format).

### 2. Collection packs (nested archives) or `__data` zipped inside `.zip` flag "Invalid Mod"
If an outer `.zip` contains nested sub-archives, or wraps pre-converted Android `<bundle>/<hash>/__data` files inside a `.zip`, extract the outer archive into a folder first.

### 3. Valid mods appear under "Unrecognized"
Standard character standing illustrations match via the built-in table, whereas **story cutscenes, dating scenes, event wallpapers**, and **newly added costumes** require local bundle indexing. Run **"Settings → Build File Index"** once and refresh the mod list.

### 4. What does "Desktop Plugin Detected (`.dll`)" or "PC-only plugin" mean?
Some PC mods include a Windows BepInEx `.dll` plugin (used to render custom buttons in the desktop client):
* **Hybrid packages**: Android cannot load `.dll` binaries (custom UI buttons are PC-only), while Spine skeletons and textures inside the package still repack and load normally in-game (extra animations can also be viewed in the built-in previewer);
* **Code-only `.dll` packages**: Pure plugin packages containing no visual assets cannot be used on Android.

---

<a id="en-shizuku"></a>
## 2. Shizuku Permissions & Installation

### 5. Shizuku is started via Wireless Debugging, but file writes still fail with permission errors
Check OEM-specific Developer options restrictions:
* **Xiaomi / HyperOS**: Enable **USB debugging (Security settings)** in Developer options as well;
* **OPPO / ColorOS / OnePlus**: Enable **Disable permission monitoring** at the bottom of Developer options;
* Restart the Shizuku service once after rebooting your device (switching back to mobile data afterwards will not stop Shizuku).

### 6. Prompt: "Pristine game asset has not been downloaded yet / skipped automatically"
*BrownDust 2* downloads assets on demand, and non-root Wireless Debugging on Android 13–16 cannot create missing subdirectories inside the game folder. View the corresponding character or scene once in-game (or download full assets in game settings), then retry.

### 7. Mod shows as installed, but nothing changed in-game / stopped working after an update
* **Restart the game**: Fully close *BrownDust 2* from recent apps and relaunch it after installing or restoring so the client reloads its cache;
* **Game update overwrite**: Official patches replace updated base bundles. Re-apply the mod in BD2 ToolsBox (use one-tap update for pre-converted bundles in the "Needs Update" section, and rebuild the file index after major client updates).

### 8. Startup prompt: "Previous install may not have finished cleanly"
If the app was force-closed mid-install, it compares game file hashes against the operation journal read-only on next launch. Tap **"Reconcile & Repair Records"** to sync the install ledger without reconverting.

---

<a id="en-preview"></a>
## 3. Live Preview & Asset Quality

### 9. Spine live preview hangs or fails on first open
Due to open-source license restrictions, the `pixi-spine` runtime is downloaded and cached on first preview use. If npm/CDN access is restricted on your network, route BD2 ToolsBox through a per-app proxy once — subsequent previews work offline.

### 10. Textures look blurry or get re-downloaded by the game (`HD` / `SD` mismatch)
If you switched between `HD` and `SD` asset quality inside the game, verify that the quality setting in BD2 ToolsBox Settings matches your game client before converting and installing.

---

<a id="en-misc"></a>
## 4. APK Architecture, Coupons & Bug Reports

### 11. Crash on PC emulator / in-app update blocked by system installer
* **ABI choice**: Use **`x86_64`** on PC Android emulators and **`arm64-v8a`** on Android phones/tablets;
* **Installer prompt**: If your ROM blocks in-app update installation, grant **Install unknown apps** permission when prompted, or tap **Save** in the update dialog to export the APK to `Download` and install manually.

### 12. Coupon "Temporary official rate limit" & how to report bugs
* **Rate limit**: Sending ~20+ coupon requests rapidly from the same IP triggers a temporary server cooldown lasting a few minutes; wait briefly and retry;
* **Bug reports**: Use **"Settings → Export Logs"** to share a diagnostic report (starting in `v0.5.0-beta.2`, exported logs include persistent crash records and metadata-only asset summaries — no mod files needed).
