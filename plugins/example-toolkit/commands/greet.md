---
description: 问候命令 - 向用户发送个性化问候
arguments:
  - name: name
    description: 要问候的人的名字
    required: false
---

# /greet 命令

这是一个示例命令，演示如何创建可调用的斜杠命令。

## 使用方式

```
/greet [name]
```

## 参数

- `name` (可选): 要问候的人的名字。如果未提供，将使用默认问候语。

## 行为

当用户调用此命令时：

1. 如果提供了名字参数，返回个性化问候：
   - "你好，{name}！欢迎使用 DiagonAlley 插件市场！"

2. 如果未提供名字，返回默认问候：
   - "你好！欢迎使用 DiagonAlley 插件市场！"

## 示例

- `/greet` - 返回默认问候
- `/greet Alice` - 返回 "你好，Alice！欢迎使用 DiagonAlley 插件市场！"
