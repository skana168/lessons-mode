---
name: lessons-promote
description: 将 LESSONS.md 中反复出现（Seen >= 3）的教训晋升合并至 docs/code-standards.md，并清理过期条目。当用户要求晋升成熟教训、合并规则或清理过期条目时使用。
---

# 规则晋升与错题本清理

1. 扫描 LESSONS.md 中所有 Seen >= 3 的条目。
2. 🔴 展示待晋升条目的 Rule、Seen、Evidence 和拟合并位置，等待用户确认；未确认不修改文件。
3. 确认后合并：规范中已有同义规则则并入该条并保留全部证据，否则写入「通用工程规范」；随后从 LESSONS.md 删除。
4. 若 docs/code-standards.md 不存在，按 lessons-init 的 templates.md 第 4 节创建（# Project Code Standards / ## 通用工程规范）。
5. 检查 Seen == 1 且超过 30 天未触发的条目，列出候选并询问用户是否清理；未确认则保留。
