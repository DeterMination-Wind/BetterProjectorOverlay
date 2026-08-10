# BetterProjectorOverlay

一个专注于 **超速投影冲突提示** 的 Mindustry 客户端模组。  
This is a client-side Mindustry mod focused on **overdrive conflict detection**.

当前版本 **v1.4.0**（minGameVersion 154）。

## 中文说明

### 功能
- 手持 `超速投影` / `超速穹顶` 时，自动预判鼠标落点放置后电网会偏向正电还是负电，并在地面渲染范围圈与正负电提示文字。
- 当 `超速投影` 落在 `超速穹顶`（以及加布/模组超速投影）范围内时，在地图上打标提示冲突。
- 提供聊天栏通知开关：触发标记时发送 `<BPO><应拆除超速>(x,y)`，同坐标只播报一次。
- 内置中英文本适配。

### 设置
模组会在设置界面添加 **Better Projector Overlay** 分类，可配置：
- 模组总开关 / 放置预判开关 / 地图标记开关 / 聊天提醒开关
- 冲突扫描间隔（1–30 秒）
- 预判文字大小（60–260%）、文字不透明度（20–100%）
- 更新检查开关、更新提示弹窗开关（检测 GitHub 新版本，默认每 6 小时一次）

### MindustryX 兼容（双入口）
- 模组内置 `main`（无 MindustryX 时的兼容入口，地图标记降级为不生效）与 `mainX`（完整接入 MindustryX 地图标记）两个入口。
- 要使用地图标记功能，需安装 MindustryX **2026.04.03 B439 或更高版本**；更旧的 MindustryX 会被模组拒绝加载并提示升级。

### 安装
- 从 Releases 下载产物（已合并桌面 + 安卓，无需区分平台）：
  - `BetterProjectorOverlay.zip`
  - `BetterProjectorOverlay.jar`
- 放入 Mindustry 的 `mods` 目录并重启。带版本号的对应文件（`BetterProjectorOverlay-<version>.jar/.zip`）可在发布备注中获取。

### 开发构建
```bash
./gradlew deploy
```
- 需要 JDK 17；安卓 `classes.dex` 打包需要本机 Android SDK（`ANDROID_SDK_ROOT`/`ANDROID_HOME` 或 `D8_PATH`）。
- 产物输出到 `dist/`（`BetterProjectorOverlay.jar`、`BetterProjectorOverlay.zip`）以及工作区上级 `构建/betterProjectorOverlay/`（带版本号）。

## English

### Features
- While holding `Overdrive Projector` / `Overdrive Dome`, it predicts whether the hovered placement tends to make affected power grids positive or negative, drawing the range circle and balance text in the world.
- When an `Overdrive Projector` is inside an `Overdrive Dome` (and modded/gaobu-style overdrive source) range, it marks the projector on the map.
- Adds a chat-toggle alert: `<BPO><Need remove overdrive>(x,y)` is sent once per coordinate.
- Includes Chinese/English localization.

### Settings
A **Better Projector Overlay** category is added to the settings menu:
- Master toggle / placement preview toggle / map marker toggle / chat alert toggle
- Conflict scan interval (1–30 s)
- Preview text size (60–260%) and opacity (20–100%)
- Update check toggle and update dialog toggle (checks GitHub every 6 hours by default)

### MindustryX compatibility (dual entry)
- The mod ships a `main` entry (compatible without MindustryX; map markers degrade to no-op) and a `mainX` entry (full MindustryX map-marker integration).
- Map markers require MindustryX **2026.04.03 B439 or newer**; older MindustryX builds are rejected with an upgrade notice.

### Install
- Download one of these merged (desktop + Android) artifacts from Releases:
  - `BetterProjectorOverlay.zip`
  - `BetterProjectorOverlay.jar`
- Put it into your Mindustry `mods` folder and restart the game. Versioned copies (`BetterProjectorOverlay-<version>.jar/.zip`) are available from release assets.

### Build
```bash
./gradlew deploy
```
- Requires JDK 17; Android `classes.dex` packaging needs a local Android SDK (`ANDROID_SDK_ROOT`/`ANDROID_HOME` or `D8_PATH`).
- Outputs go to `dist/` (`BetterProjectorOverlay.jar`, `BetterProjectorOverlay.zip`) and to the workspace `构建/betterProjectorOverlay/` folder (versioned).
