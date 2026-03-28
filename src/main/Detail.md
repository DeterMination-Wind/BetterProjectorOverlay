# Detail

## 本层职责
`src/main/` 对应 Gradle 的主源集，是“会被真正打进模组包里”的内容集合。这里的任何文件，理论上都会影响最终 jar/zip。

## 当前内容
- `java/`：Java 实现，包含模组入口、更新检查、功能逻辑。
- `resources/`：资源实现，当前主要是中英文 bundle 文案。

## 实现方式
这一级不做逻辑分发，而是做“语言边界分发”：Java 负责执行逻辑，resources 负责配置型文本。这样能满足 AGENTS 里“用户可见文案优先走 bundle”的维护约束，避免源码里到处硬编码汉字和英文句子。

## 与其他层级的关系
- 父层 `src/` 只负责把它视为主源集。
- 子层 `java/` 与 `resources/` 在打包时重新汇合到 `build/release-stage` 和最终的 `jarMerged`/`zipMerged` 中。
- 对应的生成结果分别落到 `build/classes/java/main` 与 `build/resources/main`。
