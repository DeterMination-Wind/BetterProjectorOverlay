# Detail

## 本层职责
`src/` 是源码总入口。它承载的是“手写实现”的全部核心内容，与 `.gradle/`、`build/`、`dist/` 这种生成目录相对。

## 当前内容
本层只有 `main/`，没有 `test/`、`androidTest/` 或额外 source set，说明当前工程聚焦单一主实现，没有配套单元测试树。

## 实现方式
Gradle 默认会把 `src/main/java` 当成 Java 源集，把 `src/main/resources` 当成资源源集。这个仓库沿用标准布局，因此不需要在 `build.gradle` 里额外重写 sourceSets。这样做的好处是构建脚本保持简洁，IDE 与 Gradle 的约定天然一致。

## 与其他层级的关系
- 向下分成 `main/java` 和 `main/resources` 两条线，一条产出 class，一条产出 bundle 资源。
- 向上被根目录的 Gradle 任务消费。
- 向下游 `build/classes`、`build/resources`、`build/release-stage` 提供所有原始输入。
