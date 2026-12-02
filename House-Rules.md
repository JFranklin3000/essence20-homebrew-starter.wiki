# House Rules

A house rule changes the game for everyone at once, every character and Threat in the world, without an item on anyone's sheet. The GM turns each one on or off under **Configure Settings → House Rules**.
- House rules are grouped by the module that registered them, and the world's own are listed under **This World**.
- Rolls list a house rule as the source of whatever it changes. Players can see where a ↑ or an Edge came from, and switch it off for one roll like any other modifier.

## The four examples

All four are off until you turn them on.

| House rule | What it does | Kind |
| --- | --- | --- |
| **Heroic Initiative** | Everyone rolls Initiative with an Edge | A rule (Roll Modifier) |
| **Everyone Knows Initiative** | No untrained Snag on Initiative | A rule (Roll Modifier) |
| **Extra General Perk** | Every character chooses one more General Perk at level 1, on top of their Role's | A rule (`LevelPick`) |
| **Extra Edges and Snags Count** | Two or more Edges also give ↑1, and two or more Snags give ↓1 | Code, through the `essence20.preRollOptions` hook |

**Extra General Perk** behaves like this:
- Switched on mid-campaign, it gives characters already playing the pick as a **Picks to make** button on their sheet.
- Switched off, it drops picks not yet made and keeps the Perks already chosen.
- Give it a `when` such as `["self:line:pr"]` to give it to only some characters.

## Making your own, without code

1. On the House Rules page, click **New House Rule**.
2. Give it a name, and a sentence saying what it changes.
3. Click **Add a rule**. This opens the same guided editor an item's Rules tab uses, in game words.
   - Or **drop an item** on the window to copy its rules. You can build the rule on a test item, try it on a character, then drop the item.
4. Save. Every character and Threat in the world now uses it.

World house rules are kept in the world, with a pencil to edit them and a bin to delete them. **Export Homebrew** carries them into your module, off until each GM turns them on. See [Export Homebrew](Export-Homebrew).

**What works well:** rules that change rolls, damage and Defenses (Roll Modifier, Damage Modifier, Defense Modifier, Dialog Switch).

**What doesn't:** a **Use** rule. A house rule has no sheet to put its button on.

## In code

See [For Developers](For-Developers#house-rules-in-code).

The **Essence20 Homebrew: House rules** guided tour walks through the page.
