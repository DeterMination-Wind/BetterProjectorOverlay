# Detail

## 本层职责
这个包层是模组的核心控制层。它负责两件最上层的事情：把功能挂进 Mindustry 生命周期，以及在客户端启动后检查 GitHub 是否有新版本。

## 当前内容
- `BetterProjectorOverlayMod.java`：模组主类，继承 `mindustry.mod.Mod`。
- `GithubUpdateCheck.java`：独立的更新检查工具类。
- 子包 `features/`：具体功能实现层，放置预判和冲突扫描都在这里。

## 实现方式
`BetterProjectorOverlayMod` 的 `init()` 是整个 Java 层最重要的入口。它先调用 `BetterProjectorOverlayFeature.init()` 进行功能注册，然后监听 `ClientLoadEvent`，只在第一次客户端完成加载时添加设置项、应用更新检查默认值，并触发一次更新检查。`settingsAdded` 静态布尔值是幂等保护，防止重复注册设置页。

`GithubUpdateCheck` 则把网络逻辑完全隔离出来。它先查 GitHub Releases API 的 `releases/latest`，失败时回退到读取仓库原始 `mod.json`；检查频率限制为 6 小时一次；版本比较不依赖字符串字典序，而是用正则提取数字片段逐段比较；如果用户关闭弹窗，只显示 toast；如果用户点击 Ignore，会把忽略版本写入设置。

## 设计特点
这一层非常像“应用服务层”：不直接做地图扫描细节，也不直接做文本资源存储，而是负责把功能模块串起来，并和外部平台接口打交道。这样 `features/` 可以专心处理游戏逻辑，入口类保持薄。

## 与其他层级的关系
- 向上被 `mod.json` 的 `main` 字段引用。
- 向下依赖 `features/BetterProjectorOverlayFeature.java` 完成实际功能。
- 与 `src/main/resources/bundles/` 协作，更新检查界面和功能提示都通过 `Core.bundle` 读取文本。
- 编译后对应到 `build/classes/java/main/betterprojectoroverlay/`，并进一步进入 `build/release-stage/betterprojectoroverlay/` 与最终分发包。
