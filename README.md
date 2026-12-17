# Mod Shelves

Mod Shelves sorts mods into virtual folders in Penumbra’s **Mods** tab. It keeps your mod files in place and leaves collections, priorities and enabled states unchanged.

**By BlackcodeDotExe · Version 1.7.0 · Dalamud API 15 · Requires Penumbra**

This build is experimental. The sorting rules have been tested with sample mods. In-game testing is still pending. Back up your Penumbra configuration before applying changes.

Mod Shelves works only with Penumbra. Open `/shelves` to see its status. Green means Penumbra is ready. If the message is red, follow the instructions to install, enable or reload Penumbra. The window checks again automatically.

## Install through Dalamud

1. Enable Penumbra. If you previously used a development copy of Mod Shelves, disable it first.
2. Open `/xlsettings` and go to **Experimental → Custom Plugin Repositories**.
3. Paste the URL below, click **+**, enable the entry and save.
4. Open `/xlplugins`, refresh the list, search for **Mod Shelves** and click **Install**.
5. Type `/shelves` to open the organizer.

```text
https://raw.githubusercontent.com/BlackcodeDotEXE/ModShelves-Release/main/repo.json
```

Keep the repository enabled for future updates through Dalamud. If you previously added the local repository at `127.0.0.1:48763`, disable that entry.

## Organize your mods

Open `/shelves` and choose which mods to check.

| Choose | What happens |
| --- | --- |
| **Mods outside folders** | Organize loose mods and leave existing folders alone. Start here if you're unsure. |
| **Mods that need a category** | Find unknown mods, uncertain body types and mods in Organized/Review. |
| **All mods** | Check the entire library, including folders you created. |

Archives and pre-Dawntrail folders stay protected unless you include them.

1. Click **Scan mods**. Scanning leaves everything in place.
2. Compare **Current folder** and **Destination**. Hover over a shortened name to read it in full.
3. Click a destination or **Choose category**. Pick a category, type and body type if needed, then click **Use folder**. For example, choose Motion and Dances for a dance mod.
4. Check the boxes beside the mods you want to move. Uncertain suggestions start unchecked. Choosing a different folder checks that row.
5. Click **Move selected mods**. To leave without applying anything, click **Back without moving**.

Search by mod or folder name. **Select shown** and **Uncheck shown** affect only the filtered list. If checked mods are hidden, click **Show selected** before moving them.

Your successful manual choices are saved locally for that mod in that library. Renaming the mod or changing its directory can break the match. Choose **Undo & settings** to forget all saved choices without moving files.

## Body type detection

Mod Shelves reads Penumbra’s current and legacy mod formats. It looks for male and female model targets across all options. When model and texture evidence is missing, it can use body names, option labels, descriptions and a small set of known releases. Unisex means the mod appears to cover both body types across its options. Results are estimates, especially for conversions and shared textures. All detection runs locally.

To retry mods already in Uncertain, choose **Mods that need a category** and **Scan mods**. Mods with newly resolved destinations start checked. To check loose mods and other folders too, choose **All mods**. Review the moves before applying. Saved manual choices still take priority.

## Other tabs

- **Auto-sort** moves new imports outside folders while the plugin is loaded. Unknown mods go to Review. Finish the current scan and resolve or close the results before automatic sorting resumes.
- **Export** saves a local JSON list of installed mods. Choose **Export Mod Library**, wait for completion and click **Open Export Folder**. Review the report before sharing it. Names, descriptions and folder labels can contain personal details. Share only the timestamped report.
- **Undo & settings** can restore all recorded moves for this library, including earlier sessions. This turns off auto-sort and removes saved choices for restored mods. Mods moved elsewhere since sorting are skipped. Empty folders may remain.

The plugin uses Penumbra's Changed Items, game paths and mod metadata. Suggestions may include disabled options. Check the destination before moving a mod.

Square Enix prohibits third-party tools. Using them carries account risk.
