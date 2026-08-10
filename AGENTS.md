# AGENTS.md - BetterProjectorOverlay 模组说明

## 文件结构（当前仓库）
```text
BetterProjectorOverlay/
|-- .github/
|   \-- workflows/
|       \-- release.yml            # 关键词驱动自动发版，上传 dist/*.jar、dist/*.zip
|-- src/
|   \-- main/
|       |-- java/
|       |   |-- betterprojectoroverlay/
|       |   |   |-- BetterProjectorOverlayMod.java     # main 入口（无 MindustryX 兼容）
|       |   |   |-- BetterProjectorOverlayModX.java    # mainX 入口（MindustryX 标记）
|       |   |   |-- GithubUpdateCheck.java             # 更新检查
|       |   |   \-- features/
|       |   |       \-- BetterProjectorOverlayFeature.java
|       |   \-- mdtxcompat/                            # MindustryX 桥接层
|       |       |-- LegacyMindustryXGuard.java         # 拒绝 B439 之前的旧版 MindustryX
|       |       |-- MarkerBridge.java + MindustryXMarkerBridge/NoopMarkerBridge
|       |       |-- OverlayUiBridge.java + MindustryXOverlayUiBridge/NoopOverlayUiBridge
|       |       \-- SchematicShareBridge.java + MindustryXSchematicShareBridge/NoopSchematicShareBridge
|       \-- resources/
|           \-- bundles/
|               |-- bundle.properties
|               \-- bundle_zh_CN.properties
|-- .gitignore
|-- AGENTS.md
|-- CHANGELOG.md
|-- README.md
|-- build.gradle
|-- gradlew / gradlew.bat / gradle/
|-- mod.hjson
|-- mod.json
|-- settings.gradle
|-- dist/                           # 构建产物：BetterProjectorOverlay.jar / .zip
\-- build/                          # Gradle 中间产物
```

## 架构说明
- **双入口**：`mod.json`/`mod.hjson` 同时声明 `main`（BetterProjectorOverlayMod，无 MindustryX 时地图标记为空实现）与 `mainX`（BetterProjectorOverlayModX，注入 MindustryXMarkerBridge）。两者共享 `features/BetterProjectorOverlayFeature` 逻辑。
- **mdtxcompat 桥接**：所有对 MindustryX 的调用都必须经 `mdtxcompat` 下接口（MarkerBridge 等）转发，避免源码直接依赖 MindustryX 类；`LegacyMindustryXGuard` 会在检测到早于 `2026.04.03.B439` 的 MindustryX 时抛出异常阻止加载。
- **更新检查**：`GithubUpdateCheck` 仅在请求成功后才记录时间戳（节流 6 小时），失败会回退到 raw mod.json 对比；仓库为 `DeterMination-Wind/BetterProjectorOverlay`。
- 用户可见文案一律走 `bundles/` 资源文件，不在代码中硬编码 UI 文案。

## 维护约束
- 源码以 **Java 17** 为准（build.gradle `release 17`），不要降级到 Java 8。
- 构建使用 Gradle Wrapper（`./gradlew`）；`deploy` 输出合并产物 `BetterProjectorOverlay.jar/.zip`（桌面+安卓合一，旧分离产物任务已废弃）。
- 改动 `version` 时需同步 `mod.json`、`mod.hjson`、`build.gradle` 三处；发布产物名中不带头 `v`。
- 若新增/删除源码文件或任务，请同步更新本文件树与 README 的构建说明。

命令操作请使用 PowerShell 7（`pwsh`）。
