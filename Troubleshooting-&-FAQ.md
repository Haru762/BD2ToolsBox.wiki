[[简体中文|常见问题排查]] | **English**

### 1. Some mods don't show up or appear under "Unrecognized"

1. Verify that the folder or archive contains valid `.skel`/`.json` + `.atlas` + `.png` files (or `.modfile` / `__data`). Extract password-protected archives manually first.
2. If the mod targets **story cutscenes, dating scenes, event wallpapers**, or **newly released costumes**, run **"Settings → Build File Index"** once and refresh the mod list.

---

### 2. What does "Desktop Plugin Detected (`.dll`)" mean?

Some mods created for the PC client bundle a Windows BepInEx `.dll` plugin (used to render custom interactive buttons in the desktop game) alongside Spine assets.

* **Plugin binary**: Android cannot load or execute Windows `.dll` libraries, so plugin-generated custom UI controls work on PC only;
* **Visual assets**: Illustrations, Spine skeletons, and textures inside the package still repack and work normally in the Android game, and extended animations inside `.skel` can be viewed directly in the built-in Spine Previewer.

---

### 3. Startup prompt: "Previous install may not have finished cleanly"

If the app was force-closed by the system mid-install, it compares the game directory's SHA-256 hashes against the operation journal read-only on next launch. Tap **"Reconcile & Repair Records"** to sync the install ledger with the actual game files without reconverting.

---

### 4. Mod shows as installed, but nothing changed in-game / stopped working after an update

* **Restart the game**: Fully close *BrownDust 2* from recent apps and relaunch it after installing or uninstalling so the client reloads its asset cache.
* **Game update overwrite**: Official patches that update a character's base bundle will overwrite modified cache files. Simply re-apply the mod in BD2 ToolsBox (run **Build File Index** once after major client updates).

---

### 5. Spine live preview hangs or fails on first open

Due to open-source license restrictions, the `pixi-spine` runtime is not bundled inside the APK and is fetched and cached on first preview use. If network access to npm/CDN is restricted in your region, route BD2 ToolsBox through a per-app proxy once — subsequent previews work offline once cached.
