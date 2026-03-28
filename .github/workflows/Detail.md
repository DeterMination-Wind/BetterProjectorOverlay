# Detail

## 本层职责
`.github/workflows/` 是自动发布实现层。这里的文件直接控制 tag 发布或手动触发时，GitHub 服务器怎样检出代码、安装环境、执行构建并创建 Release。

## 当前内容
本层只有 `release.yml` 一个工作流文件，因此职责很集中，没有拆分成测试、静态检查、构建多个独立流水线。

## 实现方式
`release.yml` 的执行链路很清晰：
- 触发条件有两种：`workflow_dispatch` 手动触发，或推送匹配 `v*` 的 tag。
- 环境是 `ubuntu-latest`，说明发布默认在 Linux 上完成，而不是依赖本地 Windows 开发环境。
- 先后安装 `temurin` Java 17、Gradle、Android SDK、`platforms;android-34` 和 `build-tools;34.0.0`。
- 构建阶段先删除旧 `dist/`，再优先用 `./gradlew`，否则回退到系统 `gradle`，执行 `clean deploy`。
- 只有在 tag 触发时才真正创建 GitHub Release，并把 `dist/` 目录下的 jar/zip 文件全部上传。

## 设计含义
这里明显和 `build.gradle` 的 `deploy` 任务强绑定。工作流自己不描述如何打包 Mindustry 模组，只负责准备环境并调用仓库内部既有任务，因此构建知识集中在 Gradle 脚本，CI 只做编排。这种设计减少了“本地能打、CI 不能打”的配置分叉。

## 与其他层级的关系
- 上游依赖仓库根目录中的 `build.gradle`、`settings.gradle` 和 `mod.json`。
- 下游产物是 `dist/` 内的最终分发包。
- 与 `src/` 没有直接调用关系，但工作流构建结果完全由 `src/` 内容决定。
