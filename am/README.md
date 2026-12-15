# Arsenal Mastery for OpenRAC

Ratchet & Clank 3 style weapon levels (V1 to V8) for Ratchet & Clank: Going Commando in OpenRAC.
A port of the RAC-RS mod of the same name (MIT, by rac-rs). Levels come from the weapon XP the game
already keeps and saves, so there is no extra save data. A level raises the weapon's damage and nothing
else; V3 is the game's own upgrade (Lancer -> Heavy Lancer ...). The XP table, the damage curves and
the enemy rebalance are the original's, generated from its own data files (`tools/gen_data.py`).

**Status: 0.1.0, built and simulated, never run in the game.** See "What is untested".

## Ported
- Levels V1-V5 (V8 in Challenge Mode), "All 8" cap, start-level sandbox, XP rate.
- Form changes by level: V3 evolves; Mega / Ultra by level in Challenge Mode (setting `mega`).
- Mega purchase keeps the weapon's XP and level.
- Level power (x1.25 ... x3 / x3.75), the "no weaker weapon" floor for Lava Gun and Hoverbomb Gun,
  Weapon damage multiplier, Enemy rebalance (Off / Standard / Hard). Damage goes into the weapon's own
  table rows, so it can make the killing blow.
- Level-up panel (overlay). Settings and presets.

## Not ported (yet)
- **Level badges and XP bars on the pause menu's Weapons page.** OpenRAC has no hook for text on that
  page; the `xp_display` setting is dropped.
- **The game's upgrade scene for every level** is "experimental". The default is "Only when the weapon
  changes" (V3 / Mega / Ultra), where the game's own scene plays. For other levels the mod calls the
  game's in-hand upgrade animation itself; the game's popup text after it may not fit a level that
  changes nothing (RAC-RS had a hook to fix that text; OpenRAC has none in the SDK I read).
- With scene = Off the XP bar stays full (no experience goal is written).

## How it differs from the RAC-RS mod
- Native C++ (OpenRAC script mods have no weapon table, overlay or game-function access).
- The item table comes from the game's own address, checked by content; `weapon_record` is the fallback.
- The game's own level-up check compares `XP >> 5` with the goal, so it fires up to 31 XP after a level's
  XP; the mod's fallback covers a level the check does not start.
- Hooks: `rac2.weapon.level_up`, `rac2.item.upgrade`, `rac2.level.load`.

## What is untested
Everything that touches the real game. `tests/logic_test.cpp` checks the rules against the RAC-RS README's
numbers; `tests/sim_test.cpp` plays the built mod through a fake game. The fake game's behaviour comes from
the SDK's documentation and the NG++ source, not from the real code. In particular unverified:
- the memory addresses of the weapon XP / row / owned arrays and the hero on the three discs (taken from
  NG++'s `discs.h`; the mod checks the item table by content but not these);
- that `loaded_level()` uses the numbering of the story-order table (rebalance depends on it);
- whether the game's own check tests the rows the mod sets goals on (the fallback exists for that);
- the upgrade-animation function names (`func_L00_...`) per disc; if missing, the mod logs a warning;
- the panel's position and look.
The log (`mod.info`) names each damage write, form step and level-up: send it with any bug report.
Known limit (as in the original): switching the mod off mid-level leaves levelled damage until the next load.

## Build
    python3 tools/fetch_sdk.py
    cmake -S . -B build -G Ninja
    cmake --build build
    cmake --build build --target logic_test sim_test && ctest --test-dir build
    python3 .sdk/openrac-mod-sdk-*/tools/package_mod.py build/package/arsenal_mastery -o dist
`.github/workflows/build.yml` (the SDK's template) builds the Windows package on a pushed tag.

## Licence
MIT, see LICENSE. The addresses in `src/discs.hpp` are facts about the game (rac2-decomp, and the GPL-3.0
NG++ mod's `discs.h` which names them); no NG++ code is copied.
