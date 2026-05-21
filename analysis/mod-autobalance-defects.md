# mod-autobalance 缺陷与优化报告

> 分析日期: 2026-05-21
> 模块版本: 2.2.0
> 分析范围: 全部源码（34个文件，~8,635行）

---

## 目录

- [P0 - 严重缺陷 (Critical)](#p0--严重缺陷-critical)
- [P1 - 重要缺陷 (Major)](#p1--重要缺陷-major)
- [P2 - 一般缺陷 (Minor)](#p2--一般缺陷-minor)
- [P3 - 代码质量与优化](#p3--代码质量与优化)
- [P4 - 建议改进](#p4--建议改进)

---

## P0 - 严重缺陷 (Critical)

### BUG-001: 除零风险 — `origHealth` 为零时除法崩溃

**文件**: `ABAllCreatureScript.cpp:739`
**代码**:
```cpp
float newHealthMultiplier = newHealth / origHealth;
```
**问题**: 如果 `origCreatureBaseStats->GenerateHealth(creatureTemplate)` 返回 0（某些特殊模板的 `ModHealth` 为 0），则 `origHealth` 为 0，导致浮点除零。同样问题存在于：
- `ABAllCreatureScript.cpp:876` — `newManaMultiplier = (float)newMana / (float)origMana`
- `ABAllCreatureScript.cpp:980` — `newArmorMultiplier = (float)newArmor / (float)origArmor`
- `ABAllCreatureScript.cpp:1104` — `newDamageMultiplier = newBaseDamage / origBaseDamage`
- `ABAllCreatureScript.cpp:759` — `newFinalHealth = round(origHealth * scaledHealthMultiplier)` 如果 origHealth 为 0 则结果恒为 0

**影响**: 可能导致 NaN 或 Inf 值传播到生物属性，造成不可预期的行为。

**修复建议**: 在每个除法前添加零值检查，若为零则跳过等级缩放或使用默认乘数 1.0。

---

### BUG-002: 除零风险 — `prevMaxHealth` / `prevCreateHealth` 为零

**文件**: `ABAllCreatureScript.cpp:1261, 1283, 1319`
**代码**:
```cpp
scaledCurHealth = float(newFinalHealth) / float(prevMaxHealth) * float(prevHealth);
scaledCurPower = float(newFinalMana) / float(prevMaxPower) * float(prevPower);
uint32 scaledPlayerDmgReq = float(prevPlayerDamageRequired) * float(newFinalHealth) / float(prevCreateHealth);
```
**问题**: 如果 `prevMaxHealth`、`prevMaxPower` 或 `prevCreateHealth` 为 0，导致除零。虽然前面有 `if (prevHealth && prevMaxHealth)` 检查，但 `prevCreateHealth` 在第 1319 行没有零值保护。

**影响**: 潜在崩溃或 NaN 值。

**修复建议**: 在第 1319 行前添加 `if (prevCreateHealth > 0)` 保护。

---

### BUG-003: `avgHealthDamageMultipliers` 未初始化使用

**文件**: `ABAllCreatureScript.cpp:1334-1356`
**代码**:
```cpp
float avgHealthDamageMultipliers;  // 未初始化

if (RewardScalingXP || RewardScalingMoney)
{
    avgHealthDamageMultipliers = (scaledHealthMultiplier + scaledDamageMultiplier) / 2.0f;
}
else
{
    // Reward scaling is disabled — 但 avgHealthDamageMultipliers 未赋值
}

// 后续使用：
if (RewardScalingXP)
{
    // ...
    creatureABInfo->XPModifier = avgHealthDamageMultipliers * RewardScalingXPModifier;  // 可能使用未初始化值
}
```
**问题**: 当 `RewardScalingXP` 为 true 但 `RewardScalingMoney` 为 false 时，外层 `if` 成立，`avgHealthDamageMultipliers` 被赋值。但如果未来逻辑变化导致只进入 `else` 分支，变量将未初始化。当前逻辑下实际不会触发，但这是一个脆弱的设计。

**严重程度**: 当前不触发，但属于潜在风险。

**修复建议**: 初始化为 `float avgHealthDamageMultipliers = 1.0f;`

---

### BUG-004: `GetMapInfo` 对 `nullptr` InstanceMap 的处理

**文件**: `ABUtils.cpp` 中的 `GetMapInfo()` 和 `AddCreatureToMapCreatureList()`
**问题**: 在 `AddCreatureToMapCreatureList` 第 40 行：
```cpp
InstanceMap* instanceMap = map->ToInstanceMap();
AutoBalanceMapInfo* mapABInfo = GetMapInfo(instanceMap);
```
如果 `map` 不是 `InstanceMap`（例如普通地图），`ToInstanceMap()` 返回 `nullptr`，然后 `GetMapInfo(nullptr)` 的行为取决于实现。虽然前面有 `IsDungeon()` 检查，但 `IsDungeon()` 和 `ToInstanceMap()` 的语义不完全一致。

**影响**: 潜在空指针解引用。

---

## P1 - 重要缺陷 (Major)

### BUG-005: 距离检查使用硬编码值 500 而非配置值

**文件**: `ABUtils.cpp:406`
**代码**:
```cpp
if (thisPlayer->IsWithinDist(creature, 500))
```
**问题**: 配置文件中定义了 `levelScalingDistanceCheckOverrides` 来设置距离阈值，代码第 392 行也正确读取了配置值：
```cpp
uint32 distance = levelScalingDistanceCheckOverrides[instanceMap->GetId()];
```
但在实际判断时使用了硬编码的 `500` 而非变量 `distance`。

**影响**: 配置文件中的距离设置完全无效，所有距离检查都使用 500 世界单位。

**修复建议**: 将第 406 行改为 `if (thisPlayer->IsWithinDist(creature, distance))`

---

### BUG-006: 变量遮蔽 — `creatureABInfo` 在 `OnCreatureSelectLevel` 中被重复声明

**文件**: `ABAllCreatureScript.cpp:110, 141`
**代码**:
```cpp
// 第 110 行
AutoBalanceCreatureInfo* creatureABInfo = creature->CustomData.GetDefault<AutoBalanceCreatureInfo>("AutoBalanceCreatureInfo");

// ... 第 136 行 ModifyCreatureAttributes(creature) 修改了数据 ...

// 第 141 行 — 再次声明同名变量，遮蔽了外层变量
AutoBalanceCreatureInfo* creatureABInfo = creature->CustomData.GetDefault<AutoBalanceCreatureInfo>("AutoBalanceCreatureInfo");
```
**问题**: 第 141 行的声明遮蔽了第 110 行的声明。虽然 `GetDefault` 返回同一个指针，但这违反了 C++ 最佳实践，容易导致维护时的混淆。第 141 行完全多余。

**修复建议**: 删除第 141 行的重复声明。

---

### BUG-007: `mapConfigTime = 1` 作为特殊值但语义不清

**文件**: 多处（`ABAllCreatureScript.cpp:305, 313`, `ABAllMapScript.cpp:473`, `ABPlayerScript.cpp:231`）
**问题**: `mapConfigTime` 使用 `1` 作为"需要重置"的特殊值，使用 `0` 作为"已死生物"的标记。但 `GetCurrentConfigTime()` 返回微秒级时间戳，正常值远大于 1。这导致：
- 死亡生物的 `mapConfigTime` 设为 `1`（第 313 行），与"需要重置"的 `1` 冲突
- `ResetCreatureIfNeeded` 第 305 行检查 `creatureABInfo->mapConfigTime == 1` 来跳过死亡生物，但如果 `mapABInfo->mapConfigTime` 也是 `1`（强制更新），则死亡生物不会被跳过

**影响**: 在极端情况下（强制更新后生物被杀死再复活），可能产生意外行为。

**修复建议**: 使用更明确的枚举常量（如 `MAP_CONFIG_TIME_DEAD = 0`, `MAP_CONFIG_TIME_NEEDS_RESET = 1`）或使用 `std::optional`。

---

### BUG-008: `OnPlayerLeaveAll` 中日志格式字符串参数不匹配

**文件**: `ABAllMapScript.cpp:187-189`
**代码**:
```cpp
LOG_DEBUG("module.AutoBalance", "AutoBalance_AllMapScript::OnPlayerLeaveAll: Player {} left the instance.",
    player->GetName(),
    mapABInfo->playerCount,
    mapABInfo->adjustedPlayerCount
);
```
**问题**: 格式字符串只有一个 `{}` 占位符，但传入了 3 个参数。多余的参数会被 fmtlib 忽略，但 `playerCount` 和 `adjustedPlayerCount` 不会被打印。

**影响**: 调试信息不完整，无法看到玩家数变化。

**修复建议**: 修改格式字符串为 `"Player {} left the instance. Players: {} Adjusted: {}"`

---

### BUG-009: `_debug_damage_and_healing` 被立即覆盖

**文件**: `ABUnitScript.cpp:15-16, 37-38, 58-59, 77-78`
**代码**:
```cpp
// 第 15-16 行
bool _debug_damage_and_healing = ((source && (source->GetTypeId() == TYPEID_PLAYER || source->IsControlledByPlayer())) || (target && target->GetTypeId() == TYPEID_PLAYER));
_debug_damage_and_healing = (source && source->GetMap()->GetInstanceId());
```
**问题**: 第一行的复杂条件判断结果被第二行立即覆盖。第二行只检查 source 是否存在且在实例中，完全忽略了 target 和玩家相关的判断。这意味着：
1. 只要 source 在实例中，即使不是玩家相关操作也会输出调试信息
2. 第一行的条件判断完全是死代码

**影响**: 调试输出范围过大，可能产生大量无用日志。

**修复建议**: 删除第一行赋值，或删除第二行覆盖。应该使用 `&&` 两行条件：
```cpp
bool _debug_damage_and_healing = ((source && ...) || (target && ...));
_debug_damage_and_healing = _debug_damage_and_healing && (source && source->GetMap()->GetInstanceId());
```

---

### BUG-010: `RemoveCreatureFromMapData` 中 `avgCreatureLevel` 未更新

**文件**: `ABUtils.cpp:491-545`
**问题**: 当从 `allMapCreatures` 中移除生物时，`activeCreatureCount` 被递减，但 `avgCreatureLevel` 没有被重新计算。这导致：
- 平均生物等级可能高于实际值
- 等级缩放可能基于过时的统计数据

**影响**: 随着生物被杀死/移除，平均等级统计逐渐失真。

**修复建议**: 在移除生物后重新计算 `avgCreatureLevel`，或标记需要重新计算。

---

### BUG-011: `OnPlayerLevelChanged` 中先使用后检查 null

**文件**: `ABPlayerScript.cpp:22-23`
**代码**:
```cpp
LOG_DEBUG("module.AutoBalance", "AutoBalance_PlayerScript::OnLevelChanged: {} has leveled ({}->{})", player->GetName(), oldlevel, player->GetLevel());
if (!player || player->IsGameMaster())
    return;
```
**问题**: 在第 22 行已经调用了 `player->GetName()` 和 `player->GetLevel()`，然后第 23 行才检查 `!player`。如果 `player` 为 null，第 22 行就会崩溃。

**影响**: 如果 AzerothCore 传入 null player，会导致空指针解引用崩溃。

**修复建议**: 将 null 检查移到 LOG_DEBUG 之前。

---

### BUG-012: `OnPlayerGiveXP` 中冗余的 null 检查

**文件**: `ABPlayerScript.cpp:44, 49`
**代码**:
```cpp
if (!map->IsDungeon() || !map->GetInstanceId() || !victim)
    return;
// ...
if (victim && RewardScalingXP && mapABInfo->enabled)
```
**问题**: 第 44 行已经检查了 `!victim` 并返回，所以第 49 行的 `victim &&` 永远为 true。这是冗余代码，但也暗示开发者可能不确定之前的检查是否足够。

---

### BUG-013: `OnPlayerGiveXP` 中变量遮蔽

**文件**: `ABPlayerScript.cpp:41, 51`
**代码**:
```cpp
Map* map = player->GetMap();  // 第 41 行
// ...
Map* map = player->GetMap();  // 第 51 行 — 重复声明
```
**问题**: 第 51 行的 `map` 变量遮蔽了第 41 行的同名变量。虽然值相同，但这是不必要的代码重复。

---

## P2 - 一般缺陷 (Minor)

### BUG-014: `AddCreatureToMapCreatureList` 中无用的自赋值

**文件**: `ABUtils.cpp:241`
**代码**:
```cpp
creatureABInfo->UnmodifiedLevel = creatureABInfo->UnmodifiedLevel;
```
**问题**: 这是一个空操作，没有任何效果。可能是复制粘贴错误。

**修复建议**: 删除此行。

---

### BUG-015: `RemoveCreatureFromMapData` 使用 O(n) 线性搜索

**文件**: `ABUtils.cpp:505-543`
**代码**:
```cpp
for (std::vector<Creature*>::iterator creatureIteration = mapABInfo->allMapCreatures.begin(); ...)
{
    if (*creatureIteration == creature)
    {
        mapABInfo->allMapCreatures.erase(creatureIteration);
        // ...
        break;
    }
}
```
**问题**: 每次移除生物都需要线性搜索整个向量。在大型副本（如 40 人团）中，生物数量可能达到数百个，频繁的移除操作（生物死亡）会导致 O(n²) 的总复杂度。

**修复建议**: 考虑使用 `std::unordered_set<Creature*>` 或在 `allMapCreatures` 中使用索引而非指针搜索。

---

### BUG-016: `OnPlayerLeaveAll` 遍历 `allMapCreatures` 时可能的迭代器失效

**文件**: `ABAllMapScript.cpp:158-159`
**代码**:
```cpp
for (std::vector<Creature*>::iterator creatureIterator = mapABInfo->allMapCreatures.begin(); creatureIterator != mapABInfo->allMapCreatures.end(); ++creatureIterator)
    AddCreatureToMapCreatureList(*creatureIterator, false, true);
```
**问题**: `AddCreatureToMapCreatureList` 内部可能修改 `allMapCreatures`（虽然当前传入 `addToCreatureList=false` 不会 push_back，但 `forceRecalculation=true` 路径下不会修改向量）。如果未来代码变更导致向量修改，这里会出现迭代器失效。

**修复建议**: 使用索引遍历或在遍历前复制向量。

---

### BUG-017: `getBaseExpansionValueForLevel` 整数除法

**文件**: `ABUtils.cpp:585`
**代码**:
```cpp
float vanillaMultiplier = (63 - targetLevel) / 3.0;
```
**问题**: `targetLevel` 是 `uint8` 类型，`63 - targetLevel` 是整数除法的中间结果。虽然 `3.0` 是 double 会导致最终结果是 float，但如果 `targetLevel > 63`（不应该发生但没有保护），结果会是负数。

**影响**: 如果 `targetLevel` 为 64（BC 过渡区间），`63 - 64` 在 uint8 下会溢出为 255。

**修复建议**: 添加类型转换 `(float)(63 - targetLevel) / 3.0f` 或确保 targetLevel 范围正确。

---

### BUG-018: `getStatModifiers` 中 `map` 参数可能为 null

**文件**: `ABUtils.cpp:1133-1139`
**代码**:
```cpp
AutoBalanceStatModifiers getStatModifiers(Map* map, Creature* creature)
{
    InstanceMap* instanceMap = map->ToInstanceMap();  // 未检查 map 是否为 null
```
**问题**: 函数签名允许 `map` 为 null（第二个参数 `creature` 可选），但第 1139 行直接解引用 `map` 没有 null 检查。

**修复建议**: 在函数开头添加 `if (!map) return AutoBalanceStatModifiers();`

---

### BUG-019: `isCreatureRelevant` 结果缓存可能过时

**文件**: `ABAllCreatureScript.cpp:458` 调用 `isCreatureRelevant(creature)`
**问题**: `isCreatureRelevant` 的结果被缓存在 `creatureABInfo->relevance` 中（值为 `AUTOBALANCE_RELEVANCE_TRUE/FALSE/UNCHECKED`）。但某些场景下（如生物从友好变为敌对），缓存的 relevance 值可能不再正确。

**影响**: 少数边缘情况下生物可能被错误地跳过或包含在缩放中。

---

### BUG-020: `_isAuraWithEffectType` 在非 debug 模式下也输出日志

**文件**: `ABUnitScript.cpp:548`
**代码**:
```cpp
LOG_DEBUG("module.AutoBalance_DamageHealingCC", "AutoBalance_UnitScript::_isAuraWithEffectType: SpellInfo has an aura of the target type, returning true.");
```
**问题**: 当找到匹配的 aura 类型时，无论 `log` 参数为何值，都会输出 LOG_DEBUG。而未找到时（第 554 行）则根据 `log` 参数决定是否输出。这不一致。

**修复建议**: 第 548 行也应检查 `if (log)` 条件。

---

## P3 - 代码质量与优化

### CODE-001: `ABUtils.cpp` 过大（3071行）

**问题**: 单个文件包含过多不同职责的函数：配置解析、地图数据管理、缩放曲线计算、生物相关性检查等。

**建议**: 拆分为：
- `ABConfigParser.cpp` — 配置字符串解析（7个 Load 函数）
- `ABScalingMath.cpp` — 缩放曲线和乘数计算
- `ABMapManager.cpp` — 地图数据管理

---

### CODE-002: `getStatModifiers` 和 `getInflectionPointSettings` 中大量重复代码

**文件**: `ABUtils.cpp:1133-1500+` 和 `927-1101`
**问题**: 这两个函数都包含几乎相同的 if-else 链来判断副本类型（IsHeroic + maxNumberOfPlayers），每个分支的结构完全相同，只是读取不同的全局变量。

**建议**: 使用配置数组替代大量独立全局变量：
```cpp
struct InstanceTypeConfig {
    float inflectionPoint, curveFloor, curveCeiling, bossModifier;
    AutoBalanceStatModifiers statModifiers, bossStatModifiers;
};
InstanceTypeConfig instanceConfigs[INSTANCE_TYPE_COUNT];
```

---

### CODE-003: 200+ 全局变量应封装为结构体

**文件**: `ABConfig.h/cpp`
**问题**: 200+ 个全局 `float`/`bool` 变量散落在两个文件中，没有封装。这导致：
- 命名冗长且容易冲突
- 无法批量操作（如重置所有配置）
- 难以进行单元测试

**建议**: 将相关变量封装为结构体，例如：
```cpp
struct InflectionPointConfig {
    float base, curveFloor, curveCeiling, boss;
};
struct StatModifierConfig {
    float global, health, mana, armor, damage, ccduration;
    StatModifierConfig boss;
};
```

---

### CODE-004: 字符串拼接在日志中性能浪费

**文件**: 多处
**代码**:
```cpp
instanceMap ? "-" + std::to_string(instanceMap->GetInstanceId()) : ""
```
**问题**: 即使日志级别不输出 DEBUG，这些字符串拼接仍然会执行。在 `OnAllCreatureUpdate`（每个生物每 tick）中尤其严重。

**建议**: AzerothCore 的 LOG_DEBUG 宏在非 debug 模式下应该短路求值，但 `std::to_string` 在宏参数求值时已经执行。考虑使用条件编译或 lambda 延迟求值。

---

### CODE-005: `spellIdsThatSpendPlayerHealth` 等列表应使用 `std::unordered_set`

**文件**: `ABConfig.cpp:29-54`
**问题**: 使用 `std::list<uint32>` 存储法术 ID，查找复杂度为 O(n)。`std::find` 对 `std::list` 的性能差于 `std::unordered_set`（O(1)）。

**建议**: 改为 `std::unordered_set<uint32>`。

---

### CODE-006: `allMapCreatures` 使用 `std::vector<Creature*>` 存储裸指针

**文件**: `ABMapInfo.h`
**问题**: 存储裸指针没有生命周期管理。虽然依赖 `OnCreatureRemoveWorld` 钩子清理，但如果钩子未被调用（例如生物异常销毁），会产生悬空指针。

**建议**: 考虑使用 `std::vector<WeakPtr<Creature>>` 或在使用前验证指针有效性。

---

### CODE-007: `ModifyCreatureAttributes` 函数过长（~1000行）

**文件**: `ABAllCreatureScript.cpp:411-1478`
**问题**: 单个函数超过 1000 行，难以维护和测试。

**建议**: 拆分为子函数：
- `ApplyLevelScaling(creature, ...)`
- `ApplyHealthScaling(creature, ...)`
- `ApplyManaScaling(creature, ...)`
- `ApplyArmorScaling(creature, ...)`
- `ApplyDamageScaling(creature, ...)`
- `ApplyCCDurationScaling(creature, ...)`
- `ApplyRewardScaling(creature, ...)`

---

### CODE-008: 调试日志代码占代码总量约 40%

**问题**: 大量的 `LOG_DEBUG` 调用使代码难以阅读。在 `ModifyCreatureAttributes` 中，实际逻辑约 300 行，调试日志约 700 行。

**建议**: 
1. 使用更简洁的日志格式
2. 考虑使用条件编译 `#ifdef AB_DEBUG` 包裹详细日志
3. 将重复的日志模式提取为辅助函数

---

### CODE-009: `CreatureIDsThatAreNotClones` 使用 `std::list` 线性搜索

**文件**: `ABAllCreatureScript.cpp:1498-1504`
**代码**:
```cpp
std::find(creatureIDsThatAreNotClones.begin(), creatureIDsThatAreNotClones.end(), summon->GetEntry())
```
**问题**: 虽然当前只有一个元素，但使用 `std::list` + `std::find` 是 O(n)。如果列表增长，性能会下降。

**建议**: 使用 `std::unordered_set<uint32>`。

---

## P4 - 建议改进

### IMPROVE-001: 缺少单元测试

**问题**: 项目没有测试目录或测试文件。核心算法（tanh 缩放曲线、等级缩放、属性乘数管线）没有单元测试保护。

**建议**: 
- 为 `getDefaultMultiplier()` 编写边界值测试
- 为 `getBaseExpansionValueForLevel()` 编写过渡区间测试
- 为配置解析器编写格式验证测试

---

### IMPROVE-002: `MinHPModifier` 默认值不一致

**文件**: `conf/AutoBalance.conf.dist` vs `ABWorldScript.cpp`
**问题**: `.conf.dist` 默认 `0.01`，代码回退默认值 `0.1f`。如果用户删除配置文件中的该行，实际行为会从 1% 变为 10%。

**建议**: 统一默认值。

---

### IMPROVE-003: 向后兼容层应有迁移路径

**问题**: 废弃配置项仍然有效但只输出控制台警告。没有提供自动迁移工具或文档说明如何手动迁移。

**建议**: 
1. 在 `.conf.dist` 中为每个废弃项添加注释说明替代项
2. 考虑提供迁移脚本

---

### IMPROVE-004: 国际化文本硬编码在 C++ 中

**文件**: `Message.cpp` (569行)
**问题**: 所有翻译文本硬编码在源码中，修改翻译需要重新编译。

**建议**: 考虑将文本移至配置文件或数据库表。

---

### IMPROVE-005: 缺少配置验证

**问题**: 配置值没有范围验证。例如：
- `InflectionPoint` 设为 0 会导致 `inflectionValue` 为 0，tanh 函数行为异常
- `MinHPModifier` 设为负数会导致生物血量为负
- `CurveFloor > CurveCeiling` 会导致曲线反转

**建议**: 在 `SetInitialWorldSettings()` 中添加范围验证和警告。

---

### IMPROVE-006: `OnAllCreatureUpdate` 每 tick 调用开销

**文件**: `ABAllCreatureScript.cpp:246-291`
**问题**: `OnAllCreatureUpdate` 在每个生物的每个更新 tick 都会调用 `UpdateMapDataIfNeeded` 和 `ResetCreatureIfNeeded`。虽然这些函数内部有时间戳检查来避免重复计算，但函数调用本身（包括获取 CustomData、比较时间戳）仍然有开销。

**建议**: 
1. 使用 `mapABInfo->mapConfigTime` 的脏标记来快速跳过整个函数
2. 考虑将更新逻辑移到 `OnPlayerEnterAll`/`OnPlayerLeaveAll` 中，而非每 tick 检查

---

### IMPROVE-007: `combatLockTripped` 通知使用错误的 locale

**文件**: `ABPlayerScript.cpp:224`
**代码**:
```cpp
ChatHandler(player->GetSession()).PSendSysMessage(ABGetLocaleText(locale, "leaving_instance_combat_change").c_str());
```
**问题**: `locale` 变量来自第 203 行的 `player->GetSession()->GetSessionDbLocaleIndex()`，但这里的 `player` 是触发 `OnPlayerLeaveCombat` 的玩家。在遍历 `allMapPlayers` 通知其他玩家时，使用的是触发玩家的 locale 而非目标玩家的 locale。

**修复建议**: 在循环内获取每个玩家的 locale：
```cpp
auto targetLocale = player->GetSession()->GetSessionDbLocaleIndex();
```

---

### IMPROVE-008: `ABGameObjectScript.cpp` 中日志类名错误

**文件**: `ABGameObjectScript.cpp:129`
**代码**:
```cpp
LOG_DEBUG("module.AutoBalance_DamageHealingCC", "AutoBalance_UnitScript::_Modify_Damage_Healing: Spell {}({}) is in the never modify list..."
```
**问题**: 在 `ABGameObjectScript.cpp` 中使用了 `AutoBalance_UnitScript::_Modify_Damage_Healing` 作为日志标签，应该是 `AutoBalance_GameObjectScript::_Modify_GameObject_Damage_Healing`。

---

## 缺陷统计

| 优先级 | 数量 | 说明 |
|--------|------|------|
| P0 - 严重 | 4 | 可能导致崩溃或数据损坏 |
| P1 - 重要 | 9 | 功能错误或数据不一致 |
| P2 - 一般 | 7 | 小问题或边缘情况 |
| P3 - 代码质量 | 9 | 可维护性和性能 |
| P4 - 建议改进 | 8 | 架构和流程改进 |
| **总计** | **37** | |

## 修复优先级建议

### 立即修复（P0）
1. **BUG-001**: 除零保护 — 添加零值检查
2. **BUG-002**: `prevCreateHealth` 除零保护
3. **BUG-003**: 变量初始化
4. **BUG-004**: null 指针保护

### 短期修复（P1）
1. **BUG-005**: 距离检查硬编码 — 一行修复
2. **BUG-009**: 调试标志覆盖 — 删除死代码
3. **BUG-011**: null 检查顺序 — 移动检查位置
4. **BUG-008**: 日志格式参数 — 修复格式字符串

### 中期优化（P2 + P3）
1. 重构 `getStatModifiers` 和 `getInflectionPointSettings` 减少重复代码
2. 将全局变量封装为结构体
3. 添加配置验证
4. 添加单元测试

---

*报告生成完毕。*
