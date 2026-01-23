# DiagonAlley

通用工具插件市场 - 各种实用工具和技能集合

## 简介

DiagonAlley 是一个 Claude Code 插件市场，提供各种实用的插件、技能和工具。用户可以从这里安装插件来扩展 Claude Code 的功能。

## 安装市场

将此市场添加到你的 Claude Code：

```bash
/plugin marketplace add <your-github-username>/plugins
```

## 可用插件

| 插件名称 | 描述 | 版本 |
|---------|------|------|
| example-toolkit | 示例工具包 - 演示插件结构的模板 | 1.0.0 |

## 安装插件

安装市场后，可以安装其中的插件：

```bash
/plugin install example-toolkit
```

## 目录结构

```
plugins/                           # 仓库根目录
├── .claude-plugin/
│   └── marketplace.json           # 市场索引文件
├── plugins/                       # 所有插件存放目录
│   └── example-toolkit/           # 示例插件
│       ├── .claude-plugin/
│       │   └── plugin.json        # 插件元数据
│       ├── skills/                # 技能文件
│       ├── commands/              # 命令文件
│       └── agents/                # 代理文件
└── README.md                      # 本文档
```

## 开发指南

### 创建新插件

1. 在 `plugins/` 目录下创建新文件夹：

```bash
mkdir -p plugins/my-plugin/.claude-plugin
mkdir -p plugins/my-plugin/skills
mkdir -p plugins/my-plugin/commands
mkdir -p plugins/my-plugin/agents
```

2. 创建插件元数据 `plugins/my-plugin/.claude-plugin/plugin.json`：

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "我的自定义插件",
  "skills": ["skills/"],
  "commands": ["commands/"],
  "agents": ["agents/"]
}
```

3. 在市场索引中注册插件，编辑 `.claude-plugin/marketplace.json`：

```json
{
  "name": "DiagonAlley",
  "description": "通用工具插件市场 - 各种实用工具和技能集合",
  "plugins": [
    {
      "id": "example-toolkit",
      "path": "plugins/example-toolkit"
    },
    {
      "id": "my-plugin",
      "path": "plugins/my-plugin"
    }
  ]
}
```

### 技能文件格式

技能文件使用 Markdown 格式，包含 YAML frontmatter：

```markdown
---
description: 技能的简短描述
---

# 技能名称

技能的详细说明和使用方法...
```

### 命令文件格式

命令文件定义可调用的斜杠命令：

```markdown
---
description: 命令的简短描述
arguments:
  - name: arg1
    description: 参数说明
    required: false
---

# /command-name 命令

命令的详细说明...
```

### 代理文件格式

代理文件定义子代理：

```markdown
---
description: 代理的简短描述
tools:
  - Read
  - Glob
  - Grep
---

# 代理名称

代理的职责和工作流程说明...
```

## 示例插件

`example-toolkit` 插件提供了完整的示例，包含：

- **skills/hello.md** - 示例技能文件
- **commands/greet.md** - 示例命令文件
- **agents/helper.md** - 示例代理文件

参考这些文件来创建你自己的插件组件。

## 贡献

欢迎贡献新插件！请确保：

1. 插件遵循上述目录结构
2. 包含完整的 plugin.json 元数据
3. 在 marketplace.json 中注册插件
4. 提供清晰的文档说明

## 许可证

MIT License
