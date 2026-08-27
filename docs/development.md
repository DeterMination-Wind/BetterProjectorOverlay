# 开发指南

环境、日常构建命令与调试建议。仓库级约束（文件结构、架构说明、维护约束）在根目录 [AGENTS.md](../AGENTS.md)，两者冲突时以 AGENTS.md 为准。

## 环境

- JDK 17（`build.gradle` 设 `options.release.set(17)`，CI 同样用 Temurin 17）。
- Gradle Wrapper 已入库（Gradle 8.14.3），直接用 `.\gradlew.bat`（Windows）/ `./gradlew`。
- Mindustry 编译依赖：`compileOnly "com.github.Anuken.MindustryJitpack:core:v154.3"`（JitPack），可用 `-PmindustryVersion=...` 覆盖；`minGameVersion` 为 154。
- MindustryX 编译类路径（可选）：`../MindustryX-main/work/core/build/classes/java/main` 与 `.../kotlin/main`，目录存在才加入 `compileOnly`。要编译 `mdtxcompat` 的 `MindustryX*` 实现，需要 MindustryX 工作区先有编译产物。
- 安卓打包需要 D8，探测顺序：`D8_PATH` 环境变量 → `ANDROID_SDK_ROOT` / `ANDROID_HOME` 下的 `build-tools`（取最高版本）→ 工作区根的 `commandlinetools-win-*` 目录。都没有时 `dexAndroid` 直接失败。
- Windows 下命令请用 PowerShell 7（`pwsh`）。

## 常用命令

```powershell
# 完整合并产物（桌面+安卓合一 jar/zip），日常验证首选
.\gradlew.bat clean deploy

# 只编译检查
.\gradlew.bat compileJava

# 单独出某类产物
.\gradlew.bat jarMerged      # BetterProjectorOverlay.jar（含 classes.dex）
.\gradlew.bat zipMerged      # BetterProjectorOverlay.zip（与合并 jar 同内容）
.\gradlew.bat jarDesktop     # 桌面 jar（无 dex，中间产物）
.\gradlew.bat jarAndroid     # 安卓 jar（含 dex，中间产物）
.\gradlew.bat dexAndroid     # 只跑 D8
```

仓库没有注册任何自动化测试任务（`gradlew test` 空跑通过）；验证靠 [testing.md](testing.md) 的手测清单。

## 产物去向

`deploy` = `jarMerged` + `zipMerged`，各任务完成后自动复制（无需手动拷贝）：

| 任务 | 产物 | 自动复制到 |
| --- | --- | --- |
| `jarMerged` | `build/libs/BetterProjectorOverlay.jar`（classes + `classes.dex` + mod 描述） | `dist/BetterProjectorOverlay.jar`、`../构建/betterProjectorOverlay/BetterProjectorOverlay-<版本>.jar` |
| `zipMerged` | `build/libs/BetterProjectorOverlay.zip`（与合并 jar 同内容） | `dist/BetterProjectorOverlay.zip`、`../构建/betterProjectorOverlay/BetterProjectorOverlay-<版本>.zip` |
| `jar`（旧桌面 zip） | `build/libs/betterProjectorOverlay.zip` | `../构建/betterProjectorOverlay/betterProjectorOverlay-<版本>.zip` |
| `jarDesktop` | `build/libs/betterProjectorOverlay.jar` | `../构建/betterProjectorOverlay/betterProjectorOverlay-<版本>.jar` |
| `jarAndroid` | `build/libs/betterProjectorOverlay-android.jar` | `../构建/betterProjectorOverlay/betterProjectorOverlay-<版本>-android.jar` |

只有合并产物（前两行）可分发；分离产物是中间产物（小写开头命名），不要上传 Release。详见 [release.md](release.md)。

## 代码风格要点

- 源码 UTF-8；标识符 ASCII、常规 Java 命名（`camelCase` / `PascalCase`）。
- 业务逻辑集中在静态类 `BetterProjectorOverlayFeature`，入口类只做装配；新增功能默认沿用这一分层。
- 设置键前缀 `bpo-`，bundle 键前缀 `bpo.` / `setting.bpo-`；新文案三份 bundle 同步加。
- 对 MindustryX 的任何新调用先进 `mdtxcompat` 接口，不在功能代码里直接 import `mindustryX.*`。
- 性能敏感路径沿用现有节流约定（见 [architecture.md](architecture.md) 设计约束）。

## 调试建议

- 原版客户端先冒烟：手持超速投影看预判圈与文字；放下穹顶罩住普通投影看标记/播报。
- MindustryX 路径单独验证：确认地图标记出现。日志出现 `MindustryX marker call failed` 说明标记调用抛过异常并已自动降级为 UNSUPPORTED。
- 旧版 MindustryX 加载被 `LegacyMindustryXGuard` 阻止并给出升级提示——这是预期行为，不是崩溃 bug。
- 预判数值可疑时先查多电网求和路径（`computePlacementPreview` 的 `touchedGraphs` 聚合），再查建筑加速增量公式（`estimatePowerDeltaPerSecond`）。
