# Detail

## 本层职责
仓库根目录是整个模组工程的控制面。这里同时放了三类内容：一类是面向 Gradle 的构建入口，例如 `build.gradle` 和 `settings.gradle`；一类是面向 Mindustry 的模组元数据与说明文档，例如 `mod.json`、`README.md`、`CHANGELOG.md`；另一类是目录级容器，即 `.github/`、`src/`、`.gradle/`、`build/`、`dist/`。根目录本身不承载业务逻辑实现，但决定了代码如何被编译、如何被发布、以及外部如何理解这个模组。

## 当前内容
- `build.gradle` 定义了 Java 8 兼容性、Mindustry `v154.3` 依赖、D8 查找逻辑、桌面/Android/合并包任务，以及将产物复制到 `dist/` 和工作区外“构建”目录的流程。
- `settings.gradle` 只做一件事：把根工程名固定为 `BetterProjectorOverlay`，这样 Gradle 生成的任务名和默认产物名有稳定前缀。
- `mod.json` 是 Mindustry 侧读取的模组描述文件，声明主类是 `betterprojectoroverlay.BetterProjectorOverlayMod`，版本为 `1.2.2`，最低游戏版本为 `154`。
- `README.md` 从使用者视角解释功能、安装方式和构建命令，和 `mod.json` 一起构成“对外说明层”。
- `CHANGELOG.md` 记录从 `v1.0.0` 到 `v1.1.0` 的功能演进，核心主题围绕超速预判显示链路、冲突扫描与发布流程。
- `.gitignore` 明确 `.gradle/`、`build/`、`dist/`、`out/` 属于生成物，不是源码主线。
- `AGENTS.md` 是仓库内协作约束，强调 Java 8 兼容、优先性能与可读性、文案进资源文件、命令使用 `pwsh`。

## 实现方式
这个层级通过“少量入口文件 + 多个职责目录”来驱动整个项目。Gradle 从根目录读取 `settings.gradle` 和 `build.gradle` 后，按照标准 `src/main/java`、`src/main/resources` 源集拉取源码与资源；Mindustry 在加载模组时读取 `mod.json`，再通过其中的 `main` 字段进入 Java 主类。GitHub Actions 则从 `.github/workflows/release.yml` 读取自动发布流程，调用根级 Gradle 任务 `clean deploy` 生成可发布文件。

根目录还有一个很重要的“镜像关系”：`src/` 里的源码和资源最终会在 `build/classes`、`build/resources`、`build/release-stage` 与 `dist/` 中出现不同阶段的映射版本。也就是说，根目录既是源的入口，也是产物链路的汇合点。

## 与其他层级的关系
- 向下游 `src/` 提供编译规则、资源打包规则和模组入口约定。
- 向下游 `.github/` 提供发布脚本的工作对象，即源码、版本号和 `dist/` 产物。
- 向下游 `.gradle/`、`build/`、`dist/` 提供生成依据；这些目录本身不是手写实现，而是根目录规则执行后的结果。
- 向外部 Mindustry 客户端提供 `mod.json` 这一加载契约，向开发者提供 `README.md` 与 `CHANGELOG.md` 这一认知契约。
