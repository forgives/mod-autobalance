# P1 缺陷完整修复方案

> 分析日期: 2026-05-21
> 模块版本: 2.2.0
> 目标: 修复所有 P1 级别缺陷，改善功能正确性和代码质量

---

## 概述

经过二次验证，重新评估了每个 P1 缺陷的实际严重程度。其中 BUG-007 经重新分析后降级为非问题。

| 编号 | 缺陷 | 实际严重程度 | 修复复杂度 | 状态 |
|------|------|-------------|-----------|------|
| BUG-005 | 距离检查硬编码 500 | 高（配置完全无效） | 极低（1行） | 确认 |
| BUG-006 | `creatureABInfo` 变量遮蔽 | 低（功能无影响） | 极低（删除1行） | 确认 |
| BUG-007 | `mapConfigTime = 1` 语义不清 | 无（重新验证后非问题） | — | 降级 |
| BUG-008 | 日志格式参数不匹配 | 低（调试信息不完整） | 极低（修改字符串） | 确认 |
| BUG-009 | `_debug_damage_and_healing` 被覆盖 | 中（调试范围过大） | 低（4处） | 确认 |
| BUG-010 | `avgCreatureLevel` 未更新 | 中（统计数据失真） | 低 | 确认 |
| BUG-011 | null 检查在使用之后 | 中（潜在崩溃） | 极低（移动2行） | 确认 |
| BUG-012 | 冗余 null 检查 | 无（纯代码质量） | 极低（删除1行） | 确认 |
| BUG-013 | `map` 变量遮蔽 | 低（功能无影响） | 极低（删除1行） | 确认 |

---

## BUG-005: 距离检查使用硬编码值 500 而非配置值

### 问题验证

**文件**: `src/ABUtils.cpp:408`

**当前代码** (第 392-413 行):
```cpp
if (hasLevelScalingDistanceCheckOverride(instanceMap->GetId()))
{
    uint32 distance = levelScalingDistanceCheckOverrides[instanceMap->GetId()];
    bool isPlayerWithinDistance = false;

    for (std::vector<Player*>::const_iterator playerIterator = mapABInfo->allMapPlayers.begin(); ...)
    {
        Player* thisPlayer = *playerIterator;

        if (thisPlayer->IsGameMaster())
            continue;

        if (thisPlayer->IsWithinDist(creature, 500))  // ← 硬编码 500
        {
            LOG_DEBUG("module.AutoBalance", "... is in range ({} world units) ...", distance, ...);
            isPlayerWithinDistance = true;
            break;
        }
```

**问题分析**:
- 第 394 行正确读取了配置值 `distance`
- 第 408 行的 `IsWithinDist` 却使用了硬编码的 `500`
- 日志消息（第 410 行）打印的是 `distance` 变量，与实际行为不一致
- 这意味着配置文件中的 `levelScalingDistanceCheckOverrides` 完全无效

**影响**: 用户配置的距离阈值被忽略，所有地图都使用 500 世界单位。

### 修复方案

**策略**: 将硬编码的 `500` 替换为变量 `distance`。

**文件**: `src/ABUtils.cpp`

```diff
--- a/src/ABUtils.cpp
+++ b/src/ABUtils.cpp
@@ -405,7 +405,7 @@ void AddCreatureToMapCreatureList(Creature* creature, bool addToCreatureList, bo
                     if (thisPlayer->IsGameMaster())
                         continue;

-                    if (thisPlayer->IsWithinDist(creature, 500))
+                    if (thisPlayer->IsWithinDist(creature, distance))
                     {
                         LOG_DEBUG("module.AutoBalance", "AutoBalance::AddCreatureToMapCreatureList: Creature {} ({}) | is in range ({} world units) of player {} and is considered active.", creature->GetName(), creatureABInfo->UnmodifiedLevel, distance, thisPlayer->GetName());
```

---

## BUG-006: `creatureABInfo` 在 `OnCreatureSelectLevel` 中被重复声明

### 问题验证

**文件**: `src/ABAllCreatureScript.cpp:110, 141`

**当前代码**:
```cpp
// 第 110 行
AutoBalanceCreatureInfo* creatureABInfo = creature->CustomData.GetDefault<AutoBalanceCreatureInfo>("AutoBalanceCreatureInfo");

// ... 第 136 行 ModifyCreatureAttributes(creature) 修改了数据 ...

// 第 141 行 — 再次声明同名变量，遮蔽了外层变量
AutoBalanceCreatureInfo* creatureABInfo = creature->CustomData.GetDefault<AutoBalanceCreatureInfo>("AutoBalanceCreatureInfo");
```

**问题分析**:
- `GetDefault` 返回的是同一个指针（基于 DataMap 的键值存储）
- 第 141 行的声明完全多余，遮蔽了外层变量
- 违反 C++ 最佳实践，静态分析工具会标记

**影响**: 功能无影响，但增加维护混淆风险。

### 修复方案

**策略**: 删除第 141 行的重复声明。

**文件**: `src/ABAllCreatureScript.cpp`

```diff
--- a/src/ABAllCreatureScript.cpp
+++ b/src/ABAllCreatureScript.cpp
@@ -138,8 +138,6 @@ void AutoBalance_AllCreatureScript::OnCreatureSelectLevel(const CreatureTemplate
         // store the creature's max health value for validation in `OnCreatureAddWorld`
         creatureABInfo->initialMaxHealth = creature->GetMaxHealth();

-        AutoBalanceCreatureInfo* creatureABInfo = creature->CustomData.GetDefault<AutoBalanceCreatureInfo>("AutoBalanceCreatureInfo");
-
         if (creature->GetLevel() != creatureABInfo->selectedLevel && isCreatureRelevant(creature))
         {
             LOG_DEBUG("module.AutoBalance", "AutoBalance_AllCreatureScript::OnCreatureSelectLevel: Creature {} ({}) | is set to level ({}).",
```

---

## BUG-007: `mapConfigTime = 1` 语义不清 — 重新验证后降级

### 重新验证

**原始问题**: `mapConfigTime` 使用 `1` 作为"需要重置"的特殊值，使用 `0` 作为"已死生物"的标记。但两者冲突。

**实际分析**:

经过仔细追踪代码流，发现原始报告的分析有误：

1. **死亡生物标记** (ABAllCreatureScript.cpp:315):
   ```cpp
   creatureABInfo->mapConfigTime = 1;  // 标记为"已处理的死亡生物"
   ```
   这里 `1` 确实是特殊值，但目的是标记"已处理"而非"需要重置"。

2. **强制重置标记** (多处):
   ```cpp
   mapABInfo->mapConfigTime = 1;  // 强制所有生物重新处理
   ```
   这里 `1` 也是特殊值，表示"强制重置"。

3. **关键比较** (ABAllCreatureScript.cpp:321):
   ```cpp
   if (creatureABInfo->mapConfigTime < mapABInfo->mapConfigTime)
   ```
   当两者都是 `1` 时，`1 < 1` 为 false，死生物不会被重置 — **这是正确行为**。

4. **死亡生物跳过** (ABAllCreatureScript.cpp:307):
   ```cpp
   if (creature->isDead() && creatureABInfo->mapConfigTime == 1)
       return false;
   ```
   当生物死亡且已标记为 `1` 时，直接跳过 — **这也是正确行为**。

**结论**: 虽然 `1` 被用于两种不同的语义，但逻辑上不会产生冲突。`1` 作为最小的非零值，既是"已标记"的标识，也是"需要重置"的标识，两者在比较操作中行为一致。**这不是一个实际的 bug**。

**建议**: 未来可考虑使用命名常量提高可读性，但不影响功能正确性。

---

## BUG-008: `OnPlayerLeaveAll` 中日志格式字符串参数不匹配

### 问题验证

**文件**: `src/ABAllMapScript.cpp:191-195`

**当前代码**:
```cpp
LOG_DEBUG("module.AutoBalance", "AutoBalance_AllMapScript::OnPlayerLeaveAll: Player {} left the instance.",
    player->GetName(),
    mapABInfo->playerCount,
    mapABInfo->adjustedPlayerCount
);
```

**问题分析**:
- 格式字符串只有 1 个 `{}` 占位符
- 传入了 3 个参数: `player->GetName()`, `mapABInfo->playerCount`, `mapABInfo->adjustedPlayerCount`
- fmtlib 会忽略多余的参数，但调试信息不完整

**影响**: 无法看到玩家数变化，调试困难。

### 修复方案

**策略**: 修改格式字符串，包含所有参数。

**文件**: `src/ABAllMapScript.cpp`

```diff
--- a/src/ABAllMapScript.cpp
+++ b/src/ABAllMapScript.cpp
@@ -189,7 +189,7 @@ void AutoBalance_AllMapScript::OnPlayerLeaveAll(Map* map, Player* player)
         {
             mapABInfo->playerCount = mapABInfo->allMapPlayers.size();
-            LOG_DEBUG("module.AutoBalance", "AutoBalance_AllMapScript::OnPlayerLeaveAll: Player {} left the instance.",
+            LOG_DEBUG("module.AutoBalance", "AutoBalance_AllMapScript::OnPlayerLeaveAll: Player {} left the instance. Players: {} Adjusted: {}",
                 player->GetName(),
                 mapABInfo->playerCount,
                 mapABInfo->adjustedPlayerCount
```

---

## BUG-009: `_debug_damage_and_healing` 被立即覆盖

### 问题验证

**文件**: `src/ABUnitScript.cpp:15-16, 37-38, 58-59, 77-78`

**当前代码** (4 处相同模式):
```cpp
// 第 15-16 行 (ModifyPeriodicDamageAurasTick)
bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
_debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());

// 第 37-38 行 (ModifySpellDamageTaken)
bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
_debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());

// 第 58-59 行 (ModifyMeleeDamage)
bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
_debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());

// 第 77-78 行 (ModifyHealReceived)
bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
_debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());
```

**问题分析**:
- 第一行的复杂条件（检查 source/target 是否为玩家或被玩家控制）被第二行完全覆盖
- 第二行只检查 source 是否存在且在实例中
- 结果：
  1. 只要 source 在实例中，即使不是玩家相关操作也会输出调试信息
  2. 第一行的条件判断完全是死代码
  3. 调试输出范围过大，可能产生大量无用日志

**影响**: 调试日志噪音过大，难以定位真正的玩家相关操作。

### 修复方案

**策略**: 删除第一行赋值（死代码），保留第二行作为调试条件。或者使用 `&&` 组合两行条件。

考虑到原始意图应该是"只在玩家相关操作且在实例中时输出调试日志"，使用 `&&` 组合更合理。

**文件**: `src/ABUnitScript.cpp`

```diff
--- a/src/ABUnitScript.cpp
+++ b/src/ABUnitScript.cpp
@@ -13,8 +13,7 @@ void AutoBalance_UnitScript::ModifyPeriodicDamageAurasTick(Unit* target, Unit* s
     int32 adjustedAmount = !spellInfo->IsPositive() ? amount * -1 : amount;

     // only debug if the source or target is a player
-    bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
-    _debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());
+    bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER)) && (source && source->GetMap()->GetInstanceId());

@@ -35,8 +34,7 @@ void AutoBalance_UnitScript::ModifySpellDamageTaken(Unit* target, Unit* source,
     int32 adjustedAmount = !spellInfo->IsPositive() ? amount * -1 : amount;

     // only debug if the source or target is a player
-    bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
-    _debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());
+    bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER)) && (source && source->GetMap()->GetInstanceId());

@@ -56,8 +54,7 @@ void AutoBalance_UnitScript::ModifyMeleeDamage(Unit* target, Unit* source, uint
     int32 adjustedAmount = amount * -1;

     // only debug if the source or target is a player
-    bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
-    _debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());
+    bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER)) && (source && source->GetMap()->GetInstanceId());

@@ -75,8 +72,7 @@ void AutoBalance_UnitScript::ModifyHealReceived(Unit* target, Unit* source, uint
     // healing is always positive, no need for any sign flip

     // only debug if the source or target is a player
-    bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
-    _debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());
+    bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER)) && (source && source->GetMap()->GetInstanceId());
```

---

## BUG-010: `RemoveCreatureFromMapData` 中 `avgCreatureLevel` 未更新

### 问题验证

**文件**: `src/ABUtils.cpp:497-549`

**当前代码**:
```cpp
void RemoveCreatureFromMapData(Creature* creature)
{
    AutoBalanceMapInfo *mapABInfo = GetMapInfo(creature->GetMap());
    if (!mapABInfo)
        return;

    if (mapABInfo->allMapCreatures.size() > 0)
    {
        for (auto creatureIteration = mapABInfo->allMapCreatures.begin(); ...)
        {
            if (*creatureIteration == creature)
            {
                mapABInfo->allMapCreatures.erase(creatureIteration);

                AutoBalanceCreatureInfo *creatureABInfo = creature->CustomData.GetDefault<AutoBalanceCreatureInfo>("AutoBalanceCreatureInfo");
                creatureABInfo->isInCreatureList = false;

                if (creatureABInfo->isActive)
                {
                    if (mapABInfo->activeCreatureCount > 0)
                        mapABInfo->activeCreatureCount--;
                    // ← avgCreatureLevel 未更新
                }

                break;
            }
        }
    }
}
```

**问题分析**:
- 当活跃生物被移除时，`activeCreatureCount` 被递减
- 但 `avgCreatureLevel`（平均生物等级）没有被重新计算
- 这导致平均等级统计逐渐失真
- 等级缩放依赖 `avgCreatureLevel` 来计算 `mapLevel`

**影响**: 随着生物被杀死/移除，平均等级统计偏高，可能导致等级缩放不准确。

**注意**: `avgCreatureLevel` 的重新计算在 `AddCreatureToMapCreatureList` 中通过 `forceRecalculation=true` 路径完成（在 `OnPlayerLeaveAll` 中调用）。但在 `OnCreatureRemoveWorld` → `RemoveCreatureFromMapData` 路径中不会触发。

### 修复方案

**策略**: 在移除活跃生物后，重新计算 `avgCreatureLevel`。

**文件**: `src/ABUtils.cpp`

```diff
--- a/src/ABUtils.cpp
+++ b/src/ABUtils.cpp
@@ -527,8 +527,20 @@ void RemoveCreatureFromMapData(Creature* creature)
                 if (creatureABInfo->isActive)
                 {
                     LOG_DEBUG("module.AutoBalance", "AutoBalance::RemoveCreatureFromMapData: Creature {} ({}) | is no longer active. There are {} active creatures left.",
                         creature->GetName(),
                         creature->GetLevel(),
                         mapABInfo->activeCreatureCount - 1);

                     if (mapABInfo->activeCreatureCount > 0)
                         mapABInfo->activeCreatureCount--;
                     else
                     {
                         LOG_DEBUG("module.AutoBalance", "AutoBalance::RemoveCreatureFromMapData: Map {} ({}{}) | activeCreatureCount is already 0. This should not happen.",
                             creature->GetMap()->GetMapName(),
                             creature->GetMap()->GetId(),
                             creature->GetMap()->GetInstanceId() ? "-" + std::to_string(creature->GetMap()->GetInstanceId()) : "");
                     }
+
+                    // Recalculate avgCreatureLevel after removing an active creature
+                    if (mapABInfo->activeCreatureCount > 0)
+                    {
+                        float totalLevel = 0;
+                        for (Creature* c : mapABInfo->allMapCreatures)
+                        {
+                            AutoBalanceCreatureInfo* cInfo = c->CustomData.GetDefault<AutoBalanceCreatureInfo>("AutoBalanceCreatureInfo");
+                            if (cInfo->isActive)
+                                totalLevel += c->GetLevel();
+                        }
+                        mapABInfo->avgCreatureLevel = totalLevel / mapABInfo->activeCreatureCount;
+                    }
+                    else
+                    {
+                        mapABInfo->avgCreatureLevel = 0;
+                    }
                 }

                 break;
```

---

## BUG-011: `OnPlayerLevelChanged` 中先使用后检查 null

### 问题验证

**文件**: `src/ABPlayerScript.cpp:22-23`

**当前代码**:
```cpp
LOG_DEBUG("module.AutoBalance", "AutoBalance_PlayerScript::OnLevelChanged: {} has leveled ({}->{})", player->GetName(), oldlevel, player->GetLevel());
if (!player || player->IsGameMaster())
    return;
```

**问题分析**:
- 第 22 行调用了 `player->GetName()` 和 `player->GetLevel()`
- 第 23 行才检查 `!player`
- 如果 `player` 为 null，第 22 行会崩溃（空指针解引用）

**影响**: 如果 AzerothCore 传入 null player，会导致崩溃。虽然 AzerothCore 内部应该保证 player 非空，但防御性编程要求先检查。

### 修复方案

**策略**: 将 null 检查移到 LOG_DEBUG 之前。

**文件**: `src/ABPlayerScript.cpp`

```diff
--- a/src/ABPlayerScript.cpp
+++ b/src/ABPlayerScript.cpp
@@ -18,10 +18,10 @@ void AutoBalance_PlayerScript::OnPlayerLevelChanged(Player* player, uint8 oldlev
 {
     LOG_DEBUG("module.AutoBalance", "AutoBalance:: ------------------------------------------------");

-    LOG_DEBUG("module.AutoBalance", "AutoBalance_PlayerScript::OnLevelChanged: {} has leveled ({}->{})", player->GetName(), oldlevel, player->GetLevel());
     if (!player || player->IsGameMaster())
         return;

+    LOG_DEBUG("module.AutoBalance", "AutoBalance_PlayerScript::OnLevelChanged: {} has leveled ({}->{})", player->GetName(), oldlevel, player->GetLevel());
     Map* map = player->GetMap();
```

---

## BUG-012: `OnPlayerGiveXP` 中冗余的 null 检查

### 问题验证

**文件**: `src/ABPlayerScript.cpp:46, 53`

**当前代码**:
```cpp
if (!map->IsDungeon() || !map->GetInstanceId() || !victim)  // 第 46 行
    return;

// ...

if (victim && RewardScalingXP && mapABInfo->enabled)  // 第 53 行 — victim && 永远为 true
```

**问题分析**:
- 第 46 行已经检查了 `!victim` 并返回
- 第 53 行的 `victim &&` 永远为 true
- 这是冗余代码

**影响**: 无功能影响，纯代码质量。

### 修复方案

**策略**: 删除冗余的 `victim &&` 检查。

**文件**: `src/ABPlayerScript.cpp`

```diff
--- a/src/ABPlayerScript.cpp
+++ b/src/ABPlayerScript.cpp
@@ -53,7 +53,7 @@ void AutoBalance_PlayerScript::OnPlayerGiveXP(Player* player, uint32& amount, U

-    if (victim && RewardScalingXP && mapABInfo->enabled)
+    if (RewardScalingXP && mapABInfo->enabled)
     {
         Map* map = player->GetMap();
```

---

## BUG-013: `OnPlayerGiveXP` 中变量遮蔽

### 问题验证

**文件**: `src/ABPlayerScript.cpp:43, 55`

**当前代码**:
```cpp
Map* map = player->GetMap();  // 第 43 行

// ...

if (RewardScalingXP && mapABInfo->enabled)
{
    Map* map = player->GetMap();  // 第 55 行 — 重复声明，遮蔽外层变量

    AutoBalanceCreatureInfo* creatureABInfo = ...;

    if (map->IsDungeon())  // 使用的是内层的 map
```

**问题分析**:
- 第 55 行的 `map` 遮蔽了第 43 行的同名变量
- 值相同（都是 `player->GetMap()`），所以功能无影响
- 但这是不必要的代码重复，且违反最佳实践

**影响**: 无功能影响，纯代码质量。

### 修复方案

**策略**: 删除第 55 行的重复声明。

**文件**: `src/ABPlayerScript.cpp`

```diff
--- a/src/ABPlayerScript.cpp
+++ b/src/ABPlayerScript.cpp
@@ -53,9 +53,7 @@ void AutoBalance_PlayerScript::OnPlayerGiveXP(Player* player, uint32& amount, U

     if (RewardScalingXP && mapABInfo->enabled)
     {
-        Map* map = player->GetMap();
-
         AutoBalanceCreatureInfo* creatureABInfo = victim->CustomData.GetDefault<AutoBalanceCreatureInfo>("AutoBalanceCreatureInfo");

         if (map->IsDungeon())
```

---

## 修复验证清单

### 编译验证
- [ ] 在 AzerothCore master 分支上编译通过，无新警告
- [ ] 使用 `-DCMAKE_BUILD_TYPE=Debug` 编译
- [ ] 使用 `-DCMAKE_BUILD_TYPE=Release` 编译

### 功能验证

#### BUG-005 验证
- [ ] 配置 `levelScalingDistanceCheckOverrides` 中设置特定距离值
- [ ] 验证生物在配置距离外时被标记为非活跃
- [ ] 验证生物在配置距离内时被标记为活跃
- [ ] 日志中显示的距离值与配置一致

#### BUG-006 验证
- [ ] 生物正常生成和等级缩放
- [ ] `.ab creaturestat` 显示正确的属性

#### BUG-008 验证
- [ ] 玩家离开实例时，日志显示完整的玩家数和调整后玩家数

#### BUG-009 验证
- [ ] 非玩家相关的伤害/治疗操作不输出调试日志
- [ ] 玩家相关的伤害/治疗操作正常输出调试日志
- [ ] 调试日志范围明显缩小

#### BUG-010 验证
- [ ] 杀死副本中的生物后，`.ab mapstat` 显示的平均等级合理
- [ ] 连续杀死多个生物后，平均等级不会虚高

#### BUG-011 验证
- [ ] 玩家正常升级时，日志正确输出
- [ ] GM 玩家升级时不触发缩放更新

#### BUG-012/013 验证
- [ ] XP 缩放功能正常工作
- [ ] 代码无编译警告

---

## 修复文件清单

| 文件 | 修改行数（估计） | 修改内容 |
|------|-----------------|----------|
| `src/ABUtils.cpp` | ~20 行 | BUG-005（1行）+ BUG-010（~15行） |
| `src/ABAllCreatureScript.cpp` | ~2 行 | BUG-006（删除1行） |
| `src/ABAllMapScript.cpp` | ~1 行 | BUG-008（修改格式字符串） |
| `src/ABUnitScript.cpp` | ~8 行 | BUG-009（4处合并条件） |
| `src/ABPlayerScript.cpp` | ~5 行 | BUG-011（移动2行）+ BUG-012（删除1行）+ BUG-013（删除2行） |
| **总计** | **~36 行** | |

---

## 修复优先级

### 立即修复（高影响，低风险）
1. **BUG-005**: 距离检查硬编码 — 1行修复，配置完全无效
2. **BUG-011**: null 检查顺序 — 移动2行，防止潜在崩溃

### 短期修复（中等影响，低风险）
3. **BUG-009**: 调试标志覆盖 — 合并条件，减少日志噪音
4. **BUG-010**: 平均等级未更新 — 添加重计算逻辑
5. **BUG-008**: 日志格式参数 — 修改字符串

### 代码质量（低影响，极低风险）
6. **BUG-006**: 变量遮蔽 — 删除1行
7. **BUG-012**: 冗余检查 — 删除1行
8. **BUG-013**: 变量遮蔽 — 删除2行

---

*修复方案生成完毕。*
