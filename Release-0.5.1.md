# 0.5.1 更新说明

本页记录 `0.3.3` 到 `0.5.1` 对用户、模板作者和自动化使用者最重要的变化。当前最新版本线为 `0.5.1`（2026-08-06，Alpha）。

## 0.5.1

### 新增

- **Codex Markdown 通知**：Codex companion 通知现在会渲染 Markdown，并突出显示本地文件引用，便于阅读。
- **拖放导入模板文件夹**：将模板文件夹直接拖入管理器窗口即可导入为桌宠包。

### 修复

- 修复 Codex 通知截断逻辑，确保在显示限制内保留开头上下文。
- 修复 Codex 通知生命周期与窗口推送边界问题，包括运行时关闭期间到达的通知。
- 修复 Windows 在无控制台时向 `stderr` 写日志导致的 `0xC0000409` 崩溃。
- 修复首次启动语言选择逻辑，在未配置语言时优先使用系统区域设置。

### 改进

- 加强更新清单工作流中的发布校验和生成、上传与校验流程。
- 从关于页面和 Issue 配置中移除已失效的反馈 QQ 群入口。
- 同步 0.5.1 版本元数据与各平台打包清单，并刷新仓库内置桌宠包。

## 0.5.0

- **连续摸头**：按住左键可连续触发摸头，单击只摸一次。

## 0.4.0

### 桌宠组合与生成体验

- 新增组合页，可保存和管理当前桌宠组。
- 支持恢复上次关闭前的桌宠组合。
- 双击桌宠模板可直接生成对应桌宠。

### 制作页与包处理

- 新增旧版 Shimeji 压缩包制作页：检查 zip 内容、选择候选、编辑 `info.json` 并转换为 `.mascot` 包。
- 加强桌宠包验证、图片检查和旧版解包流程，并修复重命名失败处理。

### 安全与更新机制

- 更新检查改为请求 GitHub Pages 上的静态 `latest.json` 清单，避免客户端直连 GitHub API 触发限流。
- 更新下载产物在安装前会经过 SHA-256 校验；发布 asset 名称会先清理再写入本地缓存。
- 为本地 IPC、HTTP API 与桌宠包输入增加限制和校验。

### 跨平台构建

- 新增 macOS Apple Silicon 与 Intel 的 release/debug CI 构建。
- 补充 macOS Homebrew 依赖支持，修复 macOS 打包流程。
- debug CI 构建现在会运行核心测试。

## 0.3.3

- 修复桌宠生成过程中的卡死与崩溃、双击崩溃问题。
- 修复 patpat 热点点击与长按连续触发行为。
- 修复活动窗口边缘跟随行为。
- 增强应用日志系统，为 CLI、HTTP API、本地 IPC、包导入、生成和关闭流程补充日志。

## Windows 产物命名

`0.5.1` Windows x64 常见产物：

- `NeurolingsCE_windows_x86_64_v0.5.1.zip`
- `NeurolingsCE_windows_x86_64_v0.5.1.msi`
- `NeurolingsCE_windows_x86_64_v0.5.1-setup.exe`

普通用户优先使用 `-setup.exe`；需要免安装或便携使用时使用 zip。

## 相关文档

- [导入桌宠模板](Importing-Mascots)
- [资源包制作指南](Mascot-Packs)
- [HTTP API 与 CLI](HTTP-API)
- [构建指南](Building)
- [日志与调试](Logging-and-Debugging)
- 主仓库 [CHANGELOG.md](https://github.com/qingchenyouforcc/NeurolingsCE/blob/main/CHANGELOG.md) 与 [Releases](https://github.com/qingchenyouforcc/NeurolingsCE/releases)
