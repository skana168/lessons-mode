---
name: lessons-mode
description: LESSONS.md 工作流的智能路由总控入口。自动识别用户意图与项目当前状态，智能调度初始化（lessons-init）、复盘记录（lessons-review）或规则晋升（lessons-promote）。
---

# Lessons Learned 智能模式路由器

1. 探测根目录是否存在 LESSONS.md 与 docs/code-standards.md。
2. 若文件缺失或用户要求初始化/迁移，调用 lessons-init。
3. 若用户要求晋升规则（Seen >= 3）或清理过期条目，调用 lessons-promote。
4. 若用户要求复盘提交或记录踩坑，调用 lessons-review。
