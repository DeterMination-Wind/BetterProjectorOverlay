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

## 文档索引
- 分类文档在 `docs/`，入口 [docs/README.md](docs/README.md)：
  - [architecture.md](docs/architecture.md)：双入口、预判/扫描数据流、设置系统、MindustryX 桥接。
  - [development.md](docs/development.md)：环境、构建命令、产物去向、调试建议。
  - [release.md](docs/release.md)：版本号同步、打包任务链、CI、Release 资产安全。
  - [testing.md](docs/testing.md)：按功能的手测清单。
  - [glossary.md](docs/glossary.md)：术语表。
- 新增/删除源码或任务时，同步更新 `docs/architecture.md` 的目录速查与 `docs/development.md` 的命令列表。

## Neon 聚合形态（bekBundled）
- 本模组既可独立安装，也作为子模块并入 Neon 聚合模组，靠主类的 `public static boolean bekBundled` 切换；Neon 聚合时会置 `true` 并通过 `bekBuildSettings(SettingsTable)` 接入功能设置项。
- 聚合态（`bekBundled == true`）必须跳过：自建 `ui.settings.addCategory(...)`、`GithubUpdateCheck` 启动检查与两个更新检查开关——新增任何"自建入口"逻辑时都要包 `if (!bekBundled)`。
- MindustryX 环境下 Neon 以 `BetterProjectorOverlayModX` 变体替换默认工厂（注入 `MindustryXMarkerBridge`）；改动 `main`/`mainX` 构造装配时保持两入口行为一致。

## 验证与提交规范
- 本仓库没有自动化测试；改动后按 [docs/testing.md](docs/testing.md) 手测清单验证，至少覆盖原版与 MindustryX 两类客户端。
- 改动文案时同步 `bundle.properties`、`bundle_zh_CN.properties`、`bundle_zh_TW.properties` 三份。
- 提交信息沿用现有风格（`BetterProjectorOverlay: ...` 或 conventional 前缀如 `docs:` / `perf:`），只 add 与本次改动相关的文件，禁止 `git add -A` / `git add .`。
- 工作区中未提交的进行中文件（`gradle/`、`gradlew`、`gradlew.bat`、`mod.hjson`、`BetterProjectorOverlayModX.java`、`src/main/java/mdtxcompat/`）不要随无关任务一并提交。

## 维护约束
- 源码以 **Java 17** 为准（build.gradle `release 17`），不要降级到 Java 8。
- 构建使用 Gradle Wrapper（`./gradlew`）；`deploy` 输出合并产物 `BetterProjectorOverlay.jar/.zip`（桌面+安卓合一，旧分离产物任务已废弃）。
- 改动 `version` 时需同步 `mod.json`、`mod.hjson`、`build.gradle` 三处；发布产物名中不带头 `v`。
- 若新增/删除源码文件或任务，请同步更新本文件树与 README 的构建说明。

命令操作请使用 PowerShell 7（`pwsh`）。
