# Detail

## 本层职责
`src/main/resources/` 是资源层，负责放置不会被 Java 编译器处理、但会在运行时被类路径读取的文件。当前这个模组把用户可见文案集中到了这里。

## 当前内容
本层只有 `bundles/` 子目录，没有纹理、音频、图标或额外配置文件，说明资源种类目前非常单一。

## 实现方式
Gradle 会把这里的内容原样复制到 `build/resources/main/`，随后和 class 一起被打进最终 jar/zip。Mindustry 运行时通过 `Core.bundle` 查找键值，因此只要文件路径和 bundle 命名符合约定，就能自动参与本地化。

## 与其他层级的关系
- 父层 `src/main/` 让它与 Java 源码并列。
- 子层 `bundles/` 是实际资源内容。
- 下游产物镜像是 `build/resources/main/bundles/` 与 `build/release-stage/bundles/`。
