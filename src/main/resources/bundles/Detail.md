# Detail

## 本层职责
`bundles/` 是文本本地化层。它把设置页标题、说明文字、预判结果文本、地图标记文字和聊天提示前缀都抽离成键值资源。

## 当前内容
- `bundle.properties`：默认英文文本。
- `bundle_zh_CN.properties`：简体中文文本。

## 实现方式
这里使用 Mindustry/Arc 常见的 properties bundle 方案。Java 代码通过 `Core.bundle.get(key, fallback)` 读取内容，这种写法允许在缺 key 时仍用后备文案继续运行。键名设计基本与设置 key 同名或语义对应，例如：
- `setting.bpo-enabled.name` 对应启用开关。
- `bpo.preview.positive`、`bpo.preview.negative`、`bpo.preview.none` 对应放置预判文字。
- `bpo.mark.remove` 与 `bpo.chat.remove` 分别服务地图标记和聊天播报。

从内容上看，中英文版本都覆盖了更新检查开关和提示方式，说明更新系统虽然写在 Java 包层，但用户可见部分仍被强制拉回资源层管理，符合仓库约束。

## 与其他层级的关系
- 被 `GithubUpdateCheck` 和 `BetterProjectorOverlayFeature` 在运行时读取。
- 被 `build/resources/main/bundles/` 原样复制。
- 被 `build/release-stage/bundles/` 与最终 jar/zip 打包，成为分发包的一部分。
