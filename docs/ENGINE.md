# Engine breakdown: Ultima II (MS-DOS, 1983 Sierra version as reissued by Origin in 1989)

How the program ULTIMAII.EXE works as a piece of software: the build and the image, boot, the
loops and their timing, memory, the map window and the 3D view, keyboard, sound, files, talk,
monster movement and the random numbers. The source is the hand-written 8086 assembly in
`src/*.ASM`, 19 MASM modules that rebuild ULTIMAII.EXE byte for byte ([../README.md](../README.md),
[HANDOFF.md](HANDOFF.md)). The rules of the game (formulas, odds, prices, quests) are in
[MECHANICS.md](MECHANICS.md) and are linked, not repeated. The bugs are in [FINDINGS.md](FINDINGS.md),
the naming rules in [NAMING.md](NAMING.md), and the module table, memory map and toolchain notes in
[HANDOFF.md](HANDOFF.md).

**Nothing in this document was checked in the running game**, beyond what HANDOFF.md says was
played: the relocated builds (title, demonstration, character generation and save, loading,
world map, walking, status screen; HANDOFF "Headline") and the findings it lists as tried in
DOSBox (HANDOFF "Next steps" 2, the items marked **Checked in play** in FINDINGS.md). Everything
else is read from the source.

Conventions:
- A citation is `MODULE.ASM` `Routine`, with the original address from the routine's `;@addr`
  tag where it helps (`TEXTIO.ASM` `PrintInline` @4FDF). `python3 tools/syms.py NAME|ADDR` maps one
  to the other. A data address is a DS offset written `D:0036`.
- **(inferred)** marks a conclusion drawn from the code but not stated in it or in the repository's
  docs. **(outside knowledge)** marks a claim that rests on facts outside this repository; it is rare.
- `c/*.c` is a reading aid: the same code read as C, one file per module, not byte-matching and
  never run against the game ([../c/README.md](../c/README.md)). Where it and the assembly differ,
  the assembly is right. MECHANICS.md's **(tested)** claims were run in the C harness `c/test/`, not
  in ULTIMAII.EXE (MECHANICS 17.1).
- Hex numbers end in `h` or are written with four digits, as in the source.

---

## 1. Program structure & build

### Build chain

| step | tool | what it does | evidence |
|---|---|---|---|
| assemble | MASM 4.00 (MASM 3.00 gives the same file) | one object per module of `src/u2.lnk` | [../README.md](../README.md) "Toolchain", `tools/build.py` |
| link | Microsoft LINK 3.05 (2.40 and 3.00 give the same file) | one EXE, CS:IP 0000:0100, SS:SP 0000:0000, "no STACK segment" warning | HANDOFF "Toolchain" |
| post-link | `tools/postlink.py` | appends the envelope remains copied from the GOG file, sets SS:SP, CS:IP, checksum and moves the relocation table | `tools/postlink.py` docstring, HANDOFF "The envelope" |
| compare | `tools/build.py` | sha1 of the whole file against the GOG release | `tools/build.py` docstring |

The DOS tools run in headless DOSBox (`tools/dos.py`). The repository holds neither the game nor
the tools, and never the envelope bytes (HANDOFF "The envelope").

### Segments and modules

Every module declares the same three things: an empty `CODE SEGMENT BYTE PUBLIC` (so that CODE
links first), a `DATA SEGMENT PARA PUBLIC` holding its data EXTRNs (or, in U2DATA, the data
itself) and `CGROUP GROUP CODE, DATA` (HANDOFF "Conventions"). BYTE alignment makes the 18 code
pieces join without gaps; LINK pads 740B-7410 so that DATA starts on a paragraph. There is one
code segment and one data segment, so all calls and jumps are near. The only far transfer is the
envelope stub's RETF into the program (below).

The link order is [../src/u2.lnk](../src/u2.lnk):

| # | module | original addresses | role |
|---|---|---|---|
| 1 | `START.ASM` | 0100-0730 | entry `ProgramEntry` (`ORG 100h`), title, demonstration, menu, delay loops |
| 2 | `MAIN.ASM` | 0730-0E70 | command jump table, `GameStart`, `MainLoop`, end of turn, outdoor monsters, spawning |
| 3 | `EVENTS.ASM` | 0E70-154E | monster spells, town turn, dungeon turn, dungeon cell access |
| 4 | `SHOPS.ASM` | 154E-2028 | shop dispatcher and the eight shops, talk/string printers |
| 5 | `INPUT.ASM` | 2028-2290 | digit and money entry, `CalcPrice`, monster stepping |
| 6 | `LOAD.ASM` | 2290-2362 | map, monster and talk loading, `SaveGame` |
| 7 | `MOVE.ASM` | 2362-26F9 | `ReadDirection`, `CheckStep` (terrain and transport rules), time door entry |
| 8 | `DUNGEON.ASM` | 26F9-2B65 | `MoveTimeDoor`, `DungeonLoop`, helm overview map |
| 9 | `CMDAL.ASM` | 2B65-3B92 | commands A-L |
| 10 | `CMDMZ.ASM` | 3B92-48CD | commands M-Z, the Ztats screen |
| 11 | `SCREEN.ASM` | 48CD-4C60 | CGA tables, mode switches, tiles, pixels, blocks |
| 12 | `TEXTIO.ASM` | 4C60-5400 | name table, keyboard, text, numbers, `Random`, `ReadWriteFile` |
| 13 | `CHARGEN.ASM` | 5400-5AB1 | character creation |
| 14 | `MAPVIEW.ASM` | 5AB1-5C90 | `UpdateMapView`, the map window and its caches |
| 15 | `SOUND.ASM` | 5C90-6000 | PC speaker |
| 16 | `VIEW3D.ASM` | 6000-6999 | the 3D view and line drawing |
| 17 | `SPACE.ASM` | 6999-7242 | space flight |
| 18 | `ENDGAME.ASM` | 7242-740B | space speaker helpers, Minax's death and the end |
| 19 | `U2DATA.ASM` | (7410-8AC0) | the DATA segment |

The module boundaries were chosen with `tools/cuts.py`: no 8-bit branch may cross one, because
MASM has no 8-bit external reference (HANDOFF "Conventions"). The names say what a quick read
shows; some modules hold unrelated pieces that only sat together in the original (`DUNGEON.ASM`
and `ENDGAME.ASM` say so in their headers; half of `INPUT.ASM` is monster movement).

### The image and the envelope

| image range | what |
|---|---|
| 0000-0100 | zeros from `ORG 100h` |
| 0100-740B | code, entry `ProgramEntry` @0100 |
| 7410-8AC0 | DATA, 16B0h initialised bytes; `mov ax, DATA` @0100 is the only relocation |
| 8AC0-8AE0 | envelope stub, header CS:IP 08AC:0000: SS = load segment, SP = 0, RETF to load:0100 |
| 8AE0-8FE0 | envelope tail, 500h bytes |

(HANDOFF "The executable".) The tail matches that of Ultima I's ULTIMA.EXE: the first 20Eh bytes
are the same content XOR a per-EXE key, the rest to 2F7h identical, then zeros. Both are remains of
a removed 1989 protection or loader envelope; the encrypted bytes were not decrypted. The
envelope also moved ULTIMAII's relocation table from LINK's 001E to 001C (HANDOFF "The envelope";
`tools/postlink.py`). Header: min alloc 0000, max FFFF, checksum EA36 (invalid as a sum).

The envelope bytes are loaded with the image. They lie at DS:16B0-1BD0, inside the BSS and the
start of the map buffer, which the program overwrites when it loads a map **(inferred** from the
image table and the DS map in section 4**)**.

### The source as a relocatable listing

`tools/gen.py` generated the source from the EXE; it is now edited by hand. Every address is a
symbol, every code line keeps its `;@addr` tag, and `tools/shift.py` builds with code or data
moved and checks that only addresses changed (HANDOFF "Headline"). One instruction stays as `db`
(5D31, `cmp bx,0FFFFh` in a long form MASM cannot produce). The assembler fingerprints (the
`EB xx 90` forward jumps, 16-bit displacements for named variables, a `2E` prefix kept on three
`lea` instructions) are in HANDOFF "Assembler fingerprints". Section 13 notes one assumption of
the code that relocation can break.

---

## 2. Boot & initialization

### From DOS to `ProgramEntry`

1. DOS loads the image after the PSP and enters the envelope stub at 08AC:0000 with SS:SP from the
   header, 09FE:0064 (HANDOFF "The executable").
2. The stub sets SS to the load segment and SP to 0, and RETFs to load:0100 (HANDOFF). The `ORG 100h`
   zeros make offset 0100 of the code segment `ProgramEntry`.

### `START.ASM` `ProgramEntry` (@0100)

| step | code | what it does |
|---|---|---|
| 1 | `mov ax, DATA` / `mov ds, ax` | DS = DATA (load + 0741h at run time, HANDOFF) |
| 2 | `add ax, STACK_PARA` / `mov ss, ax` / `mov sp, 100h` | SS = DS + 0310h (`STACK_PARA` = paragraphs of data, BSS and buffers, `U2DATA.ASM`), SP = 100h: a 256-byte stack at DS:3100-31FF |
| 3 | `mov al, es:[6Ch]` with ES = 40h | low byte of the BIOS tick count, copied into all six bytes `RandSeed`..`RandSeed5`, then `RandSeed` and `RandSeed1` incremented (section 14) |
| 4 | `SetTextMode` | BIOS mode 1, 40x25 text |
| 5 | `DemoSeen = 0` | the demonstration has not been seen |
| 6 | `SetDefaultSpeed`, `CalcDelayTbl` | `SpeedSetting = 00FFh`, delay table from it (section 3) |

There is no hardware detection: no CPU, memory, video adapter or DOS version check. The program
assumes a CGA (mode 4 and the B800/BA00 segments are hard-coded, `SCREEN.ASM`).

### Title, demonstration, menu

- `TitleScreen` (@013E): two text screens ("ORIGIN PROUDLY PRESENTS", "PART ][ ..."), each held by
  `TitleWait`, then the 16 KB picture PICDRA read straight into video memory (section 9) and held by
  `TitleWait` plus a fixed busy loop (`Title_DragonHold`). If the demonstration was seen
  (`DemoSeen <> 0`) it runs again; otherwise the menu.
- `MainMenu` (@0242): text menu, D / P / C. Any other key redraws it.
- `DemoShow` (@03AF): five pictures (PICOUT, PICTWN, PICDNG, PICSPA, PICMIN) with two caption rows
  each, then `jmp TitleScreen`. A sixth scene, PICCAS, is jumped over (dead bytes @04A9).
- `TitleWait`/`DemoWait` (@0688/@068F) poll the keyboard 6000h or A000h times through
  `WaitForEscape` (@0696). On Escape it pops its own return address and jumps to `MainMenu`, so
  the caller's return address stays on the stack. `MainMenu` never resets SP; the START comment
  estimates ~120 such escapes before the 256-byte stack runs out (FINDINGS "Escape during a
  title/demo wait").

### Leaving the menu

- **P**: `MAIN.ASM` `GameStart` (@0764) reads PLAYER (100h bytes; an empty name byte prints "NO
  CHARACTER ON DISK" and retries on Escape forever), recomputes the delay table from the saved
  `SpeedSetting` (0 means unset: `SetDefaultSpeed`), reads MONSTERS (800h bytes) into the monster
  shape buffer, loads the map and monster files of the saved place (`LoadMapAndMonsters`), switches
  to CGA, puts the player on foot (`PlayerTile = 78h + 2 * class`) at `SurfaceX`/`SurfaceY`, clears
  the four timers, writes a parked rocket back into the map, invalidates the tile caches, draws the
  map window and the status lines, and falls into `MainLoop`. It never returns. The rules side is
  MECHANICS 1.1.
- **C**: `CHARGEN.ASM` `CreateCharacter` (@5400) reads PLAYER; a non-blank record prints "NOT A
  BLANK PLAYER DISK" and hangs (`jmp $`). Otherwise the sketch, then PLAYER is written and the
  program restarts with `call ProgramEntry` (@5A61 per START's header), which reseeds the
  generator and resets SS:SP.

**Shutdown.** There is none. No code path calls DOS to terminate: death (`PlayerDies` @0C62
ends in `PlayerDies_Hang` @0C9A), the sun, exploding in space (`Space_Hang` @6A77), character
creation's refusal and the end of the game (`MinaxDead`, a scroll that never ends) all loop
forever. Q)uit saves and goes on playing (`CMDMZ.ASM` `CmdQuit`). The player leaves by rebooting
**(inferred** from the absence of any `int 21h` function 4Ch or `int 20h` in `src/`**)**.

---

## 3. Main loop & timing

### Loop structure

```
ProgramEntry -> TitleScreen <-> DemoShow
                     |
                  MainMenu --C--> CreateCharacter --call ProgramEntry (restart)
                     |
                     P
                     v
                 GameStart
                     v
   +------------> MainLoop (SP := 100h) ---- MapType >= 4 ----> DungeonLoop
   |                 | key                                          | key
   |                 v                                              v
   |      arrows: CheckStep (MOVE)                  ADVANCE / TURN / RETREAT / PASS
   |      space: pass                               letters: DispatchCommand
   |      A-Z: DispatchCommand -> CmdJumpTbl                         |
   |                 |                                               |
   |                 v           jmp EndCommand / EndCommandBeep     v
   |             EndCommand: by MapType
   |       0: OutdoorMonsters -> SpawnMonster -> EndTurn ------------+
   |     1-3: TownTurnVillage/Towne/Castle (EVENTS) -> EndTurn ------+
   |     4-5: DungeonTurnTower/Dungeon (EVENTS) -> DungeonTurn_End --+
   +-----------------------------------------------------------------+
```

The whole game is one chain of jumps, not of calls. Every command handler ends with
`jmp EndCommand` or `jmp EndCommandBeep` (about 130 places, `MAIN.ASM` header), the monster
loops jump on to `EndTurn` or straight to `MainLoop`, and `MainLoop` resets SP to 100h on every
pass (@0870), "forget any pending returns". So a handler may leave stray return addresses on the
stack; the next turn discards them. `MOVE.ASM` `LeaveToSurface` relies on that explicitly (its
header), and `ReadDirection`, `PayPrice` and `SpendAttrPoints` drop their caller's return address
to abort a command.

### One surface or town turn

```
MainLoop          SP := 100h; MapType >= 4 -> DungeonLoop
                  "CMD: "; AnimateWater x4, AnimateForceField
                  asleep: 20 'Z's with a busy loop, turn lost -> EndCommand
MainLoop_WaitKey  SpeedDelay(entry 0); ReadKey
                  every 256 polls: plane engine sound (PlayerTile = 26h), UpdateMapView, animate
                  after 40h x 256 polls: "PASS"
key               space: pass (0.10 food); arrow: move, CheckStep, undo if refused;
                  A-Z: DispatchCommand; else IllegalCommand
EndCommand        CR; Temp20/Temp21/Temp22 := 0 (attacks, hits, damage of this turn)
monsters          OutdoorMonsters (slots 1Fh..1) + SpawnMonster, or the town loop (1Fh..0)
EndTurn           UpdateMapView; per attack a sound, per hit XorPlayerMark/PlayHurtSound/XorPlayerMark;
                  hit points -= the turn's damage; DrawStatusLines; MoveTimeDoor (surface);
                  count down LegsParalyzed, ArmsParalyzed, SleepTurns, TimeStopTurns -> MainLoop
```

(`MAIN.ASM` `MainLoop` @086F, `EndCommand` @0A33, `EndTurn` @0BAF.) MECHANICS 1.2 has the rules of
the turn: what costs food, how damage is reduced, which commands cost a turn.

### Command dispatch

`DispatchCommand` (@09FB) checks 'A'..'Z', computes `(key - 'A') * 2` with the 6502 SEC/SBC idiom
(`stc; cmc; sbb al, 41h`), loads the handler from `CmdJumpTbl` (@0730, 26 words in CS) and does
`jmp bx` (@0A2E), the only indirect branch in the program (HANDOFF "Code character"). Everything
else falls to `INPUT.ASM` `IllegalCommand`, which still ends the turn. `DungeonLoop` enters the same
dispatcher at @285E, so the letter commands are shared by all places; each handler tests `MapType`
itself (for example `CmdAttack` branches to `Attack_Dungeon` for `MapType >= 4`).

### The dungeon and tower loop

`DUNGEON.ASM` `DungeonLoop` (@27C0) replaces the key part of `MainLoop` underground: sleep (20 'Z's,
one sleep turn less), else "CMD: " and a key wait with a time-out, then the arrows as ADVANCE /
TURN LEFT / TURN RIGHT / RETREAT, space as PASS, anything else to `DispatchCommand`. The monsters'
half is `EVENTS.ASM` `DungeonTurnTower`/`DungeonTurnDungeon`, which ends at `DungeonTurn_End`
(@1291): torch, `UpdateDungeonView`, 0.10 food (`EatFood`), status lines, `jmp MainLoop`. It does
**not** go through `EndTurn`, so the paralysis and time-stop timers do not count down underground
(FINDINGS "Game mechanics"; MECHANICS 1.2).

### Other loops

| loop | where | ends |
|---|---|---|
| plane flight | `CMDAL.ASM` `Launch_Plane`: one square per frame until 'L' lands | the whole flight is one command (MECHANICS 1.3) |
| space | `SPACE.ASM` `SpaceCmdLoop` (@6A79): stars animate until a key; H, L, arrows | `SpaceCmdLand` returns to `CmdLaunch` |
| rocket landing | `CmdLaunch` after `SpaceFlight`: the landing spot scrolls until a key | grass lands, anything else kills |
| Ztats | `CMDMZ.ASM` `CmdZtats`: text mode, wait for a key, back to CGA | ends the turn |
| shops | `SHOPS.ASM`: digit and Y/N prompts | `jmp EndCommand` |
| end of game | `ENDGAME.ASM` `MinaxDead`: scroll over a wrapping map | never |

### What drives time

**Key presses, plus poll-count time-outs.** There is no timer interrupt handler and no clock. The
game never reads the BIOS tick after start-up: the only tick read in live code is the direct read
of 0040:006C in `ProgramEntry`; `int 1Ah` occurs only in the dead calibration bytes @06B3 (decoded
in `START.ASM`). A turn passes on a key or when a poll counter runs out:

| wait | polls before "PASS" | where |
|---|---|---|
| map command prompt | 40h x 256 (`Temp21`/`Temp22` from 00h/C0h) | `MainLoop_WaitKey` |
| dungeon command prompt | 255 then 65536 (16-bit DI where the 6502 had 8-bit Y) | `Dungeon_ReadCmd` (FINDINGS) |
| direction prompt | 65536, then "PASS" and a beep | `MOVE.ASM` `ReadDirection` @2362 |
| title / demonstration | 6000h / A000h | `TitleWait`, `DemoWait` |

How long a poll takes depends on the CPU and on the delay table, so all of these time-outs are
CPU-speed dependent.

### CPU-speed delays and the dead calibration

`START.ASM` `SpeedDelay` (@0711) runs `DelayTbl[bx]` times a 12-iteration busy loop. `CalcDelayTbl`
(@06ED) fills the 20 words of `DelayTbl` (D:0580) as

```
DelayTbl[i] = (SpeedSetting - SpeedMin) * DelayFactorTbl[i] / SpeedMin,  or 0 if SpeedSetting < SpeedMin
```

with `SpeedMin = 068Ah` (D:0554) and the factors at `DelayFactorTbl` (D:0558; 0006, 02DE, 2000,
0500, 0003, 0003, 0003, ... for entries 0-6). Entry 6 is `ToneDelay` (D:058C), the unit of every
sound's duration (section 8). `SpeedSetting` is a word inside the PLAYER record (D:0074), so the
speed is saved (FINDINGS "Game mechanics").

The 1983 program measured the CPU: the dead bytes at 06B3 (decoded in the `START.ASM` comment)
waited for a BIOS tick, then counted loops of 100 `dec ax` into `SpeedSetting` until 20 ticks
(about 1.1 s) had passed. The 1989 release put `SetDefaultSpeed` over its head (@06AC:
`mov word ptr SpeedSetting, 0FFh; ret`) (HANDOFF "Code character", FINDINGS "The 1989 patches").
Since 00FFh is below `SpeedMin`, **every entry of the delay table is 0 by default**: the
speed-scaled delays vanish and only raw busy loops remain, so the game runs as fast as the CPU
lets it. Ctrl-Left / Ctrl-Right change `SpeedSetting` by 200h within `SpeedMin`..3A00h and
recompute the table (`TEXTIO.ASM` `ReadKey` @4F89-4FB3). Ctrl-Right from the default wraps to FEFFh
and makes `CalcDelayTbl`'s `div` overflow: the game hangs (FINDINGS, checked in play).

Raw busy loops that no setting scales: the title dragon's hold (`Title_DragonHold`, 5 x 2C00h),
the sleep 'Z's (`MainLoop_SleepDelay`, `Dungeon_SleepDelay`), the horse step's 255 x 32 loop
(`HorseStep_Delay` @2560, plus a `SpeedDelay`), the star field's frame wait (`StarMode * 16`
turns, `SPACE.ASM` `MoveStars`) and the sound durations at `ToneDelay = 0`. HANDOFF's `play.py`
uses GOG's DOSBox settings (CGA, 500 cycles), which is what keeps these usable on a modern host
**(inferred)**.

---

## 4. Core data structures & memory layout

### DS map

DS = load + 0741h, SS = DS + 0310h, SP = 0100h (HANDOFF). The offsets below were counted from the
`db`/`dw` lines of `U2DATA.ASM`; they agree with every offset HANDOFF gives.

| DS offset | what |
|---|---|
| 0000-0035 | "zero page" work bytes: `PlayerX`/`PlayerY`, facing, cell pointers, `PlayerTile` and the tiles around it, `DeltaX`/`DeltaY`, `Temp1F`-`Temp22`, `LookX`/`LookY`, `DungeonLevel`, `LightTurns`, `AmountHi`/`Lo`, `InlineTextPtr` (002B), cursor (002E/002F), `TextRightCol` |
| 0036-0135 | `PlayerRecord`: the 256-byte PLAYER file image |
| 0137-0236 | the monster table, 8 arrays of 32 bytes: the MONxxx file image |
| 0239-0271 | `DemoSeen`, `TextAttr`, `RandSeed`..`RandSeed5` (023F), the DOS FCB (0245, 25h bytes), the four timers (026A), the direction key codes (026E) |
| 0272-0471 | `TileCache` and `TileCacheShown`, 256 bytes each |
| 0472-0477 | `MapBufPtr` (= 1800), `MonsterBufPtr` (= 2900), `TalkBufPtr` (= 2800) |
| 0478-054F | `GraphicsMode`, line and plot work, the 3D view's per-depth arrays, star field (`StarXs`/`StarYs`, 64 each), `SoundOff`, `PlaneFlying`, `TextLeftCol` |
| 0554-05AF | `SpeedMin`, `DelayFactorTbl`, `DelayTbl` (with `ToneDelay` = entry 6) |
| 05B0-062F | `TilePtrTbl`: 64 words, tile number to bitmap record |
| 0630-16AF | `TileBmp00`-`TileBmp3F`, 42h bytes each |
| 16B0-17FF | after `D_END`: not in the file; no code refers to it **(inferred** from a search for `D_END`, which only `U2DATA.ASM` uses**)** |
| 1800-27FF | map buffer, 1000h (`MapBufPtr`) |
| 2800-28FF | talk buffer, 100h (`TalkBufPtr`) |
| 2900-30FF | monster shape buffer, 800h (`MonsterBufPtr`, the MONSTERS file) |
| 3100-31FF | stack |

The three buffer pointers are `dw D_END+150h`, `+1150h`, `+1250h`, and
`STACK_PARA equ (D_END-D_START+1A50h+15)/16` (`U2DATA.ASM`), so the buffers and the stack follow the
data wherever it ends. The whole program needs about 42 KB above the PSP **(inferred:** image to
DS + 3200h**)**.

### The player record (PLAYER file)

`PlayerRecord` (D:0036) is read and written as one 100h-byte block: file offset = D offset - 36h
(HANDOFF "Next steps" 2). The fields, from the labels of `U2DATA.ASM`:

| file offset | field | notes |
|---|---|---|
| 00-0F | name | zero-terminated; byte 0 = 0 means "no character" (`GameStart`, `CreateCharacter`) |
| 10, 11, 12 | `PlayerSex`, `PlayerClass`, `PlayerRace` | sex is the letter 'M'/'F' |
| 13, 14 | `TimeZone`, `MapType` | the two digits of the location file names (section 9) |
| 15-1A | six attributes | BCD |
| 1B-1C, 1D-1F, 20-21, 22-23 | hit points, food (with hundredths), experience, gold | BCD, high byte first |
| 24, 25 | `SurfaceX`, `SurfaceY` | the surface position the game resumes at |
| 2A | `SpawnCounter` | the outdoor spawn rotation (section 11) |
| 2B-30 | readied weapon, worn armour, readied spell, torches, keys, tools | |
| 33-35 | `RocketParked`, `RocketX`, `RocketY` | |
| 36, 37 | `RingEarned`, `Planet` | |
| 38-3A | `TimeDoorSpot`, `TimeDoorTimer`, `TimeDoorUnder` | the surface time door's state |
| 3E-3F | `SpeedSetting` | word |
| 40-AF | weapon, armour, spell and item counts | BCD bytes, `WeaponCounts`, `ArmourCounts`, `SpellCounts`, `ItemCounts` |

Not in the record, and therefore never saved: the dungeon position and facing, `DungeonLevel`,
`LightTurns`, the four timers and the monster table (which goes to its own file). Saving is
possible only outdoors, so the record always holds a surface position (section 9).

### The monster table

Eight parallel 32-byte arrays from `MonsterX` (D:0137): `MonsterX`, `MonsterY`, `MonsterHP`,
`MonsterTile` (map code; 0 = free slot; underground the kind 1-7), `MonsterUnder` (the map byte
under the monster; underground its level), `MonsterMood` (town behaviour, or 80h + talk string),
`MonsterStepX`/`MonsterStepY` (wander step; underground scratch for the new position). It is the
256-byte MON file image, loaded and saved as one block (`LOAD.ASM`). Slot 0 is skipped outdoors and
used in towns; underground slot n belongs to level n/2 (FINDINGS "Game mechanics").

**Monsters live in the map too.** Outdoors and in towns a monster's map code is written into the
map buffer and the code it covers is kept in `MonsterUnder` (`INPUT.ASM` `MoveMonsterToTarget`,
`MAIN.ASM` `SpawnMonster`). Underground the low 3 bits of a cell hold the kind
(`EVENTS.ASM` `DungeonTurn_Step`: clear the old cell's monster bits, OR the kind into the new one).
The player is not in the map; the map window draws the player's icon into the centre cache cell
(`MAPVIEW.ASM`).

### Tile pointer table

`TilePtrTbl` (D:05B0) holds 64 words `dw TileBmpNN`. Each record is 2 header bytes (04h, 10h) and
16 lines of 4 bytes, a 16x16 CGA tile (`SCREEN.ASM` `DrawTile`). A map byte is tile * 4; the window
caches hold tile * 2, which is directly a word index into the table (`MAPVIEW.ASM` header). Entry 23
(`ForceFieldTilePtr`, D:05DE) is the force field. Two routines read the table through CS with a
group-relative offset (`AnimateWater` @4AE7, `AnimateForceField` @4AF2, under a local
`ASSUME CS:CGROUP`), which works because CGROUP starts with CODE (HANDOFF "Conventions").

### CS variables and self-modifying code

There are no patched instruction operands. The code segment is written in two ways:

| what | where | written by |
|---|---|---|
| digits and letter of the inline file names | `FcbMapLetter`/`Zone`/`Type`, `FcbMon...`, `FcbTlk...`, `FcbSaveMap...`, `FcbSaveMon...` (22B6-2357) | `LoadMapAndMonsters`, `LoadTalkFile`, `SaveGame`, `SPACE.ASM` `SetMapFileLetter` @720B |
| `ReadWriteFile`'s saved arguments | `FileFunc`, `FileByteCount`, `FileDtaOfs` (4F04) | `ReadWriteFile` @52D5 |
| sound work | `SpeakerPortSave` (5C90), `SweepLow`..`SweepCur` (5DA1) | `StartTone`, `PlaySweep` |
| space flight work | `SpaceToneDivisor`, `SpaceToneStep`, `BleepCountdown`, `StarRndSeed`/`2`, `SpeakerIsOff` (6990-6998, in `VIEW3D.ASM`) | `SPACE.ASM`, `ENDGAME.ASM` |
| map window column | `MapViewCol` (in `CHARGEN.ASM`'s padding) | `MAPVIEW.ASM` @5BCC |
| helm origin | `HelmOriginX`/`Y` | `DrawHelmMap` (always 0) |

HANDOFF counts 46 writes to CS (`tools/refs.py`). Data is also changed in place: `AnimateWater`
and `AnimateForceField` rotate the bitmaps of tiles 0 and 23 by one line (`RotateTileUp` @4AFC),
which is how water and force fields animate.

---

## 5. World representation

| place | buffer layout | file (section 9) |
|---|---|---|
| surface, village, towne, castle | 64 x 64 bytes, address = buffer + 64y + x (`TEXTIO.ASM` `GetMapSquare` @50B3) | MAP?z0 .. MAP?z3 |
| tower, dungeon | 16 levels of 16 x 16 cells, one 256-byte page per level, address = buffer + level * 256 + 16y + x (`EVENTS.ASM` `ReadDungeonCell` @1451, `VIEW3D.ASM` `GetDungeonCell` @68C0) | MAP?z4, MAP?z5 |
| space | no map: the rocket's coordinates `Xeno`, `Yako`, `Zabo` (0-9) and the planet table in CS | none |

**The surface wraps; towns have an edge.** `OffMapTile` selects the behaviour. `GameStart` and the
returns to the surface set it to FFh: coordinates are taken mod 64 in the map window
(`MAPVIEW.ASM` `MapView_Wrap`), in `DirToPlayer` (the difference shifted left twice so bit 5 becomes
the sign) and in `CheckStep_Allow`. Entering a village, towne or castle sets it to 4, and every
square outside 0-3Fh shows that tile; stepping onto such a square leaves the town (`CheckStep` ->
`LeaveToSurface`). Each place is a whole 4 KB map in memory, not streamed.

**One file per kind of place and era.** `CmdEnter` (@3389) sets `MapType` from the tile underfoot and
loads `MAP<letter><TimeZone><MapType>` (section 9). The name has no term for the entrance's
position, so every village (or towne, castle, tower, dungeon) of one era or planet opens the same
map **(inferred** from `LoadMapAndMonsters`; MECHANICS 7.1 lists which files exist**)**. Towns
start at (1Fh, 3Eh); towers and dungeons at (5, 5) on level 0 facing east.

**Dungeon cells.** High nibble = feature (80h wall, C0h door, E0h secret door drawn as a wall but
passable, 20h ladder down, 10h ladder up, 40h chest), low 3 bits = monster kind (`VIEW3D.ASM`
header). Facing is a unit vector `FacingDX`/`FacingDY`; turning left is `(dx, dy) -> (dy, -dx)`,
right `(-dy, dx)` (`DungeonTurnLeft`/`Right`). Positions step mod 64 even here and the cell readers
only work below 16; the callers mask with 3Fh (`GetDungeonCell` header). `Ladder_LevelInc` has no
upper bound, so a level of 16 or more reads past the map buffer into the talk buffer and the shape
buffer (MECHANICS 8.6).

**Time doors.** `DUNGEON.ASM` `MoveTimeDoor` (@26F9, from `EndTurn` on the surface, Earth only) moves
the door tile C0h every 8 turns between four spots per era from `TimeDoorTbl` (in CS), saving the
covered byte in `TimeDoorUnder`. `MOVE.ASM` `EnterTimeDoor` restores the square, saves, and loads
the target era's surface at the matching spot. The door state lives in the PLAYER record, so it
survives a save. Rules: MECHANICS 7.5.

**Space.** `SPACE.ASM` keeps only the coordinates; `FindOrbit` (@7030) compares them with the planet
table (4,4,4 is the sun). Landing sets the file letter ('X' for Earth, 'G' elsewhere), `MapType = 0`
and `TimeZone = 4` on Earth or `TimeZone = Planet` elsewhere (`SpaceCmdLand` @7185,
`SpaceLand_Planet` @7238), and returns to `CmdLaunch`, which loads that surface.

---

## 6. Rendering

### Video modes

- **Text**: `SCREEN.ASM` `SetTextMode` (@4A1C), BIOS mode 1 (40x25 colour). Title, menu, character
  creation, Ztats.
- **Graphics**: `SetGraphicsMode` (@4A3E), BIOS mode 4 (320x200, 4 colours), background black,
  palette 1 (cyan, magenta, white). It also fills both tile caches with FFh so the next map update
  redraws everything. `GraphicsMode` (D:0478) records which mode is on.

All graphics are written straight into CGA memory, no double buffering. Even scan lines are at
B800:0000, odd ones at BA00:0000, 80 bytes per line, 2 bits per pixel.

### Video tables

Instead of computing `row * 80`, the code takes a segment per scan line from `CgaLineSegTbl` (in
CS, 160 words: B800h + 5 * (y/2) or BA00h + 5 * (y/2)) and uses x/4 as the offset; `PixelMaskTbl`
gives the mask for x mod 4 and `FillPatternTbl` the solid and dithered fill bytes (`SCREEN.ASM`
header). Only scan lines 0-159 (the window) are drawn this way; the five text rows below are BIOS
text.

### Screen layout (graphics mode)

| area | pixels / rows | drawn by |
|---|---|---|
| map window | 320 x 160 (20 x 10 tiles of 16 x 16), player at column 9, row 5 | `DrawMapWindow` |
| 3D view, star field, helm map | 256 x 128 at origin (16, 16) (`PlotOriginX`/`Y` = 16, never written) | `PlotPixel`, `FillBlock4x4` |
| message window | text rows 20-23, columns 0 to `TextRightCol` (29 with the status lines) | `PrintChar`, BIOS scroll |
| status lines | column 30, rows 20-23: H.P., FOOD, EXP., GOLD | `TEXTIO.ASM` `DrawStatusLines` @50F9 |

### Tiles, the map window and the tile caches

`MAPVIEW.ASM` `UpdateMapView` (@5AB1) is the only entry. It builds `TileCache` (20 x 10 bytes in a
256-byte array) from the 64x64 map around the player, in one of two copies of the loop (wrapping or
edged map). Each cell is compared with `TileCacheShown`: an unchanged cell gets bit 7 set and
`SCREEN.ASM` `DrawMapWindow` (@4AAD) skips it, except water (tile value 0, unless `PlaneFlying = FFh`)
and the force field (2Eh), which always redraw because they animate. After drawing, `TileCache`
without bit 7 is copied to `TileCacheShown`. So each map update costs only the tiles that changed.
`DrawTile` (@4A74) copies 4 bytes per line for 16 lines.

`UpdateMapView` is also the movement code's sensor: it leaves the tiles under and around the player
in `TileHere`, `TileNorth`, `TileSouth`, `TileEast`, `TileWest` (cache cells 6Dh, 59h, 81h, 6Eh,
6Ch), which `MainLoop` hands to `CheckStep`. The address arithmetic uses only the high byte of
`MapBufPtr` (@5B21), see section 13.

Invalidating the caches (writing FFh, which no tile value equals) forces a full redraw:
`SetGraphicsMode`, `GameStart` (entries 0-FEh only), `ExitToSurface` and `CmdLaunch` (all 256)
(FINDINGS "Game mechanics").

Effects on the window: `InvertViewArea` (@4B26, XOR of lines 0-159, used twice for a flash),
`ClearViewArea` (@4B4E), `XorBitmapCS` (@4C1E) for the attack mark `AttackMarkBmp` (a 16x16 disc in
CS) on the player's square or a neighbour (`XorPlayerMark` @5255, `XorAttackMark` @523E).
`DUNGEON.ASM` `DrawHelmMap` draws the whole 64x64 map as 256x128 pixels, 4x2 per tile, for V)iew
with a helm. `ENDGAME.ASM` `MinaxDead` scribbles tile 74h over random cells and redraws.

### The 3D view and line drawing

`VIEW3D.ASM` `UpdateDungeonView`, called from `DungeonTurn_End` (@12CD) after every turn underground:

1. Always: `TileHere`, `TileNorth` (ahead), `TileSouth` (behind) as full cell bytes, for
   `DungeonAdvance`/`DungeonRetreat` and the commands.
2. Only while `LightTurns <> 0`: `GetViewCells` walks three lines of cells (left, centre, right of
   the line of sight) for depths 0-7 into `ViewLeftCells`, `ViewAheadCells`, `ViewRightCells` and
   the monster kinds into `ViewMonsters`.
3. `DrawViewWalls` clears the screen and draws depth by depth until a wall ahead stops it (at most
   depth 6): front wall and door, side walls or openings, side doors, ladders and chests.
4. `DrawViewMonster` draws only the nearest monster in the line of sight. At depth 1 it uses the
   kind's own page of the MONSTERS buffer; farther away a generic smaller shape from page 0 at
   `MonsterShapeOfsTbl[d]`. A shape is a list of (X, pattern * 32 + Y) pairs ending with X = 0;
   each pair is one 4x4 block (`PlotShapeBlock` -> `FillBlock4x4`).

Every screen coordinate comes from one CS table, `ViewCoordTbl` (620D-6291), 16 named rows indexed by
depth; the right half mirrors the left (x' = FFh - x) and the bottom the top (`VIEW3D.ASM` table
comment). `tools/sprites.py` draws the tiles and shapes. Lines are `DrawViewLine`, an 8-bit
Bresenham from `PlotX`/`PlotY` to `LineEndX`/`LineEndY` that ORs pixels with `PlotPixel` and leaves
the end point as the next start, so polylines chain. The view is wireframe in colour 3; only the
monster blocks use the fill patterns. MECHANICS 8.3 covers what the view shows.

### Text output and inline strings

All text, in both modes, goes through `TEXTIO.ASM` `PrintChar` (@5003): BIOS `int 10h` AH=9 at
`CursorCol`/`CursorRow` with attribute or colour `TextAttr`, then the cursor is advanced and the
BIOS cursor moved (`UpdateBiosCursor`, AH=2). Bit 7 of the character is ignored, so 8Dh is a
carriage return; 0Ah is a line feed; past `TextRightCol` the text wraps; moving below row 23
scrolls rows 20-23 up with BIOS AH=6. In graphics mode the BIOS draws its own font in the chosen
colour **(outside knowledge** for what the BIOS does in mode 4**)**. `SetTextWarning` picks colour 2
(magenta) in graphics or attribute 70h (inverse) in text, used for hit points and food below 100.

Strings are mostly **inline after the call**:

| mechanism | routine | data after the call |
|---|---|---|
| inline text | `PrintInline` @4FDF | zero-terminated text in CS; it pops its return address into `InlineTextPtr`, prints, and returns past the 0 (334 calls, HANDOFF) |
| inline file name | `ReadWriteFile` @52CA | 8-character blank-padded name; returns past it |
| CS string table | `PrintNameStr` @508C | none: string n of `NameStrTbl` (4C60, 75 strings: terrain, weapons, armour, spells, items, attributes, races, classes) |
| CS table by pointer | `SHOPS.ASM` `PrintCsTblString` | none: string n of the table whose address is in `AmountHi` (pub tips, oracle verses) |
| talk buffer | `SHOPS.ASM` `PrintTalkString` | none: string n of the 256-byte TLK buffer (section 10) |

Numbers are BCD and printed nibble by nibble (`PrintBcdByte` @53B5, `PrintBcdWord` @51A5). A
disassembler must know the two inline-data calls; `tools/u2an.py` does (HANDOFF "Code character").

---

## 7. Input

### The keyboard routine

`TEXTIO.ASM` `ReadKey` (@4F4D) polls; it never waits. BIOS `int 16h` AH=1 tests for a key, AH=0
reads it. It returns AH = 0 for "no key", else AH = FFh and AL = the key with letters in upper case.

| key | result |
|---|---|
| arrows (scan 48h, 50h, 4Dh, 4Bh) | 0Eh, 19h, 05h, 17h from `ArrowScanTbl`/`ArrowKeyTbl` (4F09): the codes stored in `KeyNorth`..`KeyWest` (D:026E) that every direction test compares with |
| typed Ctrl-E, Ctrl-N, Ctrl-W | FF00h, so that only the arrows produce those codes (Ctrl-Y, 19h, is not filtered and acts as south: MECHANICS 1.4) |
| other extended keys | FF00h |
| Ctrl-S | toggles `SoundOff`, reported as no key |
| Ctrl-Right / Ctrl-Left | speed setting -/+ 200h and `CalcDelayTbl`, reported as no key (section 3) |
| Escape | FF1Bh |

`WaitKey` (@53D0) loops on `ReadKey`. `ReadTwoDigits` (@51B0), `INPUT.ASM` `ReadDigit` and
`SPACE.ASM` `ReadCoordDigit` read digits and ignore everything else; there is no backspace except in
the name prompt, where Backspace restarts the name (`CHARGEN.ASM` header).

### Escape

Escape has meaning only where code compares with FF1Bh: the title and demonstration waits (to the
menu), "NO CHARACTER ON DISK" and "WRONG DISK" (retry, `GameStart` @07DE, `ReadWriteFile` @533C), and
the dead disk-swap prompts. In play it is not a command: 1Bh is below 'A', so `DispatchCommand`
calls it an illegal command **(inferred** from @09FB**)**.

### Key flushing

After reading a key, `ReadKey` empties the BIOS buffer (`ReadKey_Flush` @4F69): there is no
type-ahead. `LoadMapAndMonsters` ends with one more `ReadKey` to drop a key pressed during the load
(@22D1). HANDOFF advises sending keys about 0.8 s apart when testing for this reason.

---

## 8. Sound

`SOUND.ASM` drives the PC speaker only: PIT channel 2 in square-wave mode (port 43h = B6h, divisor
to port 42h), speaker gated by bits 0-1 of port 61h (module header).

| layer | routines |
|---|---|
| low level | `StartTone` (program the PIT, save port 61h in `SpeakerPortSave`, gate the speaker on unless `SoundOff`), `HoldTone` (new divisor, wait `CX * (ToneDelay + 1)` iterations), `StopTone` (restore port 61h) |
| sequences | `PlayToneSeq` over `ToneSeqTbl` (three sequences, only 0 used) |
| sweeps | `PlaySweep`: divisor back and forth between two limits, with its work words in CS |
| effects | `Beep`, `PlayTrapSound`, `PlayFailSound`, `PlayAttackSound`, `PlayStepSound`, `PlayHitSound`, `PlayHurtSound`, `PlayWarpSound`, `PlaySpellSound`, `PlaySwingSound` |
| space | `ENDGAME.ASM` `SpaceSpeakerOn`/`Off`, `ToggleSpaceBleep`, and `MoveStars` changing `SpaceToneDivisor` per star |

Every sound is synchronous: the game stops while it plays. Durations are busy loops scaled by
`ToneDelay`, which is 0 at the default speed, so sound lengths follow the CPU speed (section 3).
**Ctrl-S** flips `SoundOff` in `ReadKey`; each effect then returns at once (only `StartTone` still
programs the PIT without gating the speaker). `SoundOff` is not in the PLAYER record, so it resets
at start-up **(inferred** from its offset D:054D**)**. Dead tone code: 5CED, 5E56, 5F0D. The quirks
(BP changed by four wrappers, a final divisor of 0) are in FINDINGS.

---

## 9. File I/O, data formats & saving

### FCB I/O

Every file goes through one routine, `TEXTIO.ASM` `ReadWriteFile` (@52CA), DOS 1.x style:

1. Take the 8-character name from after the call; save AH (27h read or 28h write), CX (byte count)
   and DX (buffer) in CS.
2. Clear the 25h-byte FCB at D:0245, copy the name, blank extension, default drive.
3. `int 21h` AH=0Fh open. On failure print "WRONG DISK", wait for Escape, retry forever.
4. Set the DTA (AH=1Ah) to DS:DX, or to B800:DX if the name starts with "PI" (the one place DS is
   not DATA, @5354): pictures load straight into video memory.
5. Record size 1, then the random block function AH for CX records from record 0.
6. `int 21h` AH=10h close. Transfer and close errors are not checked.

There are no paths, no extensions and no file handles: every file is in the current directory of
the default drive. The "WRONG DISK" loop is the remnant of the floppy disk swaps (section 15).

### The files

| file | size used | read / written by |
|---|---|---|
| PICDRA, PICOUT, PICTWN, PICDNG, PICSPA, PICMIN | 4000h into B800:0000 | `START.ASM` title and demonstration |
| PLAYER | 100h, `PlayerRecord` | read by `GameStart`, `CreateCharacter`; written by `CreateCharacter`, `SaveGame`, `LeaveToSurface` (Earth), `ExitToSurface` (Earth) |
| MONSTERS | 800h, shape buffer | read by `GameStart` |
| MAP<l><z><t> | 1000h, map buffer | read by `LoadMapAndMonsters`; written (letter X only) by `SaveGame` |
| MON<l><z><t> | 100h, monster table | as MAP |
| TLK<l><z><t> | 100h, talk buffer | read by `LoadTalkFile` (villages, townes, castles) |
| MAPX30 | 1000h, map buffer | read by `ENDGAME.ASM` `MinaxDead` |

`<l>` is the letter in CS (X Earth, G planets, patched by `SetMapFileLetter`), `<z>` the ASCII digit
of `TimeZone` and `<t>` that of `MapType`, patched into the inline names just before each call
(`LOAD.ASM` header). HANDOFF lists the shipped files as MAPG*/MAPX* of 4096/4224 bytes and a
384-byte PLAYER; the program transfers only the first 1000h and 100h bytes (see section 18).

### Saving

`LOAD.ASM` `SaveGame` (@22FD) returns at once unless `Planet = 0`. It copies `PlayerX`/`PlayerY` to
`SurfaceX`/`SurfaceY` and writes MAPX<z><t>, MONX<z><t> and PLAYER. It runs on E)nter (before
`MapType` changes, so it writes the surface), on a time door, on Q)uit and on L)aunch from Earth.
Leaving a town or a dungeon writes PLAYER alone. The engine consequence: **the game's own data
files are the save game**. Earth's five surface maps and their monster files are overwritten with
the current state; towns, towers, dungeons and the planets are never written and reload fresh from
disk on every visit (MECHANICS 7.6). A save is a raw dump with no header, version or checksum.

### Data formats

| format | layout | evidence |
|---|---|---|
| map | 64x64 bytes, map code = tile * 4; or 16 pages of 16x16 dungeon cells | sections 4, 5 |
| monster file | 8 x 32-byte arrays | section 4 |
| talk file | 256 bytes of zero-terminated strings, string n after the n-th zero | `PrintTalkString` |
| MONSTERS | 8 pages of 256 bytes: page 0 generic shapes by depth, pages 1-7 the kinds; page 8 is a fragment no kind reaches | `VIEW3D.ASM`, FINDINGS "Who the monsters are" |
| PIC | a raw 16 KB CGA screen, both banks | `ReadWriteFile` |
| PLAYER | the 256-byte record | section 4 |

---

## 10. Conversation

There is no script language. Talk is data in three places and code in one:

- **Talk files.** `CMDMZ.ASM` `CmdTransact` asks a direction, finds the monster there
  (`MOVE.ASM` `FindMonsterInDir`) and, if its `MonsterMood` is 80h + n, prints string n of the
  current TLK buffer with `SHOPS.ASM` `PrintTalkString`. The link from a person to a line is just the
  mood byte in the MON file. One special case sits in code: talk 81h in a castle on planet 9 sets
  `RingEarned`.
- **Hard-coded lines.** Kings (6Ch, tribute for hit points), guards, jesters, merchants and the four
  player-class figures say fixed lines chosen by `MonsterTile` in `CmdTransact`; anyone else gets
  "FUNNY, NO RESPONSE!".
- **Shops.** A merchant across a counter (code 7Ch or 80h+ with 68h beyond) goes to
  `SHOPS.ASM` `ShopDispatch`, which picks one of eight shops by `MapType` (towne or not) and the
  quarter of the 64x64 map (x and y below or above 20h). Every shop is a short prompt loop that ends
  at `EndCommand`.
- **Pub and oracle.** Their texts are CS tables, `PubTipTbl` (16BC) and `OracleVerseTbl` (1B6A),
  each a zero byte and ten strings, printed by `PrintCsTblString`. The tip or verse number comes
  from the gold paid (the pub's "BUY" always gives tip 1: FINDINGS).

The rules (who says what, Offer's specials, the clerk) are MECHANICS 9 and 13.3.

---

## 11. Monster movement / AI

There are no schedules and no pathfinding. All movement is greedy, one square per turn, and runs
inside the monsters' half of the turn.

**Control structure.** The monster loops are written as jumps: `OutdoorMonsters` and
`EVENTS.ASM` `TownTurnVillage` keep the slot in a scratch byte (`Temp29`, or `DungeonLevel` reused
as the loop index @101F), jump to `MAIN.ASM` `MonsterTurn` or `INPUT.ASM` `MonsterStepToward`, and
those jump back to `OutdoorMonsters_Next` or `TownTurnNextMonster` depending on `MapType`
(`MonsterStep_Done`). A 6502 program would have looped the same way **(inferred)**.

| place | loop | per monster |
|---|---|---|
| surface | `OutdoorMonsters` @0A6D, slots 1Fh..1 | `MonsterTurn`: maybe a spell (within 2 squares, 1 in 8, by kind), then the direction `DirToPlayer` (wrapped), reversed below 0Fh hit points; attack if that square is the player's, else `MonsterStepToward` |
| towns | `TownTurnVillage` @1013, slots 1Fh..0 | by `MonsterMood`: still, hostile (as outdoors), follow, wander (`TownTurn_Wander`) |
| underground | `DungeonTurnTower` | x step first, else y, toward the player, only on the player's level; a step onto the player is `DungeonMonsterAttack` |

`MonsterStepToward` tries the diagonal, then the vertical, then the horizontal step, each through
`MonsterCanEnter` (terrain by monster type, frozen while `TimeStopTurns <> 0`), and moves with
`MoveMonsterToTarget`, which writes the map. On horseback the slow monsters skip every other half
turn (`LightTurns` reused as a flag outdoors). The town wanderers move without `MonsterCanEnter`.
There is no line of sight: every monster homes in from the first turn.

**Spawning.** Outdoors `SpawnMonster` (@0C9C) fills the highest free slot about one turn in
four, the kind chosen by the lowest set bit of `SpawnCounter`, a counter saved in PLAYER, so kinds
come in a fixed rotation. Underground `SpawnDungeonMonsters` refills every free slot every turn.
Both write the slot's position before deciding, leaving stale values on a refusal (FINDINGS).
Numbers and rules: MECHANICS 4.5, 4.9, 8.4.

---

## 12. Rules-engine implementation

The rules are procedural code with literals in place; there are no rule tables apart from a few CS
tables of data (time door spots, planet coordinates, the 3D coordinates, the string tables).

**BCD everywhere.** Hit points, food (with a hundredths byte), experience, gold, attributes and every
item count are packed BCD. Arithmetic is 6502-style: `clc; adc; daa` to add, `stc; cmc; sbb; das;
cmc` to subtract (the `cmc` pair turns the 8086 borrow into the 6502 carry, so CF = 1 after it means
"no borrow"; `MOVE.ASM` header). There are 82 `daa`/`das` instructions in `src/` (48 and 34). Counts
wrap 99 -> 00 without a check. Where a BCD byte is compared or added as binary, the limits come out
odd (Ready, Wear, `CalcPrice`): FINDINGS "Bugs", MECHANICS "Conventions".

**Combat code structure.**
- Surface and towns, player: `CMDAL.ASM` `CmdAttack` (direction, hit roll, damage `Attack_Damage`,
  kill, loot, `AlertTownGuards`); `CmdFire` (the frigate's cannon) reuses `Attack_Damage`; killing
  Minax calls `ENDGAME.ASM` `MinaxDead` (@2CCD).
- Surface and towns, monsters: hits are not applied one by one. `MonsterAttack` and the spells add
  to three per-turn counters, `Temp20` (attacks), `Temp21` (hits), `Temp22` (damage limit), and
  `EndTurn` turns them into sounds, flashes and one subtraction from the hit points.
- Underground: `Attack_Dungeon` for the player (with the slot search bug in FINDINGS);
  `DungeonMonsterAttack` subtracts each blow directly.
- Spells: `CmdCast` dispatches on `ReadySpell`; spells work only in towers and dungeons.

**Prices.** `INPUT.ASM` `CalcPrice` runs a BCD Fibonacci-like series a number of steps set by the item
and by the bit length of Intelligence + Charisma; `PayPrice` subtracts or aborts the caller.

The numbers are in MECHANICS: combat 4, magic 5, economy 6, dungeon monsters 8.4, survival 11.

---

## 13. Memory management

There is none to speak of: no overlays, no heap, no EMS or XMS, no DOS memory calls. The program is
one small-model image whose every buffer is a fixed DS offset (section 4). Each place replaces the
previous one in the same 4 KB map buffer; the talk buffer and the 256-byte monster table are likewise
overwritten on every load. Only one map is ever in memory.

Assumptions the code makes about this fixed layout:

- **Page-aligned buffers.** `ReadDungeonCell` (@1456-146D) and `GetDungeonCell` (@68C6-68DD) add the
  level to `MapBufPtr` but then overwrite the low byte with `16y + x`; `UpdateMapView` adds only
  `MapBufPtrHi` (@5B21); `DrawViewMonster` relies on the low byte of `MonsterBufPtr` being 0
  (`VIEW3D.ASM` comment). The buffers at DS:1800 and DS:2900 are 256-byte aligned as on the Apple II
  (`EVENTS.ASM` header). Moving the data by an amount that is not a multiple of 100h would therefore
  misplace these reads **(inferred)**; see section 18.
- **Neighbouring buffers.** Dungeon level 16 is the talk buffer and level 17 the first shape page
  (MECHANICS 8.6), because the pages simply continue past the map buffer.
- **A 256-byte stack** right above the shape buffer (DS:3100-31FF). `MainLoop` resets SP every turn;
  the menu does not, which is why repeated Escapes in the title leak (section 2). An overflow would
  run down into the top of the MONSTERS shapes **(inferred)**.
- **DOS allocation.** The header asks for min 0000 and max FFFF paragraphs (HANDOFF), so the BSS,
  buffers and stack beyond the file rely on DOS giving the program all free memory **(outside
  knowledge** for DOS's rule**)**.

---

## 14. Random number generator

Two generators. MECHANICS 12 has the full account.

| generator | code | state | seeded | used for |
|---|---|---|---|---|
| `Random` | `TEXTIO.ASM` @5217 | 6 bytes `RandSeed`..`RandSeed5` (D:023F), newest first | once per program start from the BIOS tick (section 2) | every game decision: hits, damage, spells, saves, spawns, loot, steals, the pub, traps, wanderers, Minax's dying map, the space bleeps' pitch |
| `StarRnd` | `SPACE.ASM` @6D68 | 2 bytes in CS, `StarRndSeed`/`StarRndSeed2` | reset to 3Bh/67h by `ResetStarRnd` before each star-field phase | star positions; the off-course coordinates |

`Random`: `stc; al = RandSeed1; adc al, RandSeed4; adc al, RandSeed5`, store at `RandSeed`, then shift
`RandSeed..RandSeed4` down into `RandSeed1..RandSeed5` and return the new byte with the flags of
`or al, al` (callers test the sign bit). It is an add-with-carry lagged generator,
x(n) = x(n-1) + x(n-4) + x(n-5) + 1 + carry. `RandSeed2` and `RandSeed3` are only shifted, never
read (the generator reads offsets 1, 4 and 5). The seed is the low byte of 0040:006C, so there are at
most 256 distinct games per start **(inferred)**. It is not called while the game waits for a key on
a map, so the sequence depends on the commands, not on time (MECHANICS 12).

`StarRnd`: `new = seed + 9 + seed2 (+ carry)`, `seed2 = old seed`. Because it is reset at every
phase, the star field repeats the same pattern each time (`ResetStarRnd` header).

**The off-course destination.** `Hyperwarp` (@6DFD) resets `StarRnd` at the start of phase 1
(@6E1E) and again at phase 2 (@6E4F), runs 128 + 128 + 63 frames of `MoveStars` (which calls
`StarRnd` only when a star leaves the view, @6C9B/6CA1), and then, if the fuel's two low bits are set
(BCD 3 or 7), draws the three coordinates as `StarRnd() & 7` (@6EA8-6EBD). So the range is 0-7, but
the values are not fresh randomness: they depend only on how many stars left the view since the
reset, which depends on the star field when phase 2 begins. At the launch that field is fixed too
(`SpaceFlight` sets the centre to 80h,40h and calls `ScatterStars`, which resets and reseeds, right
before `Hyperwarp`, @6A4E-6A51), so the launch's result is a constant of the code. For H)yperwarp the
field carries over from the command loop; MECHANICS 12 reports (7, 1, 1) in every natural run of the
C harness and of a separate model. Section 18 compares this with FINDINGS.

---

## 15. Copy protection & platform specifics

**Copy protection.** None runs. What remains is the envelope tail and stub copied by the post-link
step (section 1): its encrypted 20Eh bytes are never executed, since the stub jumps straight to the
program (HANDOFF "The envelope"). There is no key-disk check, manual lookup or checksum in `src/`.

**Dead code islands** (kept as bytes or labelled as dead; FINDINGS "The 1989 patches and dead code"):

| address | what |
|---|---|
| 04A9 | the PICCAS demonstration scene, jumped over at 04A6 |
| 06B3 | the tail of the 1983 timer calibration |
| 0778 | "(INSERT PLAYER DISK)" and an Escape wait, jumped over at 0776 |
| 0389, 2024 | `mov di,30h`; `nop; jmp` that nothing reaches |
| 3117-3152 | a developer screen dump to PICXXX inside `CmdCast` |
| 50E4, 5380 | a second sign routine; a delay loop |
| 5CED, 5E56, 5F0D | old tone routines |
| 5414, 5A1E, 71CF, 7207 | disk prompts in CHARGEN and SPACE |

**DOS 1.x and BIOS style.** FCB file functions only (0Fh, 10h, 1Ah, 27h, 28h), BIOS video (`int 10h`
modes 1 and 4, AH=2, 6, 9, 0Bh), BIOS keyboard (`int 16h`), direct port I/O for the speaker. No DOS
2 handle calls, no directories, no command line, no exit call. CGA only.

**The 1989 binary patch.** The release looks like a 1983 build patched in place (HANDOFF
"Code character", FINDINGS):
- disk prompts were cut by turning a `call PrintInline` (E8) into a `jmp short` (EB) over the text,
  leaving stray bytes such as the 48h at 0778; three-byte calls became NOPs (71F6, 7230, MOVE 2378);
- `SetMapFileLetter` (@720B) is written into the middle of a dead prompt, so the X/G file letter is
  itself part of the patch (MECHANICS 15.2);
- the calibration was replaced by `SetDefaultSpeed`, leaving its tail at 06B3;
- zero padding at 3777, 4C55, 53F8, 5AA1, 5C89, 5FFD suggests pieces that once started at fixed
  addresses.

Whether the rest was reassembled or patched cannot be told without a 1983 image (HANDOFF "Loose
ends").

---

## 16. Lineage

What the repository's own docs and comments support:

- **A transliteration of the Apple II 6502 program.** HANDOFF "Code character" and the comments
  throughout: SEC/SBC as `stc; cmc; sbb`, BCD with `daa`/`das`, "zero page" variables at low DS
  offsets, the `(zp),y` idiom with SI = 0 (`GetDungeonCell`), page-aligned buffers "as on the Apple
  II" (`EVENTS.ASM`), 8-bit counters, "PART ][" as the Apple spelling of II (`START.ASM`). Several bugs
  are transliteration slips: the dungeon Attack search (6502 LDX sets the flags), the dungeon key
  time-out (16-bit DI for the 8-bit Y), probably Magic Missile's missing SEC (FINDINGS, MECHANICS
  15.3). The repository holds no Apple II code, so nothing is compared line by line.
- **The 1983 Sierra PC version.** The binary is that version as reissued by Origin in 1989; the title
  reads "(C)-1983,1989" (HANDOFF). PC additions visible in the code: the speed setting and its keys,
  saved in PLAYER (MECHANICS 15.3).
- **U1's ULTIMA.EXE.** The two EXEs carry the same envelope remains (HANDOFF "The envelope"), and
  `tools/postlink.py` rebuilds both. Unlike ULTIMA.EXE, ULTIMAII has no compiler output at all
  (HANDOFF "Code character", "Headline"). Nothing else in the repository relates the two programs'
  code. Section 17 compares them subject by subject.

---

## 17. Changes since Ultima I

The previous game's program in this series is the one in the sister repository `u1-decompiled`:
the **1986/87 Origin PC remake** of Ultima I (title of its `docs/ENGINE.md`). That program is three
years younger than this 1983 one, so "since" holds for the games but not for the code: these are
two independent PC conversions, and on the software side Ultima I is the newer of the two. The game
rules are compared in [MECHANICS.md](MECHANICS.md) section 16.

**What was already written.** Section 16 here ("U1's ULTIMA.EXE"), HANDOFF "Code character (why
this is not U1)" and "The envelope = the same one as U1's ULTIMA.EXE", and LESSONS-DECOMPILATION
section 1 compare the two programs as code: no C here, and the same 1989 envelope remains on both.
U1's own ENGINE.md section 16.2 has a table of its library against this program (language,
chaining, keyboard, text, video, delays, RNG, files, sound) and finds them **independent apart from
the envelope** (U1 ENGINE 16.3). The table below summarizes those and adds the subjects they leave
out. "U1 ENGINE n" is a section of `u1-decompiled/docs/ENGINE.md`; this program's side cites the
sections of this document.

| subject | Ultima I PC (u1-decompiled) | Ultima II PC (this program) |
|---|---|---|
| language | K&R C (Lattice C 3.10, small model) for all game code, over Origin's support library and the Lattice runtime (U1 ENGINE 1.2, 1.3) | hand-written 8086 assembly, a close transliteration of the 6502 code, no runtime library and no compiler idioms (sections 1, 16; HANDOFF "Code character") |
| rebuild toolchain | Lattice C 3.10, MASM 3.00, LINK 3.05 (U1 ENGINE 1.3) | MASM 4.00 (or 3.00) and LINK 3.05, then `tools/postlink.py` (section 1) |
| program structure | five EXEs (ULTIMA, GEN, OUT, SPACE, MONDAIN) that replace each other through Lattice `execl` (U1 ENGINE 1.1, 2.3) | one EXE, `ORG 100h`, 19 modules, one code and one data segment, all transfers near (section 1) |
| size | 36880 + 20112 + 69858 + 39824 + 31650 bytes; OUT needs about 102 KB and ULTIMA refuses to start below 100 KB free (U1 ENGINE 1.1, 1.6) | 37344 bytes, about 42 KB above the PSP **(inferred**, section 4**)**, and no memory or hardware check at all (section 2) |
| main loop | a `switch` in each program's `main`, ordinary calls and returns (U1 ENGINE 3.2, 7) | one chain of jumps: every command `jmp EndCommand`, `MainLoop` resets SP every turn; a 26-word jump table is the only indirect branch (section 3) |
| memory and overlays | the program split is the overlay strategy: the next EXE is loaded over the current one in the same memory block (INT 21h 4B03h); a heap holds only stdio buffers (U1 ENGINE 1.6, 13) | no overlays, heap or DOS memory calls; fixed buffers at DS offsets, and each place replaces the last in one 4 KB map buffer (section 13) |
| state between parts | command-line letters and the 820-byte record in `inuse.u1` carry the character from program to program (U1 ENGINE 2.3, 4.2) | nothing to carry: space, time doors, towns and dungeons are all inside one program; only `MapType`, `TimeZone` and the file letter change (sections 5, 9) |
| world data | the whole overworld in one file, MAP.BIN (168 x 156 cells of 4 bits), and all towns and castles in TCD.BIN (ten 38 x 18 maps) (U1 ENGINE 5, 9.2) | one MAP, MON and TLK file per place, named by a letter (X Earth, G planets), the era or planet digit and the place-type digit; 4 KB maps of one byte per square (sections 5, 9) |
| dungeons and space | generated: dungeon levels and the galaxy are rebuilt from a per-character seed in the record, never stored (U1 ENGINE 5, 14) | stored: every tower and dungeon is 16 pages of 16 x 16 cells in its map file; space is only three coordinates checked against a planet table (section 5) |
| map view | a 19 x 9 scrolling byte buffer; a step shifts it and fetches only the new edge (U1 ENGINE 5, 6.4) | a 20 x 10 tile cache compared with the last drawn one, so only changed tiles are redrawn (section 6) |
| town view | 38 x 18 tiles of 8 x 8 from a separate tile file (U1 ENGINE 6.4) | the same 16 x 16 tiles and map window as the surface; towns differ only by an edge tile (`OffMapTile`) instead of wrapping (section 5) |
| video | CGA, EGA and Tandy through one row table, with adapter detection; a monochrome EGA is refused (U1 ENGINE 6.1, 15.3) | CGA mode 4 only, hard-coded, through a per-line segment table (sections 2, 6) |
| text | BIOS teletype (INT 10h AH=0Eh) (U1 ENGINE 6.2) | BIOS write with attribute (INT 10h AH=09h); strings stored inline after the call (section 6) |
| 3D view | wall insets for depths 0-5; monsters as vector stroke lists scaled by depth, named on the message line (U1 ENGINE 6.4) | one coordinate table for depths 0-7; the nearest monster drawn in 4 x 4 blocks from a page of the MONSTERS file, a generic shape when far (section 6) |
| input | DOS direct console I/O (INT 21h AH=06h) with an animated cursor; idle Pass after 1500 polls (U1 ENGINE 7) | BIOS keyboard (INT 16h), Ctrl-S and the speed keys handled inside `ReadKey`; idle Pass after 40h x 256 polls (sections 3, 7). Both flush type-ahead |
| timing | a BIOS timer hook (INT 1Ch, 18.2 Hz) installed for each wait, plus vertical retrace waits (U1 ENGINE 3.5) | no timer at all: poll counts and busy loops; the 1983 CPU calibration is dead code and the delay table is all zeros by default (section 3) |
| sound | PC speaker toggled through port 61h in counted loops, ten fixed effects; the on/off flag is in the record (U1 ENGINE 8) | PIT channel 2 square waves, tones and sweeps with lengths scaled by `ToneDelay`; the Ctrl-S flag is not saved (section 8) |
| files | Lattice stdio over DOS 2 handles; a DOS error loops on "Insert Ultima I diskette" (U1 ENGINE 9.1, 15.2) | DOS 1.x FCBs, current directory only, one routine for every file; a failed open loops on "WRONG DISK" (section 9) |
| save format | an 820-byte record in one of four slot files, with the overworld's 40 objects inside it; the slot file is written only by Quit (U1 ENGINE 4.2, 9.3) | a 256-byte PLAYER record, plus the game's own MAPX/MONX files of Earth overwritten in place; written automatically at entrances, time doors and launches as well (sections 4, 9) |
| numbers | 16-bit C integers, shown capped at 9999 (U1 `docs/mechanics/combat.md` 1) | packed BCD with `daa`/`das`, wrapping 99 to 00 without a check (section 12) |
| conversation | none: all text is C literals and pointer tables (U1 ENGINE 10) | still no script, but talk is now data: a 256-byte TLK file per town, linked to a person by the mood byte in its MON file (section 10) |
| monster AI | one axis at a time, the order taken from the alternating low bit of Lattice `rand()`; a "+1000 moved" mark in dungeon cells (U1 ENGINE 11) | the diagonal step first, then y, then x; monsters live in parallel 32-byte arrays and are written into the map itself (sections 4, 11) |
| random numbers | `x = ror3(x + 9248h)`, reseeded from the character seed and the DOS clock (U1 ENGINE 14) | a 6-byte additive lagged generator, seeded once from the BIOS tick; a second generator for the star field (section 14) |
| copy protection | none in the code; ULTIMA.EXE carries inert remains of a 1989 loader envelope (U1 ENGINE 15.1) | the same: the same envelope remains, which `tools/postlink.py` rebuilds for both EXEs (sections 1, 15) |
| ending the program | MONDAIN's victory freezes in `waittick(0)` (U1 ENGINE 3.5) | there is no exit call anywhere: death, the sun and the victory all loop forever (section 2) |

**How much carried over.** Nothing that the code shows. No routine, table or constant of this program
reappears in Ultima I's game code or library (U1 ENGINE 16.2-16.3, comparing its `src/origin/` with
`src/*.ASM` here), and nothing here relates to Ultima I's code beyond the envelope (section 16). The
one module U1's library did take from an earlier game, the PC-speaker sound routines, came from the
Ultima III PC library, not from this program (U1 ENGINE 16.2), whose sound drives the timer chip
instead (section 8). Shared ideas without shared code: the turn ends when a key or a poll count
runs out, disk errors retry until the file appears, and data files are raw memory images with no
header or checksum (section 9; U1 ENGINE 9.2).

**One correction to U1's table.** U1 ENGINE 16.2 describes this program's delays as "CPU loops
calibrated against the BIOS clock". The calibration is in the 1983 code, but in this 1989 binary it
is dead bytes behind `SetDefaultSpeed`, so no live code reads the clock after start-up (section 3).

---

## 18. Open questions / unverified

1. **Hyperwarp off course: FINDINGS vs MECHANICS.** FINDINGS "Game mechanics" (lines 151-152) says
   the ship goes off course to "coordinates 0-7". MECHANICS 7.7, 12, 15.1, 17.2 (item 5) and 17.4
   say it always lands at (7, 1, 1). The code (`SPACE.ASM` `Hyperwarp` @6E86-6EBD) takes each
   coordinate as `StarRnd() & 7` after `ResetStarRnd` at @6E4F, so 0-7 is the possible range, but the
   generator is deterministic and reset inside the same routine. For the launch the whole input is
   fixed by the code (`SpaceFlight` @6A4E `ScatterStars`, centre 80h,40h), so the launch gives one
   constant triple; MECHANICS's (7, 1, 1) is the value its harness and model computed. For H)yperwarp
   in space the result depends on the star field left by the command loop, and MECHANICS itself
   found other triples (1, 3, 5 and rarer) with a field scrambled by hand. **Verdict:** MECHANICS is
   right in practice and for the launch by construction; FINDINGS's "0-7" is the correct range but
   reads as a random draw, which it is not. Neither was seen in the real game.
2. **`TimeZone` away from Earth.** FINDINGS "Still unknown" and its "Game mechanics" item ("or the
   planet elsewhere?"), and the `U2DATA.ASM` comment ("planet number?"), leave it open. The code
   settles it: `SPACE.ASM` `SpaceLand_Planet` stores `Planet` into `TimeZone` (@7238), and landing on
   Earth always sets `TimeZone = 4` (@71FE). MECHANICS 7.1 already says so.
3. **What `XorPlayerMark` draws.** FINDINGS "Still unknown" lists it; MECHANICS 17.2 item 6 and 1.2
   settle it (a 16x16 white disc, `AttackMarkBmp`, XORed), and the `TEXTIO.ASM` comment describes the
   same bitmap.
4. **String terminator.** HANDOFF "Code character" says strings are "terminated with 0x8D (high-bit
   CR)" and MECHANICS 15.3 says "high-bit-terminated strings". In the code the terminator is a zero
   byte (`PrintInline` @4FF7, `PrintNameStr`, `PrintTalkString`); 8Dh is a line break inside a string
   (42 inline strings end in `8Dh,0`). HANDOFF's next point says ASCIIZ, which matches the code.
5. **BCD instruction count.** HANDOFF counts `daa`/`das` "for BCD counters (78 of them)"; a search of
   `src/` finds 82 tagged `daa`/`das` lines (48 + 34). HANDOFF may count something else.
6. **`int 1Ah`.** HANDOFF lists "timer int 1Ah" among the BIOS services. In live code the tick is read
   only directly from 0040:006C (`ProgramEntry` @0112); `int 1Ah` appears only in the dead bytes at
   06B3.
7. **Relocation and alignment.** HANDOFF says builds with the data moved by +300 and +9 bytes played
   normally. By section 13 such shifts leave `MapBufPtr` off a 256-byte boundary, and
   `UpdateMapView`, `ReadDungeonCell` and `GetDungeonCell` would then read from the wrong address
   (the map window offset from the map that `GetMapSquare` sees, and wrong dungeon cells). The
   reported play covered no real dungeon (the demonstration's dungeon is the picture PICDNG), and an
   offset map window may not have been noticed. This should
   be checked in play, or the buffers kept page-aligned (for example by padding the BSS) before
   relying on data relocation **(inferred)**.
8. **File sizes.** HANDOFF gives MAPG*/MAPX* as 4096 or 4224 bytes and PLAYER as 384 bytes; the code
   transfers 1000h and 100h. What the extra 128 bytes are, and whether DOS keeps a 384-byte PLAYER at
   that size after a 256-byte random block write, was not determined (the latter is a DOS question,
   **outside knowledge**).
9. **Tool docstring.** `tools/build.py` says MASM 3.00 "runs out of symbol space"; README and HANDOFF
   say that was before the split and MASM 3.00 now gives the identical file.
10. **The envelope.** Its encrypted 20Eh bytes and what the original loader did are unknown (HANDOFF
    "Loose ends"). That the envelope bytes land in the BSS at run time is inferred (section 1).
11. **Which assembler** Sierra or Origin used (the `2E` prefix on three `lea`s, the long `cmp` at
    5D31), and whether the 1989 EXE is a patched 1983 binary or a reassembly: HANDOFF "Loose ends".
12. **Timing on real hardware.** All delays and time-outs are CPU-speed dependent (section 3). How the
    game felt on a 4.77 MHz PC, and how long the 40h x 256-poll idle "PASS" took there, was not
    measured; DOSBox's 500 cycles is the only reference in the repository.
13. **Dead stack growth.** The stack overflow into the shape buffer after many title Escapes, and its
    effect, is inferred, not observed.
