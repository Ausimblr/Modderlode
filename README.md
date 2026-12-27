<img width="3840" height="1000" alt="Modderlode" src="https://github.com/user-attachments/assets/b57a6994-a5a9-4cff-958b-e923599a000a" />

<p align="center">
  <img alt="Version 0.9.0 beta" src="https://img.shields.io/badge/v0.9.0-beta-blue">
  <img alt="Status: active development" src="https://img.shields.io/badge/status-active%20development-orange">
  <img alt="Platform: Windows" src="https://img.shields.io/badge/platform-Windows-lightgrey">

</p>

<p align="center">
  <strong>A custom content manager for The Sims 3</strong><br>
  by Ausimblr
</p>



## Contents

- [What it is](#what-it-is)
- [Before you start](#before-you-start)
- [Installing](#installing)
- [The basics](#the-basics)
- [List view and card view](#list-view-and-card-view)
- [Downloads](#downloads)
- [Configurations and conflicts](#configurations-and-conflicts)
- [The other tabs, in short](#the-other-tabs-in-short)
- [What else it can do](#what-else-it-can-do)
- [Where things live](#where-things-live)
- [Backing up](#backing-up)
- [Moving from CC Magic or S3MO](#moving-from-cc-magic-or-s3mo)
- [Getting help](#getting-help)

## What it is

<img width="1917" height="1040" alt="mods-cards" src="https://github.com/user-attachments/assets/0b57b582-eee0-4f51-b164-3bf3e2ea8749" />

Modderlode looks after your Sims 3 custom content. You keep your mods in one folder, the app merges them into a few large packages for the game to load, and it keeps track of what you have: what each mod is, what it needs, and what clashes.

It does a lot more than that if you want it to (see [What else it can do](#what-else-it-can-do)), but you don't need any of it to get started.

This is an early access build. Most of it has been tested, but some parts are new. Read `KNOWN-ISSUES.txt` before you start.

## Before you start

1. **Back up your whole The Sims 3 folder.** It holds your mods, saves and everything else the game keeps for you.
   1. Open `Documents\Electronic Arts`.
   2. Right-click the **The Sims 3** folder.
   3. Choose **Send to > Compressed (zipped) folder**. On Windows 11, choose **Show more options** first if you don't see **Send to**.
   4. Wait for the zip to finish, then move it somewhere safe, such as another drive.

   Alternatively, just make a copy of it somewhere safe. Please just do it - JUST IN CASE!
2. **You need The Sims 3 and Windows 10 or 11.** Nothing else needs installing: everything the app needs is in its folder.
3. **Close the game.** Modderlode won't move or change files while The Sims 3 is running.

## Installing

Unzip the Modderlode folder anywhere you like and run `Modderlode.exe`.

The first time it starts, Modderlode shows a setup screen. It finds your game, asks how you want to start, and makes its own folder at:

```
Documents\Electronic Arts\Modderlode
```

If you used CC Magic or S3MO before, choose **Migrate from...** on that screen (see [Moving from CC Magic or S3MO](#moving-from-cc-magic-or-s3mo)).

## The basics

1. **Put your mods in.** Put the mods you want merged into:

   ```
   Documents\Electronic Arts\Modderlode\Content\Mods
   ```

   Use any folders you like inside it. Notes, links, readmes and pictures can sit next to your mods. Only `.package` files are merged; everything else is left alone.

2. **Look them over.** Open the **Mods** tab. Your folders are on the left, your mods on the right. Switch a mod or a whole folder off if you don't want it in the game. To delete several folders at once, pick them with **Ctrl+click** (or **Shift+click** for a run of them) and press **Delete**.

3. **Merge.** Press **Merge**. Your mods are combined into a few large packages that the game loads faster.

4. **Play.** Press **Play**.

When **Rebuild Needed** shows at the top, press **Merge** again before you play.

Mods that another tool switched off by renaming them `.package.disabled` (CC Magic and some guides do this) are taken in as switched off:

- In `Content\Mods`, the app renames them back to `.package` and switches them off in its own way.
- In the game's own `Mods\Packages` and `Mods\Overrides`, they keep their `.disabled` name.

Either way you find them in **Configs > Configurations**, in the **Disabled** pool, and switching one on works like any other mod.

`Content\Mods` is the only folder you need to touch. The other folders in `Documents\Electronic Arts\Modderlode` are the app's own (see [Where things live](#where-things-live)).

## List view and card view

The **Mods** tab shows your mods in two ways. Switch between them with the two buttons above the list.

- **Card view:** one card per mod, with its picture and the most useful details. Good for browsing and for finding a mod by sight.
- **List view:** one row per mod, with more columns and less space each. Good for sorting, comparing and working through a lot of mods at once.

They offer slightly different choices, so if you can't find something in one, look in the other.

## Downloads

<img width="1913" height="1040" alt="downloads" src="https://github.com/user-attachments/assets/2fb6e16a-1207-4312-a50f-4f5e80da50fa" />


Downloads is a place to park new content before it goes into your game. Put your downloads (`.zip`, `.rar`, `.7z`, `.package`, `.sims3pack`) into:

```
Documents\Electronic Arts\Modderlode\Content\Downloads
```

On the **Mods** tab, switch the dropdown at the top left from **Content Library** to **Downloads**.

Every download is unpacked and read for you: each item in it is listed with what it is, what it needs, and whether it clashes with something you have. Readmes and pictures are kept with the item they belong to.

Nothing has to happen straight away. Downloads can hold as much as you like for as long as you like. When you're ready, tick **Import** on what you want, pick where it goes, and press **Commit**.

Mods go into your library; lots, sims, saves and worlds go into the game's own folders. The original download is kept in the Archive.

Each item goes straight into the folder you pick. If you want a download's content kept together in a folder of its own, turn on **Own Folder** for that download (or put it in a folder in `Content\Downloads` and tick the folder).

Your library catches up with what you committed when you leave Downloads (or when you press **Merge**), so committing stays quick.

## Configurations and conflicts

### Configs tab > Configurations

<img width="1914" height="1043" alt="configuration" src="https://github.com/user-attachments/assets/db29347b-f405-4873-ae21-56aa2c50d253" />


A configuration is a set of mods that are switched on. Each one shows two pools: **Enabled** and **Disabled**. Move mods between them to decide what goes into the game. Make as many configurations as you like (for example one for building, one for playing) and switch between them.

### Configs tab > Conflicts

<img width="1915" height="1042" alt="conflicts" src="https://github.com/user-attachments/assets/fe0a137a-dd0c-4860-b8fa-323aa4c603b5" />

Mods that change the same thing in the game. Pick a mod to see what it replaces and what replaces it. From there you can:

- change which one wins (**Re-prioritise**)
- leave one copy out of the merge (**Hide resource**)
- mark it as not a conflict
- archive the mod

What you hide or mark as not a conflict can be undone.

### Configs tab > Issues

Files with something wrong with them, and the fix for each:

| Problem | Fix |
|---|---|
| Duplicates | Archive or delete |
| Broken patterns and the counter / cabinet glitch | **Repair pattern** |
| Damaged files | Archive |
| Files made for another Sims game | Delete |
| Core mods made for another game version | **Match my game's version** |

## The other tabs, in short

| | Tab | What it's for |
|:---:|---|---|
| <img width="30" height="37" alt="" src="https://github.com/user-attachments/assets/1cfef4d4-29f0-4cc3-aa1c-6cbae7dccf07" /> | **Categories** | Your CC sorted as the game's catalog sorts it. Change categories for many items at once. |
| <img width="30" height="30" alt="" src="https://github.com/user-attachments/assets/8de495c9-352c-49e1-adf4-db1ef59c97d7" /> | **Collections** | Make Build/Buy collections. |
| <img width="30" height="30" alt="" src="https://github.com/user-attachments/assets/785bf6c3-4ef4-46d5-b489-bbb56e3f3ecd" /> | **Outfits, Saved sims, Pets, Households, Lots, Worlds, Saves** | What you have of each, with what it needs and what is missing. |
| <img width="30" height="30" alt="" src="https://github.com/user-attachments/assets/8976326d-b43d-4899-b937-cbe74b67fdde" /> | **Legacies** | Track your families across saves. |
| <img width="30" height="30" alt="" src="https://github.com/user-attachments/assets/76cc7f6e-db60-49d3-885d-a70a52fca1b0" /> | **Journal** | Creators, download pages, notes and pictures, kept for each item. |

Hints sit behind the blue  **<img width="30" height="30" alt="info" src="https://github.com/user-attachments/assets/b4539718-49ef-4e56-bf88-2e041cdd676e" />**  buttons in the app.

## What else it can do

For when you want something particular out of it:

- Load order by hand (**Configs > Priorities**), for mods that must win over others.
- Dependencies: what each mod needs, and what is missing.
- Look inside any package, your own or the game's.
- Open a CAS part or an object in Blender.
- Edit a CAS part's properties (ages, gender, outfits).
- Change categories, text (STBL) and tuning.
- Clone objects, build items and CAS parts from the game or from a package.
- Split a merged package into one package per item.
- Make a `.sims3pack`.
- Clean a save to make it smaller.
- Hide game items from the catalog.
- Texture editing, and seasonal and re-skinned plants.
- Polycount limits, so heavy meshes stand out.
- Checks your ASI mods and DXVK (**Configs > ASI Frameworks**): two loaders, the same mod twice, and files they need from Windows that aren't on your PC, with the installer to get (DirectX June 2010, the Visual C++ runtimes).

Most of these are in **Configs > Toolbox**. Some are newer and less tested, and stay hidden until you turn on **Options and settings > Other > Experimental Features**.

## Where things live

### `Documents\Electronic Arts\Modderlode\`

| Item | What it is |
|---|---|
| `Content\Mods` | Your mods. The one folder you use. |
| `Content\Downloads` | New downloads waiting to be looked at. |
| `Content\Archive` | Original downloads, and anything you archive (duplicates, corrupt files, conflicts, earlier versions of files the app changed, saves before cleaning). Safe to move elsewhere once you no longer need it. |
| `Journal` | Notes, pictures and links you keep for creators, guides and content. |
| `Logs` | One log for each time the app starts. Attach the latest one when you report a problem. |
| `Profiles` | Your profiles, and the app's own pictures: backdrops, and the collection icons it reads from your game. |
| `modderlode.db` | Everything you set up in the app. **Never delete this.** |
| `modderlode.ini` | The app's settings. |
| `cache.db` | What the app read from your files. Safe to delete; it is made again. |

### `Documents\Electronic Arts\The Sims 3\Mods\`

| Item | What it is |
|---|---|
| `Packages`, `Overrides` | The game's own mod folders. Modderlode shows them as Legacy and leaves them where they are. |
| `ModderlodeBuilds` | The merged packages. Made again by Merge. |
| `Resource.cfg` | Modderlode adds lines for its merged packages. A copy is kept before every change. |

## Backing up

To back up everything, copy both of these:

- `Documents\Electronic Arts\Modderlode`
- `Documents\Electronic Arts\The Sims 3`

`Content\Archive` is the largest part and can be left out if you're short on space.

## Moving from CC Magic or S3MO

Choose **Migrate from...** (on the first setup screen, or in **Configs > Toolbox**). Choose **COPY** the first time. Your old tool's files stay as they were, so you can go back. You see what will happen before anything is changed.

## Getting help

Ask questions and report problems on the [Issues page](../../issues). Press **New issue** to start one.

When you report a problem, say what you did, what you expected, and what happened, and attach the newest log from:

```
Documents\Electronic Arts\Modderlode\Logs
```

---

Please note that I did use AI in the production of this tool!

Modderlode is a fan-made tool. It is not affiliated with or endorsed by Electronic Arts (EA).
