# Mod Shelves

Mod Shelves sorts mods into virtual folders in Penumbra’s **Mods** tab. It keeps your mod files in place and leaves collections, priorities and enabled states unchanged.

**By BlackcodeDotExe · Version 1.5.0 · Dalamud API 15 · Requires Penumbra**

This build is experimental. The sorting rules have been tested with sample mods. In-game testing is still pending. Back up your Penumbra configuration before applying changes.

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

## Sort your library

Choose **Preview** to see each mod’s current and proposed folder. By default, the preview skips mods already in folders. Select **Include mods already in folders in manual preview** only if you want to reorganize custom folders too.

Review each page, then choose **Apply preview** or **Discard**. Leave the plugin running until the remaining count reaches zero. Open Penumbra and look under **Organized** for your folders.

| Folder | Examples |
| --- | --- |
| Character | Hair, Eyes, Makeup, Tattoos, Body |
| Gear | Tops, Legs, Feet, Weapons, Outfits |
| Accessories | Earrings, Necklaces, Bracelets, Rings |
| Motion | Dances, Emotes, Animations |
| Effects, Audio, Interface | VFX, Sounds, UI |
| World, Creatures | Housing, Mounts, Minions |
| Review | Mixed, Unknown |

Mod Shelves checks game file replacements and swaps across mod options, including disabled ones. It also uses English names and tags. Check **Review** for mixed packs or mods that lack clear clues.

### New imports

Enable **Auto-sort new imports at the root** to sort newly imported mods outside folders while Mod Shelves is running. Finish or discard any pending preview to resume automatic sorting.

### Undo

**Undo all recorded moves** turns off automatic sorting and attempts to restore all recorded paths in the current library, including earlier batches. It skips mods you have since moved elsewhere. Empty folders may remain.

Square Enix prohibits third-party tools. Using them carries account risk.

## Body and clothing sections in 1.2

Look under **Organized → Character → Body** or **Organized → Gear** for Male, Female, Unisex and Uncertain sections. Clothing retains its slot, for example **Gear → Female → Tops**. Tattoos also get these sections. Weapons keep their existing folder.

Model targets take priority over texture paths. Names and tags provide additional clues. Unisex means the mod appears to support both, possibly through separate options. Shared assets and conflicting descriptions can make the result uncertain.

In a manual preview, **Google mod name** opens a browser search for that mod on Google. Only clicking the button sends the name. Check the creator's compatibility notes, then use **Male**, **Female** or **Unisex** on an Uncertain row before applying. These choices affect this preview. A later scan that includes existing folders can propose a different placement. Review rows also offer search.

To migrate older folders, enable **Include mods already in folders in manual preview** and run **Preview**. Check all proposed changes before applying, since custom folders are included too.

## Changed Items and Complete Outfits in 1.3

Open `/shelves` and select **Rescan Review** to preview new matches in **Organized → Review** only. You can leave the existing folders checkbox off. Check the proposed moves and select **Apply preview**. Unresolved mods stay in Review.

Mod Shelves matches Penumbra’s Changed Items names to the game’s equipment slots. A top and legs together go to **Gear → Male, Female, Unisex or Uncertain → Complete Outfits**, even with accessories. A top with a necklace stays in Tops. A necklace alone goes to Accessories → Necklaces. Other combinations of clothing slots stay in Outfits.

The scan includes disabled options. Different options may replace different slots. Item names alone cannot reliably identify a body type, so use the preview buttons for uncertain fits. Unmatched names, unavailable item data and language differences can limit detection. The plugin still uses file paths, tags and names.

## Export your library in 1.4

Enable Penumbra, type `/shelves` and finish or discard any pending preview. Select **Export Mod Library**. Leave Mod Shelves loaded until the count finishes, then choose **Open Export Folder**. The latest report is named `ModShelves-Library-<timestamp>.json`. Each export creates a separate file in the plugin configuration folder. Delete old reports when you no longer need them.

The export reads the full installed library without moving mods. It includes names, authors, tags, virtual folders, Changed Items, equipment slots, recognized game paths, body hints, estimated fit, suggested categories and review flags. A warning indicates missing or unreadable data. Options may include disabled choices. Compatibility estimates can be wrong.

Descriptions are optional. No assets, local replacement destinations, account records or character lists are collected. Names, tags, custom folders and descriptions can still contain identifying text. Review the JSON before sharing it. Share only the report, never the entire configuration folder or shelves.json. The plugin does not upload reports.

## Preview new matches in 1.5

Open `/shelves` and choose **Preview new matches**. This scans the root and existing folders, even with the regular include-folders option off. It shows only mods that the previous rules would send to Review and the new rules can place. It compares rules during the scan, so no previous export is required. **Rescan Review** still targets only the Organized/Review folder.

Folders marked Archive, Archived or Pre-Dawntrail are excluded by default. Check **Include archived and pre-Dawntrail folders** to include them. Selected mods move to Organized when you apply, leaving their old folder structure. Uncheck any rows you want to keep in place. Review every page before applying.

The new rules use English Changed Items labels, existing folder hints and mod metadata. They recognize face sculpts, face paint, facial hair, skeleton and physics changes, scaling, combat actions, idles, dances, props and other categories. A mod can replace a dance or minion while serving a different purpose. Treat these suggestions as estimates. The export and all classification run locally.
