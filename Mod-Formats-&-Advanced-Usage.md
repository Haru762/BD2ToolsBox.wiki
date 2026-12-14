[[简体中文|Mod-格式与进阶说明]] | **English**

## Supported Folders & Archives

* **Direct Formats**: Plain extracted folders and standard `.zip` archives; nested subfolders are scanned recursively.
* **Extract Before Adding**: `.rar`, `.7z`, split archives, password-protected archives, or collection packs containing nested sub-archives must be extracted into folders first (do not simply rename `.rar` / `.7z` extensions to `.zip`).
* **Dedicated Folder Tip**: Create a dedicated directory (e.g. `BD2_Mods`) rather than adding your entire `Download` root. The app automatically places a `.nomedia` marker inside dedicated mod folders to keep textures out of your photo gallery.
* **Special Rule Packages**: Alongside standard `.skel`/`.json` + `.atlas` + `.png` assets, pre-converted `__data` bundles and `.modfile` rule packages (including `EventPackGUI` event wallpapers) are also supported.

---

## Multi-Variant Costume Grouping

When a single archive or costume folder contains multiple variant subfolders (e.g. base outfit, battle-damaged diff, accessory toggles — each containing full Spine files or partial texture patches), BD2 ToolsBox automatically groups them as **variants under the same costume entry**:

* Variants can be renamed or tagged in the character sheet (persisted by file fingerprint across directory rescans);
* Converted variant artifacts are stored in a local LRU cache, allowing fast switching back and forth without repacking.

---

## Manual Root Install (Fallback Without Shizuku)

If your device is rooted and you prefer not to run Shizuku, converted files are staged in the app's external files directory:

* **Staged Source**: `/storage/emulated/0/Android/data/com.bd2toolsbox/files/staged_shared/`
* **Game Target**: `/storage/emulated/0/Android/data/com.neowizgames.game.browndust2/files/UnityCache/Shared/`

The collapsed **"Manual install (Root)"** section at the bottom-left of the task result panel provides a one-tap shell command to copy the staged files and clean up temporary folders. Users unfamiliar with Root file operations should use Shizuku automatic installation instead.
