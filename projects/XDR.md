# XDR: X-Dazedly-Ray (UNIPACC, 1990), Mega Drive

Status: **idea**, scoped. Not started.

## The game

A horizontal shoot-'em-up released only in Japan, on 26 August 1990, by UNIPACC, a short-lived publisher
with no other game. Six stages. The credits, hidden in the ROM, give "TM AFFECT" (programmer Tsutomu
Yoshikawa, later president of Affect), "M.ESAKI" (designer Minoru Esaki) and "S.KANEDA" (composer, not
identified). Whether the studio Affect made the game is disputed: Affect did not exist yet, and its own
catalogue omits the game.

Its reputation is among the worst of the machine: in the reader ranking of *Beep! MegaDrive*, 519th of 520.

## Why it is interesting

Philippe finished the game in its time and played it again about thirty years later. His observation: the
ship's movement and handling are playable, yet frustrating to the point of being horrible, and the game
"should not be that bad". The question is what exactly was done wrong.

## What is reported (not verified)

- Contact with walls, scenery and ships is fatal; corridors are narrow; enemies can pass behind foreground
  obstacles, which are themselves fatal, and so can be neither seen nor shot (Bad Game Hall of Fame).
- At the highest speed setting, a tap moves the ship by a whole ship length (same source).
- The difficulty setting only changes enemy hit points: one hit in Easy, up to four in Hard.
- A death between a checkpoint and the boss can leave the player unable to rebuild their weapons.
- Short (about 14-20 minutes); stages 4-6 reuse the music of stages 1-3; five of six bosses share one tune.
- Brief slowdown on crowded screens; reports of enemy bullets disappearing, not reproduced in emulation.
- A contemporary review (*Raze*) cited "dodgy collision detection".

## What the ROM offers (The Cutting Room Floor)

- A debug menu (patch code `1E8A:FFFF`): Object Move Test, Hit Limit, Scroll Test, Map Position. What
  "Hit Limit" does is unknown; it may concern collisions.
- Invincibility with contact kills: word `1E88` set to any nonzero value.
- Hidden staff credits, skipped by a branch (`2E36:4E714E71` shows them).

## Hypotheses to test

The feel of the ship may come from three measurable faults, each correctable without touching the stages:

1. **Coarse steps.** Position kept in whole pixels, with no fractional part and no acceleration ramp, so
   that the smallest move at speed is too large. A 100 ms tap is 6 frames at 60 Hz: at 4 px a frame, 24 px,
   about a ship length.
2. **Latency.** The pad read every other frame, or the logic running at 30 Hz, or the input applied one
   frame late.
3. **Collision box.** A box larger than the drawn ship.

If the three measures are normal, the fault is in the stage design, and the game is bad by design. The
study must keep the two apart: a fault that can be proved (a box larger than the sprite) is not the same as
a matter of taste (fatal scenery).

## Scope of a first study

The ship in stage 1 only: pad reading, movement at each speed setting, collision with scenery and enemies.
Enemies, bosses, sound and display stay out unless the question leads there.

## What it needs

- The user's own dump of the cartridge, with its SHA-256; a private repository (e.g. `game-history-md-xdr`).
- A 68000 core: Musashi (C), compiled in the workspace; GitHub and a C compiler were available on
  2026-12-05.
- A minimal Mega Drive bus: ROM, 64 KB of work RAM, joypad port, vertical interrupt; the VDP stubbed (writes
  logged), the Z80 held in reset.
- A 68000 disassembler, and harnesses in the style of the CPC studies.

Estimated cost, with a 50 % margin: 100-150 k tokens for the base (ROM booting to a game driven by simulated
input), as much again for the ship's model and its checks, about 250-400 k tokens in all. The base would
serve every later Mega Drive cartridge study.

A first measurement can be made by hand in an emulator with frame advance and a RAM viewer (BlastEm, Genesis
Plus GX): the step in pixels per frame at each speed, the latency in frames, the gap between the collision
box and the sprite.

## Sources

- Sega Retro: https://www.segaretro.org/XDR
- The Cutting Room Floor: https://tcrf.net/XDR:_X-Dazedly-Ray
- Bad Game Hall of Fame: https://badgamehalloffame.com/xdr-x-dazedly-ray
- Sega-16 review: https://www.sega-16.com/?p=8282
- Wikipedia: https://en.wikipedia.org/wiki/XDR_(video_game)
