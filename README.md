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
| smart-dev-flow | 端到端的自动化研发流程，支持迭代循环和独立代码审查 | 2.0.0 |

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
│   ├── example-toolkit/           # 示例插件
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   ├── skills/
│   │   ├── commands/
│   │   └── agents/
│   └── smart-dev-flow/            # 研发工作流插件 v2.0
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── skills/
│       │   └── workflow.md        # 核心工作流（支持迭代循环）
│       ├── agents/
│       │   └── code-reviewer.md   # 独立代码审查代理
│       └── templates/
│           ├── DESIGN_TEMPLATE.md # 设计文档模板
│           └── PR_TEMPLATE.md     # PR 描述模板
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

## 插件详情

### example-toolkit

示例工具包，提供完整的插件结构示例：

- **skills/hello.md** - 示例技能文件
- **commands/greet.md** - 示例命令文件
- **agents/helper.md** - 示例代理文件

参考这些文件来创建你自己的插件组件。

### smart-dev-flow (v2.0)

端到端的自动化研发工作流插件，支持**迭代循环**和**独立代码审查**，确保完整实现用户需求。

#### 使用方法

```bash
# 基本用法
/feature-task "为项目实现一个基于 Redis 的分布式限流器"

# 自定义参数
/feature-task "实现用户认证功能" --max_iterations=50 --coverage_threshold=85
```

#### 参数说明

| 参数 | 默认值 | 说明 |
|-----|-------|------|
| `max_iterations` | 100 | 最大迭代次数 |
| `coverage_threshold` | 90 | 测试覆盖率阈值 (%) |

#### 工作流程

```
设计 → 审批 → [编码 → 自测 → 独立审查]循环 → 提交 PR
```

1. **阶段 1：需求分析与系统设计**
   - 解析需求，创建功能检查清单
   - 在 `docs/design/` 下生成设计文档
   - **等待用户审批**（状态锁定）

2. **阶段 2：迭代开发与自动化测试** (循环)
   - 根据设计文档编写/修改代码
   - 自动运行测试，失败则自愈修复
   - **覆盖率检查**：必须 >= 90%（可配置）

3. **阶段 3：独立代码审查** (循环)
   - 调用 `code-reviewer` 代理（独立上下文）
   - 检查：代码质量、安全性、性能、功能完整性
   - 结果：LGTM 或返回阶段 2 修复

4. **阶段 4：代码提交与合入**
   - 创建功能分支，Conventional Commits 提交
   - 自动创建 PR，包含完整的测试和审查报告

#### 迭代终止条件

满足以下**所有条件**时退出循环：
- 所有测试通过
- 覆盖率 >= threshold
- 代码审查 LGTM
- 所有功能点已实现

#### 组件说明

| 文件 | 说明 |
|-----|------|
| `skills/workflow.md` | 核心工作流逻辑 |
| `agents/code-reviewer.md` | 独立代码审查代理 |
| `templates/DESIGN_TEMPLATE.md` | 设计文档模板 |
| `templates/PR_TEMPLATE.md` | PR 描述模板 |

#### 环境依赖

- **GitHub CLI (`gh`)**：必须已安装并完成 `gh auth login`
- **Git**：配置好全局用户名和邮箱
- **测试框架**：支持 Jest/pytest/go test/cargo test/make test
- **项目元数据**：建议在项目根目录维护 `CLAUDE.md`，写明技术栈和测试命令

## 贡献

欢迎贡献新插件！请确保：

1. 插件遵循上述目录结构
2. 包含完整的 plugin.json 元数据
3. 在 marketplace.json 中注册插件
4. 提供清晰的文档说明

## 许可证

MIT License
