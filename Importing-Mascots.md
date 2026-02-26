# 导入看板娘资源包 / Importing Mascot Packs

本页面介绍如何将看板娘资源包导入 NeurolingsCE，包括支持的导入方式、压缩包格式要求和常见问题排查。

> This page explains how to import mascot packs into NeurolingsCE, including supported import methods, archive format requirements, and troubleshooting.

---

## 导入方式 / How to Import

### 方式一：拖放导入（推荐）/ Drag & Drop (Recommended)

将 `.zip` 或 `.jar` 压缩包**直接拖到管理器窗口**中即可自动导入。支持同时拖入多个文件。

> Drag and drop `.zip` or `.jar` archive files directly onto the manager window. Multiple files can be imported at once.

### 方式二：菜单导入 / File Menu

1. 点击菜单栏 **File → Import shimeji...**
2. 在弹出的文件选择对话框中，选择一个或多个压缩包
3. 等待导入完成

> 1. Click **File → Import shimeji...** in the menu bar
> 2. Select one or more archive files in the file picker
> 3. Wait for the import to finish

### 方式三：手动复制 / Manual Copy

将解压好的 `.mascot` 文件夹直接放入资源包存储目录（见下文），然后重启程序。

> Place the extracted `.mascot` folder directly into the mascots storage directory (see below), then restart the application.

⚠️ **注意 / Note**: 手动复制可能出现问题，建议优先使用拖放或菜单导入。程序会在 mascots 目录中写入 README.txt 提示此信息。

---

## 导入过程 / Import Process

导入时，程序会显示一个进度对话框（"Importing shimeji..."），完成后弹出结果提示：

| 结果 | 提示内容 |
|------|----------|
| 成功 | "Imported N mascot(s)." |
| 失败 | "Could not import any mascots from the specified archive(s)." |

导入成功后，看板娘列表会自动刷新，新导入的看板娘会立即出现在列表中。

---

## 支持的压缩包格式 / Supported Archive Formats

NeurolingsCE 的导入工具会**自动检测**压缩包内部结构，按优先级依次尝试以下四种布局：

### 布局一：Shimeji-EE 标准格式

```
archive.zip/
├── shimeji-ee.jar
├── conf/
│   ├── actions.xml
│   └── behaviors.xml
└── img/
    ├── MascotA/
    │   ├── shime1.png
    │   └── ...
    └── MascotB/
        ├── shime1.png
        └── ...
```

- 通过检测 `shimeji-ee.jar` 识别此格式
- 支持在一个压缩包中包含**多个看板娘**（img/ 下的每个子文件夹是一个独立的看板娘）
- 每个子文件夹可以有自己的 `conf/` 目录，也可以共用根级 `conf/`
- 从 Shimeji-ee 官方或 [Kilkakon](https://kilkakon.com/shimeji/) 下载的资源包通常是此格式

### 布局二：根目录格式

```
archive.zip/
├── actions.xml          ← 或放在 conf/ 下
├── behaviors.xml        ← 或放在 conf/ 下
├── img/
│   ├── shime1.png
│   └── ...
└── sound/               ← 可选
    └── *.wav
```

- `actions.xml` 和 `behaviors.xml` 在压缩包根目录（或 `conf/` 子目录中）
- 图片在 `img/` 文件夹中
- 也支持 XML 候选文件名：`action.xml`、`behavior.xml`、`動作.xml`、`行動.xml`

### 布局三：子目录格式

```
archive.zip/
└── MyMascot/
    ├── conf/
    │   ├── actions.xml
    │   └── behaviors.xml
    └── img/
        ├── shime1.png
        └── ...
```

- 看板娘的名称取自子目录名（上例中为 "MyMascot"）
- 适用于在根目录下多一层包装的情况

### 布局四：纯图片格式

```
archive.zip/
├── shime1.png
├── shime2.png
├── ...
└── shime46.png
```

- 仅包含 `shime1.png` 到 `shime46.png`（共 46 张），**不得包含** `shime47.png`
- 程序会自动生成基础的 `actions.xml` 和 `behaviors.xml`
- 生成的看板娘仅有站立、行走、坠落、拖拽等基本动作
- 适合快速预览精灵图，后续可手动完善 XML 配置

> **提示 / Tip**: 压缩包的文件扩展名不影响导入。只要文件内部是有效的 ZIP 格式即可（`.zip`、`.jar` 等均可）。

---

## 存储位置 / Storage Location

导入的资源包会被解压到以下目录：

| 平台 | 路径 |
|------|------|
| Windows | `%LOCALAPPDATA%\NeurolingsCE\mascots\` |
| Linux | `~/.local/share/NeurolingsCE/mascots/` |
| macOS | `~/Library/Application Support/NeurolingsCE/mascots/` |

每个看板娘占一个子文件夹，命名为 `<名称>.mascot`。看板娘的显示名称取自文件夹名（去掉 `.mascot` 后缀）。

> 可通过菜单 **File → Show shimeji folder** 直接打开资源包存储目录。

---

## 导入后验证 / Post-Import Validation

导入完成后，程序会自动加载新资源包并验证：

1. **文件夹名检查** — 文件夹名必须以 `.mascot` 结尾
2. **XML 解析** — `actions.xml` 和 `behaviors.xml` 必须是合法的 XML 格式
3. **行为引擎加载** — libshijima 引擎会解析 XML 中定义的动作和行为

如果验证失败，看板娘**不会出现在列表中**。可以在控制台日志中查看具体错误信息。

---

## 常见问题 / Troubleshooting

### 导入后提示 "Could not import any mascots"

**原因**：压缩包内部结构不符合上述四种布局中的任何一种。

**解决方法**：
- 检查压缩包内部是否包含 `actions.xml`（或 `conf/actions.xml`）和 `img/` 文件夹
- 确保图片数量至少为 2 张
- 如果是纯图片包，确保包含完整的 `shime1.png` 到 `shime46.png`，且不包含 `shime47.png`

### 导入成功但看板娘不显示在列表中

**原因**：文件提取成功但 XML 解析失败。

**解决方法**：
- 打开资源包目录，检查 `actions.xml` 和 `behaviors.xml` 是否存在且格式正确
- 确认 XML 文件使用 UTF-8 编码
- 检查 XML 中是否有未转义的特殊字符（如 `<` 应写为 `&lt;`）

### 控制台错误信息参考 / Console Error Reference

| 错误信息 | 含义 |
|----------|------|
| `failed to open ZIP: <path>` | 压缩包无法打开（文件损坏或格式不是 ZIP） |
| `no mascots found in <path>` | 压缩包中未找到符合条件的看板娘资源 |
| `shimeji-ee.jar found but no img/ folder` | 检测到 Shimeji-EE 格式但缺少 img 目录 |
| `failed to create dir <dir>` | 无法创建目标目录（权限问题） |
| `failed to extract index <N> to <path>` | 解压单个文件失败 |
| `couldn't load mascot: <name>` | 资源包已提取但加载失败（XML 错误） |
| `Mascot folder name must end with .mascot` | 文件夹命名不符合要求 |

---

## 相关页面 / Related Pages

- [快速开始 / Getting Started](Getting-Started) — 下载安装与首次使用
- [资源包制作指南 / Pack Creation Guide](Mascot-Packs) — 自制看板娘资源包的完整教程
- [HTTP API](HTTP-API) — 通过 REST API 控制看板娘（注：HTTP API 不支持导入操作）
