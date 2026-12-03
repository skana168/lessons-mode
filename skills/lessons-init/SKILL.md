---
name: lessons-init
description: 初始化项目的动态错题本（LESSONS.md）与永久编码规范（docs/code-standards.md），并配置 CLAUDE.md 或 AGENTS.md 入口约束。
---

# 初始化 Lessons Learned 基础设施

1. 询问用户选择入口配置：仅 CLAUDE.md、仅 AGENTS.md、或 AGENTS.md 为主 + CLAUDE.md 引用（推荐）。
2. 读取 references/templates.md。
3. 若 LESSONS.md 或 docs/code-standards.md 已存在且格式不符，必须先询问用户是否无损迁移，严禁覆盖。
4. 若入口文件已存在，检查去重后将模板内容前置插入（Prepend）到文件最开头，排在原有内容之上。
