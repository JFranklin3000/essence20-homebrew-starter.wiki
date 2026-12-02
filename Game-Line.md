# Game Lines

A homebrew game line is a show of your own, such as "M.A.S.K." or "Voltron", built on one of the five book lines' rules: G.I. Joe, Power Rangers, Transformers, My Little Pony or Welcome to Night Vale. That book line is its **family**. A M.A.S.K. line built on G.I. Joe uses G.I. Joe's Roles, Requisition and Story Points, plus whatever you switch differently.

Open it from **Configure Settings → Game Lines** (GM only), then **New line**. No code is needed.

## The fields

| Field | What it is |
| --- | --- |
| **Name** | The line's name. It can't be a book line's own name or code |
| **Uses the rules of** | The family. Roles on this line work like that book line's Roles |
| **Compendium folder** | The folder holding this line's content, from a module or this world. Its items count as this line's, and its Grid Powers and other line picks are offered to the line's characters |
| **Rules** | The switches below |
| **Extra Specializations** | Suggestions the Skill Picker offers on top of the family's, separated by commas |
| **Words** | The line's own name for the book's words. See below |
| **Look** | Frame, accent colour, logo and sheet header art. See below |

**Delete this line** removes it. Lines shipped in a module's `module.json` are listed under **From modules**.

## Rules switches

Each switch starts **As its book line**. Change only what this line does differently: *On*, *Off*, or a value.

| Switch | What it does | G.I. Joe | Power Rangers | Transformers | My Little Pony | Night Vale |
| --- | --- | --- | --- | --- | --- | --- |
| Characters can Morph | Its Roles give the Morph button | Off | **On** | Off | Off | Off |
| Characters transform from the start | Alt Modes tab and Transform button before any Alt Mode is taken | Off | Off | Off | Off | Off |
| Vehicles and Zords can have Alt Modes | Drop an Alt Mode on a Vehicle or Zord to get a Transform button. It stays a vehicle: no Energon or Hardpoints | Off | Off | Off | Off | Off |
| Characters can learn Spells | The Spells tab and Spellcasting | Off | Off | Off | **On** | Off |
| Characters take Qualifications | | **On** | Off | Off | Off | Off |
| Grid Powers | Roles grant Grid Powers, and a team can spend for a bloom | Off | **On** | Off | Off | Off |
| GM Story Point pool | The GM has Story Points of their own | On | On | On | **Off** | On |
| Story Point: +1 Defense after the roll | | On | **Off** | On | **Off** | On |
| Story Point: +5 Defense lasts the scene | | Off | Off | Off | **On** | Off |
| Requisition | The Party sheet's Requisition tab | On | On | On | **Off** | On |
| New Megaforms start as | Megazord or Combiner | Combiner | **Megazord** | Combiner | Combiner | Combiner |
| Who may join its Megaforms | Zords, Vehicles, Player Characters, NPCs. None ticked keeps the book's rules | | | | | |
| Threat Builder rules | Field Guide, Finster's, Knights of Canterlot, or Vehicle | Field Guide | Field Guide | Field Guide | **Knights of Canterlot** | Field Guide |
| Starting Essence maximum | The most one Essence holds at creation | 15 | 15 | 15 | 15 | **8** |
| Grapple escape Skills | Comma-separated. Blank keeps the book line's | | | | | |

A Megaform's own **Forming Rules** (GM, on its Combiners tab) beat the line's Megaform switches.

**When this is the world's line, its rules apply to every character.** When the world's line or a line's switches change, existing characters are updated for whatever switches actually changed. A box someone ticked by hand in Sheet Options stays ticked.

## Words

Give the book's words this line's own names, such as "Lion" for "Zord" or "Strike Mode" for "Alt Mode". Leave a word blank to keep the book's.

- **Suggested words:** Zord, Megazord, Megaform, Combiner, Morph, Ranger, Grid Power, Spectrum, Energon, Alt Mode, Bot Mode, Transform, Cybertronian, Role Point, Personal Power, Story Point, Party.
- **Other words:** any further pairs, one to a line, as `Book word = Your word`.
- Replacements match whole words in any case, including -s, -ed and -ing endings.
- When this is the world's line, the words are used everywhere. In a Crossover world, each character's sheet uses its own line's words.

Energy damage is labelled as the family labels it: Energy for Power Rangers, Transformers and My Little Pony, and Element for G.I. Joe. The line's Words can override that.

## Look

Each part is optional:
- **Frame**: Sci-fi, Pony, or each player's own Sheet Theme.
- **Accent colour.**
- **Logo** in the title bar.
- **Sheet header art.**

The line's characters, their items and their chat cards use the look. When it's the world's line, so does everything else.

## Using the line

- **Make it the world's line:** *Configure Settings → Game Line*. Its rules then apply to everyone.
- **Put a Role on it:** a Role's **Homebrew Line** field (on its sheet) names a homebrew line in the Role's own family. The Role still works as its family's Role.
- **Content:** build it in the world, in a compendium folder of its own, and pick that folder as the line's **Compendium folder**. See [Building Content](Building-Content).

To mix lines in one world, see [Mixing Lines and Crossover](Mixing-Lines-and-Crossover).

The **Essence20 Homebrew: Make a game line** guided tour walks through the editor.
