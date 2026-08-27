# 架构总览

改 `src/` 下的任何代码前先读本文。它解释 BetterProjectorOverlay（BPO）的入口选择、两条核心数据流（放置预判、冲突扫描）、设置收口与 MindustryX 兼容方式。玩家视角的一句话介绍见[项目主页](../README.md)。

## 模组定位

纯客户端预判工具：只提供本地提示，不改变投影、穹顶或电网规则，不要求服务器安装。`mod.json` / `mod.hjson` 声明 `hidden: true`——Mindustry 对 hidden 模组不加载自定义内容、不列入模组列表，适合这种只有渲染与逻辑、没有自定义内容块的模组。

## 双入口：main 与 mainX

Mindustry 只会加载描述文件里 `main` 指向的类；MindustryX 类加载器存在时则优先加载 `mainX`。

| 入口 | 类 | 环境 | 标记桥 |
| --- | --- | --- | --- |
| `main` | `betterprojectoroverlay.BetterProjectorOverlayMod` | 原版客户端（或 MindustryX 不存在） | `MarkerBridge.UNSUPPORTED`（空实现） |
| `mainX` | `betterprojectoroverlay.BetterProjectorOverlayModX` | MindustryX | `MindustryXMarkerBridge`（调 `mindustryX.features.MarkerType.newMarkFromChat`） |

两个入口共享 `features/BetterProjectorOverlayFeature` 的全部逻辑：构造时把各自的 `MarkerBridge` 交给 `configureMarkers(...)`，差异只此一处，X 变体不做任何业务逻辑。

守卫：`main` 构造时先执行 `LegacyMindustryXGuard.rejectLegacyMindustryX(...)`——检测到早于 `2026.04.03.B439` 的 MindustryX 时直接抛异常阻止加载（提示升级），否则回退 UNSUPPORTED 桥。

## 生命周期

`BetterProjectorOverlayMod#init()` → `BetterProjectorOverlayFeature.init()`（幂等，只执行一次）注册五类事件：

1. **ClientLoadEvent**：写入设置默认值并 `refreshSettings()`；独立运行时在此注册设置分类、启动更新检查。
2. **WorldLoadEvent**：清空标记/播报去重集合与电网缓存，置 `forceRescan`，重置预判缓存。
3. **BlockBuildEnd / BlockDestroy / BuildRotate / BuildTeamChange / Config**：涉及超速建筑的变更把 `forceRescan` 置真。
4. **Trigger.update**：每帧走"刷新设置（0.5s 节流）→ 更新放置预判 → 判断是否扫描标记"。
5. **Trigger.draw**：在世界层（`Layer.overlayUI` 上下）画预判圈与文字。

## 核心数据流

### 放置正负电预判（placement preview）

触发条件：玩家手持 `OverdriveProjector`（含超速穹顶）且光标在地图内。

1. **取位**：按 `InputHandler` 的锚点规则把光标世界坐标换算成放置格（偶数尺寸方块先扣掉 `block.offset`）；与上次格/方块相同且未到 8 tick 重算期则直接复用缓存。
2. **圈建筑**：遍历本队 `Groups.build`，收集范围内 `canOverdrive`、且挂有电网的建筑，按 `PowerGraph.getID()` 分组。
3. **算盈亏**：每个电网取 `getPowerBalance() * 60` 的当前盈亏，加上每个被覆盖建筑的加速增量 `net * (newScale/oldScale - 1)`（`estimatePowerDeltaPerSecond`，只计被加速放大的部分），把所有受影响电网的预测值求和，最后减去投影自身的静态需求 `consPower.usage * 60`——多电网是**合并求和**，不取最差电网。
4. **绘制**：正电绿色（`Pal.heal`）、负电红色（scarlet）的填充圆 + 描边；范围上方渲染文字（正/负 + 格式化数值/s），字号按相机缩放与设置（60%–260%）适配，透明度 20%–100% 可调。

范围内没有电网时显示 `bpo.preview.none` 文案。

### 冲突扫描与标记（scanAndMarkConflicts）

目标：找出"位于超速穹顶或加布超速范围内、因而白费"的普通超速投影。

1. **节流**：每 `bpo-scan-interval`（1–30s，默认 8s）扫一次；超速建筑增删/旋转/换队/改配置时 `forceRescan` 立即触发，但两次扫描至少间隔 60 tick（防抖）。
2. **分堆**：本队建筑分成 `sourceOverdrives`（穹顶，或任何非原版超速投影——"加布/高布"类）与 `targetProjectors`（非穹顶的超速投影）。
3. **判覆盖**：目标到任一来源的距离 ≤ 来源实际范围 + 目标半边长。范围优先反射调用建筑上的 `realRange()`（按类缓存 `Method`，避免每帧反射查找），失败退 `Ranged.range()`，再退 `block.range`。
4. **输出**：命中位置按 packed 坐标去重。地图标记走 `MarkerBridge.mark("应拆除超速 (x,y)", ...)`；聊天播报（默认关）走 `sendChatAlert`，联机时 `Call.sendChatMessage`、单机改 HUD toast。去重集合在每次读图时清空。

## 设置系统

- 所有偏好键以 `bpo-` 前缀：`bpo-enabled`、`bpo-preview-enabled`、`bpo-marker-enabled`、`bpo-chat-enabled`、`bpo-scan-interval`、`bpo-preview-text-scale`、`bpo-preview-text-alpha`；默认值集中在 `init()` 的 `Core.settings.defaults(...)`，聊天播报默认关。
- 游戏内入口：独立运行时在 `设置 → 模组 → BetterProjectorOverlay`（`ui.settings.addCategory`，仅 `!bekBundled` 时注册）；聚合运行时由 Neon 经 `bekBuildSettings(table)` 拉取同一份 `checkPref / sliderPref` 列表。
- 聚合态额外隐藏两个更新检查开关（`bpo-updatecheck` / `bpo-updatecheck-dialog`）。
- 文案源：`src/main/resources/bundles/` 下 `bundle.properties` + `bundle_zh_CN.properties` + `bundle_zh_TW.properties` 三份，键前缀 `bpo.` / `setting.bpo-`。

## 更新检查（仅独立运行）

`GithubUpdateCheck.checkOnce()` 在 `ClientLoadEvent` 且 `!bekBundled` 时执行：进程内只查一次，落盘节流 6 小时；先请求 GitHub `releases/latest`，失败回退对比 raw `mod.json` 的 `version`；版本号按数字段比较（容忍 `v` 前缀）。命中新版时弹窗（可"打开 Releases" / "忽略此版本"）或退化为 toast。仓库固定为 `DeterMination-Wind/BetterProjectorOverlay`。

## Neon 聚合形态（bekBundled 双形态）

BPO 同时是独立模组与 Neon 聚合模组的子模块，靠主类两个成员切换：

```java
public static boolean bekBundled;                                            // Neon 聚合时置 true
public static void bekBuildSettings(SettingsMenuDialog.SettingsTable table)  // 聚合设置页入口
```

- `bekBundled == true` 时：不注册独立设置分类、不跑启动更新检查、不显示更新检查开关（三处都包了 `if (!bekBundled)`）；功能项由 Neon 在自己的设置页里调用 `bekBuildSettings` 接入。
- MindustryX 环境下 Neon 会以 `BetterProjectorOverlayModX` 变体替换默认工厂，注入 `MindustryXMarkerBridge`——与本仓库 `mainX` 行为一致。

## MindustryX 桥接层（mdtxcompat）

对 MindustryX 的调用全部隔离在 `mdtxcompat` 包，功能代码只见接口：

| 类型 | 作用 | 本仓库使用情况 |
| --- | --- | --- |
| `MarkerBridge` + `MindustryXMarkerBridge` / `NoopMarkerBridge` | 地图标记 | 在用（冲突扫描的标记输出） |
| `OverlayUiBridge` + `MindustryXOverlayUiBridge` / `NoopOverlayUiBridge` | OverlayUI 能力 | 预留，模组代码尚未引用 |
| `SchematicShareBridge` + `MindustryXSchematicShareBridge` / `NoopSchematicShareBridge` | 蓝图分享 | 预留，模组代码尚未引用 |
| `LegacyMindustryXGuard` | 旧版 MindustryX 守卫 | 在用（最低 `2026.04.03.B439`） |

编译期依赖：MindustryX 类路径来自工作区 `../MindustryX-main/work/core/build/classes`（java + kotlin，目录存在才加入 `compileOnly`），源码不依赖任何 MindustryX maven 坐标。`MindustryXMarkerBridge` 运行时若调用失败会置 `available = false` 自动降级，不再重复尝试。

## 目录速查

```text
src/main/java/
|-- betterprojectoroverlay/                     入口与全局
|   |-- BetterProjectorOverlayMod.java             main 入口（守卫 / 设置分类 / 更新检查）
|   |-- BetterProjectorOverlayModX.java            mainX 入口（注入 MindustryX 标记桥）*
|   |-- GithubUpdateCheck.java                     启动更新检查（仅独立运行）
|   `-- features/
|       `-- BetterProjectorOverlayFeature.java     全部功能逻辑（预判、扫描、设置）
|-- mdtxcompat/                                 MindustryX 桥接层（接口 + 实现 + 守卫）*
src/main/resources/bundles/                     i18n：bundle / bundle_zh_CN / bundle_zh_TW
```

带 `*` 的两处（`BetterProjectorOverlayModX.java`、`mdtxcompat/`，另有 `mod.hjson` 与 Gradle Wrapper）是进行中的 MindustryX 增强工作，目前尚未提交到 git，但已参与编译与运行。

## 设计约束（务必保持）

- 纯客户端：不改电网/建筑规则，聊天播报只走原版 `Call.sendChatMessage` 路径。
- 用户可见文案走 `bundles/`，不硬编码。
- 每帧路径必须节流：预判 8 tick / 光标变化，扫描 60 tick 防抖 + 可配间隔，`realRange` 反射按类缓存。
- 源码保持 Java 17（`options.release.set(17)`）、UTF-8 编码。
