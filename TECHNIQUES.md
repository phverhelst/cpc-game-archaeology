# A dictionary of techniques found in CPC games

This is a record of what was found, not a claim about what was typical. Each entry describes a solution that one game's authors gave to a constraint of the Z80 and the Amstrad CPC, with the game, the year, the authors where known, the addresses and the status of the finding: **read**, **observed** or **verified** (see `PROTOCOL.md`). Developers of the time mostly worked alone or in small teams, and two games cannot tell what was common. The value of the record is meant to grow with the games studied, perhaps enough to show threads running from one team or one year to another.

Each entry gives the constraint, the solution, where it was found and remarks. A technique met again in another game gets a new line under "Found in", not a new entry. Entries cite addresses, never the games' code. Illustrative code, if any is added, must be written anew.

Games so far:

| Game | Year | Credits | Release studied |
|---|---|---|---|
| *The Sacred Armour of Antiriad* | 1986 | Palace Software: Andrew Fitter, Daniel Malone, Richard Joseph | CNGSoft's 2013 disk conversion |
| *Mutants* | 1987 | Denton Designs (concept); Choice Software (CPC conversion, programmed by S. Pearce, as its title page says); Ocean | trainer release and original disk |

## Memory

### M1. A narrow screen whose gaps hold the program's data

**Constraint.** 64 KB in all, of which the screen takes 16 KB, twice over for a double buffer.

**Solution.** Set the CRTC to fewer characters per line and fewer rows (Mutants: R1 = 32, R6 = 24 instead of 40 and 25). Each 2 KB block of screen memory then uses only &600 bytes and leaves 512 bytes free at its end, about 4 KB per screen buffer. Variables, tables, the stack and even code are placed in those gaps.

**Found in.** Mutants: all 30 variables of its register above &8000 lie in the gaps of the two screen buffers (&8000, &C000), as do the stack (&F7xx), the row table (&E600), the sprite mask table (&F600) and routines (&C600, &CF6F, &FExx). Status: verified for the addresses, observed for the stack.

**Remarks.** The screen area becomes 256 × 192 in mode 1 units, the size of a ZX Spectrum screen, which may also have eased a port.

### M2. Procedural maps from a small seed

**Constraint.** Fifteen maps of 64 × 64 cells would take 60 KB.

**Solution.** Generate each map at entry from a seed of two bytes ((zone + 1, zone)) with a 16-bit generator: 100 random cells and fixed borders.

**Found in.** Mutants, &0DA7-&0E40, generator &0A22. Status: verified (16 of 16 maps).

### M3. A map assembled from blocks

**Constraint.** One hand-made map of 4 KB.

**Solution.** A plan of block numbers, and blocks of 4 × 4 cells.

**Found in.** Mutants, zone 0: plan &DE00, blocks &9E00. Status: verified. The delivered objects are written into the block data themselves (&9F50), so that a rebuilt map includes them.

### M4. Music in the extra RAM, as a linear address space

**Constraint.** Music data larger than the free main memory.

**Solution.** Load the data into the 6128's extra banks and read them through a 16 KB window. Bits 15-14 of a 16-bit address choose the bank (Gate Array &C4 + n); the player switches back (&C0) after every byte.

**Found in.** Mutants, title music player &8100, banks 4-6 (about 36 KB). Status: verified.

**Remarks.** About 670 bank switches per second, at a negligible cost per byte.

### M5. Variables inside instructions

**Constraint.** Few registers; a memory access costs as much as an immediate operand.

**Solution.** Keep a variable as the operand of the instruction that uses it (LD A,n; LD HL,nn) and write it there.

**Found in.** Mutants: the colony engine's place in its buffers (&17DE, &17E1, &17E4); redraw flags (&0272, &01E8); the delivery flag (&14DF); the missile counter (&1394). Status: verified.

## Code

### C1. Configuration by patching jumps

**Constraint.** One engine for many levels, without a test per level in the inner loops.

**Solution.** At level entry, write the level's routine addresses into the CALL and JP instructions of the engine.

**Found in.** Mutants, zone entry &0363-&0404: contact rule (&058F), shot rule (&050E), spawn (&0404), creature program (&188D), from tables of 16 entries (&0621, &0641, &0661). Status: verified in all 16 zones.

### C2. Computed jump tables

**Constraint.** Dispatch on a small number without a chain of compares.

**Solution.** Write 3 × n into the offset of a JR that jumps into a table of JPs of 3 bytes.

**Found in.** Mutants, creature categories (&18F2, &19C6, &1A3A, &1C66, &1DB3, &1EA0). Status: verified.

### C3. An opcode written into the code

**Constraint.** Turn left, right or not at all, without a branch.

**Solution.** Look the opcode up in a table (INC A, DEC A or NOP) and write it into the code just before running it.

**Found in.** Mutants, &2065, from table &238C (steering towards the ship). Status: verified.

### C4. A routine switched off by its first byte

**Solution.** Make the first byte a RET; the caller still calls it.

**Found in.** Mutants, &16F6, in front of the colony-window routine &16F7, which no instruction ever switches on. Status: read (no writer found).

**Remarks.** Here a written feature left unused.

### C5. A library of primitives and levels as short scripts in assembler

**Constraint.** Sixteen kinds of enemies in little memory.

**Solution.** Write a small set of primitives, then each level's behaviour as 60 to 130 bytes of calls to them. The primitives are: look ahead, turn towards the player, write with priority, split, leave a trail, age.

**Found in.** Mutants, primitives around &1F3E-&2180, programs &1890-&1F3E. Status: verified.

**Remarks.** It sits between hard-coded enemies and a bytecode interpreter (compare D2).

## Objects and enemies

### O1. Enemies as map cells run by a cellular automaton

**Constraint.** No hardware sprites; a software sprite costs a lot to draw.

**Solution.** Make each enemy one byte of the map, whose bits are its program: type, category (the behaviour) and direction. Run one generation per turn from one buffer into another, then paste it into the map. A collision is a map lookup, and hundreds of enemies cost a few instructions each.

**Found in.** Mutants, engine &17A5, paste &175E, buffers &7119 and &7587. Status: verified.

### O2. Write priority by category

**Solution.** A cell may only overwrite an empty place or a cell of a lower or equal category. Collisions between enemies are resolved without code.

**Found in.** Mutants, &1FAA. Status: verified.

### O3. A generic object table with the hero as slot 0

**Found in.** Antiriad: eight records of 19 bytes at &B400, with state tables (&922A), scripts (&97F8) and animations (&9021). Status: verified (see `cpc-game-archaeology-antiriad`).

### O4. One speed table read both ways

**Solution.** The jump reads the table forwards to rise and backwards to fall.

**Found in.** Antiriad. Status: verified.

## Time

### T1. Bitmask timers on one counter

**Constraint.** Many rhythms, each a cheap test.

**Solution.** Test bits of one turn counter: every 2nd, 4th, 8th or 32nd turn. A long delay is a test of the counter's high byte.

**Found in.** Mutants, &DF27: homing every 2nd turn, a change of state every 8th, a change of direction every 32nd, the base woken after 768 turns (&DF28 = 3). Status: verified.

### T2. A turn-based simulation decoupled from the frame

**Solution.** The game advances one turn per pass of its main loop, whatever the number of frames it takes.

**Found in.** Mutants, main loop &109A: 4 to 5 frames a turn, depending on the load. Status: observed.

### T3. Interrupt slots that change the display mid-screen

**Solution.** The 300 Hz interrupt switches mode and palette in some of its six slots per frame: mode 0 for play, mode 1 for the panel.

**Found in.** Antiriad, &6EF2. Status: verified.

### T4. Frame work claimed by the main loop or done by the interrupt

**Solution.** The interrupt handler does the frame work (keyboard, stick, music) only when bit 7 of R is clear, so that the main loop can claim it.

**Found in.** Mutants, &09D2. Status: read. The game clears R once (&0099), so the interrupt always does it, and its writes to a shared byte (&DF1F) disturb the creature engine in 2 to 5 % of turns. Status of that effect: observed.

## Display

### D1. Double buffering with redraw caches

**Solution.** Two screen buffers, and for each a map of the cells that changed. Only those cells are redrawn into the hidden buffer.

**Found in.** Mutants: buffers &8000 and &C000, caches &2A90 and &2CD0, selected by &EFD6. Status: read.

### D2. Masked sprites through a mask table

**Solution.** For each sprite byte, a table gives the mask that keeps the background where the sprite's pixels have pen 0: screen = (screen AND mask[b]) OR b. No mask is stored with the sprite.

**Found in.** Mutants, table &F600, routine &CE1E. Status: verified by the viewer's first frame, identical to the game's screen.

### D3. An effect from a single CRTC register

**Found in.** Antiriad, the final implosion: one CRTC register write and a loop of random draws. Status: verified.

### D4. A self-displaying loading screen made by a utility

**Solution.** A screen dump and a small firmware loader that sets mode, inks and border from its own table and reads the dump straight into screen memory (CAS IN DIRECT).

**Found in.** Mutants' original disk (`LOAD.SDS`, `LOAD.SCN`). Status: read.

## Sound

### S1. A player of recorded frames

**Constraint.** Converting music from another machine or another player quickly, with a tiny playback routine.

**Solution.** Store each channel as (period, duration) events captured frame by frame from the output of another player. Vibrato, drum sweeps and every repetition are written out. Volumes are fixed and the envelope is unused.

**Found in.** Mutants' title music: 310 bytes of player at &8000, about 36 KB of data, 2 minutes 9 seconds. Status: verified for the player, inference for the capture (the periods sit on a quarter-tone grid, and 73 to 84 % of the data repeat earlier data exactly).

### S2. Drums on a tone channel

**Solution.** Below a threshold, a channel's period is read as a drum: the mixer switches that channel to noise, and the period gives the noise pitch.

**Found in.** Mutants, channel A of the title music (threshold &49, &8089). Status: verified.

### S3. A sound driver reading bytecode

**Found in.** Antiriad, &755E, called at 100 Hz. Status: verified. A routine of it writes past its table and silently erases three instruments.

## Randomness

### R1. The R register

**Found in.** Antiriad: bit 0 of R picks the starting room. Status: verified.

### R2. The player's input as entropy

**Solution.** The frame work adds the controls to the generator's state every frame, so that the sequence depends on the player's timing.

**Found in.** Mutants, &09E0 into &0B98 (generator &0A22). Status: read.

## Loading

### L1. A loader that writes its own return

**Found in.** The CNGSoft disk conversion of Antiriad (2013, not Palace's): the loader writes LDIR / RET at &0030, copies 41 KB down to &0200 and returns into the game. Status: verified.
