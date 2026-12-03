---
name: lessons-promote
description: 将 LESSONS.md 中反复出现（Seen >= 3）的教训晋升合并至 docs/code-standards.md，并清理过期条目。
---

# 规则晋升与错题本清理

1. 扫描 LESSONS.md 中所有 Seen >= 3 的条目。
2. 提炼为权威规范并合并写入 docs/code-standards.md 对应章节，随后从 LESSONS.md 删除；若 docs/code-standards.md 不存在，按 lessons-init 的模板创建。
3. 检查 Seen == 1 且超过 30 天未触发的条目，询问用户是否清理。
