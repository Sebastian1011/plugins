---
description: 对当前代码变更执行独立代码审查
argument-hint: [target] [design_doc]
---

# 独立代码审查命令

当用户执行 `/code-review` 时，对当前代码变更执行独立的代码审查。

## 参数说明

- **target**（可选）：审查目标
  - 不指定：审查所有未提交的变更（git diff）
  - 指定分支名：审查相对于该分支的变更
  - 指定文件路径：只审查指定文件
- **design_doc**（可选）：设计文档路径，用于验证功能完整性

## 执行流程

### 步骤 1：检测变更文件

首先检测需要审查的文件：

```bash
# 如果指定了 target 分支
git diff --name-only <target>...HEAD

# 如果未指定 target，检测所有变更（staged + unstaged）
git diff --name-only HEAD
git diff --name-only --cached
```

输出变更文件列表：
```
检测到以下变更文件：
- src/module/file1.ts
- src/module/file2.ts
- tests/file1.test.ts
```

如果没有检测到任何变更，输出提示并结束：
```
未检测到任何代码变更。请确保：
- 有未提交的修改，或
- 指定正确的比较分支
```

### 步骤 2：调用代码审查代理

**必须使用 Task 工具**调用 `code-reviewer` 代理，确保在独立上下文中执行审查。

**为什么必须使用 Task 工具**：
- Task 工具会创建一个**全新的、干净的上下文**
- code-reviewer 代理**不会继承**当前会话的任何对话历史
- 这确保审查是**客观的、无偏见的**

**Task 工具调用格式**：
```json
{
  "tool": "Task",
  "parameters": {
    "subagent_type": "smart-dev-flow:code-reviewer",
    "description": "独立代码审查",
    "prompt": "请对以下代码变更进行独立审查（你运行在隔离上下文中）：\n\n变更的文件列表：\n[列出所有变更文件的完整路径]\n\n设计文档路径：[如果提供了 design_doc 参数]\n\n你需要：\n1. 如有设计文档，首先读取理解需求\n2. 读取所有变更的文件\n3. 执行完整的代码审查\n4. 输出审查报告（LGTM 或 NEEDS_WORK）"
  }
}
```

### 步骤 3：输出审查结果

审查完成后，输出结构化报告：

```
═══════════════════════════════════════════════════
  代码审查完成
═══════════════════════════════════════════════════

审查结论: [LGTM | NEEDS_WORK]

[如果 NEEDS_WORK，列出需要修复的问题]
```

## 使用示例

### 审查所有未提交变更
```
/code-review
```

### 审查相对于 main 分支的变更
```
/code-review main
```

### 审查特定文件
```
/code-review src/module/file.ts
```

### 审查变更并验证功能完整性
```
/code-review main docs/design/DESIGN_20240101_feature.md
```

## 审查内容

代码审查代理将检查以下方面：

### 1. 代码质量
- 代码风格一致性
- 命名规范
- 函数/方法复杂度
- 代码可读性

### 2. 逻辑正确性
- 边界条件处理
- 错误处理完整性
- 并发/竞态条件
- 空值处理

### 3. 安全性
- 输入验证
- SQL 注入防护
- XSS/CSRF 防护
- 敏感信息处理

### 4. 性能
- 算法效率
- 资源泄漏
- N+1 查询问题

### 5. 功能完整性（如提供设计文档）
- 对照功能检查清单
- 验证所有功能点已实现

## 审查结论标准

### LGTM (Looks Good To Me)
满足以下所有条件：
- 无 HIGH 严重程度问题
- 无超过 3 个 MEDIUM 严重程度问题
- 所有功能点已实现（如有设计文档）

### NEEDS_WORK
存在以下任一情况：
- 有 HIGH 严重程度问题
- 有超过 3 个 MEDIUM 严重程度问题
- 有功能点未实现或部分实现（如有设计文档）

## 与 /feature-task 的关系

- `/code-review` 是独立命令，可随时运行
- `/feature-task` 流程中的阶段 3 会自动调用代码审查
- 两者使用相同的 `code-reviewer` 代理，确保审查标准一致
