# Elite (Firebird / Torus, 1985-1986), Amstrad CPC

Status: **idea**, scoped. Not started.

## The game

The space trading and combat game by David Braben and Ian Bell (BBC Micro, 1984). The Amstrad CPC
conversion was produced by Torus, like the ZX Spectrum one, and published by Firebird. MobyGames credits
the Z80 conversion to R. J. M. Pinto, D. M. N. Prior, M. Wighton and P. Mochan. The CPC version is
reported to be a port of the Spectrum version, with fewer ships (no Anaconda, no Transport) and some
differences in missions and titles.

## Why it is interesting

Philippe played it in its time and earned the title **Archangel**, with no way of checking at the time how
rare that was. His memory is of saving a planet from a pirate attack. In the documented versions, Archangel
is the reward of the **Thargoid Invasion** mission: destroy a space station taken over by Thargoids, guarded
by a swarm of their ships, which cannot be docked with; the reward is a hyperspace jammer and the title. The
alt.fan.elite FAQ gives the CPC version "Nova, Thargoid Base, Cloaking device, maybe more"; *Amstrad
Action* announced four special missions. Whether the CPC frames the mission differently is unknown.

## Scope: the strategic layer, not the flight

The BBC version is fully documented by Mark Moxon (https://elite.bbcelite.com/). As for *The Sentinel*,
the study is bounded to what the CPC adds or changes. Ship flight and combat are out of scope. In scope:

1. **The universe.** The BBC version generates 8 galaxies of 256 systems (2,048 in all) from three 16-bit
   seeds, "twisted" in a Tribonacci-like sequence; the galactic hyperdrive rolls each seed byte left, so
   the eighth jump returns to galaxy 1. Does the CPC generate the same 2,048 systems, byte for byte (name,
   position, economy, government, tech level, population, productivity, radius, description)? This is the
   fidelity test already made for *The Sentinel* on 204 landscapes.
2. **The markets.** Prices and quantities, their fluctuation, legal status and the police.
3. **The ranks.** Combat rating thresholds, legal status, how they are stored.
4. **The missions.** For each CPC mission: the trigger (kills, score, galaxy, rank, a counter), the
   sequence, the reward. This is the question no source answers for the CPC; for the Spectrum, the
   conditions had to be rediscovered by play in 2019. Archangel is the thread: what exactly did the player
   have to do, and how many players could have reached it?
5. **The save file.** The commander file's format, which records all of the above.

## What it needs

- The user's own disk image (DSK), with its SHA-256; a private repository.
- The existing CPC toolkit; possibly the 128 KB machine and the firmware file calls of the Mutants study.
- Mark Moxon's annotated BBC source, read locally only (it has no licence; never copied, as in the
  Sentinel study). The Spectrum version is a useful third point of comparison.

## Sources

- Mark Moxon, *Elite on the BBC Micro*: https://elite.bbcelite.com/ (deep dives "Twisting the system
  seeds", "Galaxy and system seeds", "Generating system data")
- alt.fan.elite FAQ, missions and versions: https://wiki.alioth.net/index.php/AFE_FAQ2 and
  https://wiki.alioth.net/index.php/AFE_FAQ3
- Frontier Astro, Amstrad CPC Elite: https://frontierastro.co.uk/Elite/amstrad.html
- Frontier forums, the Spectrum missions rediscovered:
  https://forums.frontier.co.uk/threads/missions-on-the-zx-spectrum-version-of-elite.545833/
- MobyGames, CPC credits: https://www.mobygames.com/game/1324/elite/credits/cpc/
