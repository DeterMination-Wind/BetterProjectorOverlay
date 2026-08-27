# BetterProjectorOverlay 文档

BetterProjectorOverlay（下文简称 BPO）的分类文档。文档以中文为主，功能名保留英文本名，便于与代码和设置界面对照。

## 从哪里开始

| 你是 | 从这里开始 |
| --- | --- |
| 玩家 | [项目主页](../README.md) |
| 想了解 BPO 怎么实现的人 | [架构总览](architecture.md) |
| 想改 BPO 代码 | [开发指南](development.md) 与[架构总览](architecture.md) |
| 准备发版 | [版本与发布](release.md) |
| 改动后要验证 | [测试指南](testing.md) |
| 遇到不认识的词 | [术语表](glossary.md) |

## 文档地图

```text
docs/
|-- README.md         本页：文档导航
|-- architecture.md   架构总览：双入口、预判/扫描数据流、设置系统、MindustryX 桥接
|-- development.md    开发指南：环境、构建命令、产物去向、调试建议
|-- release.md        版本与发布：版本号同步、打包任务链、CI、Release 资产安全
|-- testing.md        测试指南：按功能的手测清单
`-- glossary.md       术语表
```

## 相关文件

- [README.md](../README.md)：项目主页（中英双语简介、安装与兼容性说明）。
- [AGENTS.md](../AGENTS.md)：仓库维护约束（文件结构、架构说明、维护约束）。
- [CHANGELOG.md](../CHANGELOG.md)：逐版本变更记录。

## 维护约定

- 本仓库没有自动化测试，手测清单是主要验证手段；改动后按 [testing.md](testing.md) 逐项过。
- 用户可见文案改动必须同步 `src/main/resources/bundles/` 下的三份文件：`bundle.properties`、`bundle_zh_CN.properties`、`bundle_zh_TW.properties`。
- 新增/删除源码文件或 gradle 任务时，同步更新 [AGENTS.md](../AGENTS.md) 的文件树与 [architecture.md](architecture.md) 的目录速查。
- `BetterProjectorOverlayModX.java`、`mdtxcompat/`、`mod.hjson` 与 Gradle Wrapper 属于进行中的 MindustryX 增强工作，目前尚未提交；文档按工作区真实状态编写，详见 [architecture.md](architecture.md)。
