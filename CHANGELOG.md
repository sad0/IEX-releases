# Changelog

All versions are pre-releases. Games: BG2EE / EET 2.7.3, Windows x64 and Linux x64.

## 0.6.1 (2026-12-08)

### New
- **Projectile mutators (EEex opcode 408)**, Linux + Windows: opcode 408 tables (`typeMutator` / `projectileMutator` / `effectMutator` with the documented context), `EEex_Projectile_RegisterGlobalMutator`, `EEex_Projectile_GetType` / `EEex_Projectile_IsOfType` (and `projectile:getType()` / `:isOfType()`). OlvynSpells' 3E metamagic (component 1100) now works: before, IEX loaded opcode 408 but ran nothing. Nothing changes unless a mod uses opcode 408 or a global mutator. Reported by Endarire. Docs: docs/LUA_API.md (Projectile mutators).
  - Tested in game: OlvynSpells 2.6.0 unmodified installs component 1100; Maximize + Magic Missile works on the Windows build (under Wine). On Linux, OlvynSpells' own Lua reads creature data at Windows-only offsets, so its metamagic does not work there (IEX's part does).
- **Extra dice and caster level by school / arcane-divine combo**, Linux + Windows. Nothing changes until a mod sets the new stats (all 0 by default); they are set like any extended stat, with opcode 401 (the installer adds the STATS.IDS / X-STATS.2DA rows). Requested by Endarire.
  - Dice, D&D 5e style: `IEX_ATTACK_ADVANTAGE` / `IEX_ATTACK_DISADVANTAGE`, `IEX_DEFENSE_DISADVANTAGE` (on the target, Blur style), `IEX_SAVE_ADVANTAGE` / `IEX_SAVE_DISADVANTAGE` (0 to 4 extra d20s, best or worst kept; advantage and disadvantage cancel out), `IEX_ATTACK_BONUS_DIE` / `IEX_SAVE_BONUS_DIE` (+1dN, negative = -1dN; the attack die never makes a critical). Lua: `saveRoll` value point, `doubleCritical` event (a hit with two natural 20s on advantage dice), `IEX_RollDice(count, sides [, keep])`, `IEX_Features.diceRolls`. Docs: [DICE_ROLLS.md](https://github.com/sad0/IEX/blob/main/docs/DICE_ROLLS.md).
  - Caster level: `IEX_CASTER_LEVEL_<school>` for the 10 schools (ABJURATION ... WILD_MAGIC) adds to the caster level of that school's spells. Arcane / divine combo: with `IEX_COMBO_ROUNDS` set, a priest spell cast within that many rounds of a wizard spell (or the reverse) gets `IEX_COMBO_CASTER_LEVEL`, `IEX_COMBO_SAVE_PENALTY` (harder saves for its targets) and `IEX_COMBO_CASTING_SPEED`. Lua: `casterLevel` value point, `spellCombo` event, `IEX_Features.casting`. Docs: [CASTER_LEVEL_SCHOOLS.md](https://github.com/sad0/IEX/blob/main/docs/CASTER_LEVEL_SCHOOLS.md).
  - Tested in game on Linux and Wine.

### Fixed
- **Opcode 214 (Select Spell) with parameter 2 = 3**, the EEex "from Lua" mode, now works. Before, the game treated it like the vanilla mode and offered every known wizard spell, castable without limit (Artisan's Kitpack "Modal Abilities Menu (EEex)"). Reported by twicetested.444.
- `EEex_Utility_MutateItr` now passes the original values on (it was an alias of `ApplyItr`, so mod iterators whose function returns nothing stopped at once).

Tested in game on Linux and Wine (Artisan's modal menu, also with Infinity UI++ 1.4 + Bubb's Spell Menu Extended 5.2). Not tested: EET, a real Windows PC, weapon / ranged-attack projectile sources.

## 0.6.0 (2026-12-08)

New:

- **IEX Race & Class screen** (Windows + Linux, with the Multiclasses component): when the multiclass module is on,
  IEX's own screen replaces the race screen at character creation. Columns: race, 1 to 3 of the 11 base classes,
  kits grouped by class, alignment, description; Done goes straight to the abilities screen. With Infinity UI++ it
  uses UI++'s look and layout, with the game's UI the game's look. One class gives the game's class and its kit; the
  classes of one of the game's multiclasses give that class (fighter + mage = the game's Fighter/Mage); any other
  combination gives the IEX class with one kit per class. Alignments follow the game's rules for every class and kit
  picked; when no alignment fits them all (paladin + druid), the character is still made with the most virtuous one
  any of them allows (lawful good first), and a red line says so. Classes that cannot join the picks are greyed.
  This replaces the 0.5.0 Multiclass button and fixes character creation with Infinity UI++ (reported by
  twicetested.444). See [docs/FEATURES.md](docs/FEATURES.md#multiclasses).
- **Record screen**: each class line of an IEX multiclass names that class's kit (Kensai, Sorcerer, Assassin), as
  the game does for its own multiclasses.
- **Free rules** (options, all off by default; tab **Multiclasses** of the IEX options screen, or `Baldur.lua`
  `[IEX]`). They only lift the game's limits, they invent no value:
  - **Free Races** (`'Multiclass Races'`) now lifts every race limit: every race takes every class, kit and
    multiclass the game lists (humans included), and every race may dual-class. Requested by Endarire.
  - **No Ability Minimums** (`'No Ability Minimums'`): no class, kit or race minimum at creation (any score from 3),
    none to dual-class. Race maximums stay. Requested by megrimlock.
  - **No Alignment Limits** (`'No Alignment Limits'`): every class and kit allows every alignment, at creation and
    when dual-classing.
  - **No Reputation Fall** (`'No Reputation Fall'`): low reputation no longer makes a paladin or ranger fall. Story
    falls are unchanged.
  - **Fighter Multiclass Weapons** (`'Fighter Multiclass Weapons'`): a multiclass with a fighter part reaches the
    single-class fighter's weapon proficiency maximum (5 stars instead of 2). Fighting styles are unchanged.
  - **Extended Dual Class** (`'Extended Dual Class'`): a two-class creature (multiclass or dual-class) takes a third
    class, and a single class can dual-class into a two-class class. Three classes at most; each old class comes back
    on its own. Requested by Endarire.
  See [docs/FEATURES.md](docs/FEATURES.md#free-rules).
- **Free alignments** (new WeiDU component 5, not installed unless picked): every alignment for every class and kit,
  single classes included, by setting every `ALIGNMNT.2DA` cell to 1. Same effect as the No Alignment Limits option,
  but in the game files.

Fixed:

- IEX multiclasses only levelled one class on Windows (bug present in 0.5.0).

Known limits: dual-classing into a two-class class gives one spell panel at that level (the second spell class
learns its spells at its next level) and no Kit button; the game's three-class multiclasses (Fighter/Mage/Thief,
Fighter/Mage/Cleric) are not offered as extended dual-class targets.

Not tested yet, share your results: the Windows build on a real Windows PC (tested under Wine); EET; the new screen
with other UI mods than Infinity UI++.

## 0.5.0 (2026-12-05)

New:

- **Multiclasses** (Windows + Linux, new WeiDU component 4 "Multiclasses"): any 2 or 3 of the 11 base classes, 157
  new classes on top of the 12 vanilla multiclasses, one kit per class. Character creation gets a **Multiclass**
  button on the class screen. Excluded: a sorcerer with a mage or a bard, a shaman with a cleric, druid, paladin or
  ranger (their spell books cannot be shared). Without the component, or with `Baldur.lua`
  `SetPrivateProfileString('IEX','Multiclass','0')`, the game is unchanged. Options (tab **Multiclasses** of the IEX
  options screen, all off by default = vanilla rules): best weapon proficiencies of the parts, items usable if one
  part can use them, every race takes every class. Requested by Endarire. See
  [docs/FEATURES.md](docs/FEATURES.md#multiclasses).
- **Free Kits** (option, off by default): every race may take every kit of its class (a gnome mage is no longer
  forced to be an Illusionist, any race can be a Dwarven Defender...). `'IEX','Free Kits','1'` or the Multiclasses tab. See
  [docs/FEATURES.md](docs/FEATURES.md#free-kits-and-free-dual-class).
- **Free Dual Class** (option, off by default): a human may dual-class from any base class into any base class,
  paladin, monk, bard, sorcerer and shaman included, and picks a kit for the new class. Same spell book exclusions as
  multiclasses; a mage who becomes a bard (or a bard who becomes a mage) keeps the wizard book.
  `'IEX','Free Dual Class','1'` or the Multiclasses tab. See
  [docs/FEATURES.md](docs/FEATURES.md#free-kits-and-free-dual-class).

A word on balance: yes, multiclasses, free kits and free dual class can be a bit broken and unbalanced. But
everything is optional: you can install IEX without changing the game's rules at all. The multiclasses are a separate
component you choose to install, and free kits and free dual class are off by default. If you use them, it's up to you
to tune your own difficulty, for example with other mods.

Changed:

- The Windows build is now cross-compiled with MinGW-w64 (static C++ runtime). Tested under Wine.

Not tested yet, share your results: the Windows build on a real Windows PC; EET; multiclasses with mods that add
classes or kits.

## 0.4.3 (2026-12-02)

New:

- **Critical hit immunity and bypass stats** (Windows + Linux): two extended stats set with opcode 401, like any
  EEex extended stat. `IEX_CRITICAL_HIT_IMMUNITY` not 0 on a creature turns the critical hits it takes into normal
  hits, as a helmet does. `IEX_CRITICAL_HIT_BYPASS` not 0 on an attacker keeps its critical rolls critical, whatever
  the target's helmet or immunity. From spells, kits or equipped items; with neither stat set, critical hits are
  unchanged. The installer adds both names to `STATS.IDS` (first free ids from 203) and `X-STATS.2DA`: look the ids
  up by name. Requested by Endarire. See [docs/FEATURES.md](docs/FEATURES.md#critical-hit-stats).
- **Use up item charges from Lua**: `IEX_Sprite_UseItemCharge(sprite, slot[, ability])` takes one charge from a
  wand, or one item from a stack (scrolls, potions), and applies the item's own "when drained" rule at 0 (stays,
  vanishes, becomes its used-up item, recharges). And **an item use listener**,
  `IEX_Sprite_AddUseItemListener(fn)`: it runs when a creature starts an item use action and can cancel it, for
  example to spend the charge and have a familiar cast the spell instead. Requested by Endarire. See
  [docs/LUA_API.md](docs/LUA_API.md#item-charges-and-item-use).
- **Damage dealt listener**: `IEX_Sprite_AddDamageListener(fn)` runs after damage is dealt to a creature (weapon
  hits, spells, items, scripts, poison ticks) with the target, the source, the damage and its type, and the hit
  points before and after. Requested by Endarire. See [docs/LUA_API.md](docs/LUA_API.md#damage-dealt-listener).
- **Cumulative caster level** (on by default): opcode 191 casting level bonuses add up (two +1 give +2) instead of
  the last one winning. `Baldur.lua` `'IEX','Cumulative Caster Level'` 0, or the Engine Fixes tab of the IEX options
  screen, turns it off. See [docs/FEATURES.md](docs/FEATURES.md#cumulative-caster-level).

Changed:

- The Windows build is now cross-compiled on Linux (clang-cl, same Microsoft C runtime as before) and was tested
  under Wine. The Linux build is tested on a native Linux desktop.

Not tested yet, share your results: the Windows build on a real Windows PC; a quick item clicked on the action bar
and items aimed at a point (UseItemPoint) with the item use listener; the engine's "critical hit" message for a
critical hit the immunity stopped; EET.

## 0.4.2 (2026-11-22)

New:

- **Show FPS** (off by default, Windows + Linux): a small frames-per-second counter at the top right of the game
  screen, left of the portraits. Options > IEX Options > Uncap FPS > "Show FPS (IEX)", or `Baldur.lua`
  `'IEX','Show FPS'` 1. It counts the frames actually drawn, extra frames between logic updates included.
- **Per-creature UUIDs**, as in EEex: `EEex_Sprite_GetUUID(sprite)`, `EEex_Sprite_GetFromUUID(uuid)` and
  `EEex_Sprite_LoadedWithUUIDCallback(sourceSprite, uuid, func)`, plus the tables
  `EEex_Sprite_Private_LoadedWithUUIDCallbacks` / `...BySource`. Every creature gets a number that stays the same
  across saves and area changes, stored where EEex stores it (the creature's `EEEX_UUID` local, the next number in
  the `EEEX_NEXTUUID` global), so saves move between EEex and IEX with their numbers. Copies (simulacrum, project
  image) and summons get new numbers. Requested by Endarire. See [docs/LUA_API.md](docs/LUA_API.md#creature-uuids).

Changed:

- Sprite loaded listeners (`EEex_Sprite_AddLoadedListener`) now run once the creature's local variables and effect
  list are in place, as under EEex (before, IEX ran them a little earlier, when the creature entered the object
  list). Listeners can now read locals and marshal handler data there.

Improved:

- **Less slowdown with mods that run a lot of Lua on every creature, such as Tweaks Anthology.** Reading engine fields from
  Lua is faster and the Lua garbage collector runs less often (`'IEX','Lua GC Pause'`, default 400). In one fight with
  Tweaks Anthology and 20 creatures, IEX spent about 25% less time in effect list listeners, from 142 to 178 FPS with
  VSync off. Most of the remaining cost is the mods' own scripts. For timing Lua code: `IEX_PerfNow()`.

## 0.4.1 (2026-11-08)

New:

- **Mods that look for EEex at install now find IEX, with no edit to the mod.** IEX core also installs an alias:
  `EEex/EEex.tp2`, an empty component with no EEex code, listed in `WeiDU.log` as "IEX compatibility alias", plus
  comment-only `M___EEex.lua`, `M__EEex.lua` and `EEex_*.lua` files in `override`, which IEX does not use. Checks such as
  `MOD_IS_INSTALLED ~EEEX/EEEX.TP2~ ~0~`, `REQUIRE_COMPONENT ~EEex.tp2~ ~0~`, the `B3-EEex-Main` label and
  `FILE_EXISTS_IN_GAME ~EEex_Actionbar.lua~` then pass. Games with an older IEX: install `IEX/IEX.tp2` component 3.
  A real EEex folder is never overwritten. Still needing an edit: function lookups in EEex's Lua sources,
  `lua51.dll`, `EEex.dll` ([docs/MOD_COMPAT.md](docs/MOD_COMPAT.md#install-time-checks)).
- **Unlimited single-class kits** (`kitLimit`, on by default, Windows + Linux): single-class kits on KITLIST rows
  257 to 16383 get their class abilities (CLAB) at character creation, level-up, `AddKit` and dual-class.
  The engine keeps only 256 CLAB tables and reads past them for higher rows (crash or wrong abilities). No save
  format change. `Baldur.lua` `'IEX','Unlimited Kits'` 0 turns it off; also on the Engine Fixes tab.
  For kit mods: `IEX/lib/iex_kits.tpa` (`iex_kit_limit`) and a copy of Argent77's `ADD_KIT_EX`
  (`IEX/lib/a7#add_kit_ex.tpa`) install kits past WeiDU's `ADD_KIT` limit. See
  [docs/FEATURES.md](docs/FEATURES.md#unlimited-kits).
- **Five new engine fixes** (on by default, Windows + Linux, each with its own switch on the Engine Fixes tab),
  found by IEX's own engine analysis ([docs/FEATURES.md](docs/FEATURES.md#engine-fixes)):
  - `op183EffectLeak`: opcode 183 (apply EFF if an item type is equipped) leaked memory on every effect pass
    where no such item was equipped.
  - `partyXPSigned`: `AddExperienceParty` (and every other party XP award) with a negative value gave each member
    hundreds of millions of XP instead of a loss when 2 or more members were alive.
  - `op248MissingEff`: opcode 248 with a missing EFF file and parameter 2 bit 2 crashed the game.
  - `partyLevelSum`: the average party level wrapped when the levels added up past 255 (6 members of level 43+,
    or big parties): spawn points, the NPC level chart, `AddXP2DA` and rest encounters used a far too low level
    (rest encounters: far fewer creatures than the party's true level asks for).
  - `twoDARows`: a 2DA file with an indented row or a line of spaces between rows corrupted memory (crash, often
    later). Such files now load with all their rows.

Fixed:

- `op182EquippedItem` (0.4.0) leaked one effect object on every effect pass where the item was not equipped. It now
  tests the item before the engine reads the EFF.

## 0.4.0 (2026-11-04)

New:

- **Engine fixes** (on by default, Windows + Linux): opcode 182 equipped-item test, WSPECIAL.2DA SPEED column and
  launcher weapon speed, signed SPLPROT.2DA compares, TRAPLIMT.2DA off by one, opcode 33 param2 3, opcode
  206 / 232 / 256 messages, HP table modifier with dice, Simulacrum level drain on dual-classes, AddXPObject loss
  message, XP floor at 0, event triggers that lock on to one creature. `Baldur.lua`
  `'IEX','Engine Fixes'` / `'IEX','Engine Fix <name>'` (0 = off, restart needed), an **Engine Fixes** tab in the
  IEX options screen, and environment variables `IEX_ENGINE_FIXES` / `IEX_ENGINE_FIXES_OFF`.

- **HD area tiles** (`hdTiles`, on by default): PVRZ-based TIS files whose header tile size is 128 / 256 / 512 are
  drawn at 2x / 4x / 8x into the same 64x64 world tiles (the InfinityEngine-Enhancer convention). Game data stays at
  1x. Mipmaps without frame hitches (stored mips used as they are, missing ones built on a background thread and
  swapped in), seamless HD-aware tile shader, clamped sampling
  (no bleeding between tiles), door tiles included. OpenGL only; Direct3D 9 draws them at 1x. `Baldur.lua`
  `'IEX','HD Area Tiles'` 0 turns it off. See [docs/HD_PACKS.md](docs/HD_PACKS.md).
- **Unlimited class spell lists** (`spellLists`): mods add wizard and priest spells of any resref to the class lists
  (chargen, level-up, sorcerer / bard picks, dual-class, priests' automatic spells) with `IEXSPLST.2DA` or
  `IEX_SpellList_*`. The specialist bonus slot sees them; a lower `SPELLS.2DA` priest limit is kept.
- **Spell slots 51-99** (`spellSlots99`) and the **SpellSlots** companion mod.
- **Object ids never run out**: free object slots and ids are reused, which fixes the "Too many objects!" crash after
  long sessions (single player).
- **Concentration checks from Lua**: `CONCENTR.2DA` `EEex-LuaFunction=<fn>` calls the function (Tactics Remix #60,
  Tweaks Anthology #2690).
- The installer refuses games other than BG2EE / EET (BGEE and SoD included).
- **LuaJIT mode**: `loadstring`, `unpack`, the `coroutine` library and `io.popen`; on Linux, `io.popen` of a
  Windows `dir /b` listing works.

Compatibility fixes (from comparing the popular EEex mods side by side under EEex and IEX):

- Resource headers: `getAbility` / `getAbilityForLevel` on spell and item headers; mods can store their own fields on
  engine objects; item ability `type` read as 16 bits; `CGameSprite.m_nCopyParent`. BuffBot's own test suite now
  passes as under EEex; Infinity UI++'s timed effects and radar work.
- Creature file script fields (`m_scriptOverRide`, `m_scriptClass`, `m_scriptRace`, `m_scriptGeneral`,
  `m_scriptDefault`).

Fixes:

- Fog of war: IEX clears only its own visible bit, so visibility bits set by the engine or a mod are kept.

Package (compared with 0.3.1): `IEX/` adds `IEX_HdTiles.lua` and `IEX_SpellLists.lua`; the `SpellSlots/` mod is now
in the zip, next to `IEX/`.

## 0.3.1 (2026-10-30)

- Keep Game Speed: the game speed comes from `'IEX','AI Speed'` (the options screen's AI Speed), not from the tick
  rate the engine saved in `Baldur.lua`, which a mod could have raised (the game ran twice as fast after such a save).
- Options screen: with Infinity UI++, the IEX Options button is in its options column; the ESC menu stays under the
  options screen; mod tab labels shown.

## 0.3.0 (2026-10-30)

- **Native hook points** (Windows + Linux) replace engine patches that mods write in x64 machine code, with a router
  that turns EEex hook requests into native hooks. IEX's first assembly / JIT API was removed: IEX has none.
- **StickLuaFunctions**: 18 of its 24 engine hooks run natively.
- **BG Pathfinding Redux**: allied pass-through movement runs natively.
- **SadoEE**: endless ammo, attack-move, keep gear, respec, camp, chests in the ground bar, valuable containers, small
  footprint and lasting modes run natively on Windows and Linux; Party Stash and camp merchant engine calls on
  Linux; passive traps and the attack-move target work as under EEex.
- **Options screen** (`EEex_Options_*`) with EEex's layout, `\` key and button in the Options menu; `EEex.ini` and
  `InfinityLoader.ini` read.
- **EEex modules**: Empty Container, Time Step, Timer, Effect Menu, Attack Info.
- **Frame rate**: EEex's 'Uncap FPS' settings (same `Baldur.lua` keys), **frame interpolation**, **Keep Game Speed**.
- **Skip Intro Movies** (`'IEX','Skip Intro Movies'`).
- Per-creature mod data saved in games (`EEex_Sprite_AddMarshalHandlers`, EEex's save format), list row render
  listeners, opcodes 400 and 409, engine arrays as under EEex, many listener and value fixes found by an automated
  EEex-vs-IEX comparison.

## 0.2.2 (2026-10-29)

- **Unlimited fog-of-war viewers**: every party member and clairvoyance viewer clears fog and sees creatures (big
  parties); areas unload correctly with more than 15 members.
- `EEex_Read*` / `EEex_Write*` on near-null addresses raise a Lua error instead of crashing.

## 0.2.1 (2026-10-29)

- Bubb's Spell Menu Extended: spell button lists, spell list listeners, menu templates.
- The previous run's log is kept as `IEX.log.prev`.

## 0.2.0 (2026-10-29)

- Instant script actions; `EEex_LuaObject` / `EEex_Target` resolved when actions are queued.
- EEex raw memory API, UI menu API (find, items, templates, item render listeners).
- Tweaks Anthology gaps: script strings, object searches, weapon-hit and quick-list listeners.
- Engine methods callable on IEX objects.

## 0.1.0 (2026-10-28)

First preview.

- Runs inside BG2EE / EET 2.7.3 on Windows (launcher) and natively on Linux (preload).
- EEex-compatible Lua layer: listeners, game objects, sprites, scripting, resources, action bar, opcodes 401-403,
  `EEex_LuaAction` / `EEex_LuaTrigger`, the data tables and IDS entries EEex mods install against.
- Missing EEex names never raise errors: they are recorded in `IEX/missing_api.txt`.
- IEX additions: render frame rate above the logic rate, camera API, scancode keys, direct actions, loopback network
  bridge.
- WeiDU installer; bounded logging (`IEX.log` capped at 64 MB).
