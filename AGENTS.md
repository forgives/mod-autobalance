# AGENTS.md — mod-autobalance Architecture Overview

## Project Overview

**mod-autobalance** is an AzerothCore module that dynamically scales creature attributes (health, mana, damage, armor, CC duration) based on the number of players in an instance. This allows instances to be played with fewer players than designed. The core algorithm uses a **hyperbolic tangent (Inflection Point) curve** to determine attribute multipliers at different player counts.

- **Version:** 2.2.0 | **License:** GPL-2.0 | **Language:** C++17
- **Minimum AzerothCore requirement:** commit `f127e583aae3cfa51a77d056c1892a7de07ffb52`
- **Module entry point:** `src/AB_loader.cpp` — `Addmod_autobalanceScripts()` called by AzerothCore loader
- **Script registration:** `src/AutoBalance.cpp` — `AddAutoBalanceScripts()` registers 8 script hooks

### Script Architecture (8 hooks)

| Script | Base Class | File | Responsibility |
|---|---|---|---|
| `AutoBalance_WorldScript` | `WorldScript` | `ABWorldScript.cpp/h` | Config loading, global variable init |
| `AutoBalance_PlayerScript` | `PlayerScript` | `ABPlayerScript.cpp/h` | Login announcements, level changes, XP/gold scaling, combat locking |
| `AutoBalance_UnitScript` | `UnitScript` | `ABUnitScript.cpp/h` | Real-time damage/heal/CC duration modification |
| `AutoBalance_GameObjectScript` | `AllGameObjectScript` | `ABGameObjectScript.cpp/h` | Destructible GO damage/heal modification |
| `AutoBalance_AllCreatureScript` | `AllCreatureScript` | `ABAllCreatureScript.cpp/h` | **Core**: creature attribute calculation and application |
| `AutoBalance_AllMapScript` | `AllMapScript` | `ABAllMapScript.cpp/h` | Player enter/leave instance tracking |
| `AutoBalance_CommandScript` | `CommandScript` | `ABCommandScript.cpp/h` | `.ab` GM/player commands |
| `AutoBalance_GlobalScript` | `GlobalScript` | `ABGlobalScript.cpp/h` | Instance completion rewards |

### Data Model

- **`AutoBalanceCreatureInfo`** (`ABCreatureInfo.h`) — per-creature AB data (multipliers, level, state flags), attached via `CustomData`
- **`AutoBalanceMapInfo`** (`ABMapInfo.h`) — per-map AB data (player count, level range, world multiplier), attached via `CustomData`
- **`AutoBalanceInflectionPointSettings`** (`ABInflectionPointSettings.h`) — inflection point curve parameters
- **`AutoBalanceStatModifiers`** (`ABStatModifiers.h`) — stat modifiers (global, health, mana, armor, damage, ccduration)
- **`AutoBalanceLevelScalingDynamicLevelSettings`** (`ABLevelScalingDynamicLevelSettings.h`) — dynamic level scaling settings

### Extension System

- **`ABModuleScript`** (`ABModuleScript.h/cpp`) — custom `ModuleScript` base class with 3 virtual hooks:
  - `OnBeforeModifyAttributes` — can skip autobalancing for a creature
  - `OnAfterDefaultMultiplier` — can modify the calculated multiplier
  - `OnBeforeUpdateStats` — can adjust final stat values before application
- **`ABScriptMgr`** (`ABScriptMgr.h/cpp`) — singleton manager dispatching `ABModuleScript` hook calls; accessed via `sABScriptMgr` macro

### Core Algorithm Flow

1. Config loaded → `ABWorldScript::SetInitialWorldSettings()` reads all `AutoBalance.*` options
2. Player enters instance → `ABAllMapScript` updates map player data
3. Creature created → `ABAllCreatureScript::OnBeforeCreatureSelectLevel()` → `ModifyCreatureAttributes()` calculates and applies scaling
4. Multiplier calculation: `defaultMultiplier` (Inflection Point curve) × `statMod_global` × `statMod_health/mana/armor/damage`
5. Level scaling: `fixed` (unify to highest player level) or `dynamic` (preserve creature level differences)
6. Real-time damage/heal modification → `ABUnitScript` applies multipliers per event
7. Config hot-reload → tracked via `globalConfigTime` / `mapConfigTime` timestamps

## Build & Commands

This module has **no independent build system**. It compiles as an AzerothCore submodule — AzerothCore's CMake automatically discovers `src/*.cpp` files.

- **Build:** Run `cmake` + `make` from the AzerothCore root directory
- **CI:** `.github/workflows/core-build.yml` uses AzerothCore reusable workflow for compilation check only
- **No automated tests** — verification is done in-game via commands and logging
- **In-game commands:**
  - `.ab setoffset <value>` — set map offset (GM only, `SEC_GAMEMASTER`)
  - `.ab getoffset` — show current map offset (all players)
  - `.ab mapstat` — show current map AB settings (all players)
  - `.ab creaturestat` — show target creature AB settings (all players)
- **Config reload:** `.reload config` in-game to hot-reload without restart

## Code Style

### Naming Conventions

| Type | Convention | Example |
|---|---|---|
| Script classes | `AutoBalance_<ScriptType>` | `AutoBalance_AllCreatureScript` |
| Non-script classes/files | `AB<Name>` | `ABScriptMgr`, `ABUtils.cpp` |
| Enums | `AUTOBALANCE_<NAME>` | `AUTOBALANCE_SCALING_DYNAMIC` |
| Singleton access | `sAB<Name>` | `sABScriptMgr` |
| Config keys | `AutoBalance.<Category>.<SubCategory>` | `AutoBalance.InflectionPoint.CurveFloor` |
| Global variables | camelCase | `EnableGlobal`, `InflectionPoint` |
| Member variables | camelCase | `instancePlayerCount`, `selectedLevel` |

### Code Organization

- Header guards: `#ifndef __AB_<NAME>_H` / `#define __AB_<NAME>_H`
- Every file has AzerothCore GPL copyright header
- Include order: project headers → AzerothCore headers → STL headers
- Logging: `LOG_DEBUG`/`LOG_INFO`/`LOG_WARN`/`LOG_ERROR` with logger names `module.AutoBalance*`
- Config access: `sConfigMgr->GetOption<T>(key, defaultValue, logMissing)` with fallback to deprecated keys

### Git Commit Convention

Defined in `.git_commit_template.txt` — Conventional Commits format:
- **Format:** `Type(Scope/Subscope): short description`
- **Types:** feat, fix, refactor, style, docs, test, chore
- **Scopes:** CORE (C++ code), DB (database)
- **PR template:** `pull_request_template.md`

## Testing

No automated test framework is integrated. Testing is manual:

- **In-game commands:** `.ab mapstat`, `.ab creaturestat` to inspect runtime values
- **Logging:** 4 dedicated loggers — `module.AutoBalance`, `module.AutoBalance_CombatLocking`, `module.AutoBalance_DamageHealingCC`, `module.AutoBalance_StatGeneration`
- **Config hot-reload:** `.reload config` to test configuration changes without restart
- **CI:** GitHub Actions only validates compilation, no runtime tests

## Security

### Command Permissions

- `.ab setoffset` requires `SEC_GAMEMASTER` — GM-only
- `.ab getoffset` / `.ab mapstat` / `.ab creaturestat` — `SEC_PLAYER` (all players)
- GM players are excluded from player count (`IsGameMaster()` check)

### Input Validation & Safeguards

- Config values have defaults; invalid enum strings (e.g., `LevelScaling.Method`) fall back to defaults with `LOG_ERROR`
- Attribute multipliers have minimum value protection (`MinHPModifier`, `MinManaModifier`, `MinDamageModifier`, `MinCCDurationModifier`)
- CC duration has maximum value cap (`MaxCCDurationModifier`)
- Specific spell IDs excluded from modification (`spellIdsThatSpendPlayerHealth`, `spellIdsToNeverModify`)

### Combat Locking Mechanism

- Players leaving an instance during combat lock the difficulty to no less than current player count, preventing exploit by leaving to reduce difficulty
- Auto-unlocks when combat ends

### Known Risks

- `HandleABSetOffsetCommand` uses `atoi` instead of safer parsing
- Global variables (`extern`) are not thread-safe, but AzerothCore worldserver is single-threaded so this is acceptable
- `PerInstance` config string parsing (comma/space-delimited) lacks strict format validation

## Configuration

### Config File

- **Template:** `conf/AutoBalance.conf.dist` (986 lines, extremely detailed)
- **Header:** `[worldserver]` — belongs to worldserver process
- **Deployment:** Copy to `AutoBalance.conf` for customization

### Config Hierarchy (specific overrides general)

1. **Global toggle** — `AutoBalance.Enable.Global`
2. **By instance size/difficulty** — `AutoBalance.Enable.5M`, `.10M`, `.25MHeroic`, etc.
3. **Per-instance disable** — `AutoBalance.Disable.PerInstance`
4. **Inflection Point curves** — separate settings for 5M/Heroic5M/Raid/HeroicRaid
5. **By raid size override** — `InflectionPointRaid10M`, `Raid25M`, `Raid40M`
6. **Per-instance override** — `AutoBalance.InflectionPoint.PerInstance`
7. **StatModifiers** — same hierarchy (global → size → boss → per-instance → per-creature)
8. **Per-creature override** — `AutoBalance.StatModifier.PerCreature`

### Config Hot-Reload

- Supported via `.reload config` command
- `globalConfigTime` timestamp tracks config changes
- Each map/creature has its own `mapConfigTime` for re-calculation decisions

### Deprecated Config Keys

Deprecated variables listed at bottom of config file. Backward compatibility implemented via:
```cpp
sConfigMgr->GetOption<T>(newKey, sConfigMgr->GetOption<T>(oldKey, defaultValue, false), false)
```
`LOG_WARN` emitted when deprecated keys are detected.

### Internationalization

- `Message.cpp/h` — full i18n system supporting 9 locales (enUS, koKR, frFR, deDE, zhCN, zhTW, esES, esMX, ruRU)
- Use `ABGetLocaleText(locale, titleType)` to get locale-specific text
