# 导入桌宠模板

本页告诉你如何把资源包导入 NeurolingsCE、导入后文件会放到哪里，以及遇到失败时先检查什么。

## 最推荐的导入方式

把 `.zip` 或 `.jar` 资源包直接拖到管理器窗口。

这是最稳妥的方式，因为运行时会同时处理：

- 压缩包结构识别
- 解压
- 模板目录创建
- 导入后列表刷新

如果管理器提供导入按钮或菜单入口，也可以使用，但优先级仍是“拖进去试一次”。

## 手动复制什么时候用

你也可以手动把解压后的模板目录放到本机模板目录里，然后重启程序或刷新列表。

但手动复制更容易踩到这些坑：

- 目录名不是以 `.mascot` 结尾
- `actions.xml` / `behaviors.xml` 放错层级
- 图片目录不完整
- XML 可解析但模板最终无法被引擎加载

所以除非你在调试模板，平时不建议把手动复制当主流程。

## 支持的常见资源包布局

运行时会尝试自动识别几类常见结构。

### 1. 标准 Shimeji-ee 结构

```text
archive.zip/
├── shimeji-ee.jar
├── conf/
│   ├── actions.xml
│   └── behaviors.xml
└── img/
    └── <MascotName>/
```

适合从传统 Shimeji-ee 来源拿到的包。

### 2. 根目录直接带 XML 和 `img/`

```text
archive.zip/
├── actions.xml
├── behaviors.xml
└── img/
```

或 `actions.xml` / `behaviors.xml` 位于 `conf/` 下。

### 3. 外层再包一层子目录

```text
archive.zip/
└── MyMascot/
    ├── conf/
    └── img/
```

这是很多二次打包资源常见的形式。

### 4. 纯图片包

```text
archive.zip/
├── shime1.png
├── shime2.png
└── ...
```

如果资源只提供标准命名的图片序列，程序可以为它补最基础的 XML，让你先导入预览。但这类模板能力通常很有限，更适合快速试图而不是正式发布。

## 导入后的模板放在哪里

| 平台 | 位置 |
|------|------|
| Windows | `%LOCALAPPDATA%\NeurolingsCE\mascots\` |
| Linux | `~/.local/share/NeurolingsCE/mascots/` |
| macOS | `~/Library/Application Support/NeurolingsCE/mascots/` |

每个已安装模板通常会占一个独立目录，目录名以 `.mascot` 结尾。

## 模板至少需要什么

最常见的完整模板至少包含：

- `actions.xml`
- `behaviors.xml`
- `img/`
- 至少一张可用的 `shime*.png`

如果你在制作模板，请直接阅读 [资源包制作指南](Mascot-Packs)。

## 导入成功后你应该看到什么

导入成功后，一般会出现这些现象：

- 进度或结果提示结束
- 模板列表刷新
- 新模板出现在管理器中
- 你可以立即召唤它

如果压缩包解开了，但模板没有出现在列表中，通常不是“解压失败”，而是“模板格式或 XML 通过不了运行时加载”。

## 最常见的失败原因

### 资源包结构不符合识别规则

优先检查：

- 有没有 `actions.xml` / `behaviors.xml`
- 有没有 `img/`
- 目录层级是不是多包了一层甚至多层

### 模板目录名不规范

程序期望模板目录以 `.mascot` 结尾。手动复制时尤其容易漏掉。

### XML 语法错误

常见情况：

- 编码不正确
- 特殊字符未转义
- 行为名和动作名对不上

### 纯图片包不完整

如果你依赖自动补全的基础模板，图片序列不完整时很容易失败。

## 排查顺序建议

1. 先确认压缩包里是否真的有 XML 和图片目录。
2. 再确认导入后模板是否被解压到了本机模板目录。
3. 如果目录已经存在但列表里没有，优先怀疑 XML 或模板命名问题。
4. 如果你是开发者，继续看运行时日志与 `ManagerImportWorkflow` 相关代码。

## 和 CLI 的关系

当前 CLI 主要负责模板管理与运行时控制。

- `NeurolingsCE-cli --mascot list`
- `NeurolingsCE-cli --mascot add ZIP`
- `NeurolingsCE-cli --mascot remove MASCOT`

也就是说，导入模板不一定非要通过 GUI 完成。如果你在写自动化，CLI 往往更合适。具体命令格式见 [HTTP API 与 CLI](HTTP-API)。

## 下一步阅读

- [快速开始](Getting-Started)
- [资源包制作指南](Mascot-Packs)
- [HTTP API 与 CLI](HTTP-API)
