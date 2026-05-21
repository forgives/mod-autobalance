# P2 缺陷完整修复方案

> 分析日期: 2026-05-21
> 模块版本: 2.2.0
> 目标: 修复所有 P2 级别缺陷，改善代码健壮性和小问题

---

## 概述

经过二次验证，重新评估了每个 P2 缺陷的实际严重程度和触发条件。

| 编号 | 缺陷 | 实际严重程度 | 修复复杂度 | 状态 |
|------|------|-------------|-----------|------|
| BUG-014 | 无用自赋值 | 无（空操作） | 极低（删除1行） | 确认 |
| BUG-015 | O(n) 线性搜索 | 低（性能） | 中（需重构数据结构） | 确认但暂不修复 |
| BUG-016 | 迭代器失效风险 | 低（当前安全） | 低 | 确认但暂不修复 |
| BUG-017 | 整数溢出风险 | 极低（理论风险） | 极低（加类型转换） | 确认 |
| BUG-018 | `map` 参数 null 解引用 | 中（潜在崩溃） | 极低（加 null 检查） | 确认 |
| BUG-019 | relevance 缓存过时 | 低（边缘情况） | 中 | 确认但暂不修复 |
| BUG-020 | 日志条件不一致 | 低（日志噪音） | 极低（加条件） | 确认 |

---

## BUG-014: `AddCreatureToMapCreatureList` 中无用的自赋值

### 问题验证

**文件**: `src/ABUtils.cpp:243`

**当前代码**:
```cpp
else
{
    creatureABInfo->UnmodifiedLevel = creatureABInfo->UnmodifiedLevel;  // 空操作

    LOG_DEBUG("module.AutoBalance", "AutoBalance::AddCreatureToMapCreatureList: Creature {} ({}) | Original level set to ({}).",
        creature->GetName(),
        creatureABInfo->UnmodifiedLevel,
        creatureABInfo->UnmodifiedLevel);
}
```

**问题分析**:
- `creatureABInfo->UnmodifiedLevel = creatureABInfo->UnmodifiedLevel` 是一个自赋值，没有任何效果
- 可能是复制粘贴错误，原本应该赋值其他值（如 `creature->GetLevel()`）
- 但查看上方的 summon 分支（第 220-236 行），`UnmodifiedLevel` 已经在第 220 行被正确设置
- 所以这个 else 分支中的自赋值确实是多余的

**影响**: 无功能影响，纯代码质量。

### 修复方案

**策略**: 删除自赋值行。

**文件**: `src/ABUtils.cpp`

```diff
--- a/src/ABUtils.cpp
+++ b/src/ABUtils.cpp
@@ -241,8 +241,6 @@ void AddCreatureToMapCreatureList(Creature* creature, bool addToCreatureList, bo
     else
     {
-        creatureABInfo->UnmodifiedLevel = creatureABInfo->UnmodifiedLevel;
-
         LOG_DEBUG("module.AutoBalance", "AutoBalance::AddCreatureToMapCreatureList: Creature {} ({}) | Original level set to ({}).",
             creature->GetName(),
             creatureABInfo->UnmodifiedLevel,
```

---

## BUG-015: `RemoveCreatureFromMapData` 使用 O(n) 线性搜索

### 问题验证

**文件**: `src/ABUtils.cpp:509-547`

**当前代码**:
```cpp
for (std::vector<Creature*>::iterator creatureIteration = mapABInfo->allMapCreatures.begin(); creatureIteration != mapABInfo->allMapCreatures.end(); ++creatureIteration)
{
    if (*creatureIteration == creature)
    {
        mapABInfo->allMapCreatures.erase(creatureIteration);
        // ...
        break;
    }
}
```

**问题分析**:
- 每次移除生物都需要线性搜索整个向量
- 在大型副本（40人团）中，生物数量可能达到数百个
- 频繁的移除操作（生物死亡）会导致 O(n²) 的总复杂度
- 但实际影响有限：生物死亡是离散事件，不是每帧操作

**影响**: 在大型副本中频繁移除时可能有性能影响，但不是瓶颈。

### 修复方案

**暂不修复**。原因：
1. 需要修改 `ABMapInfo.h` 中的数据结构（从 `vector` 改为 `unordered_set`）
2. 影响所有遍历 `allMapCreatures` 的代码
3. 当前性能在实际场景中可接受
4. 修复风险高于收益

**未来优化建议**: 如果性能成为问题，可将 `allMapCreatures` 改为 `std::unordered_set<Creature*>`，并在遍历时使用迭代器。

---

## BUG-016: `OnPlayerLeaveAll` 遍历 `allMapCreatures` 时可能的迭代器失效

### 问题验证

**文件**: `src/ABAllMapScript.cpp:162-163`

**当前代码**:
```cpp
for (std::vector<Creature*>::iterator creatureIterator = mapABInfo->allMapCreatures.begin(); creatureIterator != mapABInfo->allMapCreatures.end(); ++creatureIterator)
    AddCreatureToMapCreatureList(*creatureIterator, false, true);
```

**问题分析**:
- `AddCreatureToMapCreatureList` 的第三个参数 `forceRecalculation=true` 表示强制重新计算
- 当 `addToCreatureList=false` 时，函数不会修改 `allMapCreatures` 向量
- 因此当前代码不会导致迭代器失效
- 但如果未来代码变更导致向量修改，这里会出现问题

**影响**: 当前无影响，未来维护风险。

### 修复方案

**暂不修复**。原因：
1. 当前代码是安全的（`addToCreatureList=false` 不修改向量）
2. 添加防御性代码（如复制向量）会增加不必要的开销
3. 代码注释已经说明了意图

**未来建议**: 如果需要在遍历中修改向量，使用索引遍历或在遍历前复制。

---

## BUG-017: `getBaseExpansionValueForLevel` 整数溢出风险

### 问题验证

**文件**: `src/ABUtils.cpp:605`

**当前代码**:
```cpp
float vanillaMultiplier = (63 - targetLevel) / 3.0;
```

**问题分析**:
- `targetLevel` 是 `uint8` 类型
- `63 - targetLevel` 是整数减法
- 如果 `targetLevel > 63`，结果会是负数（在有符号类型下）或溢出（在无符号类型下）
- 但 `uint8` 是无符号的，`63 - 64` 在 `uint8` 下会溢出为 `255`

**实际触发条件**:
- 此代码只在 `else if (targetLevel < 63)` 分支中执行
- 因此 `targetLevel` 只能是 61 或 62
- 整数溢出在当前代码结构下**不会发生**

**但为什么仍需修复**:
1. 函数签名允许外部调用者传入任意 `uint8` 值
2. 如果未来代码重构改变分支条件，溢出可能发生
3. 防御性编程

### 修复方案

**策略**: 添加显式类型转换，确保使用有符号减法。

**文件**: `src/ABUtils.cpp`

```diff
--- a/src/ABUtils.cpp
+++ b/src/ABUtils.cpp
@@ -603,7 +603,7 @@ float getBaseExpansionValueForLevel(const float baseValues[3], uint8 targetLevel
     // transition from vanilla to BC
     else if (targetLevel < 63)
     {
-        float vanillaMultiplier = (63 - targetLevel) / 3.0;
+        float vanillaMultiplier = (float)(63 - (int)targetLevel) / 3.0f;
         float bcMultiplier      = 1.0f - vanillaMultiplier;

         returnValue = (vanillaValue * vanillaMultiplier) + (bcValue * bcMultiplier);
@@ -618,7 +618,7 @@ float getBaseExpansionValueForLevel(const float baseValues[3], uint8 targetLevel
     // transition from BC to WotLK
     else if (targetLevel < 73)
     {
-        float bcMultiplier    = (73 - targetLevel) / 3.0f;
+        float bcMultiplier    = (float)(73 - (int)targetLevel) / 3.0f;
         float wotlkMultiplier = 1.0f - bcMultiplier;

         returnValue = (bcValue * bcMultiplier) + (wotlkValue * wotlkMultiplier);
```

---

## BUG-018: `getStatModifiers` 中 `map` 参数可能为 null

### 问题验证

**文件**: `src/ABUtils.cpp:1157-1163`

**当前代码**:
```cpp
AutoBalanceStatModifiers getStatModifiers (Map* map, Creature* creature)
{
    //
    // get the instance's InstanceMap
    //

    InstanceMap* instanceMap  = map->ToInstanceMap();
```

**问题分析**:
- 函数签名允许 `map` 为 null（第二个参数 `creature` 是可选的）
- 第 1163 行直接解引用 `map` 没有 null 检查
- 如果 `map` 为 null，会崩溃

**调用者分析**:
- 所有调用者都在 `ModifyCreatureAttributes` 中，此时 `map` 已通过 `GetMapInfo` 验证
- 但函数是公开的（在 `ABUtils.h` 中声明），外部模块可能传入 null

**影响**: 如果外部模块传入 null map，会崩溃。

### 修复方案

**策略**: 在函数开头添加 null 检查，返回默认值。

**文件**: `src/ABUtils.cpp`

```diff
--- a/src/ABUtils.cpp
+++ b/src/ABUtils.cpp
@@ -1157,6 +1157,12 @@ AutoBalanceStatModifiers getStatModifiers (Map* map, Creature* creature)
 {
     //
+    // null check
+    //
+    if (!map)
+        return AutoBalanceStatModifiers();
+
+    //
     // get the instance's InstanceMap
     //

```

---

## BUG-019: `isCreatureRelevant` 结果缓存可能过时

### 问题验证

**文件**: `src/ABUtils.cpp:1713-1885`

**缓存机制**:
```cpp
// 第 1737-1740 行：缓存命中
if (creatureABInfo->relevance == AUTOBALANCE_RELEVANCE_FALSE)
    return false;
else if (creatureABInfo->relevance == AUTOBALANCE_RELEVANCE_TRUE)
    return true;

// ... 各种检查 ...

// 第 1885 行：缓存设置
creatureABInfo->relevance = AUTOBALANCE_RELEVANCE_TRUE;
```

**问题分析**:
- `relevance` 一旦设置为 `TRUE` 或 `FALSE`，永远不会重置为 `UNCHECKED`
- 缓存的条件包括：
  - 是否在副本地图中（不会变）
  - 是否是玩家宠物/召唤物（不会变）
  - 是否是玩家（不会变）
  - 是否是 flavor critter（不会变）
  - 是否是临时召唤物且对玩家敌对（**可能变化**）

**可能过时的场景**:
1. 玩家被魅惑（`IsCharmed` 状态变化）
2. 临时召唤物的敌对关系变化（如 PvP 场景）
3. 生物从友好变为敌对（某些脚本触发）

**影响**: 少数边缘情况下生物可能被错误地跳过或包含在缩放中。

### 修复方案

**暂不修复**。原因：
1. 绝大多数场景下缓存是正确的
2. 添加缓存失效逻辑需要追踪所有可能改变 relevance 的事件
3. 性能收益（避免每帧重新计算）大于边缘情况的风险
4. 如果要修复，需要在 `OnCreatureAddWorld` 和 faction 变化时重置缓存

**未来建议**: 如果发现边缘情况问题，可以在以下时机重置缓存：
- `OnCreatureAddWorld` 时重置为 `UNCHECKED`
- 生物 faction 变化时重置

---

## BUG-020: `_isAuraWithEffectType` 在非 debug 模式下也输出日志

### 问题验证

**文件**: `src/ABUnitScript.cpp:532`

**当前代码**:
```cpp
if (effect.ApplyAuraName == auraType)
{
    // if the effect is an aura of the target type, return true
    LOG_DEBUG("module.AutoBalance_DamageHealingCC", "AutoBalance_UnitScript::_isAuraWithEffectType: SpellInfo has an aura of the target type, returning true.");
    return true;
}
```

**对比其他分支**:
```cpp
// 第 524 行：检查 log 参数
if (!effect.IsAura())
{
    if (log)
        LOG_DEBUG("module.AutoBalance_DamageHealingCC", "...");
    continue;
}

// 第 538 行：检查 log 参数
if (log)
    LOG_DEBUG("module.AutoBalance_DamageHealingCC", "...");
```

**问题分析**:
- 当找到匹配的 aura 类型时（第 532 行），无论 `log` 参数为何值，都会输出 LOG_DEBUG
- 未找到时（第 538 行）则根据 `log` 参数决定是否输出
- 这导致不一致的日志行为

**影响**: 即使 `log=false`，匹配 aura 时也会输出日志，增加日志噪音。

### 修复方案

**策略**: 在第 532 行添加 `if (log)` 条件。

**文件**: `src/ABUnitScript.cpp`

```diff
--- a/src/ABUnitScript.cpp
+++ b/src/ABUnitScript.cpp
@@ -529,7 +529,8 @@ bool AutoBalance_UnitScript::_isAuraWithEffectType(SpellInfo const* spellInfo, A
         if (effect.ApplyAuraName == auraType)
         {
             // if the effect is an aura of the target type, return true
-            LOG_DEBUG("module.AutoBalance_DamageHealingCC", "AutoBalance_UnitScript::_isAuraWithEffectType: SpellInfo has an aura of the target type, returning true.");
+            if (log)
+                LOG_DEBUG("module.AutoBalance_DamageHealingCC", "AutoBalance_UnitScript::_isAuraWithEffectType: SpellInfo has an aura of the target type, returning true.");
             return true;
         }
```

---

## 修复验证清单

### 编译验证
- [ ] 在 AzerothCore master 分支上编译通过，无新警告

### 功能验证

#### BUG-014 验证
- [ ] 非召唤生物正常生成，`UnmodifiedLevel` 正确

#### BUG-017 验证
- [ ] 等级缩放功能正常（Vanilla/BC/WotLK 过渡区间）

#### BUG-018 验证
- [ ] 正常副本功能不受影响
- [ ] `.ab creaturestat` 命令正常工作

#### BUG-020 验证
- [ ] `log=false` 时不输出 aura 匹配日志
- [ ] `log=true` 时正常输出

---

## 修复文件清单

| 文件 | 修改行数（估计） | 修改内容 |
|------|-----------------|----------|
| `src/ABUtils.cpp` | ~8 行 | BUG-014（删除1行）+ BUG-017（2行类型转换）+ BUG-018（6行 null 检查） |
| `src/ABUnitScript.cpp` | ~2 行 | BUG-020（加条件） |
| **总计** | **~10 行** | |

---

## 不修复的缺陷及原因

| 编号 | 缺陷 | 不修复原因 |
|------|------|-----------|
| BUG-015 | O(n) 线性搜索 | 需要重构数据结构，风险高于收益，当前性能可接受 |
| BUG-016 | 迭代器失效风险 | 当前代码实际安全（`addToCreatureList=false`） |
| BUG-019 | relevance 缓存过时 | 绝大多数场景正确，添加失效逻辑复杂度高 |

---

*修复方案生成完毕。*
