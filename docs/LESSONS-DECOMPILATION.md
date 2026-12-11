# Lessons learned: rebuilding Ultima II byte for byte

This repository rebuilds ULTIMAII.EXE (the 1983 Sierra PC version as reissued by Origin in
1989) identical to the GOG file, from 19 hand-edited MASM modules, with MASM 4.00 (or 3.00) and
LINK 3.05 in a headless DOSBox. Unlike Ultima I there was no C to recover: the game is
hand-written 8086 assembly. This file collects what that work taught: what was different about
an assembly program, what the tools did wrong, and what is still open.

It is the "why". The how-to is elsewhere and is linked, not repeated:
- [HANDOFF.md](HANDOFF.md): the executable, the code character, the source conventions, the
  toolchain and the tools;
- [NAMING.md](NAMING.md): how symbols are named and commented without changing the bytes;
- [ENGINE.md](ENGINE.md): how the program works;
- [../c/README.md](../c/README.md): the C reading aid and what its checks can and cannot show.

## 1. Find out what the code is first

The Ultima I method (match functions in C with the original compiler) did not apply. The code
has no runtime library, no `push bp; mov bp,sp` frames and no compiler idioms. It reads as a
close transliteration of the Apple II 6502 code: `stc; cmc; sbb` for SBC, byte arithmetic,
"zero page" variables at low DS offsets, BCD counters with `daa`/`das`, text with the high bit set
(HANDOFF.md, "Code character"). So the goal changed: not C, but **assembly source that
rebuilds identically and is relocatable**, with every address written as a symbol.

## 2. Generate the source, then prove it is relocatable

- **A generator loop got to the first identical build.** `tools/gen.py` writes a single-module
  MASM source from the EXE; `tools/regen.py` assembles, links and compares, and adds every line
  whose size differs to a force file, written as `db`. In the end only one instruction stays
  `db` (5D31, a long-form `cmp bx,0FFFFh` MASM cannot produce).
- **Identical is not enough: prove that the addresses are symbols.** `tools/shift.py` builds
  with padding inserted at the start of the code, of any module and of the data, and checks
  that every one of the 4585 symbolic lines moved by the right amount and nothing else changed.
  Shifted builds were then played in DOSBox (title, the whole demonstration, character
  generation and save, loading, world map, walking, status screen). Only then can code be inserted or moved.
- **Its limit:** an address still written as a number looks like a constant in both builds, so
  shift.py cannot see it. The play tests covered the main paths, not every command, the talk,
  combat or the endgame. Each 16-bit immediate was checked by hand instead (HANDOFF.md,
  "Conventions"). A second limit: some routines assume the map and monster buffers start on a
  256-byte boundary, so a data shift that is not a multiple of 100h may misplace map and dungeon
  reads even though every symbol moved correctly. The played paths entered no real dungeon (the
  demonstration's dungeon is a picture), so this is still to be checked
  ([ENGINE.md](ENGINE.md), sections 13 and 17).
- **Inline data needs a disassembler that knows about it.** 334 calls to the print routine are
  followed by an inline string, and the file loader by an 8-byte inline file name;
  `tools/u2an.py` follows them, and the A-Z jump table, the only indirect branch.

## 3. The assembler leaves fingerprints of the source

- MASM's two-pass reservation shows as `EB xx 90` for a forward `jmp` without SHORT (113
  cases). The generator writes plain `jmp L` and lets MASM recreate the NOP.
- A 16-bit displacement for a small DS offset (`mov al,[di+0076h]` as `8A 85 76 00`, 18 places)
  is what MASM emits for a **named variable**: those offsets had names in the original source.
  8-bit displacements were plain numbers.
- `lea ax,cs:[...]` keeps a 2E prefix that MASM 3 and 4 drop, and one `cmp` is in a long form
  they never pick. Both point to an older assembler, or to prefixes written by hand. Not
  settled (section 6).

## 4. Splitting into modules

- **An 8-bit branch must not cross a module boundary**: MASM has no 8-bit external reference.
  `tools/cuts.py` lists where cuts are allowed, and `tools/split.py` checks it.
- The split also fixed memory: MASM 3.00 ran out of memory on the single file (about 1220
  labels) and MASM 4.00 had about 8 KB left; each module now has more than 42 KB free.

## 5. The tools failed silently

Most time lost to the toolchain came from failures that print nothing:
- MASM 4.00 **silently drops everything after a line longer than its limit** (a 1160-character
  `db`): no error, CODE comes out empty.
- MASM 4.00 **exits without an object and without a message** when writing a listing of some
  `db n dup (...)` lines.
- `LINK U2.OBJ,U2.EXE,NUL,NUL;` **writes nothing**; `LINK U2;` and a response file work.

So the build checks the results, not the exit codes: `tools/build.py` checks that every module
produced an object and compares the sha1 of the whole file, and shift.py checks the image
length. `tools/split.py` keeps EXTRN/PUBLIC lines to 6 names. MASM also needs CRLF line ends
(`.gitattributes`), and a tool named `dis.py` in tools/ shadows the Python module capstone
imports (renamed `disrange.py`).

## 6. Other lessons

- **The envelope is shared with Ultima I.** The tail after the stub is the same as U1's
  ULTIMA.EXE (the first 0x20E bytes XOR a per-EXE key). `tools/postlink.py` appends it from
  gamedata at build time. Ultima II's envelope also moved the relocation table, so the tool lays
  the header out again and refuses unless everything else matches. The same tool rebuilds U1's
  ULTIMA.EXE.
- **Names and comments in parallel, applied once.** Eight agents commented disjoint modules
  and proposed names; the proposals were merged and applied in one rename with
  `tools/rename.py`. `tools/lint.py --code-unchanged REV` proves a change touched only comments.
- **A C reading aid needs its own checks.** `c/` reads every routine as C, and
  `tools/ccheck.py` checks it against the assembly: anchors, printed texts in order, call
  counts, tables byte for byte, mutation-tested. It cannot check logic, so the C still needs a
  second reading beside the assembly.
- **Playing the game for tests.** DOSBox reads scancodes, so send real key presses, not typed
  text, about 0.8 s apart (the game empties the keyboard buffer on every key). A PLAYER file in
  the play directory can be edited to set up a test (file offset = the D address minus 36h),
  never the one in gamedata.

## 7. What is still open

- **Which assembler** Sierra or Origin used (the 2E prefix and the long-form `cmp`). MASM 1.x/2.x
  or IBM MASM 1.0 disks would settle it.
- **Whether the 1989 EXE is the 1983 build patched in binary.** Dead islands of code nothing
  references (a load of "PICCAS", an "(INSERT PLAYER DISK)" wait jumped over) point that way.
  A 1983 Sierra release would answer it.
- **About 120 source comments end in "?"** and wait for checking in play.
- **Bugs found only by reading** (Magic Missile's extra point, Steal's alarm on a stale slot)
  cannot be shown by playing; they would need a debugger or a memory dump.
- The envelope's encrypted bytes were not decrypted; the rebuild does not need them.
- **Add to this file as work goes on**: a lesson belongs here when it would change how the next
  decompilation is planned.
