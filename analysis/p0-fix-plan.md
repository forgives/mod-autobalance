# P0 缺陷完整修复方案

> 分析日期: 2026-05-21
> 模块版本: 2.2.0
> 目标: 修复所有 P0 级别缺陷，确保零崩溃、零数据损坏

---

## 概述

经过对每个 P0 缺陷的二次验证，结合 AzerothCore 引擎的实际行为和 IEEE 754 浮点标准，重新评估了每个问题的实际严重程度和触发条件。以下是经过验证的完整修复方案。

| 编号 | 缺陷 | 实际严重程度 | 触发概率 | 修复复杂度 |
|------|------|-------------|---------|-----------|
| BUG-001 | 等级缩放除零（NaN 传播） | 高 | 低（特殊模板） | 低 |
| BUG-002 | `prevCreateHealth` 除零 | 中 | 极低 | 低 |
| BUG-003 | `avgHealthDamageMultipliers` 未初始化 | 低 | 极低（当前逻辑不触发） | 低 |
| BUG-004 | `GetMapInfo(nullptr)` 空指针 | 高 | 低 | 低 |

---

## BUG-001: 等级缩放除零 — NaN 传播导致生物属性损坏

### 问题验证

**文件**: `src/ABAllCreatureScript.cpp`

**触发链分析**:

在 `ModifyCreatureAttributes()` 中，当等级缩放启用且生物等级发生变化时，会计算等级缩放乘数。以下是 4 个除法点：

```
第 739 行: float newHealthMultiplier = newHealth / origHealth;
第 876 行: float newManaMultiplier = (float)newMana / (float)origMana;
第 980 行: float newArmorMultiplier = (float)newArmor / (float)origArmor;
第 1104 行: float newDamageMultiplier = newBaseDamage / origBaseDamage;
```

**关键分析** — 为什么 `origHealth` 可以为 0：

1. `origHealth = origCreatureBaseStats->GenerateHealth(creatureTemplate)` (第 711 行)
2. AzerothCore 中 `CreatureBaseStats::GenerateHealth` 的实现为 `BaseHealth[unit_class] * creatureTemplate->ModHealth`
3. 对于 `ModHealth = 0` 的特殊模板（如某些触发器、占位符生物），结果为 0
4. `newHealth = newBaseHealth * creatureTemplate->ModHealth` (第 729 行) 同样为 0
5. 因此 `0.0f / 0.0f = NaN`（IEEE 754 标准）

**NaN 传播路径**:

```
newHealthMultiplier = NaN
  → scaledHealthMultiplier = healthMultiplier * NaN = NaN
    → newFinalHealth = round(origHealth * NaN) = round(NaN)
      → 在 MSVC 上 round(NaN) 返回 0（实现定义行为）
        → SetMaxHealth(0) → 生物立即死亡
        → SetHealth(NaN比例) → 未定义行为
```

同样的传播路径影响 Mana、Armor、Damage。

**为什么之前没被发现**：

- `ModHealth = 0` 的模板通常是触发器/不可见生物
- 这些生物大多被 `isCreatureRelevant()` 过滤掉
- 但如果触发器的等级在 LFG 范围内且不是 critter，它仍会进入等级缩放逻辑

### 修复方案

**策略**: 在每个除法前添加零值检查。当原始值为 0 时，跳过等级缩放（乘数保持为 1.0），因为没有基准值可以计算缩放比例。

**文件**: `src/ABAllCreatureScript.cpp`

#### 修复点 1: Health 缩放（第 707-796 行）

**当前代码** (第 707-796 行):
```cpp
    // only level scale health if level scaling is enabled and the creature level has been altered
    if (LevelScaling && creatureABInfo->selectedLevel != creatureABInfo->UnmodifiedLevel)
    {
        float origHealth = origCreatureBaseStats->GenerateHealth(creatureTemplate);
        // ...
        float newBaseHealth = getBaseExpansionValueForLevel(newCreatureBaseStats->BaseHealth, mapABInfo->highestPlayerLevel);
        float newHealth = newBaseHealth * creatureTemplate->ModHealth;
        float newHealthMultiplier = newHealth / origHealth;  // ← 除零风险
        scaledHealthMultiplier = healthMultiplier * newHealthMultiplier;
        newFinalHealth = round(origHealth * scaledHealthMultiplier);
    }
```

**修复后代码**:
```cpp
    // only level scale health if level scaling is enabled and the creature level has been altered
    if (LevelScaling && creatureABInfo->selectedLevel != creatureABInfo->UnmodifiedLevel)
    {
        float origHealth = origCreatureBaseStats->GenerateHealth(creatureTemplate);

        // ... (LOG_DEBUG 保持不变) ...

        float newBaseHealth = getBaseExpansionValueForLevel(newCreatureBaseStats->BaseHealth, mapABInfo->highestPlayerLevel);
        float newHealth = newBaseHealth * creatureTemplate->ModHealth;

        // 防止除零：当 origHealth 为 0 时，无法计算等级缩放比例，跳过等级缩放
        if (origHealth <= 0.0f)
        {
            scaledHealthMultiplier = healthMultiplier;

            LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | origHealth is 0, skipping level scaling for health.",
                creature->GetName(),
                creatureABInfo->selectedLevel
            );

            uint32 origHealthU32 = origCreatureBaseStats->GenerateHealth(creatureTemplate);
            newFinalHealth = round(origHealthU32 * creatureABInfo->HealthMultiplier);
        }
        else
        {
            float newHealthMultiplier = newHealth / origHealth;
            scaledHealthMultiplier = healthMultiplier * newHealthMultiplier;
            newFinalHealth = round(origHealth * scaledHealthMultiplier);
        }

        // ... (LOG_DEBUG 保持不变) ...
    }
```

#### 修复点 2: Mana 缩放（第 856-903 行）

**当前代码** (第 876 行):
```cpp
            float newManaMultiplier = (float)newMana / (float)origMana;
```

**修复后代码**:
```cpp
            // 防止除零：当 origMana 为 0 时，跳过等级缩放
            if (origMana == 0)
            {
                scaledManaMultiplier = manaMultiplier;

                LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | origMana is 0, skipping level scaling for mana.",
                    creature->GetName(),
                    creatureABInfo->selectedLevel
                );

                newFinalMana = round(origMana * creatureABInfo->ManaMultiplier);
            }
            else
            {
                float newManaMultiplier = (float)newMana / (float)origMana;
                scaledManaMultiplier = manaMultiplier * newManaMultiplier;
                newFinalMana = round(origMana * scaledManaMultiplier);
            }
```

#### 修复点 3: Armor 缩放（第 960-1007 行）

**当前代码** (第 980 行):
```cpp
        float newArmorMultiplier = (float)newArmor / (float)origArmor;
```

**修复后代码**:
```cpp
            // 防止除零：当 origArmor 为 0 时，跳过等级缩放
            if (origArmor == 0)
            {
                scaledArmorMultiplier = armorMultiplier;

                LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | origArmor is 0, skipping level scaling for armor.",
                    creature->GetName(),
                    creatureABInfo->selectedLevel
                );

                newFinalArmor = round(origArmor * creatureABInfo->ArmorMultiplier);
            }
            else
            {
                float newArmorMultiplier = (float)newArmor / (float)origArmor;
                scaledArmorMultiplier = armorMultiplier * newArmorMultiplier;
                newFinalArmor = round(origArmor * scaledArmorMultiplier);
            }
```

#### 修复点 4: Damage 缩放（第 1081-1121 行）

**当前代码** (第 1104 行):
```cpp
        float newDamageMultiplier = newBaseDamage / origBaseDamage;
```

**修复后代码**:
```cpp
            // 防止除零：当 origBaseDamage 为 0 时，跳过等级缩放
            if (origBaseDamage <= 0.0f)
            {
                scaledDamageMultiplier = damageMultiplier;

                LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | origBaseDamage is 0, skipping level scaling for damage.",
                    creature->GetName(),
                    creatureABInfo->selectedLevel
                );
            }
            else
            {
                float newDamageMultiplier = newBaseDamage / origBaseDamage;
                scaledDamageMultiplier = damageMultiplier * newDamageMultiplier;
            }
```

---

## BUG-002: `prevCreateHealth` 除零

### 问题验证

**文件**: `src/ABAllCreatureScript.cpp:1310-1322`

**当前代码**:
```cpp
    uint32 playerDamageRequired = creature->GetPlayerDamageReq();
    if (prevPlayerDamageRequired == 0)
    {
        creature->LowerPlayerDamageReq(playerDamageRequired, true);
    }
    else
    {
        uint32 scaledPlayerDmgReq = float(prevPlayerDamageRequired) * float(newFinalHealth) / float(prevCreateHealth);
        creature->LowerPlayerDamageReq(playerDamageRequired - scaledPlayerDmgReq, true);
    }
```

**触发条件分析**:

1. `prevCreateHealth = creature->GetCreateHealth()` (第 1195 行) — 获取生物的"创建时生命值"
2. 在 AzerothCore 中，`GetCreateHealth()` 返回的是生物模板中的基础生命值
3. 如果生物模板的 `HealthMin` 和 `HealthMax` 都为 0（某些特殊模板），`GetCreateHealth()` 返回 0
4. 这种情况下 `float(newFinalHealth) / float(0) = +Inf`
5. `scaledPlayerDmgReq` 变成一个极大的数或溢出

**触发概率**: 极低。`prevPlayerDamageRequired == 0` 的检查已经覆盖了大多数边缘情况。但当 `prevPlayerDamageRequired > 0` 且 `prevCreateHealth == 0` 时会触发。

**实际影响**: `LowerPlayerDamageReq` 接收一个极大的值，可能导致生物的 loot 门槛被设为异常值。

### 修复方案

**策略**: 添加 `prevCreateHealth` 零值检查。当为 0 时，不调整伤害门槛。

**文件**: `src/ABAllCreatureScript.cpp`

**修复后代码** (第 1310-1322 行):
```cpp
    uint32 playerDamageRequired = creature->GetPlayerDamageReq();
    if (prevPlayerDamageRequired == 0)
    {
        // If already reached damage threshold for loot, drop to zero again
        creature->LowerPlayerDamageReq(playerDamageRequired, true);
    }
    else if (prevCreateHealth > 0)
    {
        // Scale the damage requirements similar to creature HP scaling
        uint32 scaledPlayerDmgReq = float(prevPlayerDamageRequired) * float(newFinalHealth) / float(prevCreateHealth);
        // Do some math
        creature->LowerPlayerDamageReq(playerDamageRequired - scaledPlayerDmgReq, true);
    }
    else
    {
        // prevCreateHealth is 0, cannot scale damage requirement - reset to 0
        LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | prevCreateHealth is 0, resetting PlayerDamageReq to 0.",
            creature->GetName(),
            creatureABInfo->selectedLevel
        );
        creature->LowerPlayerDamageReq(playerDamageRequired, true);
    }
```

---

## BUG-003: `avgHealthDamageMultipliers` 未初始化

### 问题验证

**文件**: `src/ABAllCreatureScript.cpp:1334-1409`

**当前代码**:
```cpp
    float avgHealthDamageMultipliers;  // 未初始化

    if (RewardScalingXP || RewardScalingMoney)
    {
        avgHealthDamageMultipliers = (scaledHealthMultiplier + scaledDamageMultiplier) / 2.0f;
    }
    else
    {
        // Reward scaling is disabled — avgHealthDamageMultipliers 未赋值
    }

    // 后续使用：
    if (RewardScalingXP)
    {
        // ...
        else if (RewardScalingMethod == AUTOBALANCE_SCALING_DYNAMIC)
        {
            creatureABInfo->XPModifier = avgHealthDamageMultipliers * RewardScalingXPModifier;  // 可能使用未初始化值
        }
    }

    if (RewardScalingMoney)
    {
        // ...
        else if (RewardScalingMethod == AUTOBALANCE_SCALING_DYNAMIC)
        {
            creatureABInfo->MoneyModifier = avgHealthDamageMultipliers * RewardScalingMoneyModifier;  // 可能使用未初始化值
        }
    }
```

**逻辑分析**:

- 外层 `if (RewardScalingXP || RewardScalingMoney)` 为 true 时，`avgHealthDamageMultipliers` 一定被赋值
- 外层 `if` 为 false 时（两者都禁用），内层 `if (RewardScalingXP)` 和 `if (RewardScalingMoney)` 都不会进入
- **因此在当前逻辑下，未初始化值永远不会被使用**

**但为什么仍需修复**:

1. 代码维护风险：未来修改者可能不了解这个隐式依赖
2. 静态分析工具（如 Coverity、PVS-Studio）会标记此问题
3. C++ 标准规定读取未初始化变量是未定义行为（UB），即使值未被使用，某些编译器在优化模式下可能产生意外行为

### 修复方案

**策略**: 初始化变量为安全默认值。

**文件**: `src/ABAllCreatureScript.cpp`

**修复后代码** (第 1334 行):
```cpp
    // calculate the average multiplier after level scaling is applied
    float avgHealthDamageMultipliers = 1.0f;  // 默认值 1.0（不缩放）
```

---

## BUG-004: `GetMapInfo` 对 null InstanceMap 的处理

### 问题验证

**文件**: `src/ABUtils.cpp` — 多处调用点

**调用模式分析**:

代码中存在两种调用 `GetMapInfo` 的模式：

**模式 A: 安全调用（Map* 参数）**
```cpp
// ABAllCreatureScript.cpp:424
AutoBalanceMapInfo* mapABInfo = GetMapInfo(instanceMap);  // instanceMap 可能为 nullptr
```

**模式 B: 安全调用（已有 IsDungeon 检查）**
```cpp
// ABAllMapScript.cpp:30
AutoBalanceMapInfo* mapABInfo = GetMapInfo(map);  // map 已确认是 dungeon
```

**`GetMapInfo` 实现** (ABUtils.cpp:3004-3006):
```cpp
AutoBalanceMapInfo* GetMapInfo(Map* map)
{
    AutoBalanceMapInfo* mapABInfo = map->CustomData.GetDefault<AutoBalanceMapInfo>("AutoBalanceMapInfo");
```

**关键发现**:

1. `GetMapInfo` 直接解引用 `map` 参数，没有 null 检查
2. 在 `ModifyCreatureAttributes` (ABAllCreatureScript.cpp:424) 中：
   ```cpp
   Map* map = creature->GetMap();
   InstanceMap* instanceMap = map->ToInstanceMap();
   AutoBalanceMapInfo* mapABInfo = GetMapInfo(instanceMap);
   ```
   如果 `map` 不是 `InstanceMap`（但通过了 `IsDungeon()` 检查），`ToInstanceMap()` 返回 `nullptr`

3. **但**: 在 AzerothCore 中，`IsDungeon()` 返回 true 的地图始终可以转换为 `InstanceMap`。`ToInstanceMap()` 对非实例地图返回 `nullptr`，但非实例地图的 `IsDungeon()` 返回 false

4. 调用 `ModifyCreatureAttributes` 之前，所有入口点都有 `IsDungeon()` 检查：
   - `OnBeforeCreatureSelectLevel` 第 16 行: `if (creatureMap && creatureMap->IsDungeon())`
   - `OnCreatureSelectLevel` 第 102 行: `!creature->GetMap()->IsDungeon()`
   - `OnAllCreatureUpdate` 第 252 行: `!creature->GetMap()->IsDungeon()`

5. **因此**: `instanceMap` 为 `nullptr` 的情况在正常流程中不会发生

**但防御性编程仍然建议添加保护**，因为：
- 代码中有多处 `map->ToInstanceMap()` 调用，如果任何一处遗漏了 `IsDungeon()` 检查就会崩溃
- 第三方模块通过 `ABModuleScript` 扩展时可能绕过这些检查

### 修复方案

**策略**: 在 `GetMapInfo` 函数开头添加 null 检查，返回一个安全的默认值。

**文件**: `src/ABUtils.cpp`

**修复后代码** (第 3004-3006 行):
```cpp
AutoBalanceMapInfo* GetMapInfo(Map* map)
{
    if (!map)
    {
        LOG_ERROR("module.AutoBalance", "AutoBalance::GetMapInfo: Map is null, this should not happen. Returning nullptr.");
        return nullptr;
    }

    AutoBalanceMapInfo* mapABInfo = map->CustomData.GetDefault<AutoBalanceMapInfo>("AutoBalanceMapInfo");
```

**同时需要修改所有调用点**，添加返回值 null 检查。关键调用点：

**调用点 1**: `ABAllCreatureScript.cpp:424`
```cpp
    // 当前代码:
    AutoBalanceMapInfo* mapABInfo = GetMapInfo(instanceMap);

    // 修复后代码:
    AutoBalanceMapInfo* mapABInfo = GetMapInfo(instanceMap);
    if (!mapABInfo)
    {
        LOG_ERROR("module.AutoBalance", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Failed to get map info for creature {} ({}). Skipping modification.",
            creature->GetName(), creature->GetEntry());
        return;
    }
```

**调用点 2**: `ABAllCreatureScript.cpp:301`
```cpp
    // 当前代码:
    AutoBalanceMapInfo* mapABInfo = GetMapInfo(creature->GetMap());

    // 修复后代码:
    AutoBalanceMapInfo* mapABInfo = GetMapInfo(creature->GetMap());
    if (!mapABInfo)
        return false;
```

**调用点 3**: `ABUtils.cpp:40`
```cpp
    // 当前代码:
    AutoBalanceMapInfo* mapABInfo = GetMapInfo(instanceMap);

    // 修复后代码:
    AutoBalanceMapInfo* mapABInfo = GetMapInfo(instanceMap);
    if (!mapABInfo)
        return;
```

**调用点 4**: `ABUtils.cpp:497`
```cpp
    // 当前代码:
    AutoBalanceMapInfo *mapABInfo = GetMapInfo(creature->GetMap());

    // 修复后代码:
    AutoBalanceMapInfo *mapABInfo = GetMapInfo(creature->GetMap());
    if (!mapABInfo)
        return;
```

**调用点 5**: `ABUtils.cpp:629` (`getDefaultMultiplier`)
```cpp
    // 当前代码:
    AutoBalanceMapInfo *mapABInfo = GetMapInfo(map);

    // 修复后代码:
    AutoBalanceMapInfo *mapABInfo = GetMapInfo(map);
    if (!mapABInfo)
        return 1.0f;  // 返回中性乘数
```

**调用点 6**: `ABUtils.cpp:687` (`getWorldMultiplier`)
```cpp
    // 当前代码:
    AutoBalanceMapInfo *mapABInfo = GetMapInfo(map);

    // 修复后代码:
    AutoBalanceMapInfo *mapABInfo = GetMapInfo(map);
    if (!mapABInfo)
        return worldMultipliers;  // 返回默认值
```

**调用点 7-11**: `ABUnitScript.cpp` 中的 `_Modify_Damage_Healing` (第 257-258 行):
```cpp
    // 当前代码:
    AutoBalanceMapInfo* sourceMapABInfo = GetMapInfo(source->GetMap());
    AutoBalanceMapInfo* targetMapABInfo = GetMapInfo(target->GetMap());

    // 修复后代码:
    AutoBalanceMapInfo* sourceMapABInfo = GetMapInfo(source->GetMap());
    AutoBalanceMapInfo* targetMapABInfo = GetMapInfo(target->GetMap());
    if (!sourceMapABInfo || !targetMapABInfo)
        return amount;
```

**调用点 12**: `ABPlayerScript.cpp` 中的多处调用（第 47, 84, 139, 178 行）:
```cpp
    // 每处都添加:
    AutoBalanceMapInfo* mapABInfo = GetMapInfo(map);
    if (!mapABInfo)
        return;  // 或 return amount; 取决于函数返回类型
```

---

## 修复验证清单

### 编译验证
- [ ] 在 AzerothCore master 分支上编译通过，无新警告
- [ ] 使用 `-DCMAKE_BUILD_TYPE=Debug` 编译
- [ ] 使用 `-DCMAKE_BUILD_TYPE=Release` 编译

### 功能验证

#### BUG-001 验证
- [ ] 正常副本生物缩放功能不受影响（5人本、10人团、25人团）
- [ ] 设置 `ModHealth = 0` 的自定义模板生物不会导致服务器崩溃
- [ ] 日志中能看到 "origHealth is 0, skipping level scaling" 消息

#### BUG-002 验证
- [ ] 正常生物的 loot 门槛缩放功能不受影响
- [ ] 设置 `HealthMin = 0, HealthMax = 0` 的模板不会导致异常

#### BUG-003 验证
- [ ] 禁用所有奖励缩放（`RewardScalingXP = 0`, `RewardScalingMoney = 0`）后，生物缩放正常
- [ ] 启用奖励缩放后，经验/金币缩放正常

#### BUG-004 验证
- [ ] 正常副本进出不会触发 null 检查日志
- [ ] `.ab mapstat` 和 `.ab creaturestat` 命令正常工作

### 回归测试
- [ ] 单人进入 5人普通本，生物血量正确缩放
- [ ] 单人进入 5人英雄本，生物血量正确缩放
- [ ] 2人进入 10人团，生物血量正确缩放
- [ ] 战斗中进出玩家，战斗锁定正常工作
- [ ] `.reload config` 后生物属性正确重新缩放
- [ ] `.ab creaturestat` 显示正确的乘数值

---

## 修复文件清单

| 文件 | 修改行数（估计） | 修改内容 |
|------|-----------------|----------|
| `src/ABAllCreatureScript.cpp` | ~40 行 | BUG-001（4处除零保护）+ BUG-002（1处除零保护）+ BUG-003（1处初始化）+ BUG-004（1处 null 检查） |
| `src/ABUtils.cpp` | ~30 行 | BUG-004（`GetMapInfo` null 检查 + 6 处调用点 null 检查） |
| `src/ABUnitScript.cpp` | ~3 行 | BUG-004（2处调用点 null 检查） |
| `src/ABPlayerScript.cpp` | ~8 行 | BUG-004（4处调用点 null 检查） |
| **总计** | **~81 行** | |

---

## 完整 Diff 预览

### `src/ABAllCreatureScript.cpp`

```diff
--- a/src/ABAllCreatureScript.cpp
+++ b/src/ABAllCreatureScript.cpp
@@ -736,7 +736,17 @@ void AutoBalance_AllCreatureScript::ModifyCreatureAttributes(Creature* creature)

         // the multiplier that would need to be applied to the creature's original health to get the new level's health (before per-player scaling)
-        float newHealthMultiplier = newHealth / origHealth;
+        float newHealthMultiplier;
+
+        // prevent division by zero when origHealth is 0 (e.g., ModHealth=0 templates)
+        if (origHealth <= 0.0f)
+        {
+            newHealthMultiplier = 1.0f;
+            LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | origHealth is 0, skipping level scaling for health.",
+                creature->GetName(), creatureABInfo->selectedLevel);
+        }
+        else
+        {
+            newHealthMultiplier = newHealth / origHealth;
+        }
+
         LOG_DEBUG("module.AutoBalance_StatGeneration", "...", newHealthMultiplier, newHealth, origHealth);

@@ -873,7 +883,17 @@ void AutoBalance_AllCreatureScript::ModifyCreatureAttributes(Creature* creature)

             // the multiplier that would need to be applied to the creature's original mana to get the new level's mana (before per-player scaling)
-            float newManaMultiplier = (float)newMana / (float)origMana;
+            float newManaMultiplier;
+
+            // prevent division by zero when origMana is 0
+            if (origMana == 0)
+            {
+                newManaMultiplier = 1.0f;
+                LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | origMana is 0, skipping level scaling for mana.",
+                    creature->GetName(), creatureABInfo->selectedLevel);
+            }
+            else
+            {
+                newManaMultiplier = (float)newMana / (float)origMana;
+            }

@@ -977,7 +997,17 @@ void AutoBalance_AllCreatureScript::ModifyCreatureAttributes(Creature* creature)

         // the multiplier that would need to be applied to the creature's original armor to get the new level's armor (before per-player scaling)
-        float newArmorMultiplier = (float)newArmor / (float)origArmor;
+        float newArmorMultiplier;
+
+        // prevent division by zero when origArmor is 0
+        if (origArmor == 0)
+        {
+            newArmorMultiplier = 1.0f;
+            LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | origArmor is 0, skipping level scaling for armor.",
+                creature->GetName(), creatureABInfo->selectedLevel);
+        }
+        else
+        {
+            newArmorMultiplier = (float)newArmor / (float)origArmor;
+        }

@@ -1101,7 +1121,17 @@ void AutoBalance_AllCreatureScript::ModifyCreatureAttributes(Creature* creature)

         // the multiplier that would need to be applied to the creature's original damage to get the new level's damage (before per-player scaling)
-        float newDamageMultiplier = newBaseDamage / origBaseDamage;
+        float newDamageMultiplier;
+
+        // prevent division by zero when origBaseDamage is 0
+        if (origBaseDamage <= 0.0f)
+        {
+            newDamageMultiplier = 1.0f;
+            LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | origBaseDamage is 0, skipping level scaling for damage.",
+                creature->GetName(), creatureABInfo->selectedLevel);
+        }
+        else
+        {
+            newDamageMultiplier = newBaseDamage / origBaseDamage;
+        }

@@ -1316,8 +1346,17 @@ void AutoBalance_AllCreatureScript::ModifyCreatureAttributes(Creature* creature)
     else
     {
         // Scale the damage requirements similar to creature HP scaling
-        uint32 scaledPlayerDmgReq = float(prevPlayerDamageRequired) * float(newFinalHealth) / float(prevCreateHealth);
-        // Do some math
-        creature->LowerPlayerDamageReq(playerDamageRequired - scaledPlayerDmgReq, true);
+        if (prevCreateHealth > 0)
+        {
+            uint32 scaledPlayerDmgReq = float(prevPlayerDamageRequired) * float(newFinalHealth) / float(prevCreateHealth);
+            creature->LowerPlayerDamageReq(playerDamageRequired - scaledPlayerDmgReq, true);
+        }
+        else
+        {
+            LOG_DEBUG("module.AutoBalance_StatGeneration", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Creature {} ({}) | prevCreateHealth is 0, resetting PlayerDamageReq to 0.",
+                creature->GetName(), creatureABInfo->selectedLevel);
+            creature->LowerPlayerDamageReq(playerDamageRequired, true);
+        }
     }

@@ -1334,7 +1373,7 @@ void AutoBalance_AllCreatureScript::ModifyCreatureAttributes(Creature* creature)

     // calculate the average multiplier after level scaling is applied
-    float avgHealthDamageMultipliers;
+    float avgHealthDamageMultipliers = 1.0f;

@@ -421,6 +421,11 @@ void AutoBalance_AllCreatureScript::ModifyCreatureAttributes(Creature* creature)
     InstanceMap* instanceMap = map->ToInstanceMap();
     AutoBalanceMapInfo* mapABInfo = GetMapInfo(instanceMap);

+    if (!mapABInfo)
+    {
+        LOG_ERROR("module.AutoBalance", "AutoBalance_AllCreatureScript::ModifyCreatureAttributes: Failed to get map info for creature {} ({}). Skipping.", creature->GetName(), creature->GetEntry());
+        return;
+    }
+
     // mark the creature as updated using the current settings if needed
```

### `src/ABUtils.cpp`

```diff
--- a/src/ABUtils.cpp
+++ b/src/ABUtils.cpp
@@ -3004,6 +3004,12 @@ void LoadMapSettings(Map* map)
 AutoBalanceMapInfo* GetMapInfo(Map* map)
 {
+    if (!map)
+    {
+        LOG_ERROR("module.AutoBalance", "AutoBalance::GetMapInfo: Map pointer is null. This should not happen.");
+        return nullptr;
+    }
+
     AutoBalanceMapInfo* mapABInfo = map->CustomData.GetDefault<AutoBalanceMapInfo>("AutoBalanceMapInfo");

@@ -40,6 +40,8 @@ void AddCreatureToMapCreatureList(Creature* creature, bool addToCreatureList, bo
     InstanceMap*             instanceMap    = map->ToInstanceMap();
     AutoBalanceMapInfo*      mapABInfo      = GetMapInfo(instanceMap);
+    if (!mapABInfo)
+        return;

@@ -497,6 +499,8 @@ void RemoveCreatureFromMapData(Creature* creature)

     AutoBalanceMapInfo *mapABInfo = GetMapInfo(creature->GetMap());
+    if (!mapABInfo)
+        return;

@@ -629,6 +633,8 @@ float getDefaultMultiplier(Map* map, AutoBalanceInflectionPointSettings inflecti
     AutoBalanceMapInfo *mapABInfo = GetMapInfo(map);
+    if (!mapABInfo)
+        return 1.0f;

@@ -687,6 +693,8 @@ World_Multipliers getWorldMultiplier(Map* map, BaseValueType baseValueType)
     AutoBalanceMapInfo *mapABInfo = GetMapInfo(map);
+    if (!mapABInfo)
+        return worldMultipliers;
```

### `src/ABUnitScript.cpp`

```diff
--- a/src/ABUnitScript.cpp
+++ b/src/ABUnitScript.cpp
@@ -257,6 +257,9 @@ int32 AutoBalance_UnitScript::_Modify_Damage_Healing(Unit* target, Unit* source,
     AutoBalanceMapInfo* sourceMapABInfo = GetMapInfo(source->GetMap());
     AutoBalanceMapInfo* targetMapABInfo = GetMapInfo(target->GetMap());
+    if (!sourceMapABInfo || !targetMapABInfo)
+        return amount;

@@ -139,6 +142,8 @@ AutoBalanceMapInfo* mapABInfo = GetMapInfo(map);  // ABGameObjectScript.cpp
     AutoBalanceMapInfo* targetMapABInfo = GetMapInfo(target->GetMap());
+    if (!targetMapABInfo)
+        return amount;
```

### `src/ABPlayerScript.cpp`

```diff
--- a/src/ABPlayerScript.cpp
+++ b/src/ABPlayerScript.cpp
@@ -47,6 +47,8 @@ void AutoBalance_PlayerScript::OnPlayerGiveXP(Player* player, uint32& amount, U
     AutoBalanceMapInfo* mapABInfo = GetMapInfo(map);
+    if (!mapABInfo)
+        return;

@@ -84,6 +86,8 @@ void AutoBalance_PlayerScript::OnPlayerBeforeLootMoney(Player* player, Loot* loo
     AutoBalanceMapInfo* mapABInfo = GetMapInfo(map);
+    if (!mapABInfo)
+        return;

@@ -139,6 +143,8 @@ void AutoBalance_PlayerScript::OnPlayerEnterCombat(Player* player, Unit* /*enemy
     AutoBalanceMapInfo* mapABInfo = GetMapInfo(map);
+    if (!mapABInfo)
+        return;

@@ -178,6 +184,8 @@ void AutoBalance_PlayerScript::OnPlayerLeaveCombat(Player* player)
     AutoBalanceMapInfo* mapABInfo = GetMapInfo(map);
+    if (!mapABInfo)
+        return;
```

---

## 附录: 修复后的安全性矩阵

| 场景 | 修复前行为 | 修复后行为 |
|------|-----------|-----------|
| `ModHealth=0` 模板 + 等级缩放启用 | NaN 传播 → `SetMaxHealth(0)` → 生物死亡 | 跳过等级缩放，使用玩家数缩放 |
| `HealthMin=0, HealthMax=0` 模板 + loot | `prevCreateHealth=0` → 除零 → 溢出 | 重置 loot 门槛为 0 |
| `RewardScaling` 全部禁用 | 读取未初始化变量（UB） | 使用默认值 1.0 |
| `GetMapInfo(nullptr)` | 崩溃 | 返回 nullptr，调用点安全退出 |

---

*修复方案生成完毕。*
