# 术语表

按主题归类的 BetterProjectorOverlay 术语。每条说明它在 BPO 语境下的准确含义。

## 游戏概念

### 超速投影（Overdrive Projector）
原版加速建筑，给范围内建筑提供 `speedBoost` 时间倍率。BPO 的两条数据流都围绕它：手持它时做放置预判，建成后检查它是否被更大范围的来源覆盖。

### 超速穹顶（Overdrive Dome）
超大范围、高耗电的加速建筑。穹顶范围内的普通超速投影对加速没有额外贡献，是 BPO 标记"应拆除"的典型来源；扫描时 `overdriveDome` 永远归入来源、不会成为目标。

### 高布 / 加布（gaobu / gabu）
模组社区对"大范围超速投影"类第三方建筑的俗称。`isGaobuStyleOverdrive` 按名称含 `gaobu` / `gabu` 或本地化名含"加布 / 高布"识别；并有兜底规则——所有非原版的 `OverdriveProjector` 建筑一律按来源处理，保证模组超速也被纳入覆盖判定。

### 覆盖冲突（conflict）
一座普通超速投影位于任一来源（穹顶或加布超速）的实际加速范围内——它只耗电、不再带来加速收益，应拆除。判定距离为"来源实际范围 + 目标半边长"。

### 电网合并（PowerGraph 聚合）
放置预判不做"取最差电网"，而是把覆盖到的每个 `PowerGraph` 的当前盈亏与加速增量分别算出后求和，再减去投影自身静态耗电，得到整体预测盈亏。

## 实现术语

### 放置预判（placement preview）
手持超速投影/穹顶时按光标位置模拟"如果放在这里"的电网盈亏，在世界层画圈与文字。按光标格与方块缓存，8 tick 或光标变化时重算。

### `realRange()` 反射缓存
加速建筑的实际范围方法（可被模组修改）。按建筑类缓存 `Method` 对象（`IdentityHashMap`），查不到时记哨兵值并退回 `Ranged.range()` / `block.range`，避免每帧反射查找。

### `bpo-` 设置键与 bundle
设置键前缀 `bpo-`（如 `bpo-scan-interval`）；文案键前缀 `bpo.` / `setting.bpo-`，写在 `bundles/bundle*.properties` 三份语言文件里，不允许硬编码。

### hidden
`mod.json` / `mod.hjson` 中的 `hidden: true`。Mindustry 对 hidden 模组不加载自定义内容、不列入模组列表，适合 BPO 这种纯预判渲染模组。

## 兼容与发布

### main / mainX
描述文件中的双入口声明。`main`（`BetterProjectorOverlayMod`）在原版运行、标记桥为空实现；`mainX`（`BetterProjectorOverlayModX`）由 MindustryX 类加载器优先加载，注入 `MindustryXMarkerBridge`。业务逻辑两者共享。

### bekBundled
主类上的静态布尔标记，表示"当前运行在 Neon 聚合环境"。为 `true` 时跳过自建设置分类、启动更新检查与更新检查开关；功能项改经 `bekBuildSettings(table)` 由聚合设置页接入。

### mdtxcompat
MindustryX 桥接层。对 `mindustryX.*` 类的引用只出现在该包的实现类里，功能代码面向 `MarkerBridge` 等接口；`OverlayUiBridge` / `SchematicShareBridge` 当前为预留接口。

### LegacyMindustryXGuard
旧版 MindustryX 守卫。检测到早于 `2026.04.03.B439` 的 MindustryX 时在构造期抛异常阻止加载并提示升级，避免半兼容环境。

### MarkerBridge
地图标记桥。`MindustryXMarkerBridge` 调 `mindustryX.features.MarkerType.newMarkFromChat`，调用失败自动置不可用降级；原版环境用 `UNSUPPORTED` 空实现。

### D8 / classes.dex
把 Java 字节码转成安卓 `classes.dex` 的工具链。安卓端加载 Java 模组必须包含 dex；`jarMerged` 产出的合并包已内嵌，桌面中间 jar 不含它、不能分发。

### 版本号约定
三段式字符串（如 `1.4.0`），`mod.json` / `mod.hjson` / `build.gradle` 三处同步；tag 带 `v`（如 `v1.4.0`），产物名不带。详见[版本与发布](release.md)。
