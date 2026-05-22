# mod-autobalance 项目详细分析报告

> 分析日期: 2026-05-21
> 模块版本: 2.2.0
> 当前分支: feat/forg
> 兼容性: AzerothCore master (^3.0.0)

---

## 目录

1. [项目概述](#1-项目概述)
2. [目录结构](#2-目录结构)
3. [代码统计](#3-代码统计)
4. [构建系统](#4-构建系统)
5. [架构设计](#5-架构设计)
6. [源码文件详解](#6-源码文件详解)
7. [核心算法](#7-核心算法)
8. [配置系统](#8-配置系统)
9. [游戏内命令](#9-游戏内命令)
10. [国际化支持](#10-国际化支持)
11. [数据库依赖](#11-数据库依赖)
12. [线程安全分析](#12-线程安全分析)
13. [Git 历史与贡献者](#13-git-历史与贡献者)
14. [设计亮点与潜在问题](#14-设计亮点与潜在问题)

---

## 1. 项目概述

**mod-autobalance** 是一个 AzerothCore 模块，用于在 WoW WotLK (3.3.5a) 私服中动态调整副本和团队中怪物的属性（生命值、法力值、护甲、伤害），使其基于实际玩家数量进行缩放。

### 核心功能

| 功能 | 说明 |
|------|------|
| **属性缩放** | 根据玩家数量动态调整怪物的血量、蓝量、护甲、伤害 |
| **等级缩放** | 根据最高等级玩家调整怪物等级（固定/动态两种模式） |
| **CC 持续时间缩放** | 调整控制技能（眩晕、恐惧、魅惑等）的持续时间 |
| **奖励缩放** | 按比例调整经验值和金币掉落 |
| **战斗锁定** | 进入战斗后锁定难度，防止战斗中难度突变 |
| **可破坏建筑** | 调整攻城建筑受到的伤害 |
| **Boss 奖励** | 完成旧内容 Boss 后发放代币奖励（实验性） |
| **第三方扩展** | 提供 ABModuleScript 接口供其他模块扩展 |

### 设计目标

- **单人可玩**: 使原本需要多人的副本可以单人或少量玩家完成
- **平滑缩放**: 使用双曲正切（tanh）S 曲线实现平滑的难度过渡
- **高度可配置**: 200+ 配置项，支持全局/副本类型/单个副本/单个生物四个层级的覆盖
- **零数据库依赖**: 纯 C++ 实现，无需修改数据库

---

## 2. 目录结构

```
mod-autobalance/
├── .editorconfig                    # 编辑器配置（UTF-8, 4空格缩进, 80字符行宽）
├── .gitattributes                   # Git 行尾和二进制文件检测规则
├── .git_commit_template.txt         # 约定式提交模板
├── .gitignore                       # 忽略规则
├── acore-module.json                # AzerothCore 模块元数据
├── icon.png                         # 模块图标
├── include.sh                       # 构建系统集成钩子（空文件）
├── pull_request_template.md         # PR 模板
├── README.md                        # 项目文档
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml           # Bug 报告表单
│   │   └── feature_request.yml      # 功能请求表单
│   └── workflows/
│       └── core-build.yml           # GitHub Actions CI
│
├── analysis/                        # 分析报告目录（本文件所在位置）
│
├── conf/
│   └── AutoBalance.conf.dist        # 配置文件模板（986行）
│
└── src/
    ├── AB_loader.cpp                # 模块入口点（6行）
    ├── AutoBalance.cpp              # 脚本注册（85行）
    ├── AutoBalance.h                # 核心枚举和结构体（35行）
    │
    ├── ABAllCreatureScript.cpp      # 生物缩放引擎（1622行，最大逻辑文件）
    ├── ABAllCreatureScript.h        # AllCreatureScript 钩子声明
    ├── ABAllMapScript.cpp           # 玩家进出副本处理（227行）
    ├── ABAllMapScript.h             # AllMapScript 钩子声明
    ├── ABCommandScript.cpp          # 游戏内聊天命令（186行）
    ├── ABCommandScript.h            # CommandScript 声明
    ├── ABConfig.cpp                 # 全局配置变量定义（349行）
    ├── ABConfig.h                   # 配置变量 extern 声明（321行）
    ├── ABCreatureInfo.h             # 每生物数据类（60行）
    ├── ABGameObjectScript.cpp       # 可破坏建筑伤害缩放（176行）
    ├── ABGameObjectScript.h         # GameObjectScript 钩子声明
    ├── ABGlobalScript.cpp           # 首领击杀奖励系统（45行）
    ├── ABGlobalScript.h             # GlobalScript 钩子声明
    ├── ABInflectionPointSettings.h  # 拐点设置数据类（22行）
    ├── ABLevelScalingDynamicLevelSettings.h  # 动态等级设置数据类（23行）
    ├── ABMapInfo.h                  # 每副本数据类（62行）
    ├── ABModuleScript.cpp           # 模块脚本注册实现
    ├── ABModuleScript.h             # 第三方扩展接口（30行）
    ├── ABPlayerScript.cpp           # 玩家脚本（登录/经验/金币/战斗锁定，242行）
    ├── ABPlayerScript.h             # PlayerScript 钩子声明
    ├── ABScriptMgr.cpp              # 脚本管理器单例（54行）
    ├── ABScriptMgr.h                # 脚本管理器声明（32行）
    ├── ABStatModifiers.h            # 属性修正数据类（25行）
    ├── ABUnitScript.cpp             # 实时伤害/治疗/CC修正（557行）
    ├── ABUnitScript.h               # UnitScript 钩子声明
    ├── ABUtils.cpp                  # 核心工具函数（3071行，最大文件）
    ├── ABUtils.h                    # 工具函数声明
    ├── ABWorldScript.cpp            # 配置加载（500行）
    ├── ABWorldScript.h              # WorldScript 钩子声明
    ├── Message.cpp                  # 国际化文本（569行，9种语言）
    └── Message.h                    # 国际化函数声明
```

---

## 3. 代码统计

| 指标 | 数值 |
|------|------|
| 源文件总数 | 34 个（15 .cpp + 19 .h） |
| C++ 源代码总行数 | ~8,635 行 |
| .cpp 文件行数 | ~7,700 行 |
| .h 文件行数 | ~935 行 |
| 配置文件行数 | 986 行 |
| 支持语言数 | 9 种（enUS, koKR, frFR, deDE, zhCN, zhTW, esES, esMX, ruRU） |
| 配置选项数量 | 200+ 个 |
| 提交总数 | 174 次 |
| 贡献者总数 | 37 人 |
| 项目起始时间 | 2016-12-01 |
| 最近更新 | 2026-01-16 |

### 按文件大小排序

| 文件 | 行数 | 职责 |
|------|------|------|
| `ABUtils.cpp` | 3,071 | 核心工具函数（缩放曲线、配置解析、地图数据管理） |
| `ABAllCreatureScript.cpp` | 1,622 | 生物缩放引擎（生命周期钩子、属性修改） |
| `AutoBalance.conf.dist` | 986 | 配置文件模板 |
| `Message.cpp` | 569 | 国际化文本 |
| `ABUnitScript.cpp` | 557 | 实时伤害/治疗/CC修正 |
| `ABWorldScript.cpp` | ~500 | 配置加载 |
| `ABConfig.cpp` | 349 | 全局变量定义 |
| `ABConfig.h` | 321 | 配置变量声明 |
| `ABPlayerScript.cpp` | 242 | 玩家脚本 |
| `ABAllMapScript.cpp` | 227 | 副本地图脚本 |
| `ABCommandScript.cpp` | 186 | 游戏内命令 |
| `ABGameObjectScript.cpp` | 176 | 可破坏建筑 |

---

## 4. 构建系统

本模块使用 AzerothCore 标准模块构建系统，**没有独立的 CMakeLists.txt**。

### 构建集成方式

1. **`acore-module.json`** — 声明模块元数据：
   ```json
   {
     "name": "mod-autobalance",
     "version": "2.2.0",
     "azerothcore": {
       "branch": "master",
       "compatible": "^3.0.0"
     }
   }
   ```

2. **`include.sh`** — AzerothCore 构建系统调用此脚本包含模块源码目录

3. **`.github/workflows/core-build.yml`** — CI 流水线，使用 AzerothCore 的可复用工作流 `core_build_modules.yml` 在推送和 PR 时编译模块

### 安装方式

```bash
cd modules
git clone https://github.com/azerothcore/mod-autobalance.git
# 重新编译 AzerothCore
```

---

## 5. 架构设计

### 5.1 脚本钩子系统

模块通过 AzerothCore 的 `ScriptMgr` 注册 8 个脚本类，覆盖完整的生物生命周期：

```
┌─────────────────────────────────────────────────────────────┐
│                    AzerothCore ScriptMgr                     │
├─────────────────────────────────────────────────────────────┤
│  WorldScript        → 配置加载（启动/热重载）                  │
│  AllCreatureScript  → 生物生命周期（生成/更新/销毁）            │
│  AllMapScript       → 玩家进出副本                             │
│  PlayerScript       → 玩家事件（登录/升级/经验/战斗）           │
│  UnitScript         → 伤害/治疗/CC 实时修正                    │
│  AllGameObjectScript→ 可破坏建筑伤害修正                       │
│  GlobalScript       → 首领击杀奖励                            │
│  CommandScript      → 游戏内命令                              │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              ABModuleScript（第三方扩展接口）                   │
│  OnBeforeModifyAttributes()   → 修改前拦截                    │
│  OnAfterDefaultMultiplier()   → 修改乘数                      │
│  OnBeforeUpdateStats()        → 修改最终属性                   │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 数据存储架构

模块使用 AzerothCore 的 `DataMap::Base` 系统在运行时附加数据，**无需数据库修改**：

```
Creature 对象
  └── CustomData → AutoBalanceCreatureInfo
        ├── selectedLevel (uint8)
        ├── DamageMultiplier / HealthMultiplier / ... (float)
        ├── ScaledDamageMultiplier / ScaledHealthMultiplier / ... (float)
        ├── CCDurationMultiplier (float)
        ├── XPModifier / MoneyModifier (float)
        ├── summoner (Creature*)
        ├── isCloneOfSummoner (bool)
        └── relevance (Relevance)

Map 对象
  └── CustomData → AutoBalanceMapInfo
        ├── allMapCreatures (vector<Creature*>)
        ├── allMapPlayers (vector<Player*>)
        ├── enabled (bool)
        ├── playerCount / adjustedPlayerCount (uint8)
        ├── highestPlayerLevel / lowestPlayerLevel (uint8)
        ├── worldDamageHealingMultiplier / worldHealthMultiplier (float)
        ├── combatLocked (bool)
        └── levelScaling 配置...
```

### 5.3 配置层级体系

配置采用四级覆盖体系，优先级从低到高：

```
全局默认值（ABConfig.cpp 硬编码）
    ↓ 覆盖
副本类型配置（5M/10M/25M/... × Normal/Heroic）
    ↓ 覆盖
单个副本覆盖（PerInstance 配置项，使用 -1 跳过）
    ↓ 覆盖
单个生物覆盖（PerCreature 配置项）
```

### 5.4 核心数据流

```
玩家进入副本
    │
    ▼
OnPlayerEnterAll()
    ├── AddPlayerToMap()
    ├── UpdateMapPlayerStats() → 计算 adjustedPlayerCount
    └── 遍历 allMapCreatures → ModifyCreatureAttributes()
                                    │
                                    ▼
                          ┌─────────────────────────┐
                          │  1. 相关性检查            │
                          │  2. 等级缩放计算          │
                          │  3. 拐点乘数计算 (tanh)   │
                          │  4. 属性修正查找          │
                          │  5. 生命/法力/护甲/伤害    │
                          │  6. 等级缩放调整          │
                          │  7. 应用最终值            │
                          │  8. 奖励缩放计算          │
                          └─────────────────────────┘
```

---

## 6. 源码文件详解

### 6.1 入口与注册

**`AB_loader.cpp`** (6行)
- 模块入口点，AzerothCore 模块系统调用 `Addmod_autobalanceScripts()`
- 该函数调用 `AddAutoBalanceScripts()`

**`AutoBalance.cpp`** (85行)
- 堆分配并注册所有 8 个脚本对象
- 通过 `ScriptMgr` 构造函数自注册机制

### 6.2 配置系统

**`ABConfig.h`** (321行)
- extern 声明 200+ 全局配置变量
- 包含覆盖映射类型定义（`std::map<uint32, AutoBalanceInflectionPointSettings>` 等）
- 硬编码例外列表声明

**`ABConfig.cpp`** (349行)
- 定义所有全局变量及默认值
- 硬编码三个特殊列表：
  - `spellIdsThatSpendPlayerHealth` — 24 个消耗生命值的法术（鲜血分流、生命分流等）
  - `spellIdsToNeverModify` — 1 个永不修改的法术（双子共鸣，AQ40）
  - `creatureIDsThatAreNotClones` — 1 个非克隆生物（卡拉赞 猎手阿图门合体形态）

**`ABWorldScript.cpp`** (~500行)
- `OnBeforeConfigLoad(bool reload)` — 服务器启动和 `.reload config` 时触发
- `SetInitialWorldSettings()` — 清除所有映射，读取 200+ 配置项
- 处理向后兼容的废弃配置项检测和警告
- 层级回退：每种团队规模的配置回退到通用团队配置

### 6.3 核心缩放引擎

**`ABAllCreatureScript.cpp`** (1622行) — 模块核心

| 钩子 | 触发时机 | 功能 |
|------|----------|------|
| `OnBeforeCreatureSelectLevel` | 生物生成前 | 创建数据对象，添加到追踪列表，计算目标等级 |
| `OnCreatureSelectLevel` | 等级选择后 | 再次应用属性修改，存储初始最大生命值 |
| `OnCreatureAddWorld` | 进入世界后 | 验证等级和最大生命值是否正确 |
| `OnAllCreatureUpdate` | 每次更新 tick | 检测配置变更，重置并重新应用缩放 |
| `OnCreatureRemoveWorld` | 离开世界时 | 从追踪列表移除 |

**`ModifyCreatureAttributes()`** (~1000行) — 核心缩放函数

执行流程：
1. 相关性和等级范围检查
2. 等级缩放（固定/动态模式）
3. 拐点乘数计算（通过 `getDefaultMultiplier()`）
4. 属性修正查找（通过 `getStatModifiers()`）
5. 生命值、法力值、护甲、伤害、CC 持续时间乘数计算
6. 基于等级的缩放调整（使用新等级的基础属性）
7. 应用最终值到生物（`SetMaxHealth`, `SetMaxPower`, `SetArmor` 等）
8. 按比例调整当前生命值/法力值（保持百分比不变）
9. 处理召唤物克隆检测和生命值保持
10. 计算奖励缩放（经验/金币修正）

**`_isSummonCloneOfSummoner()`** — 基于评分的启发式算法

判断召唤物是否为其召唤者的"克隆"：
- 相同 entry +2 分
- 相同生命值 +3 分
- 相同生物类型 +1 分
- 相同名称 +2 分
- 相同 display ID +1 分
- 阈值 ≥ 5 判定为克隆

### 6.4 实时伤害修正

**`ABUnitScript.cpp`** (557行)

修改运行时的伤害和治疗：

| 钩子 | 功能 |
|------|------|
| `ModifyPeriodicDamageAurasTick` | 调整持续伤害/治疗 tick |
| `ModifySpellDamageTaken` | 调整法术伤害/治疗 |
| `ModifyMeleeDamage` | 调整近战伤害 |
| `ModifyHealReceived` | 调整受到的治疗 |
| `OnAuraApply` | 调整 CC 持续时间 |

**伤害修正决策矩阵** (`_Modify_Damage_Healing`)：

| 来源 | 目标 | 使用的乘数 |
|------|------|-----------|
| 玩家 | 自身（治疗） | 不修改 |
| 玩家 | 自身（伤害） | `scaledWorldDamageHealingMultiplier` |
| 玩家 | 其他 | 不修改 |
| 玩家宠物/召唤物 | 任何 | 不修改 |
| 生物 | 玩家（治疗） | `scaledWorldDamageHealingMultiplier` |
| 生物 | 玩家（法术伤害） | `scaledWorldDamageHealingMultiplier` |
| 生物 | 玩家（百分比伤害） | `worldDamageHealingMultiplier`（未缩放） |
| 生物 | 玩家（生物伤害） | 源生物的 `ScaledDamageMultiplier` |
| 生物 | 玩家（百分比生物伤害） | 源生物的 `DamageMultiplier`（未缩放） |

**关键设计**: "缩放"与"未缩放"乘数的区分至关重要 — 带有 `SPELL_AURA_PERIODIC_DAMAGE_PERCENT` 的法术按目标生命值百分比造成伤害，如果再使用等级缩放后的伤害乘数会导致双重缩放。

### 6.5 地图与玩家管理

**`ABAllMapScript.cpp`** (227行)
- `OnPlayerEnterAll()` — 添加玩家到副本，重新计算属性，发送本地化通知
- `OnPlayerLeaveAll()` — 移除玩家，重新计算，处理战斗锁定通知

**`ABPlayerScript.cpp`** (242行)
- `OnPlayerLogin` — 登录公告
- `OnPlayerLevelChanged` — 等级变化时更新副本统计
- `OnPlayerGiveXP` — 经验乘数（动态：基于生物血量/伤害比；固定：基于玩家/最大玩家比）
- `OnPlayerBeforeLootMoney` — 金币乘数（同上逻辑）
- `OnPlayerEnterCombat` — 锁定副本难度
- `OnPlayerLeaveCombat` — 所有玩家离开战斗后解锁

**战斗锁定机制**:
```
任何玩家进入战斗
    → combatLocked = true
    → combatLockMinPlayers = 当前玩家数
    → 战斗期间离开的玩家不会降低调整后的玩家数
所有玩家离开战斗
    → 解锁，重新计算副本难度
```

### 6.6 其他脚本

**`ABGameObjectScript.cpp`** (176行)
- 修改可破坏建筑（攻城载具、门等）受到的伤害
- 使用副本的 `worldHealthMultiplier` 按比例调整

**`ABGlobalScript.cpp`** (45行)
- Boss 击杀时，为旧内容（启用等级缩放的副本）中的满级玩家发放代币奖励
- 奖励数量 = 1 + 难度等级

**`ABCommandScript.cpp`** (186行)
- 实现 `.ab` 命令组（别名 `.autobalance`）
- 4 个子命令：`setoffset`, `getoffset`, `mapstat`, `creaturestat`

### 6.7 扩展接口

**`ABModuleScript.h`** (30行)
- 定义 `ABModuleScript` 基类，提供 3 个虚函数钩子供第三方模块扩展

**`ABScriptMgr.h/cpp`** (32行 + 54行)
- 单例管理器，向所有注册的 `ABModuleScript` 实例分发钩子
- 使用 `IsValidBoolScript` 模式，任何返回 `false` 的钩子可取消操作

### 6.8 数据类

| 类 | 文件 | 字段数 | 用途 |
|----|------|--------|------|
| `AutoBalanceCreatureInfo` | `ABCreatureInfo.h` | 25+ | 每生物缩放状态 |
| `AutoBalanceMapInfo` | `ABMapInfo.h` | 29 | 每副本缩放状态 |
| `AutoBalanceInflectionPointSettings` | `ABInflectionPointSettings.h` | 3 | 拐点曲线参数 |
| `AutoBalanceLevelScalingDynamicLevelSettings` | `ABLevelScalingDynamicLevelSettings.h` | 4 | 动态等级缩放设置 |
| `AutoBalanceStatModifiers` | `ABStatModifiers.h` | 6 | 属性修正值 |

### 6.9 核心工具函数

**`ABUtils.cpp`** (3071行) — 模块最大的文件

| 函数 | 行数 | 功能 |
|------|------|------|
| `AddCreatureToMapCreatureList` | ~470 | 复杂的生物追踪列表管理（召唤物处理、克隆检测、距离过滤） |
| `getDefaultMultiplier` | ~30 | 核心数学函数：tanh S 曲线缩放乘数 |
| `getWorldMultiplier` | ~80 | 世界/环境伤害治疗乘数计算 |
| `getInflectionPointSettings` | ~60 | 根据副本类型选择拐点设置 |
| `getStatModifiers` | ~80 | 根据副本类型选择属性修正 |
| `UpdateMapDataIfNeeded` | ~100 | 主协调器：检查过期数据，刷新设置 |
| `UpdateMapPlayerStats` | ~80 | 重新计算玩家数，处理战斗锁定 |
| `LoadMapSettings` | ~80 | 加载每副本最小玩家数、等级缩放设置 |
| `isBossOrBossSummon` | ~30 | 检查是否为 Boss 或 Boss 的召唤物 |
| `isCreatureRelevant` | ~30 | 缓存的生物相关性评估 |
| `ShouldMapBeEnabled` | ~20 | 根据配置决定副本是否启用 |
| `getBaseExpansionValueForLevel` | ~40 | 跨资料片的基础属性平滑插值 |

---

## 7. 核心算法

### 7.1 缩放曲线（tanh S 曲线）

**函数**: `getDefaultMultiplier()` in `ABUtils.cpp`

**数学公式**:
```
diff = (maxPlayers / 5) * 1.5
inflectionValue = maxPlayers * InflectionPoint

curveCeilingAdjustment = curveCeiling /
    ((tanh((maxPlayers - inflectionValue) / diff) + 1) / 2
     * (curveCeiling - curveFloor) + curveFloor)

defaultMultiplier =
    ((tanh((adjustedPlayerCount - inflectionValue) / diff) + 1) / 2)
    * (curveCeiling * curveCeilingAdjustment - curveFloor) + curveFloor
```

**特性**:
- 当玩家数很少时，乘数趋近 `curveFloor`
- 在拐点处（通常为最大玩家数的某个比例），乘数为 0.5
- 当玩家数达到最大值时，乘数趋近 `curveCeiling`
- `curveCeilingAdjustment` 归一化确保实际天花板匹配配置值
- 曲线平滑，无突变

**参数说明**:
- `InflectionPoint` (默认 0.5) — 拐点位置，0.5 表示在最大玩家数的一半处
- `CurveFloor` (默认 0.0) — 曲线下限
- `CurveCeiling` (默认 1.0) — 曲线上限
- `BossModifier` (默认 1.0) — Boss 拐点乘数，>1 使 Boss 在低玩家数时更容易

### 7.2 等级缩放算法

**固定模式** (`LevelScaling.Method = "fixed"`):
```
selectedLevel = highestPlayerLevel
```
所有生物变为最高等级玩家的等级。

**动态模式** (`LevelScaling.Method = "dynamic"`):
```
selectedLevel = (highestPlayerLevel + ceiling) - (highestCreatureLevel - creatureOriginalLevel)
selectedLevel = clamp(selectedLevel, highestPlayerLevel - floor, highestPlayerLevel + ceiling)
```
保持生物之间的相对等级差距。原本比另一个生物高 3 级的生物仍然高 3 级。

**跳过范围**: 如果副本平均生物等级在玩家等级的 `SkipHigherLevels` 之上或 `SkipLowerLevels` 之内，则跳过等级缩放。

### 7.3 属性乘数管线

对于每个属性（生命值、法力值、护甲、伤害）：

```
statMultiplier = defaultMultiplier × statModifiers.global × statModifiers.<stat>
statMultiplier = max(statMultiplier, MinHPModifier)  // 应用最小下限

if (等级缩放启用 && 生物等级改变) {
    levelScaleRatio = newBaseStat / origBaseStat
    finalMultiplier = statMultiplier × levelScaleRatio
}

最终值 = 原始值 × finalMultiplier
当前值按比例调整（保持百分比不变）
```

### 7.4 跨资料片属性平滑

**函数**: `getBaseExpansionValueForLevel()`

在不同资料片之间平滑过渡基础属性值：

```
等级 ≤ 60:  使用经典旧世值
等级 61-62: 经典旧世 → 燃烧的远征 平滑混合
等级 63-70: 使用燃烧的远征值
等级 71-72: 燃烧的远征 → 巫妖王之怒 平滑混合
等级 ≥ 73:  使用巫妖王之怒值
```

**混合公式**:
```cpp
float vanillaMultiplier = (63 - targetLevel) / 3.0f;
float bcMultiplier = 1.0f - vanillaMultiplier;
returnValue = (vanillaValue * vanillaMultiplier) + (bcValue * bcMultiplier);
```

### 7.5 生物生命周期

```
┌──────────────────────────────────────────────────────────────┐
│ 1. OnBeforeCreatureSelectLevel (生成前)                       │
│    ├── 创建 AutoBalanceCreatureInfo                          │
│    ├── isBrandNew = true                                     │
│    ├── AddCreatureToMapCreatureList()                        │
│    ├── UpdateMapDataIfNeeded()                               │
│    ├── ModifyCreatureAttributes()                            │
│    └── 设置 level 输出参数                                    │
│                                                              │
│ 2. OnCreatureSelectLevel (等级选择后)                         │
│    ├── if isBrandNew:                                        │
│    │   ├── ModifyCreatureAttributes() 再次执行                │
│    │   ├── 存储 initialMaxHealth                              │
│    │   └── 设置等级                                          │
│    └── isBrandNew = false                                    │
│                                                              │
│ 3. OnCreatureAddWorld (进入世界)                              │
│    ├── 验证等级匹配 selectedLevel                             │
│    └── 验证最大生命值匹配 initialMaxHealth                     │
│                                                              │
│ 4. OnAllCreatureUpdate (每次 tick)                            │
│    ├── UpdateMapDataIfNeeded() 检查过期                       │
│    └── ResetCreatureIfNeeded() → 重置并重新缩放               │
│                                                              │
│ 5. OnCreatureRemoveWorld (离开世界)                           │
│    └── RemoveCreatureFromMapData()                           │
└──────────────────────────────────────────────────────────────┘
```

### 7.6 召唤物克隆检测

**函数**: `_isSummonCloneOfSummoner()`

使用评分系统判断召唤物是否为召唤者的克隆：

| 检查项 | 分值 |
|--------|------|
| 相同 entry | +2 |
| 相同最大生命值 | +3 |
| 相同生物类型 | +1 |
| 相同名称 | +2 |
| 相同 display ID | +1 |
| **阈值** | **≥ 5** |

克隆物继承召唤者的等级和部分属性，避免重复缩放。

---

## 8. 配置系统

### 8.1 配置文件结构

配置文件 `AutoBalance.conf.dist` (986行) 组织为以下部分：

| 部分 | 行范围 | 选项数 | 说明 |
|------|--------|--------|------|
| 日志 | 1-16 | 4 | 日志记录器名称 |
| 启用/禁用 | 17-61 | 13 | 全局和每副本类型开关 |
| 最小玩家数 | 62-109 | 6 | 全局和每副本最小玩家数 |
| 拐点设置 | 110-281 | 64+ | 每副本类型的拐点/曲线上下限/Boss修正 |
| 属性修正 | 288-572 | 144+ | 每副本类型的 6 属性 × Boss/非Boss |
| 修正覆盖 | 574-660 | 8 | 每副本/每生物覆盖 + 最小修正下限 |
| 杂项 | 682-706 | 7 | 强制/禁用生物 ID |
| 等级缩放 | 707-825 | 16+ | 等级缩放方法/阈值/天花板/地板 |
| 奖励缩放 | 827-893 | 5 | 经验/金币缩放 |
| 消息 | 895-905 | 1 | 玩家变更通知 |
| 奖励系统 | 907-942 | 4 | 实验性代币奖励 |
| 公告 | 944-954 | 1 | 登录公告 |
| 废弃设置 | 956-986 | 16 | 向后兼容的旧配置名 |

### 8.2 关键配置项

#### 启用开关
```
AutoBalance.Enable.Global = 1        # 总开关
AutoBalance.Enable.5M = 1            # 5人普通副本
AutoBalance.Enable.5MHeroic = 1      # 5人英雄副本
AutoBalance.Enable.10M = 1           # 10人团队
AutoBalance.Enable.10MHeroic = 1     # 10人英雄团队
AutoBalance.Enable.25M = 1           # 25人团队
AutoBalance.Enable.25MHeroic = 1     # 25人英雄团队
AutoBalance.Enable.40M = 1           # 40人团队
AutoBalance.Enable.15M = 1           # 15人团队
AutoBalance.Enable.20M = 1           # 20人团队
AutoBalance.Enable.OtherNormal = 1   # 其他普通副本
AutoBalance.Enable.OtherHeroic = 1   # 其他英雄副本
```

#### 最小玩家数
```
AutoBalance.MinPlayers = 1                    # 普通副本最小玩家数
AutoBalance.MinPlayers.Heroic = 1             # 英雄副本
AutoBalance.MinPlayers.Raid = 1               # 普通团队
AutoBalance.MinPlayers.RaidHeroic = 1         # 英雄团队
AutoBalance.MinPlayers.PerInstance = ""       # 每副本覆盖: "ID count, ID count"
AutoBalance.MinPlayers.Heroic.PerInstance = "" # 英雄每副本覆盖
```

#### 拐点设置（5人普通副本示例）
```
AutoBalance.InflectionPoint = 0.5             # 拐点位置
AutoBalance.InflectionPoint.CurveFloor = 0.0  # 曲线下限
AutoBalance.InflectionPoint.CurveCeiling = 1.0 # 曲线上限
AutoBalance.InflectionPoint.BossModifier = 1.0 # Boss 拐点乘数
```

#### 属性修正
```
AutoBalance.StatModifier.Global = 1.0    # 全局乘数
AutoBalance.StatModifier.Health = 1.0    # 生命值乘数
AutoBalance.StatModifier.Mana = 1.0      # 法力值乘数
AutoBalance.StatModifier.Armor = 1.0     # 护甲乘数
AutoBalance.StatModifier.Damage = 1.0    # 伤害乘数
AutoBalance.StatModifier.CCDuration = "" # CC持续时间乘数（空=不修改）
```

#### 等级缩放
```
AutoBalance.LevelScaling = 1                         # 启用等级缩放
AutoBalance.LevelScaling.Method = "dynamic"          # 方法: fixed/dynamic
AutoBalance.LevelScaling.SkipHigherLevels = 3        # 跳过阈值（高于玩家）
AutoBalance.LevelScaling.SkipLowerLevels = 5         # 跳过阈值（低于玩家）
AutoBalance.LevelScaling.DynamicLevel.Ceiling.Dungeons = 1   # 普通副本天花板
AutoBalance.LevelScaling.DynamicLevel.Floor.Dungeons = 5     # 普通副本地板
```

#### 最小修正下限
```
AutoBalance.MinHPModifier = 0.01         # 最小生命值乘数（.conf.dist 值）
AutoBalance.MinManaModifier = 0.01       # 最小法力值乘数
AutoBalance.MinDamageModifier = 0.01     # 最小伤害乘数
AutoBalance.MinCCDurationModifier = 0.25 # 最小CC持续时间乘数
AutoBalance.MaxCCDurationModifier = 1.0  # 最大CC持续时间乘数
```

### 8.3 配置解析器

`ABUtils.cpp` 中的 7 个专用字符串解析器处理逗号/空格分隔的配置字符串：

| 函数 | 输入格式 | 输出类型 |
|------|----------|----------|
| `LoadForcedCreatureIdsFromString` | `"ID, ID, ID"` | `map<int, int>` |
| `LoadDisabledDungeons` | `"ID, ID, ID"` | `list<uint32>` |
| `LoadMinPlayersPerDungeonId` | `"ID count, ID count"` | `map<uint32, uint8>` |
| `LoadInflectionPointOverrides` | `"ID IP CF CC, ..."` | `map<uint32, InflectionPointSettings>` |
| `LoadStatModifierOverrides` | `"ID G H M A D CC, ..."` | `map<uint32, StatModifiers>` |
| `LoadDynamicLevelOverrides` | `"ID SkipH SkipL Ceil Floor, ..."` | `map<uint8, DynamicLevelSettings>` |
| `LoadDistanceCheckOverrides` | `"ID Units, ..."` | `map<uint32, uint32>` |

**-1 哨兵约定**: 当值为 `-1` 时，该字段不被覆盖（允许更具体的设置生效）。缺失的尾部值也视为 `-1`。

### 8.4 向后兼容

废弃配置项仍然有效但会触发控制台警告：

| 废弃名 | 替代名 |
|--------|--------|
| `AutoBalance.enable` | `AutoBalance.Enable.Global` |
| `AutoBalance.BossInflectionMult` | `AutoBalance.InflectionPoint.BossModifier` |
| `AutoBalance.rate.*` | `AutoBalance.StatModifier*` |
| `AutoBalance.PerDungeonScaling` | `AutoBalance.InflectionPoint.PerInstance` |
| `AutoBalance.PerDungeonPlayerCounts` | `AutoBalance.MinPlayers.PerInstance` |
| `AutoBalance.DungeonScaleDownXP` | `AutoBalance.RewardScaling.XP` |
| `AutoBalance.DungeonScaleDownMoney` | `AutoBalance.RewardScaling.Money` |
| `AutoBalance.LevelHigherOffset` | `AutoBalance.LevelScaling.SkipHigherLevels` |
| `AutoBalance.LevelLowerOffset` | `AutoBalance.LevelScaling.SkipLowerLevels` |

### 8.5 热重载支持

GM 执行 `.reload config` 时：
1. 触发 `OnBeforeConfigLoad(reload=true)`
2. 清除所有覆盖映射
3. 重新读取所有配置值
4. 更新 `globalConfigTime` 时间戳
5. 各副本的 `UpdateMapDataIfNeeded()` 检测到时间戳变化，触发所有生物重新缩放

---

## 9. 游戏内命令

| 命令 | 权限 | 说明 |
|------|------|------|
| `.ab mapstat` | 所有玩家 | 显示当前副本的 AutoBalance 统计信息（玩家数、调整后玩家数、LFG范围、等级、世界乘数、生物统计） |
| `.ab creaturestat` | 所有玩家 | 显示目标生物的 AutoBalance 统计信息（等级、乘数、Boss状态、召唤信息） |
| `.ab setoffset #` | GM | 设置服务器范围的玩家难度偏移量 |
| `.ab getoffset` | 所有玩家 | 获取当前难度偏移量 |
| `.reload config` | GM | 重新加载所有配置文件（包括 AutoBalance.conf） |

命令别名：`.autobalance` = `.ab`

---

## 10. 国际化支持

**`Message.cpp`** (569行) 支持 9 种语言：

| 语言代码 | 语言 |
|----------|------|
| enUS | 英语（美国） |
| koKR | 韩语 |
| frFR | 法语 |
| deDE | 德语 |
| zhCN | 简体中文 |
| zhTW | 繁体中文 |
| esES | 西班牙语（西班牙） |
| esMX | 西班牙语（墨西哥） |
| ruRU | 俄语 |

通过 `ABGetLocaleText()` 函数根据玩家区域设置返回对应文本。

覆盖的文本类别：
- 欢迎消息和 GM 警告
- 玩家进出副本通知
- 战斗锁定消息
- 命令响应
- 所有诊断显示字符串

---

## 11. 数据库依赖

**本模块没有任何 SQL 文件或数据库修改。**

模块完全通过 C++ 脚本钩子和配置文件运行，使用 AzerothCore 的 `DataMap::Base` 自定义数据系统在运行时附加每生物和每副本数据，无需数据库修改。

唯一与数据库的交互：
- 从 `LFGDungeonEntry` 读取 LFG 副本等级信息
- 从 `creature_template` 读取生物基础属性
- 从 `creature_template` 读取生物类型标志（用于 Boss 检测）

---

## 12. 线程安全分析

### 现状

模块**没有显式的线程安全机制** — 无互斥锁、原子变量或线程局部存储。

### 为什么这在实践中是安全的

1. **单线程地图更新**: AzerothCore 每个地图实例在单线程上处理，所有生物和玩家钩子在所属地图的更新循环中触发

2. **CustomData 存储**: `AutoBalanceCreatureInfo` 和 `AutoBalanceMapInfo` 附加到各自的 `Creature` 和 `Map` 对象上，仅在所属地图线程修改

3. **全局配置变量**: 在 `OnBeforeConfigLoad` 中写入一次，之后只读。配置加载在玩家处理开始前完成

4. **覆盖映射**: 在 `OnBeforeConfigLoad` 中填充，之后视为只读。热重载时清除并重建

### 潜在风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| `globalConfigTime` 竞态 | 低 | 64位读写在大多数架构上是原子的，且写入发生在任何地图读取之前 |
| 向量操作无锁 | 低 | `allMapCreatures` 和 `allMapPlayers` 的修改（push_back, erase, clear）无同步，依赖单线程地图模型 |
| 指针有效性 | 低 | 依赖 `OnCreatureRemoveWorld` 在生物销毁前被调用 |
| 热重载竞态 | 中 | 如果配置热重载在地图更新期间发生，可能导致数据竞争 |

---

## 13. Git 历史与贡献者

### 基本信息

| 指标 | 值 |
|------|-----|
| 总提交数 | 174 |
| 贡献者数 | 37 |
| 首次提交 | 2016-12-01 |
| 最近提交 | 2026-01-16 |
| 当前分支 | feat/forg |
| 主分支 | master |

### 主要贡献者

| 排名 | 贡献者 | 提交数 |
|------|--------|--------|
| 1 | Yehonal | 64 |
| 2 | 3ndos | 12 |
| 3 | KJack | 11 |
| 4 | Stoabrogga | 11 |
| 5 | yehonal | 9 |
| 6 | locus313 | 7 |
| 7 | Micrah | 6 |
| 8 | Barbz | 4 |
| 9 | Kargatum | 4 |
| 10 | Kitzunu | 4 |

### 近期提交（最近10次）

| 哈希 | 日期 | 作者 | 描述 |
|------|------|------|------|
| `73d4ad3` | 2026-01-16 | AldebaraanMKII | Fix #218 Bad value defined - EndGameBoost |
| `ef87d78` | 2025-11-28 | Tereneckla | Changes for AC PR #23346 |
| `8382937` | 2025-08-29 | iThorgrim | Rename Creature_SelectLevel to OnCreatureSelectLevel |
| `3745544` | 2025-05-24 | Quentin Dawans | Fix if clause for minPlayers in ABUtils.cpp |
| `96e964a` | 2025-05-04 | Quentin Dawans | Add options to configure minimum players in raids |
| `ff5bf37` | 2025-05-02 | Quentin Dawans | Fix creatures not scaling based on LFG information |
| `2bf6098` | 2025-03-08 | sudlud | Fix codestyle and add enabled hook lists for performance |
| `df6a554` | 2025-02-16 | sudlud | Update ABPlayerScript.h |
| `bcc6b27` | 2024-10-27 | Francesco Borzi | Fix bad header |
| `4619c9e` | 2024-09-26 | Kewin Rausch | Divide et impera |

---

## 14. 设计亮点与潜在问题

### 设计亮点

1. **tanh S 曲线缩放** — 使用双曲正切函数实现平滑的难度过渡，避免线性缩放的突变感

2. **四级配置覆盖** — 全局 → 副本类型 → 单个副本 → 单个生物，`-1` 哨兵值允许选择性覆盖

3. **零数据库依赖** — 完全通过 C++ 和配置文件实现，安装简单，升级风险低

4. **战斗锁定** — 防止战斗中难度突变，保证战斗体验一致性

5. **召唤物克隆检测** — 基于评分的启发式算法，避免对 Boss 召唤的分身重复缩放

6. **跨资料片属性平滑** — 在经典旧世/燃烧的远征/巫妖王之怒之间平滑过渡基础属性

7. **第三方扩展接口** — `ABModuleScript` 允许其他模块扩展 AutoBalance 行为

8. **完整的热重载支持** — `.reload config` 即时生效，无需重启服务器

9. **9 语言国际化** — 覆盖主要 WoW 玩家社区语言

10. **向后兼容层** — 废弃配置项仍可使用并触发警告，平滑迁移路径

### 潜在问题

1. **MinHPModifier 默认值不一致** — `.conf.dist` 文件默认 `0.01`，但 C++ 代码回退默认值为 `0.1f`。如果配置文件中缺少该选项，代码使用 0.1，而非 0.01

2. **无显式线程安全** — 依赖 AzerothCore 的单线程地图模型。如果未来核心架构变化，可能需要添加同步机制

3. **`ABUtils.cpp` 过大** (3071行) — 作为最大的文件，包含了过多不同职责的函数，可考虑拆分

4. **硬编码例外列表** — `spellIdsThatSpendPlayerHealth`、`spellIdsToNeverModify`、`creatureIDsThatAreNotClones` 无法通过配置修改

5. **热重载竞态** — 如果 `.reload config` 在地图更新期间执行，理论上可能导致数据竞争

6. **无单元测试** — 项目没有测试目录或测试文件

7. **实验性奖励系统** — `AutoBalance.reward.*` 功能标记为实验性，默认禁用

---

## 附录 A: 文件依赖关系图

```
AB_loader.cpp
    └── AutoBalance.cpp
            ├── ABWorldScript.cpp     → ABConfig.h, ABUtils.h
            ├── ABAllCreatureScript.cpp → ABConfig.h, ABCreatureInfo.h, ABMapInfo.h, ABScriptMgr.h, ABUtils.h
            ├── ABAllMapScript.cpp    → ABConfig.h, ABMapInfo.h, ABUtils.h
            ├── ABPlayerScript.cpp    → ABConfig.h, ABCreatureInfo.h, ABMapInfo.h, ABUtils.h
            ├── ABUnitScript.cpp      → ABConfig.h, ABCreatureInfo.h, ABMapInfo.h, ABUtils.h
            ├── ABGameObjectScript.cpp→ ABConfig.h, ABMapInfo.h, ABUtils.h
            ├── ABGlobalScript.cpp    → ABConfig.h, ABMapInfo.h, ABUtils.h
            ├── ABCommandScript.cpp   → ABConfig.h, ABCreatureInfo.h, ABMapInfo.h, ABUtils.h, Message.h
            └── Message.cpp           → (standalone, i18n)

ABUtils.cpp (核心工具) ← 依赖 ABConfig.h, ABCreatureInfo.h, ABMapInfo.h
ABScriptMgr.cpp        ← 依赖 ABModuleScript.h
```

## 附录 B: AzerothCore 钩子使用清单

| 钩子基类 | 钩子名称 | 文件 |
|----------|----------|------|
| WorldScript | `OnBeforeConfigLoad` | ABWorldScript.cpp |
| AllCreatureScript | `OnBeforeCreatureSelectLevel` | ABAllCreatureScript.cpp |
| AllCreatureScript | `OnCreatureSelectLevel` | ABAllCreatureScript.cpp |
| AllCreatureScript | `OnCreatureAddWorld` | ABAllCreatureScript.cpp |
| AllCreatureScript | `OnCreatureRemoveWorld` | ABAllCreatureScript.cpp |
| AllCreatureScript | `OnAllCreatureUpdate` | ABAllCreatureScript.cpp |
| AllMapScript | `OnPlayerEnterAll` | ABAllMapScript.cpp |
| AllMapScript | `OnPlayerLeaveAll` | ABAllMapScript.cpp |
| PlayerScript | `OnPlayerLogin` | ABPlayerScript.cpp |
| PlayerScript | `OnPlayerLevelChanged` | ABPlayerScript.cpp |
| PlayerScript | `OnPlayerGiveXP` | ABPlayerScript.cpp |
| PlayerScript | `OnPlayerBeforeLootMoney` | ABPlayerScript.cpp |
| PlayerScript | `OnPlayerEnterCombat` | ABPlayerScript.cpp |
| PlayerScript | `OnPlayerLeaveCombat` | ABPlayerScript.cpp |
| UnitScript | `ModifyPeriodicDamageAurasTick` | ABUnitScript.cpp |
| UnitScript | `ModifySpellDamageTaken` | ABUnitScript.cpp |
| UnitScript | `ModifyMeleeDamage` | ABUnitScript.cpp |
| UnitScript | `ModifyHealReceived` | ABUnitScript.cpp |
| UnitScript | `OnAuraApply` | ABUnitScript.cpp |
| AllGameObjectScript | `OnGameObjectModifyHealth` | ABGameObjectScript.cpp |
| GlobalScript | `OnAfterUpdateEncounterState` | ABGlobalScript.cpp |
| CommandScript | `.ab` / `.autobalance` | ABCommandScript.cpp |

---

---

## 15. 核心工作流程详解

> 本节来自 `project_analysis.md` 的深度代码流分析，补充第7节的算法描述。

### 15.1 adjustedPlayerCount 计算逻辑 (ABUtils.cpp)

```
1. playerCount = max(allMapPlayers.size(), 1)  // 最小为1

2. 如果 combatLocked:
   - 如果新玩家数 > 旧玩家数 且 > combatLockMinPlayers:
     adjustedPlayerCount = playerCount
     combatLockMinPlayers = playerCount  // 更新锁
   - 否则:
     adjustedPlayerCount = combatLockMinPlayers ? combatLockMinPlayers : playerCount

3. 如果非 combatLocked:
   adjustedPlayerCount = playerCount

4. adjustedPlayerCount = max(adjustedPlayerCount, minPlayers)

5. adjustedPlayerCount += PlayerCountDifficultyOffset
```

### 15.2 地图数据更新逻辑 (ABUtils.cpp)

`UpdateMapDataIfNeeded(Map* map, bool force)` 触发条件: `force || globalConfigTime < globalConfigTime || mapConfigTime < globalConfigTime`

步骤:
1. 如果全局配置过期，重新扫描地图中的所有玩家
2. 调用 `ShouldMapBeEnabled()` 更新 enabled 状态
3. 调用 `LoadMapSettings()` 加载地图设置
4. 调用 `UpdateMapPlayerStats()` 更新玩家统计
5. 计算 mapLevel:
   - LevelScaling 禁用或在 skip 范围内: `mapLevel = round(avgCreatureLevel)`, `isLevelScalingEnabled = false`
   - avgCreatureLevel <= highestPlayerLevel: `mapLevel = round(avgCreatureLevel)`, `isLevelScalingEnabled = true`
   - avgCreatureLevel > highestPlayerLevel: `mapLevel = highestPlayerLevel`, `isLevelScalingEnabled = true`
6. 如果 mapLevel 变化或配置过期，更新 worldMultipliers
7. 更新时间戳

### 15.3 战斗锁定完整流程

**进入战斗** (`OnPlayerEnterCombat`, ABPlayerScript.cpp):
- 如果地图未锁定: `combatLocked = true`, `combatLockMinPlayers = playerCount`
- 含义: 锁定当前难度，不允许降低

**离开战斗** (`OnPlayerLeaveCombat`, ABPlayerScript.cpp):
- 检查是否还有其他玩家在战斗中
- 如果无人战斗且地图已锁定:
  - `combatLocked = false`, `combatLockMinPlayers = 0`
  - 如果 `combatLockTripped`（有人在战斗中离开过），通知玩家"难度不再锁定"
  - 如果玩家数在战斗期间发生了变化，设置 `mapConfigTime = 1` 触发重新计算

**在 `RemovePlayerFromMap` 中** (ABUtils.cpp):
- 如果地图已锁定且玩家离开: `combatLockTripped = true`

**在 `UpdateMapPlayerStats` 中** (ABUtils.cpp):
- 战斗锁定期间: adjustedPlayerCount 不低于 combatLockMinPlayers
- 如果新玩家加入且超过锁: 更新锁（允许变难，不允许变简单）

### 15.4 伤害/治疗/CC 完整决策矩阵

#### _Modify_Damage_Healing() 排除规则 (按优先级)

1. `!EnableGlobal` → 返回原值
2. `!source` → 返回原值（修复后不再用 target 替代）
3. 不在副本中 → 返回原值
4. source 不在世界中 → 返回原值
5. `spellIdsToNeverModify` 中的法术 → 返回原值
6. 地图未启用 → 返回原值
7. **玩家自疗** (source=player, source=target, amount>=0) → 返回原值
8. **玩家自伤+消耗生命法术** (source=player, source=target, amount<0, spell 在 `spellIdsThatSpendPlayerHealth` 中) → 返回原值
9. **玩家攻击友方** → 继续（允许修改）
10. **其他玩家来源** → 返回原值
11. **生物自伤+SPELL_AURA_SHARE_DAMAGE_PCT** → 返回原值
12. **玩家控制的宠物/召唤物** → 返回原值

#### 倍率选择逻辑

| 场景 | 使用的倍率 |
|------|-----------|
| 玩家自伤(非%生命) | `scaledWorldDamageHealingMultiplier` |
| 玩家自伤(%生命法术) | `worldDamageHealingMultiplier` (忽略等级缩放) |
| 非玩家治疗玩家 | `scaledWorldDamageHealingMultiplier` |
| 非生物伤害玩家(非%生命) | `scaledWorldDamageHealingMultiplier` |
| 非生物伤害玩家(%生命) | `worldDamageHealingMultiplier` |
| 生物伤害玩家(%生命) | `creatureABInfo->DamageMultiplier` (忽略等级缩放) |
| 生物伤害玩家(非%生命) | `creatureABInfo->ScaledDamageMultiplier` |

**关键设计**: `%最大生命值伤害`法术使用未等级缩放的倍率，因为等级缩放已经通过改变生命值间接影响了效果。

#### _Modifier_CCDuration() 条件链

1. `!EnableGlobal` → 原始持续时间
2. `!target || !caster` → 原始
3. `aura->GetDuration() != aura->GetMaxDuration()` → 原始（不是新施加的）
4. `!target->IsPlayer() || caster->IsPlayer()` → 原始（只缩放对玩家的 CC）
5. 不在副本中 → 原始
6. `ccDurationMultiplier == 1` → 原始
7. 玩家控制的宠物/召唤物施放 → 原始
8. **仅对以下 CC 类型缩放**: CHARM, CONFUSE, DISARM, FEAR, PACIFY, POSSESS, SILENCE, STUN, SPEED_SLOW_ALL

### 15.5 奖励缩放完整逻辑

#### XP 奖励缩放 (`OnPlayerGiveXP`, ABPlayerScript.cpp)

- **Dynamic 模式**: `amount = amount * creatureABInfo->XPModifier`
- **Fixed 模式**: `amount = amount * creatureABInfo->XPModifier * (currentPlayerCount / maxPlayerCount)`

#### 金钱奖励缩放 (`OnPlayerBeforeLootMoney`, ABPlayerScript.cpp)

- **生物来源**:
  - Dynamic: `loot->gold *= creatureABInfo->MoneyModifier`
  - Fixed: `loot->gold *= creatureABInfo->MoneyModifier * (currentPlayerCount / maxPlayerCount)`
- **非生物来源** (如宝箱):
  - Fixed 模式: `loot->gold *= (currentPlayerCount / maxPlayerCount)`

#### 副本完成奖励 (`OnAfterUpdateEncounterState`, ABGlobalScript.cpp)

**条件:**
1. `rewardEnabled && updated`
2. `adjustedPlayerCount >= MinPlayerReward`
3. `LevelScaling && mapLevel > 70 && lfgMinLevel > 70` (仅 WotLK 副本)
4. `type == ENCOUNTER_CREDIT_KILL_CREATURE && map->IsDungeon()`
5. 玩家列表非空

**奖励**: 团队副本 `rewardRaid` 物品 (默认 49426, 勇气纹章); 5人副本 `rewardDungeon` 物品 (默认 47241, 英雄纹章); 数量 `1 + difficulty`; 仅给满级玩家。

### 15.6 地图玩家追踪逻辑

#### OnPlayerEnterAll() (ABAllMapScript.cpp)

1. 添加玩家到地图列表 (`AddPlayerToMap`)
2. 重置地图等级统计 (highestCreatureLevel=0, lowestCreatureLevel=0, activeCreatureCount=0)
3. 如果 adjustedPlayerCount 变化: 强制更新地图数据
4. 重新评估所有生物的活跃状态
5. 通知玩家

#### OnPlayerLeaveAll() (ABAllMapScript.cpp)

1. 移除玩家 (`RemovePlayerFromMap`)
2. 重置地图等级统计
3. 重新评估所有生物
4. 更新地图数据
5. 更新 playerCount
6. 通知剩余玩家（区分战斗锁定/非锁定状态）

---

## 16. 已知缺陷与修复状态

> 综合自 `project_analysis.md` 第11.4节和 `mod-autobalance-defects.md` / `logic-bugs-review-round2.md`。

### 已修复的缺陷

| 编号 | 缺陷 | 修复来源 |
|------|------|----------|
| 死代码 | `ShouldMapBeEnabled` 中 return 后又 return | 代码已清理 |
| 变量遮蔽 | `OnCreatureSelectLevel` 中 `creatureABInfo` 重复声明 | R2-01 已修复 |
| 无效自赋值 | `UnmodifiedLevel = UnmodifiedLevel` | BUG-014 已修复 |
| 距离检查硬编码 | `IsWithinDist(creature, 500)` 不使用配置值 | BUG-005 已修复 |
| 日志拼写错误 | "Lcaling is enabled" | 代码已修正 |
| `atoi` 不安全 | `HandleABSetOffsetCommand` 和 `LoadForcedCreatureIdsFromString` 使用 `atoi` | R2-16/BUG-016 已改用 `strtol` |
| `PlayerCountDifficultyOffset` 类型不一致 | `int8` vs `uint32` | R2-18 已统一为 `int32` |
| debug 标志被覆盖 | `_debug_damage_and_healing` 两行赋值 | R2-07 已合并 |
| 多处除零风险 | `origHealth/origMana/origArmor/origBaseDamage/prevCreateHealth/maxNumberOfPlayers/originalBaseValue/scaledMaxHealth` | P0 + R2 全部已修复 |
| 空指针崩溃 | `GetMap()`/`GetMapInfo()` 缺少 null 检查 | P0 BUG-004 + R2-08/09 已修复 |
| `avgCreatureLevel` 使用 `GetLevel()` | `RemoveCreatureFromMapData` 中应用已缩放等级 | R2-10 已修复 |
| 召唤者空指针 | `ToCreature()` 可能返回 null | R2-11 已修复 |
| `avgHealthDamageMultipliers` 未初始化 | 可能 UB | BUG-003 已初始化为 1.0f |
| 治疗量 uint32 溢出 | `ModifyHealReceived` 缺少 int32 保护 | R2-12 已修复 |
| CC 持续时间类型不匹配 | `uint32` vs `int32` 比较 | R2-13 已修复 |
| 日志格式参数不匹配 | `OnPlayerLeaveAll` 缺少占位符 | BUG-008 已修复 |
| null 检查在 LOG 之后 | `OnPlayerLevelChanged` 先用 player 再检查 | BUG-011 已修复 |
| 冗余 `victim &&` 检查 | 已在上方检查过 | BUG-012 已修复 |
| `map` 变量遮蔽 | `OnPlayerGiveXP` 中重复声明 | BUG-013 已修复 |
| 整数溢出风险 | `getBaseExpansionValueForLevel` 中 `63 - targetLevel` | BUG-017 已修复 |
| `getStatModifiers` null 检查 | `map` 参数可能为 null | BUG-018 已修复 |
| `_isAuraWithEffectType` 日志不一致 | 匹配时无条件输出 | BUG-020 已修复 |

### 暂不修复的缺陷

| 编号 | 缺陷 | 原因 |
|------|------|------|
| O(n) 线性搜索 | `RemoveCreatureFromMapData` | 需重构数据结构，当前性能可接受 |
| 迭代器失效风险 | `OnPlayerLeaveAll` 遍历 `allMapCreatures` | 当前代码安全（`addToCreatureList=false`） |
| relevance 缓存过时 | `isCreatureRelevant` | 绝大多数场景正确，修复复杂度高 |

### 仍需关注的缺陷

| 缺陷 | 说明 |
|------|------|
| `LoadDynamicLevelOverrides` 使用 `uint8` 作为 map key | `ABConfig.h:23` 中 `levelScalingDynamicLevelOverrides` 的 key 是 `uint8`，但 `LoadDynamicLevelOverrides` 中用 `atoi` 解析 dungeonMapId 为 int 再存入 uint8 key。如果 mapId > 255 会截断 |
| `StatModifierRaid40M_Boss` 声明不完整 | `ABConfig.h:293` 只有 `StatModifierRaid40M_Boss_Damage`，缺少 Global/Health/Mana/Armor/CCDuration。但 ABWorldScript.cpp 中加载了所有 6 个值 |
| `lowestPlayerLevel` 初始值硬编码 | `ABUtils.cpp:2531` 中 `uint8 lowestPlayerLevel = 80;`，超过 80 级的自定义服务器可能不正确 |
| i18n 消息截断 | 部分语言（如 ruRU）的字符串被截断 |
| 硬编码例外列表 | `spellIdsThatSpendPlayerHealth`、`spellIdsToNeverModify`、`creatureIDsThatAreNotClones` 无法通过配置修改 |
| `ABUtils.cpp` 过大 | 3071行，包含过多不同职责的函数，可考虑拆分 |

---

*报告生成完毕。如有疑问或需要深入分析特定部分，请提出。*
