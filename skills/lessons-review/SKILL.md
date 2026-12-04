---
name: lessons-review
description: 审查近期 Git 提交或当前会话中的 Bug 返工，提炼可执行防错规则并更新 LESSONS.md。
---

# 代码复盘与教训沉淀

1. 检查 LESSONS.md 是否存在，不存在则引导调用 lessons-init。
2. 先判断是否为 Git 仓库：是则运行 git log --since="24 hours ago" -p（无提交则取最近 10 条）；不是或命令失败则直接提取当前会话的 Bug 根因。
3. 识别返工（Rework）、越界修改（Scope Creep）、验证缺失（Weak Verification），过滤低价值噪音。
4. 与现有条目语义比对：命中则 Seen +1 并追加 Evidence；新问题则按 Rule / Why / Evidence / Seen 格式追加。
5. 写入完成后若存在 Seen >= 3 的条目，立即调用 lessons-promote 完成晋升，无需等待用户确认。
