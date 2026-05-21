# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

mod-autobalance is an AzerothCore module that dynamically scales instance creature stats (health, mana, armor, damage, CC duration) based on the number of players present. It also supports level scaling, reward scaling (XP/money), and world damage/healing adjustments. The goal is to make dungeons and raids playable with fewer players than originally designed.

## Build and CI

This module is built as part of the AzerothCore project. There is no standalone build. To build:

1. Clone azerothcore-wotlk and place this module in `modules/mod-autobalance/`
2. Build with `-DMODULES=static` (or `dynamic`)
3. Copy `conf/AutoBalance.conf.dist` to your server's `etc/` directory

CI runs via `.github/workflows/core-build.yml`, which delegates to the shared `azerothcore/reusable-workflows` `core_build_modules.yml` workflow. It compiles the module against AzerothCore on push to `master` and on PRs.

There are no unit tests in this module. Validation is done by running the worldserver and using in-game commands (`.ab mapstat`, `.ab creaturestat`).

## Code Style

- C++ code style is checked by `python apps/codestyle/codestyle-cpp.py` (from the AzerothCore root)
- SQL code style: `python apps/codestyle/codestyle-sql.py`
- `.editorconfig`: 4-space indentation, UTF-8, 80-char line length, trailing whitespace trimmed

## Architecture

### Module Entry Point

`AB_loader.cpp` defines `Addmod_autobalanceScripts()` which calls `AddAutoBalanceScripts()` (in `AutoBalance.cpp`). The latter registers all script hooks:

- `AutoBalance_WorldScript` — server startup/config load
- `AutoBalance_PlayerScript` — player login/level change notifications
- `AutoBalance_UnitScript` — damage/healing/CC modification on units
- `AutoBalance_GameObjectScript` — destructible game object health scaling
- `AutoBalance_AllCreatureScript` — **core hook**: creature level selection, add/remove world, per-tick updates
- `AutoBalance_AllMapScript` — player enter/leave map tracking
- `AutoBalance_CommandScript` — `.ab` chat commands
- `AutoBalance_GlobalScript` — `ModifySpellDamageTaken`, `ModifyMeleeDamage`

### Core Scaling Flow

1. **Map tracking** (`ABAllMapScript`, `ABUtils`): When players enter/leave a map, `AutoBalanceMapInfo` is updated with player count, levels, and adjusted difficulty. Maps are enabled/disabled based on instance type and config.

2. **Creature scaling** (`ABAllCreatureScript`): `ModifyCreatureAttributes()` is the central function. It:
   - Calculates the default multiplier using `getDefaultMultiplier()` — a hyperbolic tangent (tanh) function parameterized by inflection point, curve floor, and curve ceiling
   - Applies stat modifiers (global, health, mana, armor, damage, CC duration) from config
   - Applies per-instance and per-creature overrides
   - Handles boss vs non-boss differentiation
   - Adjusts creature level if level scaling is enabled

3. **Real-time modification** (`ABUnitScript`): Hooks into `ModifyDamageDealt`, `ModifySpellDamageTaken`, `ModifyHealReceived`, `ModifyAuraDuration` to apply the computed multipliers during gameplay.

### Key Data Structures

All extend `DataMap::Base` for per-object storage on AzerothCore entities:

- **`AutoBalanceCreatureInfo`** (`ABCreatureInfo.h`) — per-creature scaling state: multipliers for each stat, level, summon info, relevance, activity status
- **`AutoBalanceMapInfo`** (`ABMapInfo.h`) — per-map state: player list, creature list, player counts, level info, combat locking, world multipliers
- **`AutoBalanceInflectionPointSettings`** (`ABInflectionPointSettings.h`) — inflection point value, curve floor, curve ceiling
- **`AutoBalanceStatModifiers`** (`ABStatModifiers.h`) — global/health/mana/armor/damage/CC duration modifier values
- **`AutoBalanceLevelScalingDynamicLevelSettings`** (`ABLevelScalingDynamicLevelSettings.h`) — dynamic level ceiling/floor/skip settings

### Utility Functions (`ABUtils`)

`ABUtils.h`/`ABUtils.cpp` contains the bulk of the calculation logic:
- `getDefaultMultiplier()` — tanh-based scaling curve
- `getInflectionPointSettings()` — resolves inflection config with per-instance/size overrides
- `getStatModifiers()` — resolves stat modifier config with per-instance/per-creature overrides
- `LoadMapSettings()` — initializes map config from the config file
- `UpdateMapDataIfNeeded()` — recalculates map stats when config or player count changes
- `isBossOrBossSummon()` — determines if a creature should use boss modifiers

### Script Manager (`ABScriptMgr`)

`ABScriptMgr` provides hook points for external scripts/modules to modify AutoBalance behavior:
- `OnBeforeModifyAttributes` — skip or modify before scaling
- `OnAfterDefaultMultiplier` — adjust the computed multiplier
- `OnBeforeUpdateStats` — final tuning before stats are applied

### Configuration

All settings are in `conf/AutoBalance.conf.dist`. Key config areas:
- **Enable/Disable**: Global toggle, per-instance-size toggles, per-instance-ID disable
- **Inflection Points**: Control the tanh scaling curve shape per instance size/type, with per-instance overrides
- **Stat Modifiers**: Per-stat multipliers (health, mana, armor, damage, CC duration) with boss variants, per-instance and per-creature overrides
- **Level Scaling**: Fixed or dynamic method, skip thresholds, per-instance dynamic level settings
- **Reward Scaling**: XP and money scaling based on fixed or dynamic method
- **Minimum Players**: Floor player count per instance type and per-instance-ID

Config values use `-1` as a sentinel to mean "use the less-specific default". Override priority (most specific wins): PerCreature > PerInstance > RaidSize-specific > Raid > Heroic/Normal default.

### In-Game Commands

- `.ab mapstat` — shows AB-computed map info (player count, multipliers, levels)
- `.ab creaturestat` — shows AB-computed creature info (targeted creature)
- `.ab setoffset <N>` — GM command to set global player count offset
- `.ab getoffset` — shows current offset

### Logging

Four logger channels (add to `worldserver.conf`):
- `Logger.module.AutoBalance` — main debug logs
- `Logger.module.AutoBalance_CombatLocking` — combat lock/unlock events
- `Logger.module.AutoBalance_DamageHealingCC` — real-time stat modification
- `Logger.module.AutoBalance_StatGeneration` — detailed calculation traces

## Commit Convention

Follow the template in `.git_commit_template.txt`:
```
Type(Scope/Subscope): Short description (max 50 chars)
```
Types: `feat`, `fix`, `refactor`, `style`, `docs`, `test`, `chore`
