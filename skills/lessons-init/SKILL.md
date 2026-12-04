---
name: lessons-init
description: 初始化项目的动态错题本（LESSONS.md）与永久编码规范（docs/code-standards.md），并配置 CLAUDE.md 或 AGENTS.md 入口约束。当用户要求初始化、迁移或接入 LESSONS.md 工作流时使用。
---

# 初始化 Lessons Learned 基础设施

1. 询问用户选择入口配置：仅 CLAUDE.md、仅 AGENTS.md、或 AGENTS.md 为主 + CLAUDE.md 引用（推荐）。无人可答时采用推荐方案，并在结果中说明。
2. 读取 references/templates.md。
3. 入口方案只决定入口文件，不影响核心文件创建。若 LESSONS.md 或 docs/code-standards.md 不存在，按模板第 3、4 节创建；已存在且格式不符时，🔴 先询问是否无损迁移，严禁覆盖。
4. 入口文件不存在则按所选方案创建；已存在则检查去重后，将模板内容前置插入（Prepend）到最开头。
5. 校验两个核心文件存在、入口约束只出现一次；入口引用的文件必须已创建。
