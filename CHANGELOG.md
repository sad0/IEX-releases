# Changelog

All versions are pre-releases. Games: BG2EE / EET 2.7.3, Windows x64 and Linux x64.

## 0.6.15 (2027-01-02)

Cutscenes work again on native Linux with SadoEE's big party, IEX multiclasses can use their weapons with The Artisan's Kitpack, Bubb's Spell Menu casts the extra spell levels, and there are two new options: the protagonist's death no longer has to end the game, and the combat log can name the spells being cast.

### New
- **Protagonist Death option**, Linux + Windows. Options screen, Engine Fixes tab: Default (the rules of your install, unchanged), Never Ends (the protagonist's death or petrification no longer ends the game; raise or cure them to keep them) or Always Ends (the game ends even in areas flagged "Player1 death does not end the game"). Changes in game, no restart. The game still ends when the whole party is dead (Never Ends: dead or turned to stone) or when a script ends it. Baldur.lua `SetPrivateProfileString('IEX','Protagonist Death','0')` (0 / 1 / 2). Suggested by Endarire (IEX issue #7).
- **Cast Warnings option**, off by default, Linux + Windows. Options screen, Feedback tab: when a creature on screen starts casting a wizard or priest spell, the combat log shows "Casting <spell>..." at the start of the casting animation. Innate abilities that carry the name of a wizard or priest spell are included; "Cast Warnings: All Innates" adds every innate ability. It covers every mod's spells, and spells that already show such a line (Tweaks Anthology's Explicit Cast Warnings, OlvynSpells) are not shown twice. Not covered: spells cast from items, and spells forced by scripts or cutscenes. Baldur.lua `'IEX','Cast Warnings'` and `'IEX','Cast Warnings All Innates'`. Requested by Endarire (IEX issue #13).
- **For modders**: new native hook point `castStart(sprite, spellResRef, casterType)`; `EEex_Object_Hook_OnEvaluatingUnknown`, `CAIObjectType.NOONE` and `CAIObjectType:Set` now exist.

### Fixed
- **Cutscenes no longer break with SadoEE's big party (#40) on native Linux**: black screen at a new EET game, Gorion's scene skipped, game stuck. The scripts #40 extends name Player7 to Player32; its engine patch is Windows only, and the Linux engine read those names as the creature running the script. They now name nobody, like an empty party slot. Existing installs are fixed without reinstalling SadoEE. Parties of 7+ still need the Windows game. Reported by An Open Heresy (Candlekeep-releases issue #12).
- **IEX multiclasses can use weapons again with The Artisan's Kitpack**, Linux + Windows. A Fighter/Paladin with Dreadnought and Inquisitor, or any other IEX class, could only equip weapons it had a proficiency star in: the Kitpack lists the classes that may use each weapon type, and an IEX class was on no list. IEX now looks up the classes it is made of. Works for any mod that lists classes this way (opcode 326). Reported by An Open Heresy.
- **Clubs, darts and the Mystic Fire item tweak of The Artisan's Kitpack work with IEX**, Linux + Windows, for any character, IEX class or not. IEX's installer gave its 36 stats the STATS.IDS ids from 203; the Kitpack only takes ids up to 255, ran out, and put five of its stats on the same wrong id. IEX's stats now start at 1100. Only for new installs: an existing one needs IEX and every mod installed after it to be reinstalled. The Kitpack's Eldritch Knight restriction then applies at last: for example, a plain Sorcerer can no longer wear plate armor.
- **No more crash on Level Up with Enable Multiclasses off**, Linux + Windows, when a character of an IEX class is in the party. Off now only means that no new character gets an IEX class; existing ones keep working. The option is shown once, in the Multiclasses tab.
- **Extra spell levels: wizard 10+ and priest 8+ spells can now be cast from Bubb's Spell Menu**, Linux + Windows. The menu (and IEX's own EEex keybinds) read the spell list through the Lua method `sprite:GetQuickButtons()`, which listed the engine's own levels only. It now lists the extra levels too, as the action bar does, for prepared casters and for sorcerers and shamans. The spell book no longer lets a sorcerer or a shaman "prepare" spells on the extra levels: they get one copy per known spell at rest, as on the engine's levels. Reported by twicetested.444 (IEX issue #5).

Tested in game with the release zips: BG2EE 2.7.3 Linux native and the Windows build under Wine (new install with setup-IEX: the game starts as 0.6.15, no Lua error, IEX's stats on 1100 to 1135, both new options there and at their default values); EET 2.7.3 with SadoEE's big party, Linux native, updated from 0.6.13 by copying the new files (Gorion's scene from a save, up to Imoen joining). An earlier build of this version also passed the start of a new EET game on Linux, and Gorion's scene with a party of 10 under Wine. The two options, the Kitpack fixes, the Level Up fix and the Bubb's Spell Menu fix were checked in game during development, not again with these zips. Not tested: a real Windows PC, multiplayer, the Kitpack and Spell Menu fixes on EET, Cast Warnings with spells cast at the ground or on EET, and a full playthrough.

## 0.6.14 (2026-12-31)

Resting no longer freezes with 256+ memorized innates or crashes on a spell with no usable ability, and a set of EEex 1.3.1 functions now answer exactly as EEex does.

### New
- **New EEex functions**, Linux + Windows: `EEex_Area_ForAllOfTypeInRange`, `EEex_Area_ForAllOfTypeStringInRange`, `EEex_Area_CountAllOfTypeInRange`, `EEex_Area_CountAllOfTypeStringInRange` (used by OlvynSpells and NWN in BG2), `EEex_Sprite_GetModalTimerPercentage`, `EEex_Sprite_GetContingencyTimer` and `EEex_Sprite_GetContingencyTimerPercentage`. Their answers were checked against EEex 1.3.1 in game. Reported by Endarire (IEX issue #15).

### Fixed
- **Resting no longer freezes with 256 or more memorized innate abilities**, Linux + Windows. With "Heal party on rest" on, or with the heal party button, the engine counted the caster's innates with a counter that went back to 0 after 255 (every memorized copy counts), so the game hung. The same counters for the wizard and priest spells of each level are fixed too. New engine fix, on by default. To turn it off: Engine Fixes tab, "Rest Heal Loop", or Baldur.lua `SetPrivateProfileString('IEX','Engine Fix innateHealLoop','0')`. Reported by Endarire (IEX issue #14).
- **Resting no longer crashes when a party member knows a spell with no usable ability**, Linux + Windows. The rest heal read the ability of a spell that has none usable at the caster's level (for example an old innate whose only ability starts at a higher level) and crashed on every rest. That spell is now skipped and the rest heals normally. New engine fix, on by default. To turn it off: Engine Fixes tab, "Rest Heal Crash", or Baldur.lua `SetPrivateProfileString('IEX','Engine Fix partyHealNullEffect','0')`. Found in a SadoEE crash dump (SadoEE issue #43).
- **EEex 1.3.1 parity**, Linux + Windows. These functions now behave as EEex 1.3.1 does in game. Reported by Endarire (IEX issue #15).
  - `EEex_GameObject_ApplyEffect` writes every documented field. Before, these were ignored: `m_casterLevel`, `m_minLevel`, `m_maxLevel`, `m_effectAmount3` to `m_effectAmount5`, `m_sourceFlags`, `m_res2`, `m_res3`, `m_scriptName`, `effectList` and `immediateResolve`.
  - `EEex_Sprite_GetAllOfTypeInRange` leaves the searching creature out. Line of sight is off only for `0` (and `false`).
  - `EEex_Area_GetAllOfTypeInRange` checks line of sight by default. It uses the engine's default visible terrain table, or a 16-entry terrain table passed as a Lua array. `0` / `false` turn it off.
  - `EEex_Sprite_GetCastTimerPercentage` returns a value from 0 to 1, (counter + 1) / 100, as EEex does.
  - `EEex_Resource_Demand(resref, "STO")` points at the store header fields, not at the file signature.
  - The 2DA row iterators (`EEex_Resource_Get2DARowColumnsIterator`, `...ByLabelIterator`, `Get2DARowValuesIterator`, `Get2DARowTableIterator` and the array methods) read their first argument as EEex 1.3.1 does, not as a start row, and walk every row.

Tested in game: BG2EE 2.7.3 Linux native and the Windows build under Wine, with 306 memorized innates: the rest ends and heals to full with the fix on, and the game hangs with it off. Both fixes install together, and the Engine Fixes tab lists "Rest Heal Loop" and "Rest Heal Crash". The rest crash fix was checked in game on Linux during development (crash with the fix off, a normal rest with it on); in this build it installs on Linux and Windows (Wine) and normal rests are unchanged, but the crash case itself was not reproduced again. The EEex parity checks ran on BG2EE and EET 2.7.3 (Linux and Wine), with about 3 minutes of play using cdtweaks, Tweaks Anthology, SadoEE and BGBot: 0 errors. Not tested: a real Windows PC, a multiplayer host rest, and OlvynSpells / NWN in BG2 calling the new Area functions.

## 0.6.13 (2026-12-26)

The Attack Info popup shows the game's real chance to hit, OlvynSpells' spells show up for IEX multiclasses and free dual classes, and Free Dual Class offers every pair of the game's six dual-class sources.

### Fixed
- **The Attack Info module shows the game's real chance to hit**, Linux + Windows. The popup only took the base THAC0 and the weapon's own bonus: an archer with THAC0 4 on the record screen showed 60% against AC 5 instead of 95%. It now uses the same native calculation as `EEex.GetWeaponHitChance`, with every term of the engine's attack roll (launcher and ammo bonuses, proficiency, STR / DEX, fighting style and two-weapon penalties, THAC0 effects, luck, AC modifier for the damage type, critical hit / miss ranges...). The Offhand column appears only when the creature really makes an off-hand attack, the reversed popup (Left Alt) shows the creature's off hand too, and a weapon the target is immune to shows "Immune". Turn it off in the Attack Info module options. Reported by yoshi (GitHub issue #11).
- **OlvynSpells' spells show up for IEX multiclasses and free dual classes**, Linux + Windows (Lua only). A Mage/Ranger, Mage/Monk or any class with a sorcerer part saw none of Olvyn's spells on the spell screens and could not write their scrolls. Each spell's class list now also holds every IEX class with a part in it, and, on the free dual-class spell panel, the creature's class when the class picked has a part in it. Covers every mod that ships Olvyn's ClassSpellTool (M_MEEXSP.LUA: Morpheus562's Kitpack, Skills and Abilities, Tactics Remix...). Part of the Multiclasses module (off = vanilla). Not covered: kit-only spells for a part kit. Reported by Cassius Jonus (GitHub issue #12).
- **Free Dual Class: the game's six dual-class sources now reach each other**, Linux + Windows (Lua only). A ranger could dual-class only into cleric and the classes the game never offers; ranger -> mage, thief or druid, druid -> mage or thief, mage -> druid or ranger and the other pairs of fighter, cleric, mage, thief, druid and ranger were missing, though their IEX class exists. Option off by default, as before. Found while testing issue #12.

Tested in game: BG2EE 2.7.3 Linux native (Attack Info 13/13: bow, two weapons, shield, reverse key, immunity; OlvynSpells on the creation screen for Mage/Ranger and Fighter/Sorcerer, free dual ranger -> sorcerer) and the Windows build under Wine (OlvynSpells, free dual ranger -> mage 20/20, druid -> thief 16/16). Not tested: a real Windows PC.

## 0.6.12 (2026-12-24)

IEX multiclasses no longer get stuck in class-checking dialogues (Gaelan Bayle, end of chapter 1), EEex_MatchObject works, and native Linux launches from Steam paths with spaces.

### New
- **EEex_MatchObject and EEex_MatchObjectEx work**, Linux + Windows. `EEex_MatchObject("chunk")` and `EEex_MatchObjectEx("chunk", nth, range, flags)` run the Lua chunk once per creature of the area and keep the nth nearest match; the caller's `EEex_MatchObject` object then names it. Range 0 = the caller's visual range, -1 = the whole area; flags in `X-MATOBJ.IDS` (Lua `EEex_MatchObjectFlags`). Before, the trigger was always false. Behaviour matched against EEex 1.3.1 in game (28/28 steps); not checked against EEex: MATCH_NON_SPRITES, the backlist flags, IGNORE_LOS behind a wall. Requested by Endarire (GitHub issue #4).
- **`EEex_Opcode_Hook_OnAfterSwingCheckedOp248(sourceSprite, targetSprite, bBlocked)`**, Linux + Windows: called once per melee blow that hits, after the damage and the opcode 248 on-hit effects (bBlocked = true when opcode 120 stopped the blow). StickLuaFunctions' melee attack listeners now run under IEX. Requested by Endarire (GitHub issue #4).

### Fixed
- **Dialogues that test the protagonist's class no longer stop an IEX multiclass**, Linux + Windows. Gaelan Bayle's "Very well, I'll be back with the money" ended in "No valid replies or links" for an IEX Fighter/Sorcerer and chapter 2 never started: the dialogue only lists the game's own classes. When no reply of a dialogue state is valid, IEX now tests the IEX class by its parts there (a Fighter/Sorcerer counts as FIGHTER, MAGE or FIGHTER_MAGE), and the engine picks among the matching replies as usual. Every dialogue of the game and of mods is covered; states with a valid reply and the game's own classes are unchanged. Part of the Multiclasses module (off = vanilla). Reported by twicetested (GitHub issue #10).
- **Class abilities of a multiclass part kit past KITLIST row 256**, Linux + Windows: with many kit mods, a part kit above row 256 got no class abilities from its CLAB at creation and level-up. It now gets the same table as a single-class kit on that row.
- **Native Linux: `iex-launch.sh` starts the game from any IEX folder and from paths with spaces** (Steam's `Baldur's Gate II Enhanced Edition`): libiex.so is preloaded through a link in `~/.cache/IEX/` (or `/tmp`). Also works as a Steam launch option: `"/path/to/game/iex-launch.sh" %command%`. Reported by MajesticSloth (IEX-releases issue #6).
- **Native Linux: IEX finds its files whatever their case** (case-sensitive btrfs / ext4): the `IEX/` folder, its engine descriptions and Lua files, and override tables (`STATS.IDS`, `X-STATS.2DA`, `EEex_Modules.lua`, `EEex.ini`…), read from the game folder.
- **Native Linux: when IEX stays inactive it says so on the terminal**, with the game's build id; it prints `[IEX] <version> active` when it starts.

Tested in game: BG2EE 2.7.3 Linux native and the Windows build under Wine (dialogue fallback 12/12 each, real Gaelan dialogue moves an IEX Fighter/Sorcerer to chapter 2; EEex_MatchObject 28/28). Not tested: a real Windows PC.

## 0.6.11 (2026-12-16)

The last three EEex modules (Scale, Hotkey and Invisibility), and OlvynSpells' Spirit of Power works under IEX: LuaJIT's `bit` library is always there and every STATS.IDS stat counts, with or without an X-STATS.2DA row.

### New
- **EEex modules Scale, Hotkey and Invisibility**, Linux + Windows: IEX now has all eight modules of EEex 1.3.1. A module is on when the options screen's Modules tab (EEex.ini) turns it on, or when its line in `override/EEex_Modules.lua` says true: IEX installs that file (all off) when there is none, so mods that patch it work as under EEex (Infinity UI++ and Bubb's IUI turn Scale on, High Power turns Invisibility on). Docs: [FEATURES.md](docs/FEATURES.md#eeex-player-modules). Reported by Endarire (GitHub issue #4).
  - Scale: a custom UI size ("Module: Scale" tab, "UI Size (%)"); Infinity UI++'s UI zoom setting now reaches the game. For UI mods: `B3Scale_SetPercentage`, `B3Scale_SetWidth`, `B3Scale_Reset`, `B3Scale_GetInfo`, `EEex_Menu_ScaleX/Y/XY`, `EEex_Menu_UnscaleX/Y/XY`.
  - Hotkey: spell and portrait hotkeys with key sequences and Ctrl / Shift / Alt, one line each in `override/B3Hotkey.lua` (installed with commented examples): `B3Hotkey_Cast`, `B3Hotkey_SelectPortrait`, `B3Hotkey_Run`. A hotkey names the key's character on your keyboard layout, and a key the game already uses still does its own action too.
  - Invisibility: while a selected party member sees invisible creatures (opcode 193), invisible creatures can be picked with the cursor and show their selection circle and health bar. They are still not drawn; AI and attack rules do not change.

### Fixed
- **OlvynSpells' Spirit of Power never gave its avatar**, Linux + Windows, two causes:
  - LuaJIT's `bit` library is now always available (`tobit`, `bnot`, `band`, `bor`, `bxor`, `lshift`, `rshift`, `arshift`, `rol`, `ror`, `bswap`, `tohex`, with LuaJIT's signed 32-bit results); before, only with `LuaPatchMode=EXTERNAL`. Olvyn's shared `M__MEFUN.LUA` (OlvynSpells, High Power, Better HoF) keeps its `bit.` calls when the mod was installed with EEex 1.x, and failed with "attempt to index global 'bit'". Lua 5.2's `bit32` is unchanged.
  - Every STATS.IDS id from 203 on is now an extended stat (opcode 401, `EEex_GetActorStat`, `CheckStat`), with or without an X-STATS.2DA row; without one it has no bounds and starts at 0. OlvynSpells only adds STATS.IDS lines, so its counter stayed at 0. Stats with a row keep their min / max / default.
  Reported by Endarire.

### Changed
- **Mod scan rules 7** (for mod managers such as Candlekeep; [MOD_SCAN_RULES.md](https://github.com/sad0/IEX/blob/main/docs/MOD_SCAN_RULES.md)): fewer false "unsupported" verdicts. Raw engine memory, `EEex_Label` and code protection are provided by IEX and no longer count as hard usage; legacy 32-bit EEex assembly files (OlvynSpells' `EEex_Pro.lua`, never loaded on the x64 games) are not scanned; names EEex itself does not define are no longer reported missing (`eeex_own_names` in `iex_api.json`). OlvynSpells' Metamagic, Chain Lightning, Delayed Blast Fireball and Bless components are no longer flagged. Reported by twicetested.

Tested in game, Linux and Wine, release build: zip install 4/4; Spirit of Power on EET 2.7.3 + OlvynSpells under Wine with EEex 1.3.1's empty X-STATS.2DA: avatar given 2/2 (casters in slots 1-6, and casters in slots 1-5 + 7 on slot 8 with SadoEE's big party), 0 Lua errors (0.6.10: "attempt to index global 'bit'"); `bit` checks 16/16 on Linux and Wine; extended stats 10/10 (bounds kept with a row, none without); extended stats in CheckStat 38/38 on Linux and Wine; modules tried in game on BG2EE 2.7.3, Linux and Wine. Not tested: a real Windows PC (Wine only).

## 0.6.10 (2026-12-15)

IEX options keep their value after a restart, and the Attack Info and Effect Menu popups open beside the cursor again.

### Fixed
- Options back to their defaults after a restart, Linux + Windows: every option saved in Baldur.lua (IEX's tabs, EEex modules, mods using EEex_Options_Register) was read before the game could read Baldur.lua, so the options screen showed the defaults again and options run in Lua lost their value (Attack Info "Open With Attack Cursor", font sizes, module key bindings, Timer and Effect Menu options). They now get their saved value once the game has started. Reported by Summer201D (GitHub issue #2).
- Attack Info and Effect Menu popups in the top left corner, Linux + Windows: they now open beside the cursor and stay on screen. The cursor came from Infinity_GetMousePosition (relative to the top menu); IEX now reads the engine's own pointer. Same fix for EEex_Menu_IsCursorWithinRect / EEex_Menu_IsCursorWithin. Reported by Summer201D (GitHub issue #3).

Tested in game, Linux and Wine, release build: zip install 4/4; options kept after a restart 8/8 on Linux and 8/8 under Wine; popups beside the cursor at the centre and the four corners 10/10 on Linux and 10/10 under Wine (0.6.9: 0/10, popup in the top left corner). Not tested: a real Windows PC (Wine only), EET.

## 0.6.9 (2026-12-15)

A fix for a crash on Windows when a save is loaded, Skills and Abilities' thief skills for Bards running natively, quick slots readable from Lua, and opcodes 404-407 with the EEex 1.3.1 opcode changes.

### New
- **Skills and Abilities: thief skills for Bards**, Linux + Windows: "Assign Skills to Bards" (S&A components 11 / 12) now works under IEX. A Bard's level-up gives thief skill points like a thief's: 15 per level with the mod's THIEFSKL row; before, the pool went negative from the second level-up. Points put into Pick Pockets are kept; before, the engine reset them to SKILLBRD.2DA. When a mod asks for it (S&A's M_MOTHI1.lua), the Bard's Thieving button also opens locks and disarms traps. Docs: [SA_SKILLS.md](https://github.com/sad0/IEX/blob/main/docs/SA_SKILLS.md). Reported by Endarire.
- **Quick slots readable from Lua**, Linux + Windows: `sprite.m_quickWeapons`, `sprite.m_quickSpells` and `sprite.m_quickItems` work as under EEex. Mods that take spells away and give them back, such as 5E Spellcasting, can now restore what each quick spell button held. Reported by Endarire.
- **Opcodes 406 and 407**, Linux + Windows, used by OlvynSpells:
  - 406 draws the creature as if flying: above the other creatures and not hidden by walls.
  - 407 makes the creature cast a spell on itself when the effect ends.
  Nothing is hooked until a mod applies one of them. Docs: [OP406_407.md](https://github.com/sad0/IEX/blob/main/docs/OP406_407.md). Reported by Endarire.
- **Opcodes 404 and 405**, Linux + Windows: while the creature has the effect, they change its action bar buttons. 404 turns every button of one kind into another; 405 sets one button. They work with the customizable bar and IEX multiclasses. Docs: [OP404_405.md](https://github.com/sad0/IEX/blob/main/docs/OP404_405.md). Reported by Endarire.
- **EEex 1.3.1 opcode changes**, Linux + Windows: the new parameters EEex 1.3.1 gives opcodes 146, 148, 219, 248, 249, 280, 319, 326, 333 and 342, and bit 23 of the saving throw field. Each one acts only when a mod sets that field. Docs: [EEEX_OPCODE_PARITY.md](https://github.com/sad0/IEX/blob/main/docs/EEEX_OPCODE_PARITY.md).

### Fixed
- **Windows: crash when a save is loaded** (`Access violation at game+0x3ff7d0` in IEX.log, seen under Wine on most loads, with IEX alone). IEX adds its menus while the game's start menus are open. The game then re-sorts its menu list, so the open menus pointed at other menus: one became the loot panel, drawn with no container open. The open menus are now found again by name after each menu file load.

Tested in game, Linux and Wine, release build: zip install 4/4; save loads under Wine 6/6 with no crash; Skills and Abilities Bard skills probe 29 / 0, engine control 24 / 0, reload 1 / 0; opcodes 404-407 and EEex 1.3.1 opcodes 32 / 0, reload 3 / 0; quick slots probe 21 / 1 (the one check left is the engine's: a quick spell button keeps count 0 after its spell is taken away and given back, until the mod calls SetQuickSlot or the character rests); 0.6.8 regression: Warlock 143 / 0, reload 8 / 0, Barbarian 13 / 0. Not tested: a real Windows PC (Wine only), EET.

## 0.6.8 (2026-12-13)

Companions' reserved gear and item-type limits for Use Any Item, plus what Skills and Abilities' Warlock (7.2) and Barbarian need from IEX.

### New
- **Use Any Item: NPC Gear**, Linux + Windows, off by default: Baldur.lua [IEX] 'Use Any Item NPC Gear' / `IEX_USE_ANY_ITEM_NPC_GEAR`. A character with opcode 302 (Use Any Item) may also equip the items ITEM_USE.2DA reserves to one companion (Keldorn's armor and sword, Valygar's katana...). Docs: [USE_ANY_ITEM.md](https://github.com/sad0/IEX/blob/main/docs/USE_ANY_ITEM.md). Suggested by Endarire.
- **Use Any Item: Item Type Filter**, Linux + Windows, off by default, for mods: Baldur.lua [IEX] 'Use Any Item Type Filter' / `IEX_USE_ANY_ITEM_TYPE_FILTER`. Opcode 302 with parameter 1 = an ITM item type (2 = armor, 20 = long sword...) lets the creature use items of that type only; parameter 1 = 0 is unchanged. Docs: [USE_ANY_ITEM.md](https://github.com/sad0/IEX/blob/main/docs/USE_ANY_ITEM.md). Suggested by Sopa_Nova.
- **WeiDU component "Companions' bound items can be removed and moved"**, not installed by default: Boo, Edwin's amulet, Nalia's ring, M'Khiin's gear... can be taken out, moved and given to others. Suggested by Endarire.
- **Career rules: `aprLevel`**, Linux + Windows: `IEX_Career_Set(sprite, slot, {aprLevel = 1})` makes that class count with a lower level for the weapon attack bonus (WSPATCK.2DA column); `IEX_Career_API` is 2. With it, Skills and Abilities 7.2's Warlock pacts install and play under IEX (patch for the mod: tools/morpheus/0009-warlock-sa72-iex.patch, or 0009-warlock-sa-344dbb7-iex.patch for its current main). Docs: [MODDERS.md](docs/MODDERS.md#career-rules).
- **`EEex_Sprite_IterateSelectedIDs` / `EEex_GameObject_IterateSelectedIDs`**, Linux + Windows: Skills and Abilities' Barbarian (main) offers its level-15 rage choice again instead of raging at once.
- For modders: `IEX_Eng_CheckItemUsable(game, portrait, CItem*)` (the engine's inventory check).

### Changed
- **Mod scan rules 6** (for mod managers such as Candlekeep; [MOD_SCAN_RULES.md](https://github.com/sad0/IEX/blob/main/docs/MOD_SCAN_RULES.md)): `iex_api.json` lists the hook labels IEX routes to native hook points and the EEex names IEX registers from C++. Fewer false "not compatible": Skills and Abilities' components are no longer blocked or "unknown".

Tested in game, Linux and Wine, release build: zip install 4/4, Skills and Abilities Warlock probe 143 / 0 and reload 8 / 0, Barbarian probe 13 / 0. Not tested: a real Windows PC (Wine only), EET.

## 0.6.7 (2026-12-12)

Quick spells picked from Bubb's Spell Menu stay in their slot again, and kit buttons that mods add to the action bar (Shadow Magic's Hide / Move Silently...) now show on multiclasses.

### Fixed
- **Quick spells chosen from Bubb's Spell Menu left the slot empty**, Linux + Windows: the menu sets the slot through `EEex_CInfButtonArray.SetQuickSlot`, which IEX lost once the game had registered its own Lua classes. IEX's static engine functions are now put back after that (`IEX_RestoreMethodTables`). Reported by twicetested.444.
- **Mods' action bar buttons on multiclasses**, Linux + Windows: mods that add kit buttons with EEex action bar listeners (Shadow Magic's Hide / Move Silently for Shadow Adept and Shadow Disciple, Artisan's Kitpack, Tactics Remix) test the single-class bar and the kit in the character's file, so they never matched an IEX multiclass (its own bar) nor a kit IEX keeps for a second or third class. IEX now runs those listeners for each class of the character, with that class's bar and kit, and adds the buttons they give. Docs: ACTIONBAR.md. For modders: `IEX_Multiclass_PartKits(sprite)`. Reported by twicetested.444.

Tested in game: Linux and Wine, with Bubb's Spell Menu Extended + Infinity UI++. Not tested: a real Windows PC (Wine only), EET, picking a quick spell with the game's own right-click list on an IEX multiclass bar.

## 0.6.6 (2026-12-12)

SadoEE's Faceless and respec work under IEX again (issue #1), Skills and Abilities' Cleave / Great Cleave and enemy Power Attack / Rapid Shot run natively, and extended stats are seen by the engine's own stat checks.

### New
- **Skills and Abilities: Cleave / Great Cleave**, Linux + Windows: the feats no longer turn themselves off under IEX. Needs the small mod patch [0008-sa-cleave-iex.patch](https://github.com/sad0/IEX/blob/main/tools/morpheus/0008-sa-cleave-iex.patch). For modders: hook points `meleeWeaponDamage`, `damageApplyBefore`, `damageApplyAfter`; `IEX_Sprite_WeaponStrike`, `IEX_Sprite_WeaponImmune`, `EEex.IsImmuneToWeapon`; Lua `CMessageAddEffect` messages reach the engine. Docs: [SA_FEATS.md](https://github.com/sad0/IEX/blob/main/docs/SA_FEATS.md).
- **Skills and Abilities: enemy Power Attack / Rapid Shot**, Linux + Windows: `EEex.CanAttackWithLeftHand` and `EEex.GetWeaponHitChance` fix the Lua error `MOF_EnemyModes.lua:161` when S&A enemies fight.

### Fixed
- **Extended stats (opcode 401) in script and dialogue checks**, Linux + Windows: `CheckStat`, `CheckStatGT` and `CheckStatLT` read 0 for every X-STATS.2DA stat under IEX, so a mod checking such a stat in a dialogue or script failed: Shadow Magic's `IS_SHADOW_ADEPT` (Kryn Darkflame's shop) is the reported case. IEX now hooks the engine's own stat read, so every engine path sees extended stats: script and dialogue triggers, TOKENTXT.2DA tokens, SPLPROT.2DA rows (opcodes 318 / 324 / 326), `IEX_GetStat`. Reported by twicetested.444 and Crack Baby.
- **SadoEE Faceless and respec did nothing** ("EEex_Read: null address (0x770)" in IEX.log), Linux + Windows: `EEex_UDToPtr` / `EEex_PtrToUD` / `EEex_UDEqual` gave 0 for the engine's own Lua objects (`createCharScreen`, `worldScreen`, `storeScreen`...). Their address is now read as under EEex, they can be passed to every IEX function taking an engine object, and their fields can be read and written (`createCharScreen.m_nGameSprite`...). Fields SadoEE reads that IEX did not describe are added too (global creature list, world map, area statics). Reported by Summer201D ([issue #1](https://github.com/sad0/IEX/issues/1)).
- **missing_api.txt** no longer lists SadoEE's engine patch calls (`EEex_JITNear`, `EEex_HookIntegrityWatchdog_*`: IEX runs those SadoEE components through its own native hooks) nor names EEex does not define either (`EEex_ReadS16`). Other mods' uses are still listed.

Not tested: a real Windows PC (Wine only), EET.

## 0.6.5 (2026-12-11)

Extra spell levels become real spell levels: learning, class spells, slot progression, spell numbers and protections, plus the LeUI and Infinity UI++ books. And a fix for the high level abilities of a kit in the game's multiclasses, reported by Crack Baby.

### New
- **Learning spells of level 10+ / 8+**, Linux + Windows, with Extra Spell Levels on: opcode 147 (scrolls), the `AddSpecialAbility` action and WeiDU `ADD_KNOWN_SPELL` put a wizard spell of SPL level 10+ / a priest spell of level 8+ on its own level (before, it was written past the engine's lists). A level past the IEXSPLVL.2DA maximum is refused. Docs: [MODDERS.md](https://github.com/sad0/IEX-releases/blob/main/docs/MODDERS.md#extra-spell-levels-wizard-10-priest-8).
- **Class spells of levels 10+ / 8+**, Linux + Windows, with Extra Spell Levels on: priests learn their class spells of these levels on their own, as for levels 1-7; sorcerers and shamans pick them at level-up from SPLSRCKN / SPLSHMKN columns 10+ / 8+, capped to the spells that exist (none: no pick screen). Lists: `SPWI10nn` / `SPPR8nn` files or IEXSPLST.2DA rows. Stock UI, LeUI and Infinity UI++.
- **Spell numbers for levels 10+**, Linux + Windows, with Extra Spell Levels on: SPWI / SPPR spells of level 10+ get numbers of their own (SPWI1001 = 21001, SPPR1203 = 11203) for SPELL.IDS, `Spell()`, `HaveSpell()` and the cast triggers. The resref forms (`SpellRES`...) still work.
- **WeiDU group "Spell slot progression (full casters)"**, Linux + Windows, components 9-14, **not installed by default**: the slot tables of wizards, sorcerers, dragon disciples, clerics, druids and shamans go on past wizard 9 / priest 7, each new level following the table's own pace. Choose as far as the tables go, wizard 10, 12, 15, 20 (priest 8, 10, 13, 18) or type a level. Turns Extra Spell Levels on. WeiDU function `IEX_EXTEND_SPELL_TABLE` for mods. Docs: [FEATURES.md](https://github.com/sad0/IEX-releases/blob/main/docs/FEATURES.md#extra-spell-levels).
- **"Epic Spell Slot" HLA**, Linux + Windows, WeiDU component 15 in the group "HLA spells: level and slots", **not installed by default**: a repeatable high level ability (up to 5 picks, full casters and their multiclasses) gives one slot of wizard level 10 / priest level 8 per pick, on top of the class tables' own slots there. Idea from twicetested.444.
- **Extra spell levels with LeUI and Infinity UI++**, Linux + Windows: LeUI's side page button goes on to wizard 10 / priest 8; Infinity UI++ keeps its own book (its < > go past 9 / 7, its Memorized pane gets rows for the extra levels, memorize / unmemorize from its lists).

### Changed
- **Spell level protections and levels 10+**, with Extra Spell Levels on: a spell of SPL level 10+ is now stopped by the protections of its own level: op102 / op199 parameter 1, op200 / op201 / op259 parameter 2 = 10 or more (the engine ignored those values); Spell Turning, Deflection and Trap use up that many levels. Protections of levels 1-9 let it through. In 0.6.4 such a spell counted as level 9.
- **HLA spells on their own level** (WeiDU components 7 / 8 / 15): the install also writes level 10 (wizard) / 8 (priest) in the HLA spells' SPL header, so they are real spells of that level.

### Fixed
- **High level abilities of a kit in the game's multiclasses** (Mage/Thief, Fighter/Thief, Fighter/Mage/Thief... with one kit per class): a Shadowdancer thief got the plain thief's traps instead of Shadow Twin, Shadow Maze and Shadow Form, since the game reads the multiclass's own list (LUMT0...) whatever the kits. A class whose kit has a list of its own (Shadowdancer, Swashbuckler, a mod's kit) now gets that kit's abilities in place of the class's, with no duplicates. IEX multiclasses (Cleric/Mage/Thief...) already did. Reported by Crack Baby.

## 0.6.4 (2026-12-10)

Extra spell levels for mods (wizard 10+, priest 8+), Skills and Abilities' Warlock under IEX, and new options, all off by default: unlimited summons, no XP cap, a customizable action bar. Plus multiclass fixes reported by Crack Baby.

### New
- **Extra Spell Levels**, Linux + Windows, **off by default**: wizard levels 10+ and priest levels 8+, kept by IEX for each creature and in saves. IEX adds no spells: these levels are a tool for mods. The books show them and can memorize and unmemorize; resting refills them; their spells are cast from the action bar like the others (the sorcerer / shaman rules are kept). Slots come from the MXSPL* column named after the level (`10` in MXSPLWIZ, `8` in MXSPLPRS...); IEXSPLVL.2DA (`MAX_PRIEST` / `MAX_MAGE`) sets the highest level shown. Opcodes 42 / 62 work on these levels; the spell level protections (op102 / op199 / op200 / op201 / op259) treat a spell of level 10+ as level 9. SPELL.IDS numbers cannot hold level 10: cast and test these spells by resref (`SpellRES`, `HaveSpellRES`...). **A save in which a creature uses these levels needs IEX.** Baldur.lua `SetPrivateProfileString('IEX','Extra Spell Levels','1')`. Idea from twicetested.444. Docs: [MODDERS.md](https://github.com/sad0/IEX-releases/blob/main/docs/MODDERS.md#extra-spell-levels-wizard-10-priest-8).
- **WeiDU group "HLA spells: level and slots"**, Linux + Windows, **not installed by default** (= as the base game): high level ability spells picked at level-up go to wizard level 10 / priest level 8. Component 7: the slots continue the class tables (MXSPLWIZ / MXSPLSRC / MXSPLDD column 10, MXSPLPRS / MXSPLDRU / MXSPLSHM column 8, written by the installer). Component 8: one slot for each HLA spell picked. HLA spells picked before the install stay on levels 9 / 7. Idea from twicetested.444.
- **Spell Book Arrows**, Linux + Windows, **off by default**: the spell book's level tabs give way to a centered "Spell level X" label between left / right arrows, so a book can show any number of levels. Baldur.lua `SetPrivateProfileString('IEX','Spell Book Arrows','1')` (not on the options screen yet).
- **Customizable action bar**, Linux + Windows, **off by default** (Options > Multiclasses, or Baldur.lua `SetPrivateProfileString('IEX','Custom Action Bar','1')`): Shift + right click on one of the six buttons after Talk puts the next button of that character's own set there (Stealth, Thieving, Turn Undead, quick weapons, quick spells...), Ctrl + right click the previous one (the set loops); Shift + right click on Talk restores the default. Kept per character in the save. Any class: the game's Cleric/Thief can put Thieving back on its bar. Asked by Crack Baby. Docs: [FEATURES.md](docs/FEATURES.md#customizable-action-bar).
- **Remove XP Cap**, Linux + Windows, **off by default**: no class has an experience cap (single classes, the game's multiclasses and IEX multiclasses), as with Tweaks Anthology's "Remove XP cap", without rewriting any table. Levels still stop at XPLEVEL.2DA's last level (40) unless a mod extends it. Options screen, Engine Fixes tab, or Baldur.lua `SetPrivateProfileString('IEX','Remove XP Cap','1')`. Asked after Crack Baby's question. Docs: [FEATURES.md](docs/FEATURES.md#remove-xp-cap).
- **Unlimited Summons** and **Unlimited Celestial Summons**, Linux + Windows, both **off by default**: party summons (Animate Dead, Monster Summoning, Conjure Elemental...) are no longer stopped at the SUMMLIMT.2DA limit (5, "You cannot summon any more creatures."); the second option allows more than one deva / planetar at a time. Enemies were never limited. Options screen, Engine Fixes tab, or Baldur.lua `SetPrivateProfileString('IEX','Unlimited Summons','1')` / `SetPrivateProfileString('IEX','Unlimited Celestial Summons','1')`. Requested on Discord. Docs: [FEATURES.md](docs/FEATURES.md#unlimited-summons).
- **Skills and Abilities Warlock (#491)**, Linux + Windows: the Warlock in morpheus562's main branch installs and runs under IEX with [0007-warlock-iex-career.patch](https://github.com/sad0/IEX/blob/main/tools/morpheus/0007-warlock-iex-career.patch) (apply after 0005 and 0006). Mage experience and the pact's attack rate come from IEX's career rules; Warlock pairs and pacts are rows on IEX's Race & Class screen; level-up, Epic (HLA) feats, dual-class both ways and saves work. New for the mod: `CInfGame.m_ruleTables` (PROFS, ABDCSCRQ, ABDCDSRQ, HPCLASS, DUALCLAS, LUABBR, LUNUMAB), `C2DArray` lookups and `CString:SetFromChars` (`IEX_CStringAssign`). The patch needs IEX 0.6.4. Requested by morpheus562.

### Fixed
- **IEX multiclass action bar**: classes with more class buttons than slots (Cleric/Mage/Thief, Thief/Bard, Paladin/Thief... 26 classes) no longer lose one: Stealth was missing on the Cleric/Mage/Thief bar. As on the game's Cleric/Thief bar, Thieving gives way and goes to quick item slot 3. Reported by Crack Baby.
- **Character creation stuck on Memorize Mage Spells** for a specialist mage with a Shadowdancer, Dwarven Defender, Dragon Disciple, Dark Moon, Sun Soul, cleric of Tyr or cleric of Tempus kit in another class (IEX classes, and the game's multiclasses with one kit per class, e.g. a gnome Cleric/Mage/Thief): Done stayed greyed even with the school's spells memorized.
- **Multiclass kits the engine tests by itself** (one kit per class): a Wild Mage part kept its random caster level and wild surges only with the default item rule; with "Multiclass Item Usability" (usable if one part can) it lost both. That option now only changes item checks. A Shadowdancer kit on a class other than the one stored in the creature now lets the character hide while seen, and each part's kit gives its own backstab multiplier, sneak attack dice and crippling strike. Reported by Crack Baby.

Tested in game on Linux and Wine (BG2EE 2.7.3) on fresh installs from these zips (IEX components 0, 4, 6): the game starts with IEX 0.6.4 and every hook in place. Each feature was tested in game on Linux before the merge (extra spell levels on Linux and Windows); the action bar and the memorize fix also with the release code. Not tested: a real Windows PC (Wine only), EET, a real mouse click on the action bar (tested with the engine's keyboard right click), saves with level 10+ / 8+ spells loaded without IEX (they need IEX), Spell Turning on level 10+ spells.

## 0.6.3 (2026-12-10)

Mostly for morpheus562's Skills and Abilities (Favored Soul on IEX's Race & Class screen, the Warlock's class rules, the 3.5 Edition feats), plus multiclass fixes. Nothing changes for games without those mods, except the caster level option below.

### New
- **Skills and Abilities 3.5 Edition feats (#600)**, Linux + Windows: the feat system installs and runs under IEX with [0006-sa-feats-iex.patch](https://github.com/sad0/IEX/blob/main/tools/morpheus/0006-sa-feats-iex.patch) (needs IEX component 6). Point Blank Shot, Empower Spell, Hamstring, Lingering Song, the level-up feat picker and Epic abilities run on native IEX points. Cleave / Great Cleave stay off (no native version yet). New `EEex_DoFile`, `IEX_CreateChar_CompleteHLA`, `IEX_EffectDice_Effect`. Requested by morpheus562. Docs: [SA_FEATS.md](https://github.com/sad0/IEX/blob/main/docs/SA_FEATS.md).
- **Race & Class choices for mod classes**, Linux + Windows (multiclasses on): `IEX_RaceClass_AddChoice{...}` adds a row under a base class on IEX's Race & Class screen (game UI, Infinity UI++, LeUI), alone or as a part of a multiclass. Skills and Abilities' Favored Soul uses it with [0005-favored-soul-iex-race-class-choice.patch](https://github.com/sad0/IEX/blob/main/tools/morpheus/0005-favored-soul-iex-race-class-choice.patch). Requested by morpheus562. Docs: [MODDERS.md](docs/MODDERS.md#race--class-choices).
- **Career rules**, Linux + Windows (multiclasses on): `IEX_Career_Set(sprite, slot, {xp, thac0, attacks, symbol})` gives one career of one character its own XP, THAC0, warrior attack and HLA rows (Skills and Abilities' Warlock: Mage XP, Cleric THAC0, no warrior attacks; its Fighter part keeps its own). Saved with the creature. Off unless a mod sets rules. Requested by morpheus562. Docs: [MODDERS.md](docs/MODDERS.md#career-rules).
- **High-level abilities picked**: `IEX_Sprite_GetSelectedHLAs(sprite)` and the EEex field `sprite.m_lstSelectedLevelUpAbilities` (read-only). Filled when Done ends the level-up (or the creation). Requested by morpheus562.
- **Multiclass creation with lefreut's Enhanced UI (LeUI)**: with LeUI installed (BG2EE, BG1EE or SoD skin), IEX's Race & Class screen uses LeUI's look.
- **Kits for the game's own multiclasses**: Fighter/Mage, Mage/Thief and the 8 others get one kit per class on IEX's Race & Class screen, and stay the game's class (scripts and NPCs still see a Fighter/Mage). Reported by Crack Baby.
- **Mods' multiclass kits in 3-class combos**: a kit a mod gives one of the game's multiclasses (Artisan's Arcane Trickster for Mage/Thief) can be taken by any IEX class holding those classes, with a normal kit for the third. Suggested by Crack Baby.
- EEex names Skills and Abilities needed: `m_pEngineCreateChar.m_nGameSprite` (the character being made), `m_nCurrentStep`, `m_nExtraSpells`, `m_nExtraSkillPoints`, `m_nCurrentSpellLevelChoice(Max)`, `m_nSelectedSpecialistSpells`, the level-up / HLA picker fields; `sprite:getCasterLevelForSpell`, `CInfGame:SelectToolbar`; lists' `RemoveHead()` / `AddTail()`; `m_derivedStats.m_nProficiency<Weapon>`; memorized spell levels of `CDerivedStats`; `m_knownSpellsInnate` as a one-entry array.

### Changed
- **Cumulative Caster Level (op191) is now off by default**: stacking op191 bonuses changes a game rule, and IEX keeps the game rules unless an option is on (it was on since 0.4.3). Turn it on in the IEX options, Engine Fixes tab, or with Baldur.lua `SetPrivateProfileString('IEX','Cumulative Caster Level','1')`. Docs: [FEATURES.md](docs/FEATURES.md#cumulative-caster-level).

### Fixed
- **IEX multiclasses stopped at 983,333 XP per class** (2,950,000 in all), so they never reached high level abilities, even in Throne of Bhaal. An IEX class now has the XP cap of its parts' rows (8,000,000 in all with ToB), at most the campaign cap. Reported by Crack Baby.
- **IEX multiclasses got high level abilities from their first class only**: they now get them like the game's multiclasses, the picks of every class and one list of every class's abilities (kits included).
- Multiclass creation: a class with a Mage or Sorcerer part but no wizard kit no longer gets one extra wizard spell per level from another part's kit.

Tested in game on Linux and Wine (BG2EE 2.7.3): on fresh installs from these zips with Skills and Abilities #490 + #300 + #600 (patched), Favored Soul creation and the feats (level-up, Epic); on the same code before packaging, Infinity UI++, career rules (creation, level-up, reload), class groups, combat feats, feats saved and reloaded, the HLA list after a real HLA pick. Not tested: a real Windows PC, EET, morpheus562's unreleased Warlock files (tested with our own class rules). Known: Epic abilities picked at character creation (a game started at high level) are granted, but Skills and Abilities does not keep the feat choices (the mod's own check; also expected under EEex, not confirmed).

## 0.6.2 (2026-12-09)

For morpheus562's mods: his Skills and Abilities, Tactics Remix, Enhanced Powergaming Scripts and morpheus-tweaks
components below now run under IEX unchanged (except where noted). Nothing changes for games without them.

### New
- **Favored Soul (Skills and Abilities #490)**, Linux + Windows: native hook point `itemClassUsable` on the two class checks of an item (inventory and equip), and `EEex_TryLabel`. The mod's two asm requests (`MOFS-WeaponClassCheck` / `MOFS-EquipClassCheck`) are routed to it: a Favored Soul can use the weapons the mod allows. Without the mod nothing is hooked into Lua.
- **IEX component 6: empty `InfinityLoader.db`**, for mods that append EEex loader patterns to it (Skills and Abilities stops at install without the file). Install it only for those mods: other installers read the file as "EEex's loader is here" (Wares of the Planes, chriz-bg-modpack #630), which is why core does not create it. Uninstall the component to remove the file.
- **IE Subraces (morpheus-tweaks #7) with IEX's Race & Class screen** (component 4), Linux + Windows: the screen lists the mod's races (Planetouched included) and opens its subrace popup; the subrace picked is kept. Before, the screen skipped the popup and characters got no subrace. Tested with Infinity UI++ 1.4.
- `CAIObjectType:evalAsAIBase(caller)` (Tactics Remix's AI triggers: `MOIsMoving`, `MOIsCasting`, `MORemoveMagic1`...). It returns the object typed to its class (a creature is a `CGameSprite`).
- `CDerivedStats:GetSpellState` / `GetAtOffset`, `CGameSprite:getCastTimerPercentage` (`EEex_Sprite_GetCastTimerPercentage`), `EEex_PointerSize` / `EEex_PtrSize`.
- [docs/MODDERS.md](docs/MODDERS.md): IEX for mod authors (how to detect IEX, the EEex alias, what is and is not supported, class IDs).

- **morpheus-tweaks #11 (Engine-Level Fixpack) and #12 (Time Stop timers)**, for morpheus562's mods: the mod's EEex hook requests now go to native IEX hook points (no asm, no JIT); its Lua files run unchanged. Linux + Windows: summon pools (deva / planetar past the summon limit), scribe-scroll school, coast fog, sequencer range, Lightning Bolt path, Spell Shield, save feedback (the message shows the winning roll), the blind-death guard of M_MOBLND, and Linux ports of its three byte patches (backstab Dexterity threshold, non-party item slot, trigger override scope). Windows only for now: Simulacrum spellbook, NPC level-table replacement, weapon-hand bonuses, and **Time Stop #12** (creature timers in the caster's area are held while time is stopped). Not done: M_MOBLND's footprint sight (it needs `EEex_Architecture`). As shipped, both components ask for EEex component 1 and do not install under IEX (as #10; a one-line change in the mod fixes it). Details: [MORPHEUS_FIXPACK.md](https://github.com/sad0/IEX/blob/main/docs/MORPHEUS_FIXPACK.md).
- **Damage dice advantage / disadvantage / reroll**, Linux + Windows: extended stats set with opcode 401. `IEX_WEAPON_DICE_ADVANTAGE` / `_DISADVANTAGE` (0 to 4) roll a creature's weapon damage dice again and keep the best / worst full roll; `IEX_DICE_REROLL_BELOW` rerolls weapon dice showing N or less once (Great Weapon Fighting). `IEX_SPELL_DICE_ADVANTAGE` / `_DISADVANTAGE` / `IEX_SPELL_DICE_REROLL_BELOW` do the same for the opcode 12 (Damage) and 17 (Heal) dice of the creature's spells. New Lua value point `effectDice(source, target, opcode, numDice, diceSize, roll)` (Maximize / Empower). All 0 by default: no rule changes. Requested by Endarire. Docs: [DAMAGE_DICE.md](https://github.com/sad0/IEX/blob/main/docs/DAMAGE_DICE.md).
- **Metamagic hooks**, Linux + Windows: `IEX_SPELL_PENETRATION` (Penetrating Spell), `IEX_DAMAGE_TYPE_SUBST` (Elemental Substitution), `IEX_IGNORE_SILENCE` (Silent Spell: the creature's own casts skip the silence test; scripts still see it silenced), `IEX_IGNORE_SPELL_FAILURE` (Still Spell; dead magic still fails), `IEX_SPELL_RANGE_PERCENT` (Distant Spell), `IEX_SPELL_MIN_RANGE` (Reach Spell). Lua: `IEX_Spell_CastOnSecondTarget` (Twin Spell), `IEX_Spell_SetRangeMultiplier`, `IEX_Spell_SetReach`, `IEX_Projectile_SetLingering` (Lingering Spell, from an opcode 408 mutator), `IEX_ExtendedStatId`. All off by default. Requested by Endarire. Docs: [METAMAGIC_HOOKS.md](https://github.com/sad0/IEX/blob/main/docs/METAMAGIC_HOOKS.md).
- **`IEX_HASTE_LEVEL`**, Linux + Windows: computed extended stat, 0 not hasted (movement-only haste counts as 0), 1 haste, 2 improved haste. Counts opcode 16 and the spells listed in the new `IEXHASTE.2DA` (Spell Revisions' Haste / Improved Haste, Offensive Spin). Lua `IEX_Sprite_GetHasteLevel(sprite)`. Requested by Endarire. Docs: [HASTE_LEVEL.md](https://github.com/sad0/IEX/blob/main/docs/HASTE_LEVEL.md).
- **SPLPROT.2DA reads extended stats**: SPLPROT rows (opcodes 318 / 324 / 326...) can test X-STATS.2DA stats such as `IEX_HASTE_LEVEL`; the engine alone always read 0 for them.

### Changed
- Native hooks on the same engine call now run one after the other (SadoEE's stealth reveal with Silent Spell): the second one now chains over the first instead of failing to install.
- `EEex_Resource_Fetch` returns a resource object (`Demand()`, `nSize`) for every resource type, as EEex does (morpheus-tweaks #11, Skills and Abilities' retraining, chriz's scroll casting). `EEex_UDToPtr` accepts a number.
- IEX #4 (multiclasses) leaves alone a class ID that CLASS.IDS gives to another mod's class: no default class on it, never assigned in a game, and no second CLASS.IDS line written over it at install.
- `EEex_Object_EvalStringAsAIBase` returns the object typed to its class (it returned a plain `CGameObject`).

### Fixed
- **Opcode 402**: a permanent effect is now marked done after its Lua function runs, not before. Radiant and Negative Energy (morpheus-tweaks #10) returned at once and dealt no energy damage.

Tested in game on Linux and Wine (BG2EE 2.7.3), on fresh installs from these zips: Favored Soul, IE Subraces + Infinity UI++ 1.4, morpheus-tweaks #11 + #12 (Windows: installed with the `REQUIRE_COMPONENT` line edited; Linux: its Lua files copied, its installer needs the Windows exe) including Time Stop under Wine, the metamagic phase with SadoEE's stealth reveal chained on Silent Spell, haste levels and dice. On Linux only: Tactics Remix #58 #62 + Enhanced Powergaming Scripts #14 (short fight, no Lua error), Radiant and Negative Energy #10 (same `REQUIRE_COMPONENT` edit). Not tested: a real Windows PC, EET, the subrace applied in game after creation, morpheus-tweaks #9; for the fixpack, real fights for most fixes (dual wield, an NPC level-table swap, contingencies during Time Stop).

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
