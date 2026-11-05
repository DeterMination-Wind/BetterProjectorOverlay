# BetterProjectorOverlay

> [!NOTE]
> 若有反馈，请发送反馈到bugsoc@qq.com / If you have any feedback, please send it to bugsoc@qq.com

## 中文

> 在放下超速投影前，就看清它会带来什么电力影响和冲突。

BetterProjectorOverlay 是一个 Mindustry 客户端预判工具。它帮助你在放置超速投影或超速穹顶时提前发现电网压力和覆盖冲突，减少“放下之后才发现供电不够”或需要返工的情况。

它只提供本地提示，不改变投影、穹顶或电网规则。模组适合大型工厂和多人服务器，服务器无需安装。

### 兼容性与安装

需要 Mindustry v154 或更高版本。下载 Release 中的 BetterProjectorOverlay.zip 或 BetterProjectorOverlay.jar，放入 Mindustry 的 mods 目录并重启游戏。

原版客户端可以使用核心提示。地图标记功能需要 MindustryX 2026.04.03 B439 或更高版本；没有 MindustryX 时会自动降级。

### 构建

~~~powershell
.\gradlew.bat deploy
~~~

需要 JDK 17；打包 Android 版本还需要本机 Android SDK。

## English

> See the power impact and conflicts before placing an overdrive projector.

BetterProjectorOverlay is a Mindustry client-side preview tool. It helps you notice power pressure and projector or dome overlap before placement, reducing the cases where a placement has to be undone after it destabilizes a grid.

It only provides local guidance and does not change projector, dome, or power-network rules. It is useful in large factories and multiplayer servers without requiring a server installation.

### Compatibility and install

Mindustry v154 or newer is required. Download BetterProjectorOverlay.zip or BetterProjectorOverlay.jar from Releases, put it in Mindustry's mods directory, and restart the game.

Core previews work on the vanilla client. Map-marker integration requires MindustryX 2026.04.03 B439 or newer; without it, the mod falls back automatically.

### Build

~~~powershell
.\gradlew.bat deploy
~~~

JDK 17 is required. Android packaging also requires a local Android SDK.
