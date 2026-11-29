# A protocol for the verified reverse engineering of Amstrad CPC games

This protocol describes how to take an Amstrad CPC game apart, understand it subsystem by subsystem, and prove that the understanding is correct.

| Version | Game | Repository | What it added |
|---|---|---|---|
| 1 | *The Sacred Armour of Antiriad* (Palace Software, 1986) | `cpc-game-archaeology-antiriad` | the method |
| 2 | *Mutants* (Denton Designs and Choice Software, Ocean, 1987) | `cpc-game-archaeology-mutants`, to be published | the register of routines, observation as a status, directed tests and coverage, segment harnesses, the study of how a game was made |

It is still a description of what worked on two games, meant to be refined on others.

## Principles

**The binary is the only source of truth.** Magazine articles, manuals, memories, other versions of the game and our own intuitions are leads and checks, never evidence. A claim about how the game works is accepted when a model written from that claim reproduces the game's behaviour, checked byte for byte against the original code running in an emulator.

**Every claim carries a status:**

- **read**: a reading of the code;
- **observed**: an experiment in the emulator shows it;
- **verified**: a model reproduces it, value for value.

Documents, registers and viewers show the status next to each claim. A reading can be wrong in ways that look plausible: in Mutants, two readings that seemed obvious were overturned by tests.

**The stance is that of a museum curator, not a modder.** Bugs and oddities of the original are documented and reproduced, never fixed in the model:

- in Antiriad, a sound routine writes past its table and silently erases three instruments;
- in Mutants, two zones rebuild their colony every turn because their cells are never counted.

**Nothing that belongs to the rights holders is distributed.** Repositories contain code, documentation and checksums. Every game file, memory image, disassembly, graphic, score or recording is regenerated locally from the user's own copy by an extractor. See `LEGAL_AND_ETHICS.md`.

**Everything is reproducible.** A newcomer with the same disk image must be able to run one command and get the same files and the same verification results.

## Phase 1: identify the release, and its authors

Record which release you have:

- the format (tape or disk), publisher, year and language;
- whether it is an original, a conversion, a re-release or a cracked version;
- its SHA-256, which is published instead of the file.

The Antiriad disk studied first is a 2013 tape-to-disk conversion by CNGSoft. Its loader, its opening logo and the curtain effect that reveals the loading screen are CNGSoft's work, not Palace's. The Mutants image first supplied is a cracked release with a trainer, which patches the game's code.

**Record the credits of this release, not of the game in general.** Concept, programming, graphics and sound were often done by different people, and a port was often programmed by another studio. Mutants was designed by Denton Designs and programmed by Choice Software. This changes what the code can tell about its authors, and what a comparison between platforms means.

**Compare the releases you have, byte for byte.** Do it file by file and, where files differ, block by block. Know which bytes are the original's before reading them: the Mutants trainer turns the instruction that takes away a ship into a NOP.

## Phase 2: extract the files

`python3 -m cpcarch.dsk image.dsk` lists the AMSDOS catalogue, and `python3 -m cpcarch.dsk image.dsk NAME.EXT out` extracts a file with its AMSDOS header removed. Standard and extended DSK images in DATA or SYSTEM format are supported.

Copy-protected disks are not read directly yet. Mutants' original is protected by Speedlock: its catalogue can be read, but the protected track and the encrypted loader cannot. A cracked or converted release can serve to reach the game. The comparison of phase 1 then says how far it can be trusted. Tape images (CDT/TZX) are not supported yet. Contributions are welcome.

Note the names of the files on the disk. Development-style names (`SHIPG.CHR`, `MAZEG.MAP`, `RAM4.BIN` in Mutants) are clues about the authors' build chain.

## Phase 3: reach the game's entry point, and check the emulator

Rather than reimplementing a loader's decompressor, run it.

**Running the loader.** `cpcarch.loader.run_loader` executes the loader in SkoolKit's Z80 core, made CPC-compatible by `cpcarch.cpcsim`. It answers firmware calls, skips HALT, simulates VSYNC, and stops when the program counter reaches the entry point you name. Some loaders need more:

- firmware file calls answered with the disk's files;
- Gate Array RAM banking, when files go into the extra banks of a 6128 (Mutants loads three);
- a saved state that keeps the CRTC registers and the palette, not only the memory.

The result is the memory image of the game, ready to start: 64 KB, or 128 KB with its banks.

**Using the image.** From it, `python3 -m cpcarch.sna` writes a `.SNA` snapshot that a real emulator (WinAPE, CPCEC, Caprice) can open, which is useful to look at the game while reading its code. `cpcarch.emu.CPC` runs the game itself in Python, deterministic and scriptable:

- 300 Hz interrupts;
- palette and mode changes per interrupt slot;
- the keyboard matrix;
- screenshots.

**Check the emulator against what the game expects.** A game waits for signals: VSYNC, the timing of interrupts, keyboard lines. If the emulator gets one wrong, the game behaves wrongly, often silently. In Mutants the VSYNC window was too short, so the main loop never saw it and the game ignored the fire button. The fix came from reading what the game waits for. Write down every correction made to the emulator, with the reason.

## Phase 4: draw the first maps

**The memory map.** Disassemble recursively from the entry point, the interrupt handler and any other entry you find (`cpcarch.rdis`). Then build a memory map: where the code, the data and the screen are, which variables live where. Locate:

- the main loop;
- the interrupt handler, and what it does at each of its six slots per frame;
- the screen layout (mode, palette changes, split screens, CRTC settings);
- the keyboard reading.

Render screens from the emulator to see what each region of memory becomes.

**The map of the game.** Before choosing a subsystem, establish what the game is: its rooms, levels or zones; its objects and goals; its progression; how a game ends, if it ends. Confirm it with one forced experiment where possible. In Mutants, setting the delivered count to 14 and flying onto the delivery block showed the level loop, and that there is no ending. Without this map, one models the player's ship before knowing what the game is about.

**Variants of the same code.** When a game patches its own code per level or per zone, save the state of each one and compare their memory. In Mutants, comparing the 16 zone states showed every patch site at once: four jumps, six jump-table offsets and two limits of zone 0. This is cheaper and more complete than reading.

**The register of routines and variables.** Start it here and keep it to the end. Each routine, inline block or variable gets one entry:

- its address and name;
- its gameplay effect;
- its status (read, observed, verified);
- the evidence;
- the memory it writes, as measured;
- a column for the other platforms, where the same mechanic can be compared (Antiriad's hero moves differently on the C64).

Keep the register as a source file from which the documents (`ROUTINES.md`, `VARIABLES.md`) and a JSON file for the viewers are generated.

**Measuring writes.** Profile the game and record, for each memory write, two things:

- the instruction that made it, which needs no assumption about where routines begin and end;
- the routines active at that moment, delimited by the stack (entered by CALL, left when SP rises above its entry value).

Keep the interrupt handler apart, so that the routine it interrupts is not credited with its writes. A profiler without that barrier gives plausible and wrong results, as Mutants' first one did.

## Phase 5: one subsystem at a time, observe, model and verify

Choose a subsystem: player movement, the object animator, collisions, enemy scripts or a colony engine, the status panel, the sound driver.

**Observe.** Between reading and verifying, an experiment can establish a behaviour. Force a state, play a few turns, watch the result. Two rules matter:

- **Watch every relevant variable.** Mutants' border drain was first misread because the lives counter, which reset the energy each time, was not watched.
- **Run a control.** An experiment that removed a creature's head seemed to show the chain dying; a control without the change showed the chain left the square anyway.

**Model.** Transcribe the code into Python, close to it: same variables, same order of operations, same 8-bit arithmetic, with the original address in a comment on each function. Do not improve or simplify it yet. Where the game keeps its state in its own code (patched operands, jumps, opcodes), let the model read and write those bytes too.

**Verify, by segments.** Much of a game's logic is inline code reached by jumps, not routines entered by CALL. The harness therefore compares segments, each with:

- an entry address and a set of exit addresses;
- an explicit list of display bytes left out (the screen, redraw caches, the text printer's state).

Run the real game in the emulator through a scenario. At the segment's entry, copy memory. At its exit, apply the model to the copy and compare the two on every address that either side wrote. Report differences by name ("shot 2 byte 4", "map (36, 21)"), not by address alone.

Two checks are needed. The step-by-step check resynchronises the model on the game at every segment and finds local mistakes. The continuous check lets the model run alone and finds drifts that accumulate over time. In Mutants, the continuous check is the finished viewer page, played next to the game (phase 7).

**Scenarios, directed tests and coverage.** Keyboard scenarios reach the common paths and miss the rest: in Mutants, only 3 shots in hundreds hit a cell that could be destroyed.

- **Scenarios that react.** An autopilot that reads the game's memory and only chooses the keys is a legitimate scenario. It reaches what fixed scripts miss.
- **Directed tests.** Run the game to a segment's entry, set the state by hand (a shot over a chosen cell value, the ship next to a chosen creature), let the game run the segment, and compare. In Mutants, 2 560 directed runs covered every contact and shot rule of the 16 zones.
- **A coverage report.** For each scenario, count the events from the game's own results: shots fired, cells destroyed, ships lost, creatures reborn. A scenario that passes without reaching anything proves little.
- **A mutation check.** Put a deliberate error in the model and make sure the harness catches it. In Mutants, a friction of &50 instead of &60 gave 7 differing segments in 60 turns.

**Expect the following difficulties**, met in Antiriad or Mutants:

- **Interrupts in the middle of a segment.** An interrupt can change memory the model does not expect. Sometimes this is a real behaviour of the game, not noise. Mutants' frame interrupt writes the stick into the byte that the creature engine uses for a cell's direction, which changes the colony in 2 to 5 % of turns. The method that worked has two steps:
  1. Verify the logic with the interrupt's work moved out of the segment. In Mutants, setting bit 7 of R makes the handler skip its frame work.
  2. Measure the real effect separately, as an experiment, and document it as a finding.
- **Volatile memory.** Some memory is meant to differ: the stack, the sound driver's state, a panel that displays raw memory. Exclude it explicitly and say why.
- **Raw Z80 timing.** SkoolKit counts raw Z80 T-states, but the CPC's Gate Array stretches every instruction to a multiple of 4 T-states (1 µs). Logic is unaffected. Anything timed to the raster must be modelled in CPC microseconds.
- **Firmware conventions.** With the firmware intercepted, registers that it normally maintains hold zero. The CPC firmware keeps the Gate Array port and mode in BC', for instance.
- **Hidden randomness.** Games read the R register, or mix the player's input into their generator. A deterministic emulator always draws the same values, which can hide a branch. Antiriad picks its starting room from bit 0 of R.
- **Self-modifying code.** Read the code as it is in memory at the time of the call. Mutants keeps its configuration in patched CALLs and JPs, computed JR offsets, an opcode written into the code, and variables held in the operands of LD instructions.
- **Flags that test nothing.** An instruction can look like a test without being one. In Mutants, a load of the level flag precedes a CALL Z, but the Z flag comes from the decrement before it. Only a directed test showed that the energy reaching exactly 0, not the level, decides.

**Check against the manual and the press.** They are not evidence, but they are good checks. In Mutants, the manual's line about the barrier led to the correction of the border reading, and its list of weapons explained a variable. Record every agreement and disagreement between the manual and the code.

## Phase 6: extract the data into neutral formats

Once a routine is understood, the data it reads can be extracted: movement tables, room descriptions, object lists, enemy scripts, music, generated maps. Write them as JSON or plain binary with a documented layout, generated locally by a script and never committed. These files serve other languages, ports and tools.

## Phase 7: ports, viewers and sandboxes

A model in Python can be ported to JavaScript and turned into an interactive page where the game can be played and its internal values watched, each with its status.

**Verify the port against the game itself**, on the same recorded segments as the Python model: in Mutants, about 8 000 segments in zone 1, then about 240 in each zone. Antiriad first compared the port with the Python model, by MD5 hashes of the full memory after 320 turns from 26 starting points.

**Verify the finished page end to end.** Run it under Node.js, with stubs for the browser, from the game's memory at a turn. Give it the controls the game read at each turn, and compare the whole map and the player's state after every turn. This catches errors in the page's own turn loop, which a check of the port alone does not. Mutants' viewer passed 26 scenarios, 3 921 turns over the 16 zones.

Pages embed game data, so they are built by a script and never committed.

## Phase 8: document the subsystems

Each subsystem gets a document in prose:

- what it does, and how, with addresses;
- the figures that characterise it (heights, speeds, durations, counts);
- what the verification covered, with its coverage;
- what remains outside the model.

A project-state document summarises the findings for whoever resumes the work, and keeps a record of the corrections: what was first believed, and what showed it wrong.

## Phase 9: how the game was made

The code also documents its authors. Once the subsystems are understood, collect what they say about how the game was built, in a document of its own, keeping facts and inferences apart:

- the order of routines in memory, which often follows the order of writing;
- shared subroutines, which show reuse;
- dead code, and features written then switched off;
- variables loaded but not tested, and other leftovers;
- the shapes of constants (bitmask timers, round caps);
- the solutions to the machine's constraints (memory, speed, screen);
- the names of files on the disk;
- the credits and any testimony.

Add the techniques found to `TECHNIQUES.md`, the shared dictionary, with the game, the year, the addresses and the status. Compare the result with `DEVELOPMENT_PLAN.md`. Mutants' version of this document shows a library of primitives written first, then sixteen zones written as short scripts in assembler, in order. It also shows a feature switched off, an orphan program, and a progression added last.

## Repository layout for a game

A game repository following this protocol contains:

- **`README.md`**: what the game is, which release was studied (with its SHA-256), who made it, how to extract, what was found.
- **`checksums.sha256`**: hashes of the expected input files and of every intermediate memory image, so that users know whether their copy is the same release.
- **`extract.py`**: from the user's disk image to `build/` (game files, memory images), checking every hash.
- **`make_all.py`** (or an equivalent): regenerates every product and runs every verification.
- **The register** (`analysis/registry/` or similar): the source file, the measurement script, the generated documents.
- **One folder per subsystem**, each with its model, its harness and its document. Experiments, with their controls, go in their own folder.
- **`.gitignore`**, excluding `build/` and every generated file.

`templates/` contains starting points for these files.

**Before publishing.** A study often starts in a private repository that keeps everything, game material included, so that nothing is lost. The public repository is a fresh one:

1. start from a copy without the game material;
2. check `git ls-files` against `LEGAL_AND_ETHICS.md`;
3. make sure every page and picture is generated, never committed;
4. publish the hashes of every release used.

## Working with an AI assistant

Both studies were carried out by a person directing an AI assistant (Claude, by Anthropic), which wrote most of the code and documentation. This protocol is what made that collaboration trustworthy.

Every claim had to pass an automated comparison with the original code, and the assistant's own mistakes surfaced the same way as anyone else's: a wrong reading of a sound command, a misread test, a profiler that credited the wrong routine.

The person's role is not only to approve. In Mutants, the person stopped a study that was going too fast, asked for the map of the game before the details, and called the register of routines essential. Whoever uses an assistant should say so, and should keep verification, not plausibility, as the criterion of truth.
