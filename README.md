# 拾光客户端公开构建仓库

本仓库**只包含 GitHub Actions 构建工作流**，不包含客户端源代码。客户端源代码保存在私有仓库 `ttwyce/video-parse-platform-client` 中，工作流通过仓库 Secret `CLIENT_REPO_TOKEN` 以只读方式拉取源码并构建。

## 构建内容

- **Windows x64**：`flutter build windows --release`，打包为 `shiguang-v<版本>-windows-x64.zip`
- **Android arm64-v8a**：`flutter build apk --release --split-per-abi --target-platform android-arm64`，产物为 `shiguang-v<版本>-arm64-v8a.apk`（默认只打 arm64 单架构分包）
- 构建完成后会在本仓库自动发布 GitHub Release，并提供公开下载直链，供拾光「更新配置」使用。

## 触发方式

1. 手动触发（推荐）：进入 Actions → **Build Shiguang Client (Public Build)** → Run workflow
   - `source_ref`：私有仓库分支 / 标签 / 提交 SHA，默认 `master`
   - `release_tag`：Release 标签，留空自动使用 `v<客户端版本号>`
   - `create_release`：是否发布 Release，默认 `true`
2. 推送 `v*` 标签时自动构建并发布 Release（需同时在私有客户端仓库存在同名 ref）。

## 必需 Secret

- `CLIENT_REPO_TOKEN`：仅用于拉取私有客户端仓库的 GitHub Token（需要私有仓库 `video-parse-platform-client` 的只读权限；经典 PAT 需包含 `repo` scope）。

## 注意

- 本仓库为公开仓库，**禁止提交任何客户端源代码、签名文件、密钥或内部配置**。
- 每次发布的产物版本号取自私有仓库 `client/pubspec.yaml`，下载地址在私有平台的「公告与更新」后台按 Windows / Android 分端配置。
