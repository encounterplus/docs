---
title: Development Folder
description: Work on game systems in a folder of your own on the Mac, such as a git repository, and have the app read them where they are.
---

:::caution[Pre-release]
The development folder is not in a released version of the app yet. It can change before it
ships, and this page may not match the version you have.
:::

On a Mac, the app can read game systems from a folder outside its own storage. Keep each system in
a repository of its own, open in your editor and under version control, and the app uses the files
where they are: nothing is copied into the app, and there is no archive to build between edits.

The development folder is available on Mac only.

## Setting it up

**Settings → Advanced Settings → Development Folder → Choose Folder…**

Pick the folder that holds your systems, one per subfolder:

```
systems/
├── mysystem/          # a repository
│   ├── system.json
│   ├── config.json
│   ├── entities.json
│   └── …
└── another-system/
    └── …
```

Every subfolder with a `system.json` is listed, with the `id` and `version` it declares. The
subfolder's own name doesn't matter: the app knows a system by the `id` in its `system.json`.

The app keeps access to the folder across launches. **Change Folder…** picks another one, and
**Forget Folder** drops it.

## Adding a system

**Add** puts the system into the app: it reads `system.json` and the collection files the folder
holds into the library, then loads the system. It is the same as installing a package, except that
the files stay in your folder.

Each system in the list shows where it stands:

| Status | What you can do |
| --- | --- |
| **not added** | **Add** it. |
| **added** | **Update** it, or **Remove** it. |
| **linked, not in the library** | **Add** it again, from the files where they are. |
| **linked to** *another folder* | **Relink** it to this one, for example after moving your repositories. |
| **installed in the app** | Nothing: a system with this id is already installed from a package or an import. |

An installed system is never replaced. To work on the same system from your folder, delete the
installed copy in the **System Manager** first. That also deletes its library entries, the ones
that aren't in a module or campaign.

## Working on it

Edit the files in your folder with any editor, then:

- **Reload on Change**, on the same screen and on by default, reloads the loaded system whenever its
  views, forms, schemas, themes, styles or scripts change. Changes in `sheets/` and `cache/` don't
  reload it. Turn it off to reload by hand with **Reload System**, as described in
  [the development loop](/system-development/#3-reload).
- **Update** reads `system.json` and the collection files again: the entity collections
  (`monsters.json` and the like), `pages.json` and the other content files. Use it after changing
  those. Reloading only re-reads the definitions.

If you change the `id` in `system.json`, the folder is listed under the new id as **not added**.
**Add** it again, then delete the system under the old id in the **System Manager**.

## It behaves like any other system

Once added, a linked system works like an installed one: library entries, editors, views,
[sheets](/system-development/sheets/) and the web client. The app writes into your folder where it
would write into its own copy of a system:

- `cache/` holds what loading generates, such as the exported
  [model schemas](/system-development/schemas/) and `cache/ep.d.ts`, the
  [sheet SDK](/system-development/sheets/) types. Add it to `.gitignore`.
- Library entries you create in the app keep their images in the system folder, in a folder named
  after the entity type's collection.

Two things are different, so they can't damage a repository:

- **Remove Unused Image Files** (in Advanced Settings) leaves a linked system's folder alone.
- The app's web server never serves hidden files or folders, so `.git` and `.env` files stay
  private to your Mac.

## Releases come from your repository

A linked system is released by your repository, not by the app:

- **Packages.** The Package Manager shows a linked system as **LINKED**, and doesn't install or
  update it. Importing a `.system` archive with the same id is refused too.
- **Export.** The app doesn't export a linked system, and **Export Everything** leaves it out. Build
  the `.system` archive with your repository's own build script instead (see
  [Packaging & Distribution](/system-development/packaging/)).

Library entries you created in the app can still be exported one by one, with **Export → Entity**,
to bring them into the repository for your build.

## Removing a system

**Remove** on the Development Folder screen, or **Delete** in the System Manager, removes the system
from the app, along with its library entries. Modules and campaigns stay. Your folder and its files
are not touched. The loaded system can't be removed: load another one first.

Systems you added from a folder you no longer use don't appear in the list after you choose another
folder. They stay in the System Manager, but the app loses access to their files at its next launch
and can no longer load them. Delete them there.
