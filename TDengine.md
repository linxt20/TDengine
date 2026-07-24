# TDengine 查询计划构建与分发流程

## 一、整体流程概览

查询计划的构建和分发主要经过以下几个阶段：

```
逻辑计划构建 (createLogicPlan)
  ↓
逻辑计划优化 (optimizeLogicPlan)
  ↓
逻辑计划切分 (splitLogicPlan)
  ↓
逻辑计划扩展 (scaleOutLogicPlan)
  ↓
物理计划创建 (createPhysiPlan)
  ↓
计划验证 (validateQueryPlan)
  ↓
计划分发到节点
```

### 主要入口函数

文件: `source/libs/planner/src/planner.c`

函数: `qCreateQueryPlan`

该函数是查询计划构建的主入口，依次调用各个阶段的处理函数。

## 二、逻辑计划构建 (createLogicPlan)

### 2.1 函数位置

文件: `source/libs/planner/src/planLogicCreater.c`

函数: `createLogicPlan`

### 2.2 构建过程

1. 创建逻辑子计划节点: 创建 `SLogicSubplan` 结构，设置 queryId、groupId、subplanId
2. 创建逻辑节点树: 调用 `createQueryLogicNode` 根据 AST 创建逻辑节点树
3. 设置父子关系: 调用 `setLogicNodeParent` 建立节点间的父子关系
4. 设置子计划类型: 根据是否有扫描操作设置子计划类型（SCAN、MERGE等）
5. 调整数据顺序要求: 调用 `adjustLogicNodeDataRequirement` 设置数据顺序要求

### 2.3 adjustLogicNodeDataRequirement 的作用

文件: `source/libs/planner/src/planUtil.c`

函数: `adjustLogicNodeDataRequirement`

该函数用于调整逻辑节点的数据顺序要求（Data Order Requirement），确保计划树中每个节点的输入和输出数据顺序满足上层算子的需求。

重要说明: 该函数不会在计划树中插入Sort节点，它只是通过设置节点的`requireDataOrder`和`resultDataOrder`属性来标记数据顺序要求，并通过调整扫描节点的`scanType`和`scanSeq`来满足顺序要求。

数据顺序级别（EDataOrderLevel）:
- `DATA_ORDER_LEVEL_NONE`: 无顺序要求
- `DATA_ORDER_LEVEL_IN_BLOCK`: 块内有序
- `DATA_ORDER_LEVEL_IN_GROUP`: 组内有序（用于分组聚合、窗口函数等）
- `DATA_ORDER_LEVEL_GLOBAL`: 全局有序（用于排序、连接等）

处理逻辑:
- 从根节点开始，自顶向下传播数据顺序要求
- 根据节点类型调整：
  - Scan节点: 根据要求设置扫描类型（TABLE或TABLE_MERGE），设置输出顺序。如果要求是GLOBAL级别且是超级表，设置`scanType = SCAN_TYPE_TABLE_MERGE`
  - Agg节点: 分组聚合的输出顺序只能是NONE，除非只有keep_order函数
  - Window节点: 根据窗口类型设置最小顺序要求（INTERVAL窗口最小为IN_GROUP）
  - Sort节点: 可以满足任何顺序要求，Sort节点本身会设置`resultDataOrder`为GLOBAL级别
  - Join节点: 输入和输出数据顺序最低为GLOBAL级别
  - Partition节点: 输出顺序不能是GLOBAL级别

调整顺序的方式:
1. 通过扫描顺序: 对于Scan节点，如果上层要求GLOBAL顺序且排序键是主键，可以通过调整`scanSeq`（扫描顺序）来满足，而不是插入Sort节点
2. 通过扫描类型: 对于超级表扫描，如果要求GLOBAL顺序，设置`scanType = SCAN_TYPE_TABLE_MERGE`，表示需要合并多个子表的有序数据
3. 标记顺序要求: 对于其他节点，通过设置`requireDataOrder`和`resultDataOrder`属性，供后续优化规则使用

示例:
```
查询: SELECT * FROM t ORDER BY ts DESC

逻辑计划构建后:
  Sort (ORDER BY ts DESC, resultDataOrder: GLOBAL)
    └─ Scan (scanSeq: ASC, requireDataOrder: GLOBAL)

adjustLogicNodeDataRequirement处理后:
  Sort (ORDER BY ts DESC, resultDataOrder: GLOBAL)
    └─ Scan (scanSeq: ASC, requireDataOrder: GLOBAL, scanType: TABLE_MERGE)

注意: 此时还没有插入Sort节点，只是标记了顺序要求。
后续的SortPrimaryKey优化规则会检测到排序键是主键，删除Sort节点并调整scanSeq为DESC。
```

作用: 确保计划在执行时能够满足数据顺序要求，避免不必要的排序操作，同时为后续优化提供信息。该函数是查询优化的一部分，但它本身不插入节点，而是通过属性设置和扫描参数调整来满足顺序要求。

### 2.4 逻辑节点创建函数列表

逻辑计划构建过程中，会根据AST节点类型创建对应的逻辑节点。所有逻辑节点的创建函数如下：

#### 2.4.1 基础节点创建

文件: `source/libs/planner/src/planLogicCreater.c`

函数: `createQueryLogicNode` - 根据语句类型创建逻辑节点

- `createSelectLogicNode` - 创建SELECT语句逻辑节点
- `createSetOperatorLogicNode` - 创建集合操作逻辑节点（UNION等）

#### 2.4.2 表相关节点创建

函数: `doCreateLogicNodeByTable` - 根据表类型创建逻辑节点

- `createScanLogicNode` - 创建表扫描逻辑节点（`QUERY_NODE_LOGIC_PLAN_SCAN`）
- `createSubqueryLogicNode` - 创建子查询逻辑节点
- `createJoinLogicNode` - 创建连接逻辑节点（`QUERY_NODE_LOGIC_PLAN_JOIN`）
- `createVirtualTableLogicNode` - 创建虚拟表逻辑节点（`QUERY_NODE_LOGIC_PLAN_VIRTUAL_TABLE_SCAN`）

#### 2.4.3 SELECT语句中的节点创建

函数: `createSelectFromLogicNode` - 创建SELECT FROM子句的逻辑节点树

按顺序创建以下节点（如果存在）：

1. ExternalWindow节点: `createExternalWindowLogicNode` - 创建外部窗口逻辑节点（`QUERY_NODE_LOGIC_PLAN_WINDOW`）
2. Partition节点: `createPartitionLogicNode` - 创建分区逻辑节点（`QUERY_NODE_LOGIC_PLAN_PARTITION`）
3. Window节点: `createWindowLogicNode` - 创建窗口逻辑节点（`QUERY_NODE_LOGIC_PLAN_WINDOW`）
   - `createWindowLogicNodeByInterval` - 间隔窗口
   - `createWindowLogicNodeBySession` - 会话窗口
   - `createWindowLogicNodeByState` - 状态窗口
   - `createWindowLogicNodeByEvent` - 事件窗口
   - `createWindowLogicNodeByCount` - 计数窗口
   - `createWindowLogicNodeByAnomaly` - 异常窗口
   - `createWindowLogicNodeByExternal` - 外部窗口
4. Fill节点: `createFillLogicNode` - 创建填充逻辑节点（`QUERY_NODE_LOGIC_PLAN_FILL`）
5. Agg节点: `createAggLogicNode` - 创建聚合逻辑节点（`QUERY_NODE_LOGIC_PLAN_AGG`）
6. IndefRowsFunc节点: `createIndefRowsFuncLogicNode` - 创建不定行函数逻辑节点（`QUERY_NODE_LOGIC_PLAN_INDEF_ROWS_FUNC`）
7. InterpFunc节点: `createInterpFuncLogicNode` - 创建插值函数逻辑节点（`QUERY_NODE_LOGIC_PLAN_INTERP_FUNC`）
8. ForecastFunc节点: `createForecastFuncLogicNode` - 创建预测函数逻辑节点（`QUERY_NODE_LOGIC_PLAN_FORECAST_FUNC`）
9. ImputationFunc节点: `createImputationFuncLogicNode` - 创建插补函数逻辑节点（`QUERY_NODE_LOGIC_PLAN_IMPUTATION_FUNC`）
10. Distinct节点: `createDistinctLogicNode` - 创建去重逻辑节点
11. Sort节点: `createSortLogicNode` - 创建排序逻辑节点（`QUERY_NODE_LOGIC_PLAN_SORT`）
12. Project节点: `createProjectLogicNode` - 创建投影逻辑节点（`QUERY_NODE_LOGIC_PLAN_PROJECT`）

#### 2.4.4 其他逻辑节点类型

在计划构建过程中还可能创建以下节点：

- `QUERY_NODE_LOGIC_PLAN_EXCHANGE` - Exchange节点（在切分阶段创建）
- `QUERY_NODE_LOGIC_PLAN_MERGE` - Merge节点（在切分阶段创建）
- `QUERY_NODE_LOGIC_PLAN_GROUP_CACHE` - GroupCache节点
- `QUERY_NODE_LOGIC_PLAN_DYN_QUERY_CTRL` - 动态查询控制节点

### 2.5 VirtualScan（虚拟扫描）节点

#### 2.5.1 VirtualScan的概念

文件: `source/libs/planner/src/planLogicCreater.c`

函数: `createVirtualTableLogicNode`、`createVirtualSuperTableLogicNode`、`createVirtualNormalChildTableLogicNode`

节点类型: `QUERY_NODE_LOGIC_PLAN_VIRTUAL_TABLE_SCAN`

VirtualScan（虚拟表扫描节点）是TDengine中用于处理虚拟表的特殊扫描节点。虚拟表包括：

- 超级表（Super Table）: 包含多个子表的逻辑表
- 虚拟子表（Virtual Child Table）: 通过列引用（column reference）关联多个物理表的虚拟表

VirtualScan节点本身不直接扫描数据，而是作为多个实际表扫描节点的容器，协调多个子扫描节点的执行。

#### 2.5.2 VirtualScan的结构

VirtualScan节点包含：
- `pScanCols`: 需要扫描的列列表
- `pScanPseudoCols`: 需要扫描的伪列（标签列等）列表
- `pChildren`: 子节点列表，包含多个实际的表扫描节点
- `pVgroupList`: vgroup列表信息
- `scanAllCols`: 是否扫描所有列

#### 2.5.3 Scan节点如何配合VirtualScan

超级表场景 (`createVirtualSuperTableLogicNode`):

文件: `source/libs/planner/src/planLogicCreater.c`

函数: `createVirtualSuperTableLogicNode`

对于超级表，VirtualScan的子节点创建过程：

1. 创建主表扫描节点: 调用 `createScanLogicNode` 创建第一个子表的扫描节点（`pRealTableScan`），该节点设置 `dynamicOp=true` 和 `virtualStableScan=true`
2. 创建标签扫描节点（可选）: 如果需要扫描标签列（`pScanPseudoCols`不为空），调用 `createTagScanLogicNode` 创建标签扫描节点
3. 创建ins_columns扫描节点: 调用 `createScanLogicNode` 创建ins_columns表的扫描节点（`pInsColumnsScan`），用于获取子表信息
4. 创建动态查询控制节点: 创建 `DynQueryCtrl` 节点包装VirtualScan和ins_columns扫描
5. 添加到VirtualScan: 将主表扫描节点和标签扫描节点添加到VirtualScan的 `pChildren` 列表中

结构示例:
```
DynQueryCtrl (动态查询控制)
  ├─ VirtualScan (超级表)
  │   ├─ Scan (主表扫描，dynamicOp=true, virtualStableScan=true)
  │   └─ TagScan (标签扫描，可选)
  └─ Scan (ins_columns扫描)
```

虚拟子表场景 (`createVirtualNormalChildTableLogicNode`):

文件: `source/libs/planner/src/planLogicCreater.c`

函数: `createVirtualNormalChildTableLogicNode`、`addSubScanNode`

对于虚拟子表，VirtualScan的子节点创建过程：

1. 分析列引用: 遍历 `pScanCols`，查找有列引用（`hasRef=true`）的列
2. 创建多个扫描节点: 对于每个被引用的物理表，调用 `addSubScanNode` 创建扫描节点
   - `addSubScanNode` 函数会：
     - 查找引用表（`findRefTableNode`）
     - 创建引用扫描节点（`createRefScanLogicNode`）
     - 添加需要扫描的列到扫描节点（`scanAddCol`）
     - 使用Hash表（`refTablesMap`）去重，同一个物理表只创建一个扫描节点
3. 添加到VirtualScan: 遍历 `refTablesMap`，将所有扫描节点添加到VirtualScan的 `pChildren` 列表中（第1232-1238行）
4. 添加标签扫描（可选）: 如果需要扫描标签列，添加TagScan节点

结构示例:
```
VirtualScan (虚拟子表)
  ├─ Scan (引用表1: t1, 扫描列: col1, col2)
  ├─ Scan (引用表2: t2, 扫描列: col3)
  └─ TagScan (标签扫描，可选)
```

关键代码位置:
- `addSubScanNode` (第899-938行): 创建单个引用表的扫描节点
- `createRefScanLogicNode`: 创建引用扫描节点
- `createVirtualNormalChildTableLogicNode` (第1232-1238行): 遍历refTablesMap添加扫描节点到VirtualScan

示例:
假设虚拟表v1的列col1引用表t1的col1，列col2引用表t2的col2，列col3引用表t1的col3：

```
VirtualScan (v1)
  ├─ Scan (t1, 扫描列: col1, col3)  // t1被引用两次，但只创建一个Scan节点
  └─ Scan (t2, 扫描列: col2)
```

这样设计的好处是：
- 虚拟表可以跨多个物理表查询
- 通过VirtualScan统一管理多个物理表的扫描
- 在优化阶段可以将聚合等操作下推到各个物理表扫描节点（如PushDownAgg优化）

## 三、逻辑计划优化 (optimizeLogicPlan)

### 3.1 函数位置

文件: `source/libs/planner/src/planOptimizer.c`

函数: `optimizeLogicPlan`、`applyOptimizeRule`

### 3.2 优化规则应用机制

优化采用基于规则的优化器（RBO），通过迭代应用优化规则直到无法继续优化。优化规则分为两类：

#### 3.2.1 Pattern规则（模式匹配规则）

这类规则通过 `optFindPossibleNode` 函数在计划树中查找匹配特定模式的节点，然后进行优化。

匹配机制: 使用回调函数 `FMayBeOptimized` 判断节点是否可能被优化，递归遍历计划树查找匹配节点。

典型规则:
- `ScanPath`: 查找扫描节点，优化扫描路径
- `PushDownCondition`: 查找可以下推条件的节点
- `PushDownAgg`: 查找 `Agg -> VirtualScan` 模式
- `SortPrimaryKey`: 查找排序节点，判断是否为主键排序

#### 3.2.2 节点类型规则（直接节点处理规则）

这类规则直接处理特定类型的节点，不需要复杂的模式匹配。

典型规则:
- `EliminateProject`: 消除冗余的Project节点
- `EliminateSetOperator`: 消除冗余的SetOperator节点
- `MergeProjects`: 合并多个Project节点

### 3.3 优化规则列表

优化规则按顺序应用，包括：

1. ScanPath (`scanPathOptimize`): 优化扫描路径
2. PushDownCondition (`pdcOptimize`): 条件下推
3. EliminateNotNullCond (`eliminateNotNullCondOptimize`): 消除非空条件
4. JoinCondOptimize (`joinCondOptimize`): 连接条件优化
5. HashJoin (`hashJoinOptimize`): Hash连接优化
6. StableJoin (`stableJoinOptimize`): 稳定表连接优化
7. GroupJoin (`groupJoinOptimize`): 分组连接优化
8. sortNonPriKeyOptimize (`sortNonPriKeyOptimize`): 非主键排序优化
9. SortPrimaryKey (`sortPrimaryKeyOptimize`): 主键排序优化
10. SortForjoin (`sortForJoinOptimize`): 连接排序优化
11. SmaIndex (`smaIndexOptimize`): SMA索引优化
12. PushDownLimit (`pushDownLimitOptimize`): Limit下推
13. PartitionTags (`partTagsOptimize`): 分区标签优化
14. MergeProjects (`mergeProjectsOptimize`): 合并Project节点
15. RewriteTail (`rewriteTailOptimize`): 重写Tail函数
16. RewriteUnique (`rewriteUniqueOptimize`): 重写Unique函数
17. splitCacheLastFunc (`splitCacheLastFuncOptimize`): 拆分CacheLast函数
18. LastRowScan (`lastRowScanOptimize`): 最后一行扫描优化
19. TagScan (`tagScanOptimize`): 标签扫描优化
20. TableCountScan (`tableCountScanOptimize`): 表计数扫描优化
21. EliminateProject (`eliminateProjOptimize`): 消除Project节点
22. EliminateSetOperator (`eliminateSetOpOptimize`): 消除SetOperator节点
23. PartitionCols (`partitionColsOpt`): 分区列优化
24. Tsma (`tsmaOptimize`): TSMA优化
25. EliminateVirtualScan (`eliminateVirtualScanOptimize`): 消除虚拟扫描
26. PushDownAgg (`pdaOptimize`): 聚合下推

优化规则的完整性和扩展性:
- 这些优化规则覆盖了TDengine查询优化的主要场景，包括：
  - 扫描优化（ScanPath、SmaIndex、Tsma等）
  - 连接优化（JoinCondOptimize、HashJoin、GroupJoin等）
  - 聚合优化（PushDownAgg）
  - 排序优化（SortPrimaryKey、sortNonPriKeyOptimize等）
  - 投影优化（MergeProjects、EliminateProject等）
  - 特殊函数优化（RewriteTail、RewriteUnique等）
- 优化规则采用迭代应用的方式，直到无法继续优化
- 规则系统是可扩展的，可以通过添加新的优化规则来支持新的优化场景
- 每个优化规则都是独立的，可以单独启用或禁用

切分规则的完整性和扩展性:
- 切分规则覆盖了分布式执行的主要场景：
  - 超级表切分（SuperTableSplit）
  - 单表连接切分（SingleTableJoinSplit）
  - Union切分（UnionAllSplit、UnionDistinctSplit）
  - 虚拟表切分（VirtualtableSplit、DynVirtualScanSplit）
  - 特殊场景切分（MergeAggColsSplit、SmaIndexSplit）
- 切分规则采用模式匹配的方式，可以灵活匹配不同的计划模式
- 规则系统是可扩展的，可以通过添加新的切分规则来支持新的分布式执行场景
- 每个切分规则都是独立的，可以单独启用或禁用

为什么看起来简单:
- 这些规则虽然看起来简单，但每个规则都经过精心设计，针对特定的优化场景
- 规则的简单性使得系统易于理解和维护
- 规则的组合应用可以产生复杂的优化效果
- 实际的优化效果取决于规则的组合和查询的复杂度

### 3.5 节点消除优化规则 

优化规则中有一类特殊的规则用于消除与查询无关的冗余节点，提高查询效率：

#### 3.5.1 EliminateProject（消除Project节点）

文件: `source/libs/planner/src/planOptimizer.c`

函数: `eliminateProjOptimize`、`eliminateProjOptimizeImpl`

优化逻辑:
- 当Project节点只是简单传递列（不改变列名、不添加条件、不限制行数）时，可以消除
- 将Project节点的投影列合并到子节点
- 如果Project节点是UnionAll的投影，需要特殊处理

优化示例:
```
优化前:
  Project (col1, col2)
    └─ Scan (col1, col2, col3)

优化后:
  Scan (col1, col2)  // Project节点被消除，只保留需要的列
```

#### 3.5.2 EliminateSetOperator（消除SetOperator节点）

文件: `source/libs/planner/src/planOptimizer.c`

函数: `eliminateSetOpOptimize`

优化逻辑:
- 当SetOperator节点（UNION、INTERSECT等）只有一个子节点时，可以消除
- 直接使用子节点替换SetOperator节点

#### 3.5.3 EliminateVirtualScan（消除VirtualScan节点）

文件: `source/libs/planner/src/planOptimizer.c`

函数: `eliminateVirtualScanOptimize`、`eliminateVirtualScanOptimizeImpl`

优化逻辑:
- 当VirtualScan节点只有一个子节点，且所有扫描列都有引用（`hasRef=true`）时，可以消除
- 将VirtualScan的子节点直接提升到父节点
- 清除扫描路径优化标志，允许重新优化

优化示例:
```
优化前:
  Agg (SUM)
    └─ VirtualScan
        └─ Scan (t1)  // VirtualScan只有一个子节点

优化后:
  Agg (SUM)
    └─ Scan (t1)  // VirtualScan节点被消除
```

节点消除的切分影响:
- 节点消除发生在优化阶段，在切分之前
- 消除冗余节点后，切分规则可以更准确地识别需要切分的节点
- 例如，消除VirtualScan后，Agg节点可以直接切分Scan节点，而不需要处理VirtualScan的复杂性

#### 3.4.1 Aggregate（聚合）算子优化

优化规则: `PushDownAgg` (`pdaOptimize`)

文件: `source/libs/planner/src/planOptimizer.c`

函数: `pdaOptimize`

优化模式: Pattern规则，匹配 `Agg -> VirtualScan -> TableScan` 模式

优化前:
```
Agg (SUM, COUNT)
  └─ VirtualScan
      ├─ TableScan (t1)
      ├─ TableScan (t2)
      └─ TableScan (t3)
```

优化后:
```
Merge
  ├─ Agg (SUM, COUNT) -> TableScan (t1)
  ├─ Agg (SUM, COUNT) -> TableScan (t2)
  └─ Agg (SUM, COUNT) -> TableScan (t3)
```

优化效果:
- 将聚合操作下推到各个表扫描节点，每个表扫描节点执行部分聚合
- 在Merge节点上合并各个部分聚合的结果
- 减少数据传输量，提高查询效率
- 对于可交换聚合函数（SUM、COUNT、MAX、MIN等），这种优化是安全的

限制条件:
- 聚合函数不能涉及标签列（tag column），因为标签列需要从虚拟扫描节点读取
- 虚拟扫描的所有子节点都必须参与聚合

#### 3.4.2 Sort（排序）算子优化

优化规则: `SortPrimaryKey` (`sortPrimaryKeyOptimize`)

文件: `source/libs/planner/src/planOptimizer.c`

函数: `sortPrimaryKeyOptimize`、`sortPrimaryKeyOptimizeImpl`

优化模式: Pattern规则，匹配排序键为主键的Sort节点

优化前:
```
Sort (ORDER BY ts DESC)
  └─ Scan (scanSeq: ASC)
```

优化后:
```
Scan (scanSeq: DESC, sortPrimaryKey: true, scanType: TABLE_MERGE)
```

优化效果:
- 如果排序键是主键（ts列），直接调整扫描顺序（`scanSeq`）来满足排序要求
- 删除Sort节点，避免显式排序操作
- 对于超级表扫描，设置 `scanType = SCAN_TYPE_TABLE_MERGE` 和 `sortPrimaryKey = true`
- 利用TDengine时序数据库主键有序的特性，避免排序开销

示例:
- 查询: `SELECT * FROM t ORDER BY ts DESC`
- 优化前: Scan(ASC) -> Sort(DESC)
- 优化后: Scan(DESC, sortPrimaryKey=true)

#### 3.4.3 Join（连接）算子优化

连接算子有多种优化规则：

1. 连接条件优化 (`JoinCondOptimize`)

文件: `source/libs/planner/src/planOptimizer.c`

函数: `joinCondOptimize`

优化原理:
该优化规则通过分析连接条件中的时间范围，合并或调整扫描节点的时间范围，减少需要扫描的数据量。

优化逻辑:
- INNER JOIN: 收集连接下所有扫描节点的时间范围，计算交集，然后将所有扫描节点的时间范围设置为交集范围
- LEFT JOIN: 右表的时间范围调整为左表的时间范围（右表匹配左表）
- RIGHT JOIN: 左表的时间范围调整为右表的时间范围（左表匹配右表）

优化效果:
- 减少扫描数据量，提高查询效率
- 对于时间序列数据库，时间范围优化特别重要
- 避免扫描不必要的时间段数据

详细示例:

示例1 - INNER JOIN时间范围合并:
```
查询: SELECT * FROM t1 INNER JOIN t2 ON t1.ts = t2.ts WHERE t1.ts BETWEEN 100 AND 200 AND t2.ts BETWEEN 150 AND 250

优化前:
  Join (INNER)
    ├─ Scan (t1, timeRange: [100, 200])
    └─ Scan (t2, timeRange: [150, 250])
    // 左表扫描100-200，右表扫描150-250，但连接条件要求时间相等
    // 实际只需要扫描交集范围[150, 200]

优化后:
  Join (INNER)
    ├─ Scan (t1, timeRange: [150, 200])  // 合并为交集范围
    └─ Scan (t2, timeRange: [150, 200])  // 合并为交集范围
    // 两个表都只扫描交集范围，减少扫描数据量
```

示例2 - LEFT JOIN时间范围调整:
```
查询: SELECT * FROM t1 LEFT JOIN t2 ON t1.ts = t2.ts WHERE t1.ts BETWEEN 100 AND 200

优化前:
  Join (LEFT)
    ├─ Scan (t1, timeRange: [100, 200])
    └─ Scan (t2, timeRange: [无限制])  // 右表可能扫描全部数据

优化后:
  Join (LEFT)
    ├─ Scan (t1, timeRange: [100, 200])
    └─ Scan (t2, timeRange: [100, 200])  // 右表调整为左表的时间范围
    // 右表只需要扫描与左表匹配的时间范围
```

示例3 - 多层连接的时间范围合并:
```
查询: SELECT * FROM t1 JOIN t2 ON t1.ts = t2.ts JOIN t3 ON t2.ts = t3.ts
      WHERE t1.ts BETWEEN 100 AND 200 AND t2.ts BETWEEN 150 AND 250 AND t3.ts BETWEEN 180 AND 300

优化前:
  Join (INNER)
    ├─ Join (INNER)
    │   ├─ Scan (t1, timeRange: [100, 200])
    │   └─ Scan (t2, timeRange: [150, 250])
    └─ Scan (t3, timeRange: [180, 300])

优化后:
  Join (INNER)
    ├─ Join (INNER)
    │   ├─ Scan (t1, timeRange: [180, 200])  // 三个表的交集
    │   └─ Scan (t2, timeRange: [180, 200])  // 三个表的交集
    └─ Scan (t3, timeRange: [180, 200])      // 三个表的交集
    // 所有表都只扫描三个时间范围的交集[180, 200]
```

2. Hash连接优化 (`HashJoin`)

文件: `source/libs/planner/src/planOptimizer.c`

函数: `hashJoinOptimize`

优化效果:
- 将连接算法选择为Hash Join
- 适用于等值连接且数据量较大的情况
- 设置 `joinAlgo = JOIN_ALGO_HASH`

3. 分组连接优化 (`GroupJoin`)

文件: `source/libs/planner/src/planOptimizer.c`

函数: `groupJoinOptimize`

优化前:
```
Join
  ├─ Scan (left)
  └─ Scan (right)
```

优化后:
```
Join
  ├─ Partition (by join_key) -> Scan (left)
  └─ Partition (by join_key) -> Scan (right)
```

优化效果:
- 在连接前插入Partition节点，按照连接键进行分区
- 相同连接键的数据会被分到同一个分区，提高连接效率
- 适用于等值连接，可以减少连接时的数据比较次数

## 四、逻辑计划切分 (splitLogicPlan)

### 4.1 函数位置

文件: `source/libs/planner/src/planSpliter.c`

函数: `splitLogicPlan`、`applySplitRule`

### 4.2 切分机制

切分采用规则驱动的方式，通过模式匹配查找需要切分的节点，然后应用切分规则。切分规则使用 `splMatch` 函数匹配特定模式，匹配成功后应用对应的切分函数。

匹配机制: 使用 `FSplFindSplitNode` 回调函数判断节点是否需要切分，递归遍历计划树查找匹配节点。

### 4.3 操作流切分与数据流切分（标记）

TDengine的切分处理可以分为两大类：操作流切分和数据流切分。这两种切分在切分阶段混合进行，共同完成分布式查询计划的构建。

#### 4.3.1 操作流切分（根据操作阻塞逻辑进行切分）

操作流切分是指根据算子的阻塞特性，将阻塞算子拆分为部分执行（Partial）和合并（Merge）两部分，实现算子的并行化执行。

操作流切分的类型：

1. Agg节点切分（`stbSplSplitAggNode`）
   - 创建 `PartAgg`（部分聚合）和 `MergeAgg`（合并聚合）
   - 切分过程：
     - 操作流切分：将 `Agg` 拆分为 `MergeAgg`（上层）和 `PartAgg`（下层）
     - 数据流切分：将 `Scan` 按vgroup切分，每个vgroup的子计划都包含 `PartAgg`
     - 创建 `Exchange` 节点连接 `MergeAgg` 和多个包含 `PartAgg` 的子计划
   - 示例：`Agg -> Scan` 切分为 `MergeAgg -> Exchange -> [PartAgg -> Scan(vg1), PartAgg -> Scan(vg2), PartAgg -> Scan(vg3)]`
   - 注意：这不是简单的"下推"，而是操作流切分（拆分算子）和数据流切分（切分数据）的混合过程

2. Sort节点切分（`stbSplSplitSortNode`）
   - 创建 `PartSort`（部分排序）和 `SortMerge`（排序合并）
   - 切分过程：
     - 操作流切分：将 `Sort` 拆分为 `SortMerge`（上层）和 `PartSort`（下层）
     - 数据流切分：将 `Scan` 按vgroup切分，每个vgroup的子计划都包含 `PartSort`
     - 创建 `Exchange` 节点连接 `SortMerge` 和多个包含 `PartSort` 的子计划
   - 示例：`Sort -> Scan` 切分为 `SortMerge -> Exchange -> [PartSort -> Scan(vg1), PartSort -> Scan(vg2), PartSort -> Scan(vg3)]`

3. Window节点切分（`stbSplSplitWindowNode`）
   - 切分窗口函数，创建部分窗口和合并窗口

4. Partition节点切分（`stbSplSplitPartitionNode`）
   - 切分分区节点

5. Join节点切分（`stbSplSplitJoinNode`）
   - 切分连接的左右子节点，分别处理

操作流切分的目的：
- 将阻塞算子（需要等待所有输入数据才能输出结果的算子）并行化
- 减少单个节点的计算压力
- 提高查询的并行度和执行效率

#### 4.3.2 数据流切分（数据分成多份，在多个节点上）

数据流切分是指将数据按照分布（vgroup）切分，实现数据的并行处理。

数据流切分的类型：

1. Scan节点切分（`stbSplSplitScanNode`）
   - 按vgroup切分扫描节点
   - 示例：`Scan(vgroups: [vg1, vg2, vg3])` 切分为多个 `Scan(vg1)`, `Scan(vg2)`, `Scan(vg3)`

2. VirtualScan切分（`virtualTableSplit`）
   - 按子表切分虚拟表扫描

3. 扩展阶段的数据流切分（`scaleOutLogicPlan`）
   - 按vgroup扩展子计划，为每个vgroup创建独立的子计划副本
   - 这是最后的数据流切分步骤

数据流切分的目的：
- 将数据分布到多个节点并行处理
- 利用数据本地性，减少数据传输
- 实现水平扩展，提高查询吞吐量

#### 4.3.3 切分顺序与混合切分

切分规则的应用顺序：

切分规则按以下顺序迭代应用（直到无法继续切分）：

```2114:2124:source/libs/planner/src/planSpliter.c
static const SSplitRule splitRuleSet[] = {
  {.pName = "SuperTableSplit",        .splitFunc = stableSplit},
  {.pName = "SingleTableJoinSplit",   .splitFunc = singleTableJoinSplit},
  {.pName = "UnionAllSplit",          .splitFunc = unionAllSplit},
  {.pName = "UnionDistinctSplit",     .splitFunc = unionDistinctSplit},
  {.pName = "SmaIndexSplit",          .splitFunc = smaIndexSplit}, // not used yet
  {.pName = "InsertSelectSplit",      .splitFunc = insertSelectSplit},
  {.pName = "VirtualtableSplit",      .splitFunc = virtualTableSplit},
  {.pName = "MergeAggColsSplit",      .splitFunc = mergeAggColsSplit},
  {.pName = "DynVirtualScanSplit",    .splitFunc = dynVirtualScanSplit},
};
```

SuperTableSplit中的混合切分：

在 `SuperTableSplit` 中，操作流切分和数据流切分是混合进行的，不是严格先操作流后数据流：

1. 先进行操作流切分：识别阻塞算子（Agg、Sort、Window等），创建Part/Merge结构
2. 同时进行数据流切分：在创建子计划时，按vgroup切分Scan节点
3. 示例：`Agg -> Scan` 的切分过程：
   - 操作流切分：创建 `MergeAgg` 和 `PartAgg`
   - 数据流切分：将 `Scan` 按vgroup切分为多个 `Scan` 子计划
   - 最终结果：`MergeAgg -> Exchange -> [PartAgg -> Scan(vg1), PartAgg -> Scan(vg2), PartAgg -> Scan(vg3)]`

扩展阶段的纯数据流切分：

扩展阶段（`scaleOutLogicPlan`）是纯数据流切分：
- 将包含多个vgroup的子计划按vgroup扩展
- 为每个vgroup创建独立的子计划副本
- 这是最后的数据流切分步骤

#### 4.3.4 完整切分流程示例

以 `SELECT SUM(value) FROM stable GROUP BY tag1` 为例，展示操作流和数据流切分的完整过程：

```
步骤1: 逻辑计划构建
  Agg (SUM, GROUP BY tag1)
    └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])

步骤2: 切分阶段（混合切分）
  MergeAgg (SUM)  ← 操作流切分：创建Merge节点
    └─ Exchange
        └─ PartAgg (SUM, GROUP BY tag1) -> Scan (vgroups: [vg1, vg2, vg3])
            ↑ 操作流切分：创建Part节点    ↑ 数据流切分：保留vgroup列表

步骤3: 扩展阶段（纯数据流切分）
  MergeAgg (SUM)
    └─ Exchange
        ├─ PartAgg -> Scan (vg1)  ← 数据流切分：为每个vgroup创建副本
        ├─ PartAgg -> Scan (vg2)
        └─ PartAgg -> Scan (vg3)
```

总结：

1. 操作流切分：针对Agg、Sort、Window、Partition、Join等阻塞算子，创建Part/Merge结构
2. 数据流切分：针对Scan节点按vgroup切分，以及扩展阶段的vgroup副本创建
3. 切分顺序：混合进行，在`SuperTableSplit`中同时处理；扩展阶段是最后的数据流切分
4. 设计优势：职责分离，切分关注算子结构，扩展关注数据分布，便于维护和优化

这种混合设计既保证了阻塞算子的并行化（操作流切分），又实现了数据的分布式处理（数据流切分），两者协同完成分布式查询计划的构建。

### 4.4 切分规则详解

#### 4.4.1 SuperTableSplit（超级表切分）

函数: `stableSplit`、`stbSplFindSplitNode`

匹配模式: 查找超级表相关的节点（Scan、Join、Agg、Sort、Window、Partition）

切分逻辑: 
SuperTableSplit不仅根据数据分区（vgroup）进行切分，更重要的是根据算子类型进行不同的切分处理。该规则会：
1. 识别需要切分的算子类型（Scan、Join、Agg、Sort、Window、Partition）
2. 根据算子类型调用对应的切分函数
3. 创建Exchange节点和子计划，实现分布式执行

根据节点类型调用不同的切分函数：
- Scan节点: `stbSplSplitScanNode` - 按vgroup切分扫描节点
- Join节点: `stbSplSplitJoinNode` - 切分连接的左右子节点
- Agg节点: `stbSplSplitAggNode` - 创建部分聚合（PartAgg）和合并聚合（MergeAgg）
- Sort节点: `stbSplSplitSortNode` - 创建部分排序（PartSort）和排序合并（SortMerge）
- Window节点: `stbSplSplitWindowNode` - 切分窗口函数
- Partition节点: `stbSplSplitPartitionNode` - 切分分区节点

示例 - Scan节点切分:

切分前:
```
Scan (stable: s1, vgroups: [vg1, vg2, vg3])
```

切分后（切分阶段）:
```
Exchange
  └─ Subplan (type: SCAN, vgroups: [vg1, vg2, vg3])  // 只有一个子计划，包含所有vgroup
      └─ Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])  // Scan节点仍包含所有vgroup
```

**注意**：切分阶段只创建一个子计划，该子计划包含所有vgroup信息。真正的vgroup拆分发生在扩展阶段。

示例 - Agg节点切分（简单情况）:

切分前:
```
Agg (SUM, GROUP BY tag1)
  └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])
```

切分后（切分阶段）:
```
MergeAgg (SUM)
  └─ Exchange
      └─ Subplan (type: SCAN, vgroups: [vg1, vg2, vg3])  // 只有一个子计划，包含所有vgroup
          └─ PartAgg (SUM, GROUP BY tag1) -> Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])
              ↑ 操作流切分：创建PartAgg    ↑ 数据流切分：保留所有vgroup
```

**注意**：切分阶段只创建一个子计划，该子计划包含所有vgroup信息。真正的vgroup拆分发生在扩展阶段。

示例 - Agg节点切分（复杂情况：Agg下有Sort节点）:

切分前:
```
Agg (SUM, GROUP BY tag1)
  └─ Sort (ORDER BY tag1, ts)  // 分组排序
      └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])
```

切分后（切分阶段）:
```
MergeAgg (SUM)
  └─ SortMerge (ORDER BY tag1, ts, mergeKeys: [tag1, ts])  // 有序合并
      └─ Exchange
          └─ Subplan (type: SCAN, vgroups: [vg1, vg2, vg3])  // 只有一个子计划，包含所有vgroup
              └─ PartAgg (SUM, GROUP BY tag1) -> PartSort (ORDER BY tag1, ts) -> Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])
                  ↑ 操作流切分：创建PartAgg和PartSort    ↑ 数据流切分：保留所有vgroup
```

说明: 当Agg下有Sort节点时，切分会创建`PartAgg -> PartSort -> Scan`的算子链，并在MergeAgg下创建SortMerge节点进行有序合并。但切分阶段只创建一个子计划，包含所有vgroup信息。

示例 - Sort节点切分（简单情况）:

切分前:
```
Sort (ORDER BY ts DESC)
  └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])
```

切分后（切分阶段）:
```
SortMerge (ORDER BY ts DESC, mergeKeys: [ts])
  └─ Exchange
      └─ Subplan (type: SCAN, vgroups: [vg1, vg2, vg3])  // 只有一个子计划，包含所有vgroup
          └─ PartSort (ORDER BY ts DESC) -> Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])
              ↑ 操作流切分：创建PartSort    ↑ 数据流切分：保留所有vgroup
```

**注意**：切分阶段只创建一个子计划，该子计划包含所有vgroup信息。真正的vgroup拆分发生在扩展阶段。

示例 - Sort节点切分（复杂情况：Sort下有Project节点）:

切分前:
```
Sort (ORDER BY ts DESC)
  └─ Project (col1, col2)  // 投影节点
      └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])
```

切分后:
```
SortMerge (ORDER BY ts DESC, mergeKeys: [ts])
  └─ Exchange
      ├─ PartSort (ORDER BY ts DESC) -> Project (col1, col2) -> Scan (vg1)  // 子计划1
      ├─ PartSort (ORDER BY ts DESC) -> Project (col1, col2) -> Scan (vg2)  // 子计划2
      └─ PartSort (ORDER BY ts DESC) -> Project (col1, col2) -> Scan (vg3)  // 子计划3
```

说明: 当Sort下有Project节点时，切分会保持Project节点在PartSort和Scan之间，每个子计划都包含完整的算子链。

示例 - Join节点切分（简单情况）:

切分前:
```
Join (INNER)
  ├─ Scan (stable: s1, vgroups: [vg1, vg2])
  └─ Scan (stable: s2, vgroups: [vg3, vg4])
```

切分后:
```
Join (INNER)
  ├─ Merge
  │   ├─ Scan (s1, vg1)  // 子计划1
  │   └─ Scan (s1, vg2)  // 子计划2
  └─ Merge
      ├─ Scan (s2, vg3)  // 子计划3
      └─ Scan (s2, vg4)  // 子计划4
```

示例 - Join节点切分（复杂情况：Join下有Agg节点）:

切分前:
```
Join (INNER)
  ├─ Agg (SUM, GROUP BY tag1)
  │   └─ Scan (stable: s1, vgroups: [vg1, vg2])
  └─ Agg (SUM, GROUP BY tag1)
      └─ Scan (stable: s2, vgroups: [vg3, vg4])
```

切分后:
```
Join (INNER)
  ├─ MergeAgg (SUM)
  │   └─ Exchange
  │       ├─ PartAgg (SUM, GROUP BY tag1) -> Scan (s1, vg1)  // 子计划1
  │       └─ PartAgg (SUM, GROUP BY tag1) -> Scan (s1, vg2)  // 子计划2
  └─ MergeAgg (SUM)
      └─ Exchange
          ├─ PartAgg (SUM, GROUP BY tag1) -> Scan (s2, vg3)  // 子计划3
          └─ PartAgg (SUM, GROUP BY tag1) -> Scan (s2, vg4)  // 子计划4
```

说明: 当Join下有Agg节点时，会先切分Agg节点，创建PartAgg和MergeAgg，然后再切分Join节点。

#### 4.4.2 SingleTableJoinSplit（单表连接切分）

函数: `singleTableJoinSplit`、`sigTbJoinSplFindSplitNode`

匹配模式: 匹配单表连接（`isSingleTableJoin = true`）且子节点不是Exchange节点

单表连接的概念:
单表连接是指连接的左右两个表都是单表（`TSDB_CHILD_TABLE`、`TSDB_NORMAL_TABLE`等），而不是超级表。单表连接的特点是：
- 左右表的数据都存储在一个vgroup中
- 不需要按vgroup切分，但需要将右表切分出来单独执行
- 左表保持在主计划中，右表切分为独立的子计划

与普通Join的区别:
- 普通Join（超级表连接）: 左右表都是超级表，需要按vgroup切分，每个vgroup独立执行连接
- 单表连接: 左右表都是单表，只需要将右表切分为子计划，左表保持在主计划中

切分逻辑: 
- 将连接的右子节点切分出来，创建Exchange节点和扫描子计划
- 左子节点保持在主计划中，不切分
- 创建Exchange节点用于数据交换

示例:

切分前:
```
Join (single table, isSingleTableJoin=true)
  ├─ Scan (t1, vgroup: vg1)  // 单表t1
  └─ Scan (t2, vgroup: vg2)  // 单表t2
```

切分后:
```
Join (single table)
  ├─ Scan (t1, vgroup: vg1)  // 左表保持在主计划
  └─ Exchange                 // 创建Exchange节点
      └─ Scan (t2, vgroup: vg2)  // 右表切分为子计划
```

为什么只切分右表:
- 左表保持在主计划中，可以直接使用
- 右表切分为子计划，通过Exchange节点交换数据
- 这样可以实现连接的并行执行，同时保持左表数据的本地性

#### 4.4.3 UnionAllSplit（Union All切分）

函数: `unionAllSplit`、`unAllSplFindSplitNode`

匹配模式: 匹配Project节点（`QUERY_NODE_LOGIC_PLAN_PROJECT`）且子节点数量大于1

注意: UnionAll在逻辑计划中表现为Project节点，该Project节点有多个子节点（每个子节点是一个查询）。

切分逻辑: 
- 将Project节点的各个子查询切分为独立的子计划
- 调用`unionSplitSubplan`为每个子查询创建子计划
- 创建Exchange节点替换Project节点
- 设置子计划类型为`SUBPLAN_TYPE_MERGE`

切分示例:

切分前:
```
Project (targets: [col1, col2])  // UnionAll表现为Project节点
  ├─ Query1 (SELECT col1, col2 FROM t1)
  ├─ Query2 (SELECT col1, col2 FROM t2)
  └─ Query3 (SELECT col1, col2 FROM t3)
```

切分后:
```
Exchange (targets: [col1, col2])  // Project节点被Exchange节点替换
  ├─ Subplan1 -> Query1  // 子计划1
  ├─ Subplan2 -> Query2  // 子计划2
  └─ Subplan3 -> Query3  // 子计划3
```

UnionAll vs UnionDistinct:
- UnionAll: 直接合并结果，不去重，表现为Project节点
- UnionDistinct: 需要去重，表现为Agg节点，分组键为所有投影列

#### 4.4.4 UnionDistinctSplit（Union Distinct切分）

函数: `unionDistinctSplit`、`unDistSplFindSplitNode`

匹配模式: 匹配Agg节点（`QUERY_NODE_LOGIC_PLAN_AGG`）且子节点数量大于1，且有分组键（`pGroupKeys`）

重要说明: UnionDistinct在逻辑计划创建阶段就已经转换为Agg节点了！

UnionDistinct的转换过程:
1. 逻辑计划创建阶段 (`createDistinctLogicNode`):
   - 当SQL语句包含`SELECT DISTINCT`时，`createDistinctLogicNode`函数会创建一个Agg节点
   - 将SELECT的所有投影列作为分组键（`pGroupKeys`）
   - 不包含聚合函数，只用于去重
   - 文件: `source/libs/planner/src/planLogicCreater.c` (第2654-2704行)

2. UnionDistinct的处理:
   - `UNION DISTINCT`在AST解析时会被转换为多个查询的Union，每个查询的DISTINCT会转换为Agg节点
   - 最终的UnionDistinct结构是：Agg节点有多个子节点（每个子节点是一个查询）

切分逻辑: 
- 匹配Agg节点，且该节点有多个子节点（表示是UnionDistinct）
- 调用`unionSplitSubplan`将每个子查询切分为独立的子计划
- 创建Exchange节点，将Agg节点的分组键作为Exchange的目标列
- 设置子计划类型为`SUBPLAN_TYPE_MERGE`

切分示例:

切分前:
```
Agg (GROUP BY col1, col2)  // UnionDistinct转换后的Agg节点
  ├─ Query1 (SELECT DISTINCT col1, col2 FROM t1)
  ├─ Query2 (SELECT DISTINCT col1, col2 FROM t2)
  └─ Query3 (SELECT DISTINCT col1, col2 FROM t3)
```

切分后:
```
Agg (GROUP BY col1, col2)  // 去重聚合节点
  └─ Exchange (targets: [col1, col2])
      ├─ Subplan1 -> Query1  // 子计划1
      ├─ Subplan2 -> Query2  // 子计划2
      └─ Subplan3 -> Query3  // 子计划3
```

Agg节点的工作方式:
- Agg节点通过分组键（`pGroupKeys`）对数据进行分组
- 对于UnionDistinct，分组键就是所有投影列
- 每个分组只保留一行，实现去重效果
- 多个子查询的结果通过Exchange节点汇总到Agg节点进行去重

#### 4.4.5 VirtualtableSplit（虚拟表切分）

函数: `virtualTableSplit`、`virtualTableFindSplitNode`

匹配模式: 匹配虚拟表扫描节点（`QUERY_NODE_LOGIC_PLAN_VIRTUAL_TABLE_SCAN`）且有子节点，且第一个子节点不是Exchange节点

切分逻辑: 
- 遍历VirtualScan的所有子节点（每个子节点是一个实际的表扫描）
- 为每个子扫描节点创建Exchange节点和扫描子计划
- 设置子计划类型为`SUBPLAN_TYPE_MERGE`

切分示例:

切分前:
```
VirtualScan (超级表s1)
  ├─ Scan (t1)  // 子表1的扫描
  ├─ Scan (t2)  // 子表2的扫描
  └─ Scan (t3)  // 子表3的扫描
```

切分后:
```
VirtualScan (超级表s1)
  └─ Exchange
      ├─ Subplan1 -> Scan (t1)  // 子计划1
      ├─ Subplan2 -> Scan (t2)  // 子计划2
      └─ Subplan3 -> Scan (t3)  // 子计划3
```

#### 4.4.6 MergeAggColsSplit（合并聚合列切分）

函数: `mergeAggColsSplit`、`mergeAggColsFindSplitNode`

匹配模式: 匹配Agg节点，且该节点：
- 只有一个子节点
- 父节点是Merge节点
- Merge节点的`colsMerge`标志为true
- 子节点是Scan节点

切分逻辑: 
- 将Agg节点下的Scan节点切分为独立的子计划
- 创建Exchange节点连接Merge和Scan子计划

切分示例:

切分前:
```
Merge (colsMerge=true)  // 合并聚合列
  └─ Agg (cols函数)
      └─ Scan (t1)
```

切分后:
```
Merge (colsMerge=true)
  └─ Exchange
      └─ Subplan1 -> Agg (cols函数) -> Scan (t1)  // 切分为子计划
```

#### 4.4.7 DynVirtualScanSplit（动态虚拟扫描切分）

函数: `dynVirtualScanSplit`

匹配模式: 匹配动态查询控制节点（`QUERY_NODE_LOGIC_PLAN_DYN_QUERY_CTRL`）且查询类型为虚拟表扫描（`DYN_QTYPE_VTB_SCAN`）

切分逻辑: 
- 将动态虚拟扫描切分为多个子计划
- 每个子计划对应一个vgroup或子表

切分示例:

切分前:
```
DynQueryCtrl (DYN_QTYPE_VTB_SCAN)
  └─ VirtualScan (动态扫描)
```

切分后:
```
DynQueryCtrl (DYN_QTYPE_VTB_SCAN)
  └─ Exchange
      ├─ Subplan1 -> VirtualScan (vg1)  // 子计划1
      ├─ Subplan2 -> VirtualScan (vg2)  // 子计划2
      └─ Subplan3 -> VirtualScan (vg3)  // 子计划3
```

### 4.5 stableSplit中Scan节点切分与计划扩展的区别

`stableSplit` 针对Scan节点的切分和计划扩展（`scaleOutLogicPlan`）是两个不同阶段的操作，它们有本质的区别：

#### 4.5.1 stableSplit中的Scan节点切分（切分阶段）

**函数**: `stbSplSplitScanNode`、`splCreateScanSubplan`

**切分过程**:
1. 创建Exchange节点，将Scan节点从父计划中分离
2. 调用 `splCreateScanSubplan` 创建一个Scan子计划
3. 调用 `splSetSubplanVgroups` 将Scan节点的 `pVgroupList`（包含所有vgroup）交换到子计划的 `pVgroupList` 中
4. 设置子计划类型为 `SUBPLAN_TYPE_SCAN`

**关键特点**:
- **只创建一个子计划**：无论有多少个vgroup，切分阶段只创建一个子计划
- **子计划包含所有vgroup信息**：子计划的 `pVgroupList` 包含所有vgroup（如 `[vg1, vg2, vg3]`）
- **Scan节点仍包含所有vgroup**：子计划中的Scan节点的 `pVgroupList` 也包含所有vgroup
- **创建Exchange节点**：用于连接父计划和Scan子计划

**代码位置**:
```80:95:source/libs/planner/src/planSpliter.c
static SLogicSubplan* splCreateScanSubplan(SSplitContext* pCxt, SLogicNode* pNode, int32_t flag) {
  SLogicSubplan* pSubplan = NULL;
  terrno = nodesMakeNode(QUERY_NODE_LOGIC_SUBPLAN, (SNode**)&pSubplan);
  if (NULL == pSubplan) {
    return NULL;
  }
  pSubplan->id.queryId = pCxt->queryId;
  pSubplan->id.groupId = pCxt->groupId;
  // TODO(smj):refact here.
  pSubplan->subplanType = nodeType(pNode) == QUERY_NODE_LOGIC_PLAN_VIRTUAL_TABLE_SCAN ? SUBPLAN_TYPE_MERGE : SUBPLAN_TYPE_SCAN;
  pSubplan->pNode = pNode;
  pSubplan->pNode->pParent = NULL;
  splSetSubplanVgroups(pSubplan, pNode);
  SPLIT_FLAG_SET_MASK(pSubplan->splitFlag, flag);
  return pSubplan;
}
```

```66:78:source/libs/planner/src/planSpliter.c
static void splSetSubplanVgroups(SLogicSubplan* pSubplan, SLogicNode* pNode) {
  if (QUERY_NODE_LOGIC_PLAN_SCAN == nodeType(pNode)) {
    TSWAP(pSubplan->pVgroupList, ((SScanLogicNode*)pNode)->pVgroupList);
  } else if (QUERY_NODE_LOGIC_PLAN_VIRTUAL_TABLE_SCAN == nodeType(pNode)) {
    // do nothing, since virtual table scan node is SUBPLAN_TYPE_MERGE
  } else if (QUERY_NODE_LOGIC_PLAN_DYN_QUERY_CTRL == nodeType(pNode) && ((SDynQueryCtrlLogicNode *)pNode)->qType == DYN_QTYPE_VTB_SCAN) {
    TSWAP(pSubplan->pVgroupList, ((SDynQueryCtrlLogicNode*)pNode)->vtbScan.pVgroupList);
  } else {
    if (1 == LIST_LENGTH(pNode->pChildren)) {
      splSetSubplanVgroups(pSubplan, (SLogicNode*)nodesListGetNode(pNode->pChildren, 0));
    }
  }
}
```

#### 4.5.2 计划扩展（扩展阶段）

**函数**: `scaleOutByVgroups`、`scaleOutForScan`

**扩展过程**:
1. 检查子计划的 `pVgroupList`，如果存在多个vgroup，则进行扩展
2. 遍历 `pVgroupList` 中的每个vgroup
3. 为每个vgroup调用 `singleCloneSubLogicPlan` 创建一个子计划副本
4. 调用 `setScanVgroup` 将每个副本的Scan节点设置为只包含一个vgroup
5. 将所有副本添加到同一个Group中

**关键特点**:
- **为每个vgroup创建副本**：如果有3个vgroup，就创建3个子计划副本
- **每个副本只包含一个vgroup**：每个子计划副本的Scan节点只包含一个vgroup信息
- **真正的数据流切分**：这是真正的数据流切分，将数据分布到多个节点

**代码位置**:
```89:105:source/libs/planner/src/planScaleOut.c
static int32_t scaleOutByVgroups(SScaleOutContext* pCxt, SLogicSubplan* pSubplan, int32_t level, SNodeList* pGroup) {
  int32_t code = TSDB_CODE_SUCCESS;
  for (int32_t i = 0; i < pSubplan->pVgroupList->numOfVgroups; ++i) {
    SLogicSubplan* pNewSubplan = singleCloneSubLogicPlan(pCxt, pSubplan, level);
    if (NULL == pNewSubplan) {
      return terrno;
    }
    code = setScanVgroup(pNewSubplan->pNode, pSubplan->pVgroupList->vgroups + i);
    if (TSDB_CODE_SUCCESS == code) {
      code = nodesListStrictAppend(pGroup, (SNode*)pNewSubplan);
    }
    if (TSDB_CODE_SUCCESS != code) {
      break;
    }
  }
  return code;
}
```

#### 4.5.3 完整流程对比

以 `SELECT * FROM stable` 为例，stable分布在3个vgroup（vg1, vg2, vg3）上：

**步骤1: 切分阶段（stableSplit）**

切分前:
```
Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])
```

切分后:
```
Exchange
  └─ Subplan (type: SCAN, pVgroupList: [vg1, vg2, vg3])  // 只有一个子计划
      └─ Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])  // 包含所有vgroup
```

**步骤2: 扩展阶段（scaleOutLogicPlan）**

扩展前:
```
Subplan (type: SCAN, pVgroupList: [vg1, vg2, vg3])
  └─ Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])
```

扩展后:
```
Group0: [
  Subplan1 (pVgroupList: [vg1])  // 为vg1创建副本
    └─ Scan (stable: s1, pVgroupList: [vg1]),  // 只包含vg1
  Subplan2 (pVgroupList: [vg2])  // 为vg2创建副本
    └─ Scan (stable: s1, pVgroupList: [vg2]),  // 只包含vg2
  Subplan3 (pVgroupList: [vg3])  // 为vg3创建副本
    └─ Scan (stable: s1, pVgroupList: [vg3])   // 只包含vg3
]
```

#### 4.5.4 核心区别总结

| 特性 | stableSplit中的Scan切分 | 计划扩展 |
|------|------------------------|---------|
| **阶段** | 切分阶段（splitLogicPlan） | 扩展阶段（scaleOutLogicPlan） |
| **子计划数量** | 只创建1个子计划 | 为每个vgroup创建1个副本 |
| **vgroup信息** | 子计划包含所有vgroup | 每个副本只包含1个vgroup |
| **Scan节点** | Scan节点包含所有vgroup | 每个副本的Scan节点只包含1个vgroup |
| **目的** | 创建分布式执行的逻辑结构 | 创建物理执行计划，实现数据并行 |
| **Exchange节点** | 创建Exchange节点 | 不创建新节点，使用已有的Exchange |
| **职责** | 算子结构的切分 | 数据分布的扩展 |

**设计原因**:
1. **职责分离**：切分阶段关注算子结构，扩展阶段关注数据分布
2. **灵活性**：可以在切分后、扩展前进行其他优化
3. **可扩展性**：可以独立扩展切分规则或扩展策略

### 4.6 切分后的结构

切分后会创建以下类型的节点和子计划：

- Exchange节点: 用于数据交换，连接扫描子计划和合并节点
- Merge节点: 用于合并多个子计划的结果（Merge、SortMerge等）
- Scan子计划: 在各个vgroup上执行的扫描子计划，包含完整的算子链（切分阶段创建，扩展阶段按vgroup复制）

## 五、逻辑计划扩展 (scaleOutLogicPlan)

### 5.1 函数位置

文件: `source/libs/planner/src/planScaleOut.c`

函数: `scaleOutLogicPlan`、`doScaleOut`

### 5.2 扩展机制

逻辑计划扩展是将切分后的逻辑计划按照数据分布（vgroup）或计算节点进行复制扩展，为每个vgroup或计算节点创建独立的子计划副本。

扩展与切分的关系:
- 切分阶段: 根据算子类型和模式匹配，将计划切分为多个子计划，但此时子计划可能还包含多个vgroup
- 扩展阶段: 将包含多个vgroup的子计划，按照vgroup进行复制扩展，每个vgroup创建一个子计划副本

为什么切分和扩展不合并起来:

虽然切分阶段也涉及数据分区处理，但切分和扩展分离有以下原因：

1. 职责分离:
   - 切分阶段: 关注的是算子类型的切分（如Agg切分为PartAgg和MergeAgg），创建分布式执行的逻辑结构
   - 扩展阶段: 关注的是数据分布的扩展（按vgroup复制子计划），创建物理执行计划

2. 切分阶段的限制:
   - 切分规则创建的子计划可能还包含多个vgroup信息（`pVgroupList`）
   - 切分阶段只创建子计划结构，不创建vgroup副本
   - 例如：切分规则创建一个Scan子计划，该子计划包含`pVgroupList = [vg1, vg2, vg3]`，但此时只有一个子计划

3. 扩展阶段的必要性:
   - 扩展阶段才会真正按vgroup拆分，为每个vgroup创建独立的子计划副本
   - 每个子计划副本设置对应的vgroup信息，分配到对应的vnode执行
   - 例如：扩展阶段会创建Subplan1(vg1)、Subplan2(vg2)、Subplan3(vg3)三个副本

4. 设计优势:
   - 模块化: 切分和扩展职责清晰，易于理解和维护
   - 灵活性: 可以在切分后、扩展前进行其他优化（如节点消除）
   - 可扩展性: 可以独立扩展切分规则或扩展策略

用户分析的评价:
- 用户的分析有一定道理：切分阶段确实涉及数据分区处理
- 但分离设计有其合理性：切分关注算子结构，扩展关注数据分布
- 如果合并，会导致切分规则过于复杂，难以维护

为什么扩展阶段还有多个vgroup的subplan:
切分规则创建的子计划可能还包含多个vgroup信息（`pVgroupList`），扩展阶段才会真正按vgroup拆分。例如：
- 切分规则创建了一个Scan子计划，该子计划包含`pVgroupList = [vg1, vg2, vg3]`
- 扩展阶段会为每个vgroup创建一个子计划副本：Subplan1(vg1)、Subplan2(vg2)、Subplan3(vg3)

扩展方式: 不是规则匹配，而是根据子计划类型（`ESubplanType`）进行不同的扩展策略。

### 5.3 扩展策略

子计划类型（ESubplanType）说明:

扩展策略根据子计划的类型（`ESubplanType`）进行不同的处理。子计划类型在逻辑计划创建和切分阶段设置，包括：

- `SUBPLAN_TYPE_SCAN`: 扫描类型子计划，包含Scan节点，需要按vgroup扩展
- `SUBPLAN_TYPE_MERGE`: 合并类型子计划，包含Merge、SortMerge等节点，通常不扩展（除非是动态虚拟扫描）
- `SUBPLAN_TYPE_COMPUTE`: 计算类型子计划，包含计算节点，按计算节点数量扩展
- `SUBPLAN_TYPE_HSYSSCAN`: 高优先级系统表扫描，按vgroup扩展
- `SUBPLAN_TYPE_PARTIAL`: 部分类型子计划（已废弃）

文件: `include/libs/nodes/plannodes.h` (第410-417行)

子计划类型的设置时机:
- 逻辑计划创建阶段: 根据是否有扫描操作设置（`setLogicSubplanType`）
- 切分阶段: 根据切分后的节点类型设置（`splSetSubplanType`、`splCreateScanSubplan`）

#### 5.3.1 SCAN类型扩展（SUBPLAN_TYPE_SCAN）

函数: `scaleOutForScan`、`scaleOutByVgroups`

SCAN类型: 子计划类型为`SUBPLAN_TYPE_SCAN`，表示该子计划包含Scan节点，需要按vgroup扩展。

扩展逻辑: 
- 如果子计划有vgroup列表（`pVgroupList`），按照vgroup列表扩展
- 调用`scaleOutByVgroups`为每个vgroup创建一个子计划副本
- 每个副本设置对应的vgroup信息（调用`setScanVgroup`）
- 如果子计划没有vgroup列表，按照MERGE类型扩展（创建单个合并子计划）

扩展是根据数据所在的vgroup进行切分的:
- 每个vgroup对应一个数据副本（replica）
- 扩展阶段为每个vgroup创建独立的子计划副本
- 每个子计划副本会在对应的vnode上执行

与切分规则的关系:
- 切分规则创建的子计划可能包含多个vgroup（`pVgroupList`）
- 扩展阶段将这些vgroup拆分为独立的子计划副本
- 切分规则关注的是算子类型的切分（如Agg切分为PartAgg和MergeAgg）
- 扩展阶段关注的是数据分布的扩展（按vgroup复制子计划）

经典示例:

场景: 查询超级表s1，该表的数据分布在3个vgroup（vg1, vg2, vg3）上

切分后的逻辑计划:
```
Subplan (type: SCAN, vgroups: [vg1, vg2, vg3])  // subplanType = SUBPLAN_TYPE_SCAN
  └─ Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])
```

扩展过程:
```
Level 0:
  Group0: [
    Subplan1 (vg1) -> Scan (s1, vg1),  // 为vg1创建副本
    Subplan2 (vg2) -> Scan (s1, vg2),  // 为vg2创建副本
    Subplan3 (vg3) -> Scan (s1, vg3)   // 为vg3创建副本
  ]
```

每个子计划副本的执行:
- Subplan1在vg1所在的vnode上执行，只扫描vg1的数据
- Subplan2在vg2所在的vnode上执行，只扫描vg2的数据
- Subplan3在vg3所在的vnode上执行，只扫描vg3的数据

这样实现了数据的并行扫描和分布式执行。

#### 5.3.2 MERGE类型扩展（SUBPLAN_TYPE_MERGE）

函数: `scaleOutForMerge`

MERGE类型: 子计划类型为`SUBPLAN_TYPE_MERGE`，表示该子计划包含Merge、SortMerge等合并节点，通常不扩展。

扩展逻辑:
- 对于普通MERGE类型，创建单个合并子计划（不扩展）
- 对于动态查询控制的虚拟表扫描（`DYN_QTYPE_VTB_SCAN`），按照vgroup扩展

示例:

扩展前:
```
Subplan (type: MERGE)  // subplanType = SUBPLAN_TYPE_MERGE
  └─ Merge
      └─ Exchange
```

扩展后:
```
Group (level 0):
  └─ Subplan1 -> Merge -> Exchange  // 不扩展，创建单个子计划
```

#### 5.3.3 COMPUTE类型扩展（SUBPLAN_TYPE_COMPUTE）

函数: `scaleOutForCompute`

COMPUTE类型: 子计划类型为`SUBPLAN_TYPE_COMPUTE`，表示该子计划包含计算节点，需要按计算节点数量扩展。

扩展逻辑: 按照计算节点数量（`numOfComputeNodes`）扩展，每个计算节点创建一个子计划副本

示例:

扩展前:
```
Subplan (type: COMPUTE, numOfComputeNodes: 3)  // subplanType = SUBPLAN_TYPE_COMPUTE
  └─ ComputeNode
```

扩展后:
```
Group (level 0):
  ├─ Subplan1 -> ComputeNode  // 计算节点1
  ├─ Subplan2 -> ComputeNode  // 计算节点2
  └─ Subplan3 -> ComputeNode  // 计算节点3
```

### 5.4 扩展过程示意图

经典场景: 查询`SELECT SUM(value) FROM stable GROUP BY tag1`，stable分布在3个vgroup上

步骤1: 切分后的逻辑计划树
```
Subplan (type: SCAN, vgroups: [vg1, vg2, vg3])
  └─ MergeAgg (SUM)
      └─ Exchange
          └─ PartAgg (SUM, GROUP BY tag1) -> Scan (stable: s1, pVgroupList: [vg1, vg2, vg3])
```

步骤2: 扩展过程（递归处理）

Level 0 (SCAN类型扩展):
```
Group0: [
  Subplan1 (vg1) -> PartAgg -> Scan (s1, vg1),  // vg1副本
  Subplan2 (vg2) -> PartAgg -> Scan (s1, vg2),  // vg2副本
  Subplan3 (vg3) -> PartAgg -> Scan (s1, vg3)   // vg3副本
]
```

Level 1 (MERGE类型扩展):
```
Group1: [
  Subplan4 -> MergeAgg -> Exchange
    └─ 连接到Group0的所有父计划 (Subplan1, Subplan2, Subplan3)
]
```

说明:
- Level 0: 按vgroup扩展，每个vgroup创建一个子计划副本
- Level 1: MERGE类型不扩展，创建单个合并子计划
- 每个子计划副本在对应的vnode上执行
- MergeAgg节点合并所有PartAgg的结果

### 5.5 层次关系建立

函数: `pushHierarchicalPlan`、`pushHierarchicalPlanForNormal`、`pushHierarchicalPlanForCompute`

逻辑:
- 建立父子子计划之间的层次关系
- 对于COMPUTE类型，如果父子计划数量相等，一一对应连接
- 对于普通类型，每个子计划连接到所有父计划

## 六、物理计划创建 (createPhysiPlan)

### 6.1 函数位置

文件: `source/libs/planner/src/planPhysiCreater.c`

函数: `createPhysiPlan`、`doCreatePhysiPlan`、`buildPhysiPlan`

### 6.2 物理计划创建过程

物理计划创建将逻辑计划转换为物理执行计划，这个过程涉及计划树结构的转换和分布式执行相关的优化。

#### 6.2.1 计划树结构转换

转换过程:
1. 递归遍历逻辑计划树: 从根节点开始，递归遍历所有逻辑子计划
2. 创建物理子计划: 为每个逻辑子计划创建对应的物理子计划（`SSubplan`）
3. 创建物理算子节点: 将逻辑节点转换为物理算子节点
4. 建立层次关系: 建立物理子计划之间的父子关系
5. 按层级组织: 将子计划按层级（level）组织到 `pSubplans` 列表中

结构变化:

逻辑计划结构:
```
QueryLogicPlan
  └─ pTopSubplans: [Subplan1, Subplan2, ...]
      └─ 每个Subplan有pChildren和pParents
```

物理计划结构:
```
QueryPlan
  └─ pSubplans: [
      Level0: [Subplan1, Subplan2, ...],
      Level1: [Subplan3, Subplan4, ...],
      ...
    ]
  └─ 每个Subplan有pChildren和pParents
```

#### 6.2.2 物理算子节点创建

函数: `createPhysiNode`、`doCreatePhysiNode`

转换映射:
- `QUERY_NODE_LOGIC_PLAN_SCAN` -> `QUERY_NODE_PHYSICAL_PLAN_TABLE_SCAN`
- `QUERY_NODE_LOGIC_PLAN_AGG` -> `QUERY_NODE_PHYSICAL_PLAN_HASH_AGG`
- `QUERY_NODE_LOGIC_PLAN_SORT` -> `QUERY_NODE_PHYSICAL_PLAN_SORT`
- `QUERY_NODE_LOGIC_PLAN_JOIN` -> `QUERY_NODE_PHYSICAL_PLAN_JOIN`
- `QUERY_NODE_LOGIC_PLAN_MERGE` -> `QUERY_NODE_PHYSICAL_PLAN_MERGE`
- `QUERY_NODE_LOGIC_PLAN_EXCHANGE` -> `QUERY_NODE_PHYSICAL_PLAN_EXCHANGE`

关键处理:
- 数据块描述符: 为每个物理节点创建输入和输出数据块描述符（`SDataBlockDescNode`）
- Slot映射: 建立slot ID映射关系，用于数据传递
- 表达式重写: 将逻辑表达式转换为物理执行表达式
- 执行节点信息: 设置子计划的执行节点（vnode或计算节点）

## 七、计划分发

物理计划创建完成后，通过调度器（scheduler）将计划分发到各个执行节点。

分发过程:
1. 子计划分组: 按照层级组织子计划
2. 节点分配: 根据子计划的vgroup信息，分配到对应的vnode节点
3. 任务创建: 为每个子计划创建执行任务
4. 任务调度: 通过调度器将任务分发到各个节点执行

文件: `source/libs/scheduler/src/schFlowCtrl.c`

函数: `schLaunchTasksInFlowCtrlListImpl`

## 八、阻塞算子的优化与切分处理

### 8.1 Aggregate（聚合）算子

#### 8.1.1 优化处理

优化规则: `PushDownAgg` (`pdaOptimize`)

优化前:
- 聚合操作在虚拟扫描节点之后执行
- 所有表的数据需要先传输到虚拟扫描节点，再进行聚合
- 数据传输量大

优化后:
- 聚合操作下推到各个表扫描节点
- 每个表扫描节点执行部分聚合
- 在Merge节点上合并部分聚合结果
- 数据传输量显著减少

优化示例:
```
优化前:
SELECT SUM(value) FROM stable
  Agg (SUM)
    └─ VirtualScan
        ├─ TableScan (t1)
        ├─ TableScan (t2)
        └─ TableScan (t3)

优化后:
  Merge (SUM合并)
    ├─ Agg (SUM) -> TableScan (t1)  // 部分聚合
    ├─ Agg (SUM) -> TableScan (t2)  // 部分聚合
    └─ Agg (SUM) -> TableScan (t3)  // 部分聚合
```

#### 8.1.2 切分处理

切分规则: `SuperTableSplit` (`stableSplit`)

切分函数: `stbSplSplitAggNode`、`stbSplCreatePartAggNode`

Partial Agg和Partial Sort的复杂情况:

Partial Agg和Partial Sort不仅出现在简单的`Agg -> Scan`或`Sort -> Scan`模式中，还会出现在更复杂的算子链中：

1. Agg下有Sort节点:
   - 当Agg节点下有一个Sort节点时（如`Agg -> Sort -> Scan`），切分时会创建`PartAgg -> PartSort -> Scan`的算子链
   - 如果启用了非阻塞模式（`forceCreateNonBlockingOptr`），会创建SortMerge节点进行有序合并
   - 文件: `source/libs/planner/src/planSpliter.c` (第1106-1133行)

2. Agg下有Partition节点:
   - 当Agg节点下有Partition节点时（如`Agg -> Partition -> Scan`），切分时会创建`PartAgg -> Partition -> Scan`的算子链
   - 文件: `source/libs/planner/src/planSpliter.c` (第950-958行)

3. Agg下有Window节点:
   - 当Agg节点下有Window节点时，切分逻辑会特殊处理窗口函数
   - 文件: `source/libs/planner/src/planSpliter.c` (第891-898行)

4. Sort下有其他算子:
   - Sort节点下可能有Project、Fill等节点，切分时会保持这些节点的结构
   - 文件: `source/libs/planner/src/planSpliter.c` (第1279-1299行)

5. 跨表聚合（Cross Table Agg）:
   - 当聚合涉及多个子表时，会调用`stbSplSplitAggNodeForCrossTable`进行跨表切分
   - 文件: `source/libs/planner/src/planSpliter.c` (第1106-1133行)

6. 多子计划聚合（Cross Table Multi Subplan）:
   - 当Agg节点有TSMA子计划时，会调用`stbSplSplitAggNodeForCrossTableMulSubplan`进行特殊处理
   - 文件: `source/libs/planner/src/planSpliter.c` (第1046-1105行)

复杂示例 - Agg下有Sort节点:
```
切分前:
  Agg (SUM, GROUP BY tag1)
    └─ Sort (ORDER BY tag1, ts)  // 分组排序
        └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])

切分后:
  MergeAgg (SUM)
    └─ SortMerge (ORDER BY tag1, ts, mergeKeys: [tag1, ts])  // 有序合并
        └─ Exchange
            ├─ PartAgg (SUM, GROUP BY tag1) -> PartSort (ORDER BY tag1, ts) -> Scan (vg1)
            ├─ PartAgg (SUM, GROUP BY tag1) -> PartSort (ORDER BY tag1, ts) -> Scan (vg2)
            └─ PartAgg (SUM, GROUP BY tag1) -> PartSort (ORDER BY tag1, ts) -> Scan (vg3)
```

复杂示例 - Agg下有Partition节点:
```
切分前:
  Agg (SUM, GROUP BY tag1)
    └─ Partition (BY tag1)
        └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])

切分后:
  MergeAgg (SUM)
    └─ Exchange
        ├─ PartAgg (SUM, GROUP BY tag1) -> Partition (BY tag1) -> Scan (vg1)
        ├─ PartAgg (SUM, GROUP BY tag1) -> Partition (BY tag1) -> Scan (vg2)
        └─ PartAgg (SUM, GROUP BY tag1) -> Partition (BY tag1) -> Scan (vg3)
```

切分示例:
```
切分前:
  Agg (SUM, GROUP BY tag1)
    └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])

切分后:
  MergeAgg (SUM)
    └─ Exchange
        ├─ PartAgg (SUM, GROUP BY tag1) -> Scan (vg1)  // 子计划1
        ├─ PartAgg (SUM, GROUP BY tag1) -> Scan (vg2)  // 子计划2
        └─ PartAgg (SUM, GROUP BY tag1) -> Scan (vg3)  // 子计划3
```

切分效果:
- 每个vgroup上独立执行部分聚合
- 减少单个节点的内存压力
- 提高并行度

### 8.2 Sort（排序）算子

#### 8.2.1 优化处理

优化规则: `SortPrimaryKey` (`sortPrimaryKeyOptimize`)

优化前:
- 排序操作需要显式执行
- 需要收集所有数据后进行排序
- 内存和CPU开销大

优化后:
- 如果排序键是主键，利用扫描顺序
- 删除Sort节点，避免显式排序
- 对于超级表，设置 `sortPrimaryKey = true`

优化示例:
```
优化前:
SELECT * FROM t ORDER BY ts DESC
  Sort (ORDER BY ts DESC)
    └─ Scan (scanSeq: ASC)

优化后:
  Scan (scanSeq: DESC, sortPrimaryKey: true)
```

#### 8.2.2 切分处理

切分规则: `SuperTableSplit` (`stableSplit`)

切分函数: `stbSplSplitSortNode`、`stbSplCreatePartSortNode`

Partial Sort的创建时机: Partial Sort（部分排序）是在切分规则中创建的，不是在优化规则中创建的。

Partial Sort的复杂情况:

Partial Sort不仅出现在简单的`Sort -> Scan`模式中，还会出现在更复杂的算子链中：

1. Sort下有Project节点:
   - 当Sort节点下有Project节点时（如`Sort -> Project -> Scan`），切分时会保持Project节点
   - 文件: `source/libs/planner/src/planSpliter.c` (第1301-1323行)

2. 分组排序（Group Sort）:
   - 当Sort节点设置了`groupSort=true`时，会设置扫描节点的分组排序标志
   - 文件: `source/libs/planner/src/planSpliter.c` (第1266-1277行)

3. Sort下有Fill节点:
   - Sort节点下可能有Fill节点，切分时会保持Fill节点的结构

复杂示例 - Sort下有Project节点:
```
切分前:
  Sort (ORDER BY ts DESC)
    └─ Project (col1, col2)
        └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])

切分后:
  SortMerge (ORDER BY ts DESC, mergeKeys: [ts])
    └─ Exchange
        ├─ PartSort (ORDER BY ts DESC) -> Project -> Scan (vg1)
        ├─ PartSort (ORDER BY ts DESC) -> Project -> Scan (vg2)
        └─ PartSort (ORDER BY ts DESC) -> Project -> Scan (vg3)
```

切分示例:
```
切分前:
  Sort (ORDER BY ts DESC)
    └─ Scan (stable: s1, vgroups: [vg1, vg2, vg3])

切分后:
  SortMerge (ORDER BY ts DESC, mergeKeys: [ts])
    └─ Exchange
        ├─ PartSort (ORDER BY ts DESC) -> Scan (vg1)  // 子计划1
        ├─ PartSort (ORDER BY ts DESC) -> Scan (vg2)  // 子计划2
        └─ PartSort (ORDER BY ts DESC) -> Scan (vg3)  // 子计划3
```

切分效果:
- 每个vgroup上独立排序
- SortMerge节点合并多个有序流
- 减少单个节点的排序压力

### 8.3 Join（连接）算子

#### 8.3.1 优化处理

优化规则: `JoinCondOptimize`、`HashJoin`、`GroupJoin`

优化前:
- 连接条件可能不够优化
- 扫描时间范围可能过大
- 连接算法可能不是最优

优化后:
- 连接条件优化，合并扫描时间范围
- 选择合适的连接算法（Hash Join、Nested Loop等）
- 对于等值连接，可能插入Partition节点进行分组连接

优化示例 - 连接条件优化:
```
优化前:
SELECT * FROM t1 JOIN t2 ON t1.ts = t2.ts
  Join (INNER)
    ├─ Scan (t1, timeRange: [100, 200])
    └─ Scan (t2, timeRange: [150, 250])

优化后:
  Join (INNER)
    ├─ Scan (t1, timeRange: [100, 250])  // 合并时间范围
    └─ Scan (t2, timeRange: [100, 250])  // 合并时间范围
```

优化示例 - 分组连接优化:
```
优化前:
SELECT * FROM t1 JOIN t2 ON t1.tag1 = t2.tag1
  Join (INNER)
    ├─ Scan (t1)
    └─ Scan (t2)

优化后:
  Join (INNER)
    ├─ Partition (by tag1) -> Scan (t1)  // 按连接键分区
    └─ Partition (by tag1) -> Scan (t2)  // 按连接键分区
```

#### 8.3.2 切分处理

切分规则: `SuperTableSplit` (`stableSplit`)

切分逻辑:
- 递归切分连接的左右子节点
- 如果子节点是扫描节点，调用 `stbSplSplitMergeScanNode` 进行切分
- 如果子节点是连接节点，递归切分
- 为每个切分的扫描节点创建Merge节点合并结果
- 设置子计划类型为 `SUBPLAN_TYPE_MERGE`

切分示例:
```
切分前:
  Join (INNER)
    ├─ Scan (stable: s1, vgroups: [vg1, vg2])
    └─ Scan (stable: s2, vgroups: [vg3, vg4])

切分后:
  Join (INNER)
    ├─ Merge
    │   ├─ Scan (s1, vg1)  // 子计划1
    │   └─ Scan (s1, vg2)  // 子计划2
    └─ Merge
        ├─ Scan (s2, vg3)  // 子计划3
        └─ Scan (s2, vg4)  // 子计划4
```

切分效果:
- 连接的左右表分别切分
- 每个vgroup上独立执行连接
- Merge节点合并连接结果
- 提高连接并行度