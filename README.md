# Coovlen’s Absolver Mods

Use one catalog link to browse eight mods and patches in Absolver Mod Manager.

1. Open **Catalogs** in Absolver Mod Manager.
2. Paste this URL into **Add a catalog link** and select **Add**.

   ```text
   https://raw.githubusercontent.com/Coovlen/absolver-mods/main/catalog.json
   ```

3. Find **Coovlen's Absolver Mods** and choose the mods that fit your setup. Close the game before applying changes.

Use separate profiles for vanilla and Plus. Enable Matchmake Anywhere Guard only in your vanilla profile.

## Outfits

**Ichigo 0.5.0** includes the Shihakusho overtop, sandals, Hakama trousers and Zangetsu as four separate items. Each download includes one PAK with item registration built in. Keep the matching SIG beside it. **Choose one build per profile.**

- **[Redux](https://raw.githubusercontent.com/Coovlen/absolver-mods/66eb02bec6e803efaf0f8ea22efd667c8be0f899/downloads/Ichigo-One-PAK-Redux-0.5.0.zip)** works with Redux 3.2, All Cosmetics 2.0.4 and Sword Reskins 1.2.1. Load Ichigo after both gear mods. The [Redux manifest](manifests/ichigo-standalone.json) updates the previous outfit in place.
- **[Base Game](https://raw.githubusercontent.com/Coovlen/absolver-mods/66eb02bec6e803efaf0f8ea22efd667c8be0f899/downloads/Ichigo-One-PAK-Base-0.5.0.zip)** needs no other mods. Use this [standalone build](manifests/ichigo-solo.json) with the original gear lists. Keep it out of Redux, Plus and profiles with other gear list overrides.

### Install or upgrade

1. Close Absolver and back up your character. Disable **Ichigo - Local Compatibility** if you used an earlier release.
2. Install the appropriate Ichigo build from the catalog or import its ZIP once. Save and apply your profile. The old registration script and second PAK are no longer needed.
3. Keep existing inventory entries. If any pieces are missing, use a compatible inventory editor to add just those entries from `inventory.json` unequipped. The PAK registers the pieces and leaves saves alone.

Both builds take priority over the equipment and weapon lists while active. They preserve their supported source rows and append four entries. Switching to an incompatible profile or loading without registration can remove those pieces from your save.

The sleeves, cuffs, sash, pleats and white ribbon retain the 0.4.0 cloth simulation. The item links, gear lists and packed meshes passed file checks. Live movement and multiplayer visibility remain unverified.

Coovlen adapted [Ichigo Kurosaki by Cyrone](https://sketchfab.com/3d-models/ichigo-kurosaki-4d874ca9990d4ea6a48cfe85f60a3f6d) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Redux build integrates a compatibility patch for [J0KER’s gear lists](https://github.com/d13J0KER/absolver-mods).

## Inventory and decks

- **[Absolver Equipment Bank](manifests/absolver-equipment-bank.json) · 0.1.0 experimental** — Back up your character before testing. At an altar, open **Equipment → Protections** and select a preset (1, 2 or 3). Press **F8**, click the right stick or choose **Equipment Bank** below the presets. **Save current** archives all nine positions, including empty ones. Keep the suggested name or type your own. Select an outfit to preview its pieces and dye indices, then confirm **Load** to replace only the active preset. **Undo load** swaps it back. Rename, overwrite or delete entries and restore the last deletion. Arrows, D-pad or left stick move the highlight. Enter or A selects and Esc or B backs out. The bank is separate for each character. It requires the matching pieces and dyes in your inventory. Removing mods or salvaging a piece can prevent an outfit from loading. Tested with simulated game functions only. [Download Equipment Bank 0.1.0](https://raw.githubusercontent.com/Coovlen/absolver-mods/48a59d04d665810325ca02188f98d6f967480f38/downloads/Absolver-EquipmentBank-0.1.0-experimental.zip).
- **[Inventory Cleanup](manifests/inventoryduplicatecleanup-p.json) · 0.6.0** — Back up your save first. Open a clothing item's options and select **Keep 1 copy (+)** with your controller or mouse. Each press raises the limit by one, wrapping from 10 to 1. Choose **Clean up inventory** to preview the whole inventory. Check the count and Fragment reward before confirming. Colors count together. Broken, intact and distinct modded item definitions have separate limits. Equipped and locked items take priority.
- **[Absolver Deck Bank](manifests/absolver-deck-bank.json) · 0.4.9 experimental** — Fixes the 0.4.8 startup crash caused by malformed Practice HUD keybind fields. Open the bank and click **Keybind settings** at the top right to customize keyboard keys and controller buttons. Pick bindings from the four settings pages, then **Apply and close**. Changes persist across restarts and all characters, and the prompts follow your choices. **Cancel** discards changes; **Restore defaults** waits for Apply. Duplicate bindings are rejected. Click **How to use Deck Bank** beside Settings for the in-game guide. Both new buttons open only with a mouse click. Defaults: **F8** in Meditation, **F6** to save and **F7** to load in Practice or the editor. Tap the right stick to load; hold for half a second to save. Arrows, D-pad or left stick navigate; Enter/A selects and Esc/B backs out. Physical Enter and Esc retain their usual roles when naming a deck. Settings change Deck Bank controls only, so choose keys unused by Absolver. The prior editor-exit and Practice-return fixes remain. Saved decks and their per-character format are unchanged. Keep one enabled copy. All 206 offline tests passed. A live Steam launch with Redux 3.2 loaded the character and displayed the in-game menu without a new crash report. Broader gameplay, physical-controller and multiplayer testing remain unverified.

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

Use the [catalog](catalog.json) for current versions or download [Matchmake Anywhere Guard 0.2.0](https://raw.githubusercontent.com/bogorici-ui/absolver-mods/8beedd855fcb6416b5f4ced8544eb58d5b0290aa/downloads/Matchmake-Anywhere-Guard-Vanilla-0.2.0.zip) and [Deck Bank 0.4.9](https://raw.githubusercontent.com/Coovlen/absolver-mods/a8616a7611c0ffb7f9590278e26cf40e01b419ec/downloads/Absolver-DeckBank-0.4.9-experimental.zip) directly. Keep the PAK and matching SIG together. Enable only one version of each mod.

The [individual manifests](manifests) list download links, SHA-256 checksums, file sizes, dependencies and conflicts. Guard passed offline checks with vanilla, Plus and Redux move lists. Live matchmaking, enemy spawning and respawning still need in-game testing.

Upstream catalogs for base mods are maintained by [J0KER](https://github.com/d13J0KER/absolver-mods) and [Absolver Redux](https://github.com/AbsolverRedux/absolver-mods).
