# Coovlen’s Absolver Mods

Use one catalog link to browse seven mods and patches in Absolver Mod Manager.

1. Open **Catalogs** in Absolver Mod Manager.
2. Paste this URL into **Add a catalog link** and select **Add**.

   ```text
   https://raw.githubusercontent.com/Coovlen/absolver-mods/main/catalog.json
   ```

3. Find **Coovlen's Absolver Mods** and choose the mods that fit your setup. Close the game before applying changes.

Use separate profiles for vanilla and Plus. Enable Matchmake Anywhere Guard only in your vanilla profile.

## Outfits

**[Ichigo - Separate Outfit](manifests/ichigo-standalone.json) · 0.4.0** adds Shihakusho, Sandals, Hakama and Zangetsu as four separate items. The white ribbon has its own Unreal cloth simulation. Both body fits allow more movement in the sleeves, cuffs, sash tails and trouser pleats. The cloth meshes keep their detail at low view distance, which can cost more to render at a distance. Adapted from [Ichigo Kurosaki by Cyrone](https://sketchfab.com/3d-models/ichigo-kurosaki-4d874ca9990d4ea6a48cfe85f60a3f6d) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Upgrading from 0.2.1, 0.2.2 or 0.3.0** · Close the game, update the outfit and keep your existing compatibility patch enabled after it. Apply your profile. Your existing inventory entries still work.

**First install** · The catalog installs the assets. You also need the local patch and an inventory import. Version 0.4.0 passed Blender playback and package checks. In-game cloth motion and multiplayer behavior remain unverified. The [previous build](https://raw.githubusercontent.com/Coovlen/absolver-mods/26bb6af8c1594d43dc023db5e9bc7ca5b3778009/downloads/Ichigo-Separate-Outfit-0.3.0.zip) uses the same four inventory entries.

1. Close Absolver and back up your character. Install All Cosmetics 2.0.4 and Sword Reskins 1.2.1.
2. Install the outfit and extract the [full ZIP with instructions](https://raw.githubusercontent.com/Coovlen/absolver-mods/e9d29107098d5d266300c2c34592ce508b4c0eec/downloads/Ichigo-Separate-Outfit-0.4.0.zip) to a working folder. Run `py -3 build_registration.py` there with Python 3.9 or newer.
3. Import the generated `Ichigo-Local-Compatibility.zip` separately. Enable the outfit after both required mods and put the patch last. It extends the two gear lists. Other overrides of those lists can conflict.
4. Use a compatible inventory editor to add one unequipped copy of each missing entry listed in `inventory.json`. The ZIP contains reference values and no save editor. Keep both PAKs enabled when loading the character or the game may drop the four items.

## Inventory and decks

- **[Absolver Equipment Bank](manifests/absolver-equipment-bank.json) · 0.1.0 experimental** — Back up your character before testing. At an altar, open **Equipment → Protections** and select a preset (1, 2 or 3). Press **F8**, click the right stick or choose **Equipment Bank** below the presets. **Save current** archives all nine positions, including empty ones. Keep the suggested name or type your own. Select an outfit to preview its pieces and dye indices, then confirm **Load** to replace only the active preset. **Undo load** swaps it back. Rename, overwrite or delete entries and restore the last deletion. Arrows, D-pad or left stick move the highlight. Enter or A selects and Esc or B backs out. The bank is separate for each character. It requires the matching pieces and dyes in your inventory. Removing mods or salvaging a piece can prevent an outfit from loading. Tested with simulated game functions only. [Download Equipment Bank 0.1.0](https://raw.githubusercontent.com/Coovlen/absolver-mods/48a59d04d665810325ca02188f98d6f967480f38/downloads/Absolver-EquipmentBank-0.1.0-experimental.zip).
- **[Inventory Cleanup](manifests/inventoryduplicatecleanup-p.json) · 0.6.0** — Back up your save first. Open a clothing item's options and select **Keep 1 copy (+)** with your controller or mouse. Each press raises the limit by one, wrapping from 10 to 1. Choose **Clean up inventory** to preview the whole inventory. Check the count and Fragment reward before confirming. Colors count together. Broken, intact and distinct modded item definitions have separate limits. Equipped and locked items take priority.
- **[Absolver Deck Bank](manifests/absolver-deck-bank.json) · 0.4.7 experimental** — After Load or Edit, the editor gets control back for Esc, controller Back and mouse clicks. Edit from Practice releases the bank controls before opening the editor. Hover over a saved deck or highlight it to preview its top-right sequence and alternative attack. Stats come from the running game. In the editor, F6 and F7 share the transparent row with Select and Unequip. In Practice, release **Esc**, **Xbox B** or **PlayStation Circle** on **Current Mod** to close only Deck Bank. Open **Meditation → Combat Deck** and press **F8** or click the right stick. Move the gold corners with the arrows, D-pad or left stick. Press **Enter**, **Xbox A** or **PlayStation ×** to open the highlighted folder. **V** cycles Xbox, PlayStation and automatic prompts. Press **2** to change weapons. In Practice and the editor, **F6** opens Save deck and **F7** opens Load deck. The prompts follow the last input device. Tap the right stick to load or hold it for half a second to save. Naming a deck requires a keyboard. Long names appear below the highlighted deck. Keep only one Deck Bank entry enabled. All 188 offline checks passed. Live gameplay and multiplayer remain unverified.

## Matchmaking · Vanilla only

**[Matchmake Anywhere Guard](manifests/matchmakeanywhereguard-p.json) · 0.2.0 experimental** — Start a solo search at an altar. You can leave the altar and keep searching while you stay in the same area.

- **Before enabling Guard**, disable the original Matchmake Anywhere and any older matchmaking patches. Keep Guard off in Plus and Redux profiles. Both mods replace the altar menu.
- **If you die or change areas**, Guard asks the game to cancel the search. If it stops, queue again manually. The [original mod's author](https://www.nexusmods.com/absolver/mods/40?tab=description) reported missing enemies after travel and occasional black screens on respawn. Cancellation is a precaution. It may come too late if a match has already been found.
- **How Guard checks for vanilla** — The loaded move list must match all 247 vanilla IDs. Mods that only change stats can keep the same IDs. Use a vanilla profile even with this check.

## Absolver Plus 1.2

- **[Blink Punch 12f v3](manifests/blinkpunch12fv3-p.json) · 3.0.0** — Experimental timing and animation with +6 on hit and +4 on block. The move table also includes 1 XP move learning.
- **[Mawashi 12f visibility fix](manifests/mawashi12fblinkcompatvisibilityfix-p.json) · 1.0.1** — Requires Blink Punch v3. Gives Mawashi +7 on hit and +4 on block. Disable older Mawashi patches. The shared move table includes both moves, so keep Blink enabled and load Mawashi last.

Load **Plus 1.2 → Blink Punch v3 → Mawashi**. Skip Mawashi if you only want Blink Punch.

## Downloads and verification

Use the [catalog](catalog.json) for current versions or download [Matchmake Anywhere Guard 0.2.0](https://raw.githubusercontent.com/bogorici-ui/absolver-mods/8beedd855fcb6416b5f4ced8544eb58d5b0290aa/downloads/Matchmake-Anywhere-Guard-Vanilla-0.2.0.zip) and [Deck Bank 0.4.7](https://raw.githubusercontent.com/Coovlen/absolver-mods/beb9fc745a4e536e329ef123b74b84b3969b6267/downloads/Absolver-DeckBank-0.4.7-experimental.zip) directly. Keep the PAK and matching SIG together. Enable only one version of each mod.

The [individual manifests](manifests) list download links, SHA-256 checksums, file sizes, dependencies and conflicts. Guard passed offline checks with vanilla, Plus and Redux move lists. Live matchmaking, enemy spawning and respawning still need in-game testing.

Upstream catalogs for base mods are maintained by [J0KER](https://github.com/d13J0KER/absolver-mods) and [Absolver Redux](https://github.com/AbsolverRedux/absolver-mods).
