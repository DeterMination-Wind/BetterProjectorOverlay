# 版本与发布

BetterProjectorOverlay 的发版规则与产物链。原则：**版本号与构建都在本地完成，CI 只在 tag 推送后把 `dist/` 产物发成 GitHub Release**。

## 版本号体系

- 版本号是三段式字符串（当前 `1.4.0`），**不带 `v` 前缀**，需要同步三处：`mod.json`、`mod.hjson`、`build.gradle` 的 `version`。
- git tag 带 `v` 前缀（如 `v1.4.0`）；发布产物文件名不带 `v`（如 `BetterProjectorOverlay-1.4.0.jar`）。
- `minGameVersion` 为 154；更新检查（`GithubUpdateCheck`）按数字段比较版本，会剥掉历史 `v` 前缀。

## 发布前本地必做步骤

1. **更新版本号**：手改 `mod.json` / `mod.hjson` / `build.gradle` 三处并核对一致。
2. **本地完整构建**：
   ```powershell
   .\gradlew.bat clean deploy
   ```
   安卓打包需要可用 D8（`ANDROID_SDK_ROOT` / `ANDROID_HOME` 或 `D8_PATH`），探测顺序见 [development.md](development.md)。
3. **拷贝并核实产物**：
   - `dist/BetterProjectorOverlay.jar` 与 `dist/BetterProjectorOverlay.zip` 都存在、大小合理。
   - 合并 jar 内含 `mod.json`、桌面主类与 `classes.dex`。
   - `../构建/betterProjectorOverlay/` 会同时出现带版本号的副本，可作核对参考。

## 打包任务链

`deploy` 背后的链路：

```text
classes ──► d8InputJar ──► dexAndroid ──► jarMerged ──► zipMerged ──► dist/ + 构建/
             (classes+      (d8 --min-api    (classes+      (同内容 zip)
              resources,     14 --release,   classes.dex+
              无副作用)       android.jar +   mod.json/
                             classpath)      mod.hjson)
```

要点：

- `dexAndroid` 用 `--min-api 14 --release` 出 `classes.dex`，并把 `android.jar` 与编译类路径交给 D8。
- `jarMerged` 从项目根目录直接打进 `mod.json` 与 `mod.hjson`，是唯一安装形态的来源。
- 旧 `jar` / `jarDesktop` / `jarAndroid` 任务仍保留用于本地对照，其产物是中间产物，不进 Release。

## CI（`.github/workflows/release.yml`）

触发：推送 `v*` tag 或手动 dispatch。流程：

1. Temurin 17 + Gradle + Android SDK（`build-tools;34.0.0`）。
2. `--no-daemon clean deploy` 重建 `dist/`。
3. `softprops/action-gh-release` 上传 `dist/*.jar` 与 `dist/*.zip`，自动生成 Release notes。

## Release 资产安全规则

Mindustry 游戏内安装器会取 Release API 返回的**第一个 `.jar`**，且不按操作系统挑资产。因此：

- 一个 Release 有且只有 `dist/` 里那一个 `.jar`（合并包），加一个同名 `.zip`。
- 严禁把 `betterProjectorOverlay-android.jar`、桌面中间 jar 或 D8 输入 jar 传上 Release。
- 发布后用 API 复查：
  ```bash
  gh release view <tag> --json assets
  ```
  发现多余 `.jar` 立即删除。
