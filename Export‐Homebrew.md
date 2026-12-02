# Export Homebrew

**Configure Settings → Export Homebrew → Export as Module** (GM only) packages the world's homebrew as a module anyone can install. You get a `.zip` with no build step needed: the compendiums are written in the browser.

## The window

| Field | |
| --- | --- |
| **Name** | The module's title. Required |
| **Folder name** | The module's id and folder: lower-case letters, digits and hyphens. Left blank, it comes from the name. **Keep it the same between versions** so an update replaces the old copy |
| **Version** | Numbers and dots, such as `1.0.0`. Raise it each time you share a new copy |
| **Author**, **Description** | |
| **Compendiums** | The world's own compendiums to include |
| **Include the world's images and sounds** | Art and sounds the compendiums use from this world's files are copied into the module and repointed, so they show on other tables. The system's and other modules' files are left as links |
| **Homebrew game lines** | Lines made in this world. They ship in the module's `module.json` |
| **House rules** | World house rules. They ship off until each GM turns them on |
| **Settings** | Only settings changed from the defaults are listed. A GM who turns the module on is asked once whether to use them |

Export Homebrew remembers the last name and version you used.

**Export** builds the zip, then reports how many compendiums and files it holds. If some files couldn't be copied, it says how many: those still point at your world, and the console lists them.

## Installing the zip

1. Unzip it into the Foundry **Data/modules** folder.
2. Restart Foundry.
3. Turn the module on in any Essence20 world.

Nobody needs Essence20 Homebrew to use it.

**Exporting again to the same folder name replaces the files.** Delete the old module folder first, or its compendiums keep their old contents.

## Sharing with updates

- **Simplest:** send the zip.
- **With updates:**
  1. Put the exported module on GitHub.
  2. Attach its `module.json` and the zip to a release.
  3. Set `manifest` and `download` in `module.json` to those files' URLs.

  Others then install it from the manifest URL in Foundry and get your updates. Export again with a higher version every time you share a change.

Before you share, read [Your Words, Not the Book's](Your-Words-Not-the-Books).

The **Essence20 Homebrew: Export Homebrew** guided tour walks through the window.
