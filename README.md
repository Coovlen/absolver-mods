# Coovlen’s Absolver Mods

Add all nine mods and patches to Absolver Mod Manager with one catalog link.

1. Open **Catalogs** in Absolver Mod Manager.
2. Paste this URL into **Add a catalog link** and select **Add**.

   ```text
   https://raw.githubusercontent.com/bogorici-ui/absolver-mods/main/catalog.json
   ```

3. Find **Coovlen's Absolver Mods** and choose the mods that fit your setup. Close the game before applying changes.

**Check your base mod versions first.** The patches below target specific versions. Newer releases of Plus, All Cosmetics and Redux may replace the same files. Keep Plus and Redux in separate profiles.

## Inventory and decks

- **[Inventory Cleanup](manifests/inventoryduplicatecleanup-p.json) · 0.6.0** — Back up your save first. Open a clothing item's options and select **Keep 1 copy (+)** with your controller or mouse. Each press raises the limit by one, wrapping from 10 to 1. Choose **Clean up inventory** to preview the whole inventory. Check the count and Fragment reward before confirming. Colors count together. Broken, intact and distinct modded item definitions have separate limits. Equipped and locked items take priority.
- **[Absolver Deck Bank](manifests/absolver-deck-bank.json) · 0.4.0 experimental** — Open **Meditation → Combat Deck** and press **F8** or click the right stick. Move the gold corners with the arrows, D-pad or left stick. Press **Enter**, **Xbox A** or **PlayStation ×** to open the highlighted folder. **V** cycles Xbox, PlayStation and automatic prompts. Press **2** to change weapons. **F6** saves and **F7** opens the bank from the editor or Practice. Naming a deck requires a keyboard. Keep only one Deck Bank entry enabled. Offline checks passed. Multiplayer with unmodded players is untested.

## Matchmaking

- **[Matchmake Anywhere Guard](manifests/matchmakeanywhereguard-p.json) · 0.1.0** — Disable the original Matchmake Anywhere first. Guard aims to keep a solo search active within the same area. Death or a change of area can end the search. Queue again manually.
- **[Redux + Matchmake Anywhere Compatibility](manifests/redux-matchmake-compatibility.json) · 1.0.0 for Redux 3.0.1** — Enable only when both requirements are installed. Load **Redux 3.0.1 → Guard 0.1.0 → compatibility patch**. Disable the patch if you disable either requirement.

Both matchmaking builds are experimental. If travel, co-op or respawning breaks, disable Guard and its compatibility patch together.

## Absolver Plus 1.2

Choose **one** QoL build if you want faster learning and lower costs.

- **[QoL for Plus 1.2](manifests/qol-plus12-compatibility-p.json) · 0.2.0** — Use with Plus alone. It lowers move learning to 1 XP, multiplies style learning by 10 and makes respecs free.
- **[QoL for Plus 1.2 and All Cosmetics 1.2.1](manifests/qol-plus12-cosmeticscompat-p.json) · 0.3.0** — Use with both base mods. This version preserves all 272 equipment shop entries.

Other Plus patches can be selected individually, subject to their dependencies.

- **[Karshi Full Torso](manifests/karshifulltorso-p.json) · 0.3.0** — Fits skull artwork around the ribs and waist for six dyes. Load after other Karshi replacements. Equip Karshi Ceremonial Dye and remove the outer shirt. Coovlen made the coverage patch. The original art and models are by the Absolver Plus creators.
- **[Blink Punch 12f v3](manifests/blinkpunch12fv3-p.json) · 3.0.0** — Experimental timing and animation with +6 on hit and +4 on block. The move table also includes 1 XP move learning.
- **[Mawashi 12f visibility fix](manifests/mawashi12fblinkcompatvisibilityfix-p.json) · 1.0.1** — Requires Blink Punch v3. Gives Mawashi +7 on hit and +4 on block. Disable older Mawashi patches. The shared move table includes both moves, so keep Blink enabled and load Mawashi last.

For the move and shop patches, load **Plus 1.2 → All Cosmetics 1.2.1 (optional) → the matching QoL build (optional) → Blink Punch v3 → Mawashi**. Skip any optional mods you don't use.

## Downloads and verification

Download the [Deck Bank 0.4.0 package](https://raw.githubusercontent.com/bogorici-ui/absolver-mods/8c4447961d8d5cf5e3d0ec660a13508506899867/downloads/Absolver-DeckBank-0.4.0-experimental.zip) or use the catalog for the latest version of each mod. The [release downloads](https://github.com/bogorici-ui/absolver-mods/releases) include the earlier Deck Bank 0.3.2 build. Each ZIP contains a PAK and a same-name SIG. Keep them together and enable only one copy of each mod. The game's base files and the Plus, All Cosmetics and Redux base mods are separate.

The [catalog](catalog.json) points to [individual manifests](manifests) with download URLs, SHA-256 checksums, sizes in bytes, dependencies and conflicts. The packages were checked offline. In-game behavior and compatibility with newer base mods still need testing.

Upstream catalogs for base mods are maintained by [J0KER](https://github.com/d13J0KER/absolver-mods) and [Absolver Redux](https://github.com/AbsolverRedux/absolver-mods).
