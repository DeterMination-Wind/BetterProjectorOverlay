# Detail

## 本层职责
`src/main/java/` 是全部 Java 源码的起点。这里决定了模组启动时注册哪些事件、如何扫描建筑、怎样计算预判、如何与 MindustryX 和 GitHub 交互。

## 当前内容
本层只有一个包目录 `betterprojectoroverlay/`，说明项目没有拆成多模块或多顶级包，代码组织偏紧凑。

## 实现方式
Gradle 的 `compileJava` 任务会把这里的 `.java` 编译为 `build/classes/java/main` 下的 `.class`。由于 `build.gradle` 强制了 `sourceCompatibility`、`targetCompatibility` 和 JDK 9+ 时的 `--release 8`，所以这里所有实现都受 Java 8 语法与字节码约束。

## 与其他层级的关系
- 父层 `src/main/` 负责把它与资源源集并列。
- 子层 `betterprojectoroverlay/` 是真正的命名空间入口。
- 下游镜像目录是 `build/classes/java/main/`。
