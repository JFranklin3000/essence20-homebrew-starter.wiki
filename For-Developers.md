# For Developers

## House rules in code

`scripts/house-rules.mjs` registers the four example house rules through the system's module API, `game.essence20.rules`. To make your own:

1. Copy an entry in `RULE_HOUSE_RULES`.
2. Change its fields:
   - **`id`**: unique, with your module's id in front (`my-ranger-homebrew-…`).
   - **`label`** and **`hint`**: what the GM sees in House Rules. Use your own words.
   - **`rules`**: the same JSON an item's Rules tab writes.

The easy way to get the JSON: make the house rule in Foundry first, then copy its rules from the world setting, or from a test item's Rules tab (its JSON view).

**A plain switch your code reads.** Register a house rule with no rules, then check `game.essence20.rules.houseRuleEnabled(id)`. *Extra Edges and Snags Count* does this: it listens to the `essence20.preRollOptions` hook, which runs just before the Roll Options Dialog opens, and adds a ↑1 with `addSource` when a roll has two or more Edges.

The rest of the API (`registerRuleType`, `registerStep`, `registerTag`, `registerRollSources`, `registerRuleHelper`) lets a module extend the rules engine without importing system files. It's documented in the system's `docs/ARCHITECTURE.md`.

## Shipping lines, house rules and settings in a module

A module can carry these in its `module.json` flags:
- **`flags.essence20.gameLines`**: homebrew game lines. They keep working whether or not Essence20 Homebrew is on.
- **`flags.essence20.houseRules`**: house rules.
- **`flags.essence20.settings`**: recommended settings, offered once per module version, from an allow-list.

Export Homebrew writes all three for you.

## The menus

`scripts/homebrew-menus.mjs` only puts the system's own windows (`game.essence20.homebrew.GameLinesConfig` and `HomebrewExport`) on the settings page. The windows themselves live in the system, so a table that plays the books never sees them.

## Keeping content in git

- `packs/_source/` holds each compendium's contents as JSON, one file per document.
- Foundry only reads the compiled `packs/<name>` folders, which git ignores.

To build, with the world closed:

```
npm install
npm run build
```

`npm install` is only needed once. `npm run build` compiles the JSON into the packs.

```
npm test
```

This checks the manifest and the JSON. To go the other way (edit in Foundry, then save as JSON), use the Foundry CLI's `package unpack`.

## Releases

Publishing a GitHub release runs `.github/workflows/release.yml`, which builds and attaches `module.json` and `module.zip`. A pre-release goes out on a separate beta channel.

## Licence

[MIT No Attribution](https://github.com/JFranklin3000/essence20-homebrew-starter/blob/main/LICENSE): use it, copy it and change it freely, with no credit needed.
