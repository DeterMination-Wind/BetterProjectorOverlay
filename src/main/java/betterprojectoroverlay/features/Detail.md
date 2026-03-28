# Detail

## 本层职责
`features/` 是模组真正的业务实现层。用户在游戏里看到的预判圆圈、正负电文字、地图标记、聊天播报，都由这里驱动。

## 当前内容
本层只有 `BetterProjectorOverlayFeature.java` 一个文件，但它内部同时承载设置项同步、事件注册、预判缓存、冲突扫描、MindustryX 反射集成等多段逻辑，因此它实际上是一个聚合型功能类。

## 实现方式
这个类的实现可以拆成五个子系统：

第一，设置系统。它用一组 `bpo-*` key 持久化启用状态、预判开关、标记开关、聊天开关、扫描间隔、文字大小和透明度；`buildSettings()` 把这些设置注册到 Mindustry 设置面板；`refreshSettings()` 以 0.5 秒节流刷新内存态，避免每帧大量读设置。

第二，放置预判系统。`updatePlacementPreview()` 只在玩家手持 `OverdriveProjector` 或 `OverdriveDome` 类方块时工作；它读取鼠标世界坐标换算 tile，缓存上一次 tile、方块与下一次重算时间，避免每帧重复计算；`computePlacementPreview()` 扫描 `Groups.build`，收集范围内可被超速影响且有电网的己方建筑，按 `PowerGraph` 聚合当前电量平衡和新增速度倍率带来的功率增量，最终得出“放下去后整体是正电还是负电”。

第三，绘制系统。`drawPlacementPredictionWorld()` 在 `Trigger.draw` 阶段以世界坐标绘制覆盖圆与边框；`drawPlacementTextWorld()` 用 `Fonts.outline`、`GlyphLayout`、`Fill.rect` 和 `font.draw` 直接在世界层画文字与背景。它显式处理显示缩放、透明度、整数坐标开关和对象池归还，说明作者已经针对之前版本的文本显示问题做过专门修正。

第四，冲突扫描系统。`scanAndMarkConflicts()` 周期性遍历建筑，把“超速来源”和“待检查投影”分开收集；来源包括 `overdriveDome` 和所有非原版但属于 `OverdriveProjector` 的超速方块；目标则是普通超速投影；然后通过 `isCoveredBySource()` 和 `realOverdriveRange()` 判断目标是否被其他超速来源覆盖。一旦命中，就用 `markedPositions` 和 `announcedPositions` 做去重，分别触发地图标记和聊天提示。

第五，兼容层。`MindustryXMarkers` 不直接编译期依赖 MindustryX，而是运行时用反射找 `mindustryX.features.MarkerType.newMarkFromChat`。找到就启用，失败就静默降级，这保证了模组在没有 MindustryX 的环境里也不会崩。

## 与其他层级的关系
- 父层 `betterprojectoroverlay/` 把这里当成纯业务子包调用。
- 与 `src/main/resources/bundles/` 强耦合，所有 UI 文案、聊天前缀、标记文本都从 bundle key 获取。
- 编译后对应 `build/classes/java/main/betterprojectoroverlay/features/`，再被复制到 `build/release-stage/betterprojectoroverlay/features/` 和最终 jar/zip。
