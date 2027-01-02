# IEX features

Everything IEX does that a player can see or set, with its setting. All features work on Windows and Linux
(BG2EE / EET 2.7.3) unless a line says otherwise.

Settings live in `Baldur.lua` (the game's settings file, see [INSTALL.md](INSTALL.md#where-the-logs-are)) as lines
like `SetPrivateProfileString('IEX','HD Area Tiles','0')`. Edit it while the game is closed. Many settings are also
in the [IEX options screen](#iex-options-screen). The full list is at the end: [settings reference](#settings-reference).

Status marks: **WIP** = in progress, not finished or not in this release.

## EEex compatibility

The main feature: mods written for EEex run on IEX unchanged, on Windows and Linux. What is covered and what is not:
[MOD_COMPAT.md](MOD_COMPAT.md). For modders: [LUA_API.md](LUA_API.md).

- EEex calls IEX does not have never stop the game with a Lua error: the mod gets a stand-in that does nothing, and
  the name goes to `IEX/missing_api.txt`.
- IEX has no x64 assembly / JIT API. Engine patches that mods write in machine code are replaced by IEX's own native
  hooks where IEX has one (BG Pathfinding Redux, StickLuaFunctions, SadoEE); on Linux this is the only way they can
  work at all.

## Smooth frame rate and frame interpolation

The game draws frames at the monitor's refresh rate (60 FPS on a 60 Hz monitor, 144 on a 144 Hz one) while the
game logic keeps its normal speed (30 updates per second by default).

- **Frame interpolation**: creatures and projectiles are drawn between their positions in the extra frames, so they
  glide instead of stepping 15 times per second. The drawn picture is one logic step behind (33-66 ms). Only drawing
  changes: AI, pathfinding and saves never see the in-between positions. Active only while the frame rate is above
  the logic rate.
- **Keep Game Speed**: some mods raise the game's update rate to get more frames (Tweaks Anthology "Dynamic FPS",
  60 outside combat), which also makes the whole game run faster. With Keep Game Speed on, they get the frames and
  the game keeps its speed. BuffBot's fast mode still speeds the game up, as intended. Off = as under EEex.
- **AI Speed** is the game speed: updates per second (default 30). 60 runs the game twice as fast. With Keep Game
  Speed on, this setting decides the speed, not the engine's saved 'Maximum Frame Rate'.

| Setting | Default | Options screen |
|---|---|---|
| `'EEex','Uncap FPS'` | 1: frames independent of logic updates. 0: one frame per update (the engine's own behaviour). | Uncap FPS tab |
| `'EEex','VSync Enabled'` | 1: wait for the monitor refresh. 0: as many frames as possible. | yes |
| `'EEex','Uncap FPS Limit Enabled'`, `'EEex','Uncap FPS Limit'` | 0, 144: frame rate cap | yes |
| `'EEex','Uncap FPS Busy Wait Threshold'` | 1: last ms of each wait spun (more precise pacing) | yes |
| `'EEex','Uncap FPS Fullscreen VRR'` | 0. Stored and shown for EEex compatibility; IEX does not use it yet. | yes |
| `'IEX','Frame Interpolation'` | 1 | yes |
| `'IEX','Keep Game Speed'` | 1 | yes |
| `'IEX','Show FPS'` | 0. 1: a small frames-per-second counter at the top right of the game screen, left of the portraits (frames actually drawn, half-second average). | yes |
| `'IEX','Lua GC Pause'` | 400: how far Lua memory grows before the next garbage collection (200 = Lua's default). Lower uses less memory, higher less time. | no |
| `'IEX','AI Speed'` | 30 (1-240) | yes |
| `'IEX','Frame Rate'` | 0 = use the settings above. Any other value overrides them: frames per second, -1 = monitor refresh rate. | yes |

The `EEex` keys are the same keys and defaults as EEex's "Uncap FPS" options, so an existing `Baldur.lua` keeps its
settings.

Known limits: a few effects that the engine counts per drawn frame run at the frame rate (touch-scroll inertia, the
area flash, menus that count frames). EEex's 'Lua GC Steps' and 'Remove Middle Mouse Scroll Multiplier' options are
not implemented.

## Creature UUIDs

Every creature has a number that stays the same across saves and area changes, as under EEex
(`EEex_Sprite_GetUUID`, see [LUA_API.md](LUA_API.md#creature-uuids)). Mods use it to remember a creature between
sessions. Nothing to set. Saves keep their numbers when moved between EEex and IEX. Requested by Endarire.

## Critical hit stats

Two extended stats for mods, set with opcode 401 (special = the stat id from `STATS.IDS`; mods look the id up by
name: `IDS_OF_SYMBOL (~STATS~ ~IEX_CRITICAL_HIT_IMMUNITY~)`, parameter 2 = 1 to set, parameter 1 = 1). IEX's
installer adds them (free ids from 1100 since 0.6.15, from 203 before) with their `X-STATS.2DA` rows (min 0, max 1, default 0).

- `IEX_CRITICAL_HIT_IMMUNITY` not 0 on a creature: critical hits against it become normal hits, as with a helmet
  that averts critical hits (normal damage, no opcode 341 effect).
- `IEX_CRITICAL_HIT_BYPASS` not 0 on an attacker: its critical rolls stay critical hits, whatever the target's helmet
  or immunity.
- From spells, kits (permanent effects) or equipped items. With neither stat set, critical hits are unchanged. No
  setting: the rule is active when the stats are in `STATS.IDS`.

Tested on Windows (under Wine) and Linux in a fight where every roll is a critical hit, 15 hits per case: no stat 15
critical hits; immunity 0; immunity + bypass 15; helmet 0; helmet + bypass 15. Not tested yet: whether the engine's
own "critical hit" feedback line still shows for a critical hit the immunity stopped. Requested by Endarire.

## Item charges and item use

`IEX_Sprite_UseItemCharge` uses up a wand charge or one item of a stack from Lua, with the item's own "when drained"
rule, and `IEX_Sprite_AddUseItemListener` lets a mod see, and cancel, a creature starting to use an item. See
[LUA_API.md](LUA_API.md#item-charges-and-item-use). Requested by Endarire.

## Damage dealt listener

`IEX_Sprite_AddDamageListener` runs a Lua function after damage is dealt to a creature (weapon hits, spells, items,
scripts, poison ticks), with the damage, its type, the hit points before and after, and the source. See
[LUA_API.md](LUA_API.md#damage-dealt-listener). Requested by Endarire.

## Cumulative caster level

Opcode 191 (casting level bonus) normally sets the wizard or priest casting level bonus: two +1 items give +1, and
the last effect applied wins (a -1 curse can wipe out a +3 item). With IEX each opcode 191 effect adds its value: two
+1 give +2, +3 and -1 give +2. A single effect behaves as before.

- Off by default since 0.6.3 (it changes a game rule). `Baldur.lua`
  `SetPrivateProfileString('IEX','Cumulative Caster Level','1')` turns it on (restart needed; also on the Engine
  Fixes tab of the IEX options screen). Environment variable
  `IEX_CUMULATIVE_CASTER_LEVEL=0` / `1` for tests.
- `IEX.log`: off: `Cumulative caster level: off ...`; on: `Cumulative caster level: waiting for the first opcode 191
  effect`, then `... on (op191 effects add up)`.

Tested on Windows (under Wine) and Linux: two +1 effects give a bonus of 2.

## HD area tiles

Area graphics (the tiles of the background) drawn at 2x, 4x or 8x resolution, from HD packs installed in
`override/`. Game data stays the same: areas, walls, doors, search maps and positions are unchanged, so HD packs
work with saves and with other mods. Zoom in to see the extra detail.

- OpenGL only (the game's default renderer). With Direct3D 9 (`Baldur.lua` 'Graphics' 'Backend' 1, Windows) HD tiles
  are drawn at normal size and `IEX.log` says so once.
- Areas without an HD pack are drawn exactly as before.
- Smooth filtering at every zoom level (mipmaps), no seams between tiles, works with "Use Nearest Neighbour Scaling".

| Setting | Default |
|---|---|
| `'IEX','HD Area Tiles'` | 1 (on). 0 turns it off; read at game start. Not in the options screen. |

For pack authors (file format, VRAM, how to check it works): [HD_PACKS.md](HD_PACKS.md).

HD creature sprites: being studied, not in this release.

## Unlimited class spell lists

The wizard and priest spell lists players pick from (character creation, level-up, sorcerer and bard picks,
dual-class, the spells priests get automatically) normally stop at slot 50 of each level (`SPWI<level>01-50`,
`SPPR<level>01-50`). With IEX, mods can add any number of spells to these lists, with any resource name.

- Mods add rows to `IEXSPLST.2DA` (the IEX installer creates it empty) or call `IEX_SpellList_Add` from Lua
  ([LUA_API.md](LUA_API.md#class-spell-lists)). The feature (`spellLists`) turns itself on when the first spell is
  added; with an empty list nothing changes.
- Added spells go through the engine's usual checks (file exists, spell level matches, `HIDESPL.2DA`, class / kit /
  school / alignment exclusion flags). The specialist mage bonus slot sees them too.
- A lower `SPELLS.2DA` limit for priests still applies to the engine slots of the automatic priest spells.

Limits: scripts and WeiDU still number spells (`Spell()` by number, `ADD_SPELL`, IDS names): that stays at 99 per
level. Very large lists (tens of thousands) make the character creation spell screen slow. Mods that inject spells
into the chargen lists themselves (ClassSpellTool, SFO's extra spells) may show a spell twice if it is also in an IEX
list; not tested.

Tested on Windows (character creation for every caster class, level-up, dual-class) and Linux (character creation,
priest spells, dual-class).

## Spell slots 51-99

The `SpellSlots` mod, shipped in the IEX archive, makes wizard and priest spells in slots 51-99 (`SPWI<level>51-99`,
`SPPR<level>51-99`) available to players like slots 01-50.

- Install it right after IEX, before spell mods, ClassSpellTool mods and SFO mods.
- It sets the `MAGE` and `PRIEST` rows of `SPELLS.2DA` to 99, hides the engine's own internal spells in 51-99 in
  `HIDESPL.2DA`, and turns on the IEX switch `spellSlots99` at game start. It also works with EEex on Windows.
- `SpellSlots_Status` (Lua) tells what happened.

Limit: WeiDU's `ADD_SPELL` still fills slots 01-50 only.

Tested with IEX on Windows; Linux uses the same native switch.

## Multiclasses

Any 2 or 3 of the 11 base classes (fighter, paladin, ranger, cleric, druid, shaman, mage, sorcerer, monk, thief,
bard), including two of one group (fighter / paladin, cleric / druid, thief / bard): 157 new classes. A creature has
one wizard and one priest spell book, and a spontaneous caster cannot share its book with a class that memorizes, so
there is no sorcerer with mage or bard, and no shaman with cleric, druid, paladin or ranger. Requested by Endarire.

- **Install**: WeiDU component 4 of `IEX/IEX.tp2`, "Multiclasses". It copies `IEXMULTI.2DA` (the class table), adds
  the classes to `CLASS.IDS` and their names and descriptions to `CLASTEXT.2DA` (English).
- **Creation**: IEX's **Race & Class** screen replaces the race screen: race, 1 to 3 of the 11 base classes, kits
  grouped by class, alignment, description. Done goes straight to the abilities screen. With Infinity UI++ it has
  UI++'s look and layout, with lefreut's Enhanced UI (LeUI) LeUI's look (0.6.3), with the game's UI the game's look. One class gives the game's class and its kit; the
  classes of a game multiclass give that class (fighter + mage = the game's Fighter/Mage); any other
  combination gives the IEX class, one kit per class. The game's multiclasses also take one kit per class (0.6.3) and
  stay the game's class for scripts and NPCs. Classes that cannot join the picks are grey. Alignments: those
  every class and kit picked allows; when none fits them all (paladin + druid), the most virtuous one any of them
  allows is given (lawful good, neutral good, chaotic good, lawful neutral...) and a red line says so. The creation
  goes on with the steps of every part (spells of each book, hated race, thief skills...). The record screen names
  each part's kit.

  ![IEX Race & Class screen with Infinity UI++](img/iex-0.5.1-race-class-infinity-ui.png)
- **Rules**: saving throws and THAC0 are the best of the parts, hit points and experience follow the vanilla
  multiclass rules, each part gets its class abilities, bard song, monk fists, turn undead, fallen paladin or ranger,
  action bar buttons. Class tables (THIEFSKL, CLASTHAC, PROFSMAX...) without a row for the class are answered from the
  parts' rows; a mod's own row wins.
- **Races**: a race takes a multiclass when it takes each part and every vanilla multiclass made of its parts. Humans
  take none, as in the vanilla game; paladin and monk combinations need the Free Races option ([Free rules](#free-rules)).
- **Options** (IEX options screen, tab **Multiclasses**; all off by default, vanilla rules):
  `'IEX','Multiclass Weapon Proficiencies','1'` best of the parts; `'IEX','Multiclass Item Usability','1'` an item is
  usable if one part can use it; `'IEX','Multiclass Races','1'` every race takes every class (Free Races, see
  [Free rules](#free-rules)).
  `'IEX','Multiclass','0'` (Enable Multiclasses, restart needed) brings back the game's own class screens: no new
  character gets an IEX class, existing ones keep working (since 0.6.15). Environment variable `IEX_MULTICLASS=0`
  installs nothing, `1` turns everything on.
- **Mods that list classes** (0.6.15): a spell given to a set of classes with one opcode 326 effect per class (The
  Artisan's Kitpack: who may use each weapon type) is given to an IEX class when every part is on the list; with Multiclass
  Item Usability one part is enough, if the list also names one of the game's multiclasses. Opcodes 318, 319 and 324 still
  compare the class ID.
- **Dialogues** (0.6.12): when no reply of a dialogue state is valid, the IEX class is tested by its parts there (a
  Fighter/Sorcerer counts as FIGHTER, MAGE or FIGHTER_MAGE), so dialogues that only list the game's classes (Gaelan
  Bayle at the end of chapter 1) no longer end in "No valid replies or links". States with a valid reply are unchanged.
- **Class IDs**: 124 classes have a fixed ID; the others get a free ID the first time a game uses them (kept in the
  save). Scripts and mods should name the class: `IEX_Multiclass_IdOf("FIGHTER_PALADIN_MONK")`.
- Known limits: a Cleric/Sorcerer memorizes its priest spells in game (not at creation); a shaman part next to a
  wizard book gets its priest spells at the first level up; level drain does not lower thief skills.
- Lua: `IEX_Multiclass()`, `IEX_Multiclass_Classes()`, `IEX_Multiclass_SubClasses(id)`, `IEX_Multiclass_Assign(name)`,
  `IEX_Multiclass_IdOf(name)`, `IEX_Multiclass_NameOf(id)`, `IEX_Multiclass_SetOption(name, value)`.

Tested on Linux and on Windows under Wine.

## Free kits and free dual class

Two options of the multiclass module, **off by default**: IEX does not change the game's rules unless asked. IEX
options screen, tab **Multiclasses**, or `Baldur.lua`.

- **Free Kits** (`'IEX','Free Kits','1'`): every race may take every kit of its class, single classes and
  multiclasses alike. A gnome mage can stay a generalist or take any school; any race can be a Dwarven Defender. The alignment
  limits of kits stay.
- **Free Dual Class** (`'IEX','Free Dual Class','1'`): a human may dual-class from any base class into any base class
  (paladin, monk, bard, sorcerer and shaman too), and picks a kit for the new class with the **Kit** button of the
  dual-class screen. The vanilla rules stay: humans only, ability minimums, alignment, the old class frozen until the
  new one passes its level. Excluded, as for multiclasses: sorcerer with mage or bard, shaman with cleric, druid,
  paladin or ranger. A mage who becomes a bard, or a bard who becomes a mage, keeps the wizard book. Kits the vanilla
  game never lets dual-class (Dwarven Defender, Barbarian, Wild Mage, kits added by mods without a DUALCLAS row) can.

Tested on Linux and on Windows under Wine.

## Free rules

Options of the multiclass module, all **off by default**: IEX does not change the game's rules unless asked. IEX
options screen, tab **Multiclasses**, or `Baldur.lua`. They only lift the game's limits; no value is invented.

- **Free Races** (`'IEX','Multiclass Races','1'`): no race limit. Every race takes every class, kit and multiclass the
  game lists (humans included) and every race may dual-class. Requested by Endarire.
- **No Ability Minimums** (`'IEX','No Ability Minimums','1'`): no class, kit or race minimum at creation (any score
  from 3) and none to dual-class. Race maximums stay. Requested by megrimlock.
- **No Alignment Limits** (`'IEX','No Alignment Limits','1'`): every class and kit allows every alignment, at creation
  and when dual-classing. WeiDU component 5 "Free alignments" does the same in the game files (`ALIGNMNT.2DA`).
- **No Reputation Fall** (`'IEX','No Reputation Fall','1'`): low reputation no longer makes a paladin or ranger fall.
  Falls from the story (scripts, dialogs) are unchanged.
- **Fighter Multiclass Weapons** (`'IEX','Fighter Multiclass Weapons','1'`): a multiclass with a fighter part reaches
  the single-class fighter's weapon proficiency maximum (5 stars instead of 2). Fighting styles are unchanged: the
  game gives no class a third star there.
- **Extended Dual Class** (`'IEX','Extended Dual Class','1'`): a two-class creature (vanilla or IEX multiclass, or a
  dual-class) takes a third class, and a single class can dual-class into a two-class class (it becomes the IEX
  three-class class). Three classes at most. Each old class comes back on its own once the highest new class passes
  its level. The usual checks stay (level 2+, minimums, alignment, humans only) unless the options above lift them.
  Requested by Endarire. Known limits: into a two-class class, one spell panel at that level (the second spell class
  learns its spells at its next level) and no Kit button; the game's three-class multiclasses (Fighter/Mage/Thief,
  Fighter/Mage/Cleric) are not offered.

Tested on Linux and on Windows under Wine.

## Unlimited kits

The engine keeps the class abilities table (CLAB) of only 256 kits: a single-class kit on `KITLIST.2DA` row 257 or
higher crashes the game or gets no or wrong abilities at character creation, level-up, `AddKit` and dual-class.
With IEX, single-class kits work up to row 16383 (`KIT.IDS` 0x7FFF). True multiclass kits never had the limit.

- On by default (`kitLimit`), Windows and Linux. No save format change.
- `Baldur.lua` `SetPrivateProfileString('IEX','Unlimited Kits','0')` turns it off (restart needed; also on the
  Engine Fixes tab of the IEX options screen). Environment variable `IEX_KIT_LIMIT=0` for tests.
- Installing kits past row 256: WeiDU's own `ADD_KIT` refuses them (it expects GemRB or ToBEx, and stops at 1280).
  Kit mods use `IEX/lib/iex_kits.tpa` and Argent77's `ADD_KIT_EX` instead
  ([MOD_COMPAT.md](MOD_COMPAT.md#kit-mods-past-256-kits)). Kit mods that use `ADD_KIT` are not changed and keep
  working on rows up to 256.
- A save with such a kit still loads without IEX, but that character's next level-up, `AddKit` or dual-class has
  the engine bug again: mods using rows past 256 should require IEX.

Tested on Windows and Linux: character creation with kits on rows 257 and 301, level-up, `AddKit` to another kit
and back, save and reload, level-up after reload, dual-class (same result as a kit on row 249); with the feature off,
the same kits crash (row 257, Windows) or get no abilities. Not tested yet: level drain, EET.

## Unlimited fog-of-war viewers

Every party member and every clairvoyance-type viewer clears fog of war and sees creatures, however many there are.
The unmodded engine keeps only 15 viewers per area, and viewers past the 8th clear no fog. This matters for
big-party mods (tested with 17 party members) and fixes areas that never unload with more than 15 members.

- On by default. `IEX_Features.partyVision` is true when it is active.
- Bits of the visibility map that the engine or a mod sets for other uses are left alone.
- Turn it off (for tests): environment variable `IEX_NO_PARTY_VISION=1`.

## Object ids that never run out

The engine gives every game object (creatures, projectiles, effects on the ground...) an id and never reuses them.
After many hours in one session (about 30,000 objects created since the last load) it runs out, prints "Too many
objects!" and the game crashes when the next creature enters an area. IEX reuses free ids, so this never happens.

- On by default, single player only (multiplayer sessions keep the engine's ids).
- Turn it off (for tests): environment variable `IEX_OBJECT_IDS=0`.

## Engine fixes

Fixes for engine bugs that the EE Fixpack "Code fixes" thread on Gibberlings3 lists as fixed by EEex, written by IEX
from the bug descriptions. All are **on by default**, on Windows and Linux. Each fix checks the game's code first; if
the code differs (other build, another patch) that fix is left out and `IEX.log` lists it as not installed.

| Name | Fix |
|---|---|
| `op182EquippedItem` | Opcode 182 (apply EFF if item equipped) applies only when the item really is equipped (it applied almost always, and never for the amulet slot). |
| `weaponSpeed` | The WSPECIAL.2DA SPEED column is applied (High / Grand Mastery speed bonus), and ranged attacks use the launcher's weapon speed instead of the ammo's (always 0). |
| `splprotSigned` | SPLPROT.2DA compares stats as signed numbers (negative resistances no longer count as huge values). |
| `trapLimit` | TRAPLIMT.2DA cap respected exactly (it allowed one trap more). |
| `op33SaveVsDeath` | Opcode 33 with param2 = 3 changes save vs. death, not save vs. wands. |
| `immunityMessages` | Opcode 206 shows any string given in param1; the opcode 232 / 256 "cannot cast multiple instances" message shows. |
| `hpTableModifier` | HP tables: the static modifier is added when a die roll is set (1d6+2 rolled 1d6). |
| `simulacrumLevelDrain` | Opcode 236 (Simulacrum): the level drain uses the average level of dual- and multi-class creatures. |
| `negativeXPFeedback` | `AddXPObject()` with a negative value shows "The Party Has Lost Experience", as `AddExperienceParty`. |
| `xpFloor` | XP never goes below 0 (it wrapped to the maximum). |
| `eventTriggerObjects` | Event triggers with standard objects (`AttackedBy(PartySlot1,DEFAULT)`, `Heard(...)`) follow whoever the object names now, instead of locking on to one creature. Current EEex still has this bug. |

Since 0.4.1, also fixes found by IEX's own engine analysis (not in that thread):

| Name | Fix |
|---|---|
| `op183EffectLeak` | Opcode 183 (apply EFF if an item type is equipped) no longer leaks memory on every effect pass where no such item is equipped. (Opcode 182 had the same leak; `op182EquippedItem` covers it.) |
| `partyXPSigned` | Party XP with a negative value (`AddExperienceParty(-1000)`, XPLIST `P_` values...) takes XP away. It gave each member about 4.3 billion / members XP when 2 or more were alive. A loss is shared rounded toward zero (-1000 over 6 members: -166 each). |
| `op248MissingEff` | Opcode 248 (melee hit effect) with a missing EFF file and parameter 2 bit 2 no longer crashes. |
| `partyLevelSum` | The average party level no longer wraps when the members' levels add up past 255 (ARE spawn points, the NPC level chart on area load, `AddXP2DA`). |
| `twoDARows` | 2DA files with an indented row or a line of only spaces between rows load correctly (all rows kept; lines of spaces ignored). The engine wrote past its row arrays (crash, often later). Files without such lines load exactly as before. |
| `innateHealLoop` | Resting no longer freezes when a caster has 256 or more memorized innate abilities, or 256+ spells of one level (the rest heal counted them with a byte that wrapped to 0). Options screen: "Rest Heal Loop". Since 0.6.14, reported by Endarire. |
| `partyHealNullEffect` | Resting no longer crashes when a party member knows a spell none of whose abilities is usable at their caster level: that spell is skipped. Options screen: "Rest Heal Crash". Since 0.6.14 (SadoEE issue #43). |

Tested on Windows and Linux with each fix off and on: the opcode 182 / 183 leak (memory grew 35-135 MB a minute in
the test, flat with the fixes), `AddExperienceParty(-1000)` with 6 members, `AddXP2DA` with a party level sum of 300,
an indented 2DA list and an indented startup table (both crash without the fix), opcode 248 with a missing EFF
(crash without the fix). The spawn point and NPC level chart uses of the party level are patched but were not run in
a game.

Not done: the chargen kit list bug (a generalist school flagged unusable turns the "Mage" entry into a specialist).

Settings (defaults on; a change applies after a game restart):

| Setting | Effect |
|---|---|
| `'IEX','Engine Fixes'` | 0 turns every fix off. |
| `'IEX','Engine Fix <name>'` | 0 turns that one fix off, e.g. `SetPrivateProfileString('IEX','Engine Fix xpFloor','0')`. Names in the table above. |
| Options screen | **Engine Fixes** tab: a master switch and one toggle per fix. |
| `IEX_ENGINE_FIXES=0` / `1` (environment) | Sets the master switch, overriding `Baldur.lua`. |
| `IEX_ENGINE_FIXES_OFF=name,name` (environment) | Turns off the fixes named; when it is set, the per-fix `Baldur.lua` keys are ignored. |

`IEX.log` says `Engine fixes: on: ...; not installed: ...`.

Also in the Lua layer (always on):

- **UI text function alias**: UI mods made for 2.6 call `t()`, 2.7 renamed it `getUiString()`. IEX provides
  whichever is missing, so 2.6-era UI mods do not show empty labels on 2.7.
- **No crash from early messages**: a mod that displays a message before a game exists (start-up, main menu)
  crashed the engine. The text now goes to `IEX.log` instead.

## Protagonist Death option

What happens when the protagonist dies or is turned to stone. Options screen, **Engine Fixes** tab, or
`SetPrivateProfileString('IEX','Protagonist Death','<value>')`. Linux and Windows, since 0.6.15. Suggested by Endarire.

| Value | Effect |
|---|---|
| 0 Default | The rules of your install, unchanged. |
| 1 Never Ends | The protagonist's death or petrification does not end the game: raise or cure them to keep them. |
| 2 Always Ends | The game ends, even in areas flagged "Player1 death does not end the game". |

A change applies at once. The game still ends when the whole party is dead (Never Ends: dead or turned to stone) or when
a script ends it. As in the game, a flagged area prevents the whole-party game over too.

## Cast Warnings

Off by default. When a creature on screen starts casting a wizard or priest spell, the combat log shows
`Casting <spell>...` at the start of the casting animation. Linux and Windows, since 0.6.15. Requested by Endarire.

| Option (Feedback tab) | `Baldur.lua` key | Default | Shows |
|---|---|---|---|
| Cast Warnings | `'IEX','Cast Warnings'` | 0 | Wizard and priest spells, plus innate abilities that carry the name of one |
| Cast Warnings: All Innates | `'IEX','Cast Warnings All Innates'` | 0 | Every innate ability as well (needs Cast Warnings on) |

Both apply at once and cover every mod's spells. Spells that already write such a line (Tweaks Anthology's Explicit Cast
Warnings, OlvynSpells) are not shown twice; invisible casters are not shown. Not covered: spells cast from items, and
spells forced by scripts or cutscenes.

Details: [CAST_WARNINGS.md](https://github.com/sad0/IEX/blob/main/docs/CAST_WARNINGS.md).

## Unlimited summons

Since 0.6.4, Windows and Linux, both **off by default** (they change a game rule):

- **Unlimited Summons**: party summons (opcodes 67, 127 and 331: Animate Dead, Monster Summoning, Conjure Elemental...)
  are no longer stopped at the SUMMLIMT.2DA `NORMAL` limit (5 in the game, "You cannot summon any more creatures.").
- **Unlimited Celestial Summons**: more than one deva / planetar at a time (`CELESTIAL` row). Other summons still
  follow Unlimited Summons.

Enemies were never limited. Turn them on in the options screen (Engine Fixes tab), with Baldur.lua
`SetPrivateProfileString('IEX','Unlimited Summons','1')` / `SetPrivateProfileString('IEX','Unlimited Celestial Summons','1')`,
or the environment variables `IEX_UNLIMITED_SUMMONS=1` / `IEX_UNLIMITED_CELESTIAL_SUMMONS=1`. Lua:
`IEX_Features.unlimitedSummons` / `.unlimitedCelestialSummons`, `IEX_SummonLimit()`.

## Remove XP cap

Since 0.6.4, Windows and Linux, **off by default** (it changes a game rule). On, no class has an experience cap:
single classes, the game's multiclasses and IEX multiclasses alike. The result is the same as Tweaks Anthology's
"Remove XP cap", but done at run time: no table is written. A save's XP is not cut back on load. Levels still come
from XPLEVEL.2DA (40 levels in the game's table); for higher levels a mod must extend it. With Tweaks' component
installed the option adds nothing more.

Turn it on in the options screen (Engine Fixes tab), with Baldur.lua `SetPrivateProfileString('IEX','Remove XP Cap','1')`
or `IEX_REMOVE_XP_CAP=1`. Lua: `IEX_Features.removeXPCap`, `IEX_XPCap()`.

## Extra spell levels

Since 0.6.4, Windows and Linux, **off by default**: Baldur.lua `SetPrivateProfileString('IEX','Extra Spell Levels','1')`.
For mods: IEX adds no spells. Wizard levels 10+ and priest levels 8+ are kept for each creature and in saves; the
books show them, memorize and unmemorize; resting refills them; their spells are cast from the action bar and, since 0.6.15, from Bubb's Spell Menu. **A save in
which a creature uses these levels needs IEX.** Modders: [MODDERS.md](MODDERS.md#extra-spell-levels-wizard-10-priest-8).

Since 0.6.5 these are real spell levels: scrolls (opcode 147), `AddSpecialAbility` and WeiDU `ADD_KNOWN_SPELL` learn a
spell of level 10+ / 8+ on its own level; priests learn their class spells of these levels, sorcerers and shamans pick
them at level-up; the spell level protections (op102 / op199 / op200 / op201 / op259) stop them at their own level;
SPWI / SPPR spells of level 10+ get spell numbers (SPWI1001 = 21001). The books of LeUI and Infinity UI++ show them too.

- **HLA spells on a level of their own** (WeiDU group "HLA spells: level and slots", not installed by default): high
  level ability spells picked at level-up go to wizard level 10 / priest level 8, and their SPL header says that level.
  Component 7: slots continue the class tables; component 8: one slot for each HLA spell picked; component 15 (since
  0.6.5): a repeatable HLA "Epic Spell Slot" (up to 5 picks, full casters and their multiclasses) gives one slot of
  wizard 10 / priest 8 per pick. HLA spells picked before the install stay on levels 9 / 7.
- **Spell slot progression** (WeiDU group "Spell slot progression (full casters)", components 9-14, since 0.6.5, not
  installed by default): the slot tables of wizards, sorcerers, dragon disciples, clerics, druids and shamans go on past
  wizard 9 / priest 7, each new level following the table's own pace. Choose how far: as far as the tables go, wizard
  10, 12, 15, 20 (priest 8, 10, 13, 18), or type a level. Turns Extra Spell Levels on.
- **Spell Book Arrows** (Baldur.lua `SetPrivateProfileString('IEX','Spell Book Arrows','1')`, off by default): the
  level tabs give way to a "Spell level X" label between arrows, so a book can show any number of levels.

Idea from twicetested.444.

## Customizable action bar

Since 0.6.4, Windows and Linux, **off by default**: Options > Multiclasses > Customizable Action Bar, or Baldur.lua
`SetPrivateProfileString('IEX','Custom Action Bar','1')`. Any class.

- **Shift + right click** on one of the six buttons after Talk (the two quick weapons and the four class buttons) puts
  the next button of the character's own set there, **Ctrl + right click** the previous one.
- **Shift or Ctrl + right click on Talk** puts the character's bar back to its default.
- The set: the buttons of the character's own bar, the class buttons it has elsewhere (Thieving of the game's
  Cleric/Thief, the extra buttons of an IEX class), the quick spells of a caster, the quick weapons. A character never
  gets a button its class does not have: the game's rules do not change.
- Kept per character, saved with the game.

IEX multiclasses with more class buttons than slots (Cleric/Mage/Thief, Thief/Bard, Paladin/Thief... 26 classes)
keep all of them even with the option off: as on the game's Cleric/Thief bar, Thieving gives way and goes to quick
item slot 3.

## BG Pathfinding Redux, native

BG Pathfinding Redux (by Zach Hopkins) lets party members and other allies walk through one another; walls, doors,
neutrals and enemies still block. Its own runtime needs EEex's assembly API, so IEX runs its movement rule natively
instead (Windows and Linux). The mod's other optional features (attack spacing, gentle settle, visual route
preference, enemy cooperation, overlap escape, its F3-F6 keys) are not native yet.

| Setting | Default |
|---|---|
| `'IEX','Pathfinding Redux'` | On when the mod is installed. Options screen: Movement tab, "Allied Pass-Through". |
| `bg-redux-movement.ini` `[Movement] OutOfCombatOnly` | The mod's own setting: allies block one another during combat. Options screen: "Only Outside Combat". |
| Left Ctrl + Left Shift + F1 / F2 | As in the mod: allied passage on/off for the session / out-of-combat-only mode (saved). |

## EEex player modules

EEex's optional modules, switched on in `EEex.ini` (`[<Name> Module] Enable=1`, read at game start) or in the
options screen's Modules tab:

| Module | What it does |
|---|---|
| Empty Container | Empty containers get a gray highlight. |
| Time Step | A key (D) advances a paused game by one tick; held half a second, time flows. |
| Timer | Bars next to the party portraits: modal action (red), contingency (green), spell / item cooldown (cyan). |
| Effect Menu | Hold a key (Left Shift) over a creature to list the spells affecting it. |
| Attack Info | To-hit chances of the selected party against the creature under the attack cursor (Left Alt: the reverse), as the game rolls them (same calculation as `EEex.GetWeaponHitChance`); "Immune" when the target is immune to the weapon. |
| Scale | A custom UI size: "Module: Scale" tab, "Custom UI Scale" and "UI Size (%)" (0 = the game's scaled UI, 768 pixels high; 100 = one UI pixel per screen pixel). Infinity UI++'s UI zoom setting uses it. |
| Hotkey | Spell and portrait hotkeys with key sequences and Ctrl / Shift / Alt, one line each in `override/B3Hotkey.lua` (installed with commented examples): `B3Hotkey_Cast(keys, spell [, secondSpell])`, `B3Hotkey_SelectPortrait(keys, portrait [, keepSelection])`, `B3Hotkey_Run(keys, fn)`. |
| Invisibility | While a selected party member sees invisible creatures (opcode 193), invisible creatures can be picked with the cursor and show their selection circle and health bar (still not drawn). |

A module is also on when its line in `override/EEex_Modules.lua` says true (IEX installs the file, all off, when
there is none; Infinity UI++ and Bubb's IUI turn Scale on, High Power turns Invisibility on). Since IEX 0.6.11.

## Concentration checks from Lua

Mods that set `CONCENTR.2DA` to `EEex-LuaFunction=<function>` (Tactics Remix #60, Tweaks Anthology #2690) get their
function called when a caster is hit, as under EEex. The function gets `damageData.damageTaken` and
`damageData.targetSprite`; `effect` and `sourceSprite` are not passed yet.

## Skip intro movies

Skips the movies the game plays at start (logos, intro) and shows the main menu at once. Movies later in the game
still play.

| Setting | Default |
|---|---|
| `'IEX','Skip Intro Movies'` | 0. 1 skips them. Not in the options screen. Environment variable `IEX_SKIP_INTRO=1` does the same. |

## LuaJIT mode libraries

IEX keeps the game's own Lua 5.2. Mods that need EEex's LuaJIT mode (BuffBot, EEex Remote Console) get what they use
from it: the `io` and `os` libraries, `loadstring`, `unpack`, `coroutine` and `io.popen`. LuaJIT's `bit` library
(signed 32-bit results) is always there, whatever the setting below (since IEX 0.6.11). On Linux,
`io.popen('dir /b "<folder>\<pattern>"')` (a Windows command some mods use to list files) returns the same listing.

| Setting | Default |
|---|---|
| `InfinityLoader.ini` `[General] LuaPatchMode` | `INTERNAL`. `EXTERNAL` or `REPLACE_INTERNAL_WITH_EXTERNAL` gives mods these libraries. IEX component 2 sets it. |
| `InfinityLoader.ini` `[General] LogFile` | empty. A file name in the game folder gets a copy of every Lua `print()` line. |

## IEX options screen

IEX has the options screen EEex mods register their tabs in (`EEex_Options_*`), with EEex's layout.

- Open it with the **IEX Options** button in the game's Options menu (with Infinity UI++: in its options column), or
  with the **`\`** key. Values apply at once; a few say "(applies after a restart)".
- IEX's own tabs: **Miscellaneous Keybinds** (the open key, a key that shows key codes), **Modules** (EEex.ini
  modules), **Uncap FPS** (frame rate and game speed, above), **Movement** (Pathfinding Redux, shown when it is
  available), **Engine Fixes** (master switch and one toggle per [engine fix](#engine-fixes), restart required;
  [Protagonist Death](#protagonist-death-option)), **Feedback** ([Cast Warnings](#cast-warnings)).
  Mods add their own tabs.

## Use Any Item options

Two options for opcode 302 (Use Any Item), both off by default, Linux and Windows (Engine Fixes tab of the options
screen, or Baldur.lua):
- **NPC Gear** (`'Use Any Item NPC Gear'`): a character with opcode 302 may also equip the items ITEM_USE.2DA reserves
  to one companion (Keldorn's armor and sword, Valygar's katana...). Suggested by Endarire.
- **Item Type Filter** (`'Use Any Item Type Filter'`, for mods): opcode 302 with parameter 1 = an ITM item type
  (2 = armor, 20 = long sword...) lets the creature use items of that type only; parameter 1 = 0 is unchanged.
  Suggested by Sopa_Nova.

WeiDU component "Companions' bound items can be removed and moved" (not installed by default): Boo, Edwin's amulet,
Nalia's ring, M'Khiin's gear... can be taken out, moved and given to others. Suggested by Endarire.

Details: [USE_ANY_ITEM.md](https://github.com/sad0/IEX/blob/main/docs/USE_ANY_ITEM.md).

## Settings reference

`Baldur.lua` keys (`SetPrivateProfileString('<section>','<key>','<value>')`):

| Section | Key | Default | Feature |
|---|---|---|---|
| IEX | Frame Rate | 0 | [Frame rate](#smooth-frame-rate-and-frame-interpolation) |
| IEX | Frame Interpolation | 1 | Frame rate |
| IEX | Keep Game Speed | 1 | Frame rate |
| IEX | Show FPS | 0 | Frame rate |
| IEX | Lua GC Pause | 400 | Frame rate |
| IEX | AI Speed | 30 | Frame rate |
| IEX | HD Area Tiles | 1 | [HD area tiles](#hd-area-tiles) |
| IEX | Skip Intro Movies | 0 | [Skip intro movies](#skip-intro-movies) |
| IEX | Pathfinding Redux | on if the mod is installed | [Pathfinding Redux](#bg-pathfinding-redux-native) |
| IEX | Options Key | `\` | [Options screen](#iex-options-screen) |
| IEX | Keycode Output Key | `` ` `` | Options screen |
| IEX | Engine Fixes | 1 | [Engine fixes](#engine-fixes) |
| IEX | Engine Fix `<name>` | 1 | Engine fixes (one key per fix) |
| IEX | Protagonist Death | 0 | [Protagonist Death option](#protagonist-death-option) |
| IEX | Cast Warnings | 0 | [Cast Warnings](#cast-warnings) |
| IEX | Cast Warnings All Innates | 0 | [Cast Warnings](#cast-warnings) |
| IEX | Unlimited Kits | 1 | [Unlimited kits](#unlimited-kits) |
| IEX | Cumulative Caster Level | 0 | [Cumulative caster level](#cumulative-caster-level) |
| IEX | Unlimited Summons | 0 | [Unlimited summons](#unlimited-summons) |
| IEX | Unlimited Celestial Summons | 0 | [Unlimited summons](#unlimited-summons) |
| IEX | Remove XP Cap | 0 | [Remove XP cap](#remove-xp-cap) |
| IEX | Custom Action Bar | 0 | [Customizable action bar](#customizable-action-bar) |
| IEX | Use Any Item NPC Gear | 0 | [Use Any Item options](#use-any-item-options) |
| IEX | Use Any Item Type Filter | 0 | [Use Any Item options](#use-any-item-options) |
| IEX | Multiclass | 1 | [Multiclasses](#multiclasses) (needs WeiDU component 4) |
| IEX | Multiclass Weapon Proficiencies | 0 | Multiclasses |
| IEX | Multiclass Item Usability | 0 | Multiclasses |
| IEX | Multiclass Races | 0 | Multiclasses |
| IEX | Free Kits | 0 | [Free kits](#free-kits-and-free-dual-class) |
| IEX | Free Dual Class | 0 | [Free dual class](#free-kits-and-free-dual-class) |
| IEX | No Ability Minimums | 0 | [Free rules](#free-rules) |
| IEX | No Alignment Limits | 0 | [Free rules](#free-rules) |
| IEX | No Reputation Fall | 0 | [Free rules](#free-rules) |
| IEX | Fighter Multiclass Weapons | 0 | [Free rules](#free-rules) |
| IEX | Extended Dual Class | 0 | [Free rules](#free-rules) |
| EEex | Uncap FPS | 1 | Frame rate |
| EEex | VSync Enabled | 1 | Frame rate |
| EEex | Uncap FPS Limit Enabled | 0 | Frame rate |
| EEex | Uncap FPS Limit | 144 | Frame rate |
| EEex | Uncap FPS Busy Wait Threshold | 1 | Frame rate |
| EEex | Uncap FPS Fullscreen VRR | 0 | stored only |

Other files: `EEex.ini` (module switches), `InfinityLoader.ini` (Lua libraries, log file), `bg-redux-movement.ini`
(Pathfinding Redux).

Environment variables (for testing; set them before starting the game):

| Variable | Effect |
|---|---|
| `IEX_SKIP_INTRO=1` | Skip the intro movies. |
| `IEX_NO_PARTY_VISION=1` | Engine fog of war (15 viewers). |
| `IEX_OBJECT_IDS=0` | Engine object ids. |
| `IEX_PATHFINDING=0` / `1` | Pathfinding Redux off / on for this run. |
| `IEX_NO_PATHFINDING=1` | Pathfinding Redux hooks not installed. |
| `IEX_ENGINE_FIXES=0` / `1` | [Engine fixes](#engine-fixes) master switch (overrides `Baldur.lua`). |
| `IEX_KIT_LIMIT=0` / `1` | [Unlimited kits](#unlimited-kits) off / on (overrides `Baldur.lua`). |
| `IEX_CUMULATIVE_CASTER_LEVEL=0` / `1` | [Cumulative caster level](#cumulative-caster-level) off / on (overrides `Baldur.lua`). |
| `IEX_MULTICLASS=0` / `1` | [Multiclasses](#multiclasses) not installed at all / fully on (overrides `Baldur.lua`). |
| `IEX_ENGINE_FIXES_OFF=name,name` | The engine fixes named off (the per-fix `Baldur.lua` keys are then ignored). |
