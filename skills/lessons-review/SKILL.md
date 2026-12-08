---
name: lessons-review
description: 审查近期 Git 提交或当前会话中的 Bug 返工，提炼可执行防错规则并更新 LESSONS.md。
---

# 代码复盘与教训沉淀

1. 检查 LESSONS.md 是否存在，不存在则引导调用 lessons-init。
2. 先判断是否为 Git 仓库：是则运行 git log --since="24 hours ago" -p（无提交则取最近 10 条）；不是或命令失败则直接提取当前会话的 Bug 根因。
3. 识别返工（Rework）、越界修改（Scope Creep）、验证缺失（Weak Verification），过滤低价值噪音。
4. 按规则含义匹配现有条目；新条目沿用 Rule / Why / Evidence / Seen 格式。Evidence 每行记录一条 `YYYY-MM-DD | 来源 ID | 简述`：
   - Git 用完整提交哈希（`git:<sha>`）和提交者日期（`git show -s --format=%cs <sha>`）；会话用稳定的事件引用（如 `session:<会话ID>/<消息ID>`）和事件原始日期，不用复盘当天的日期。
   - 同一条教训下，同一来源 ID 或已知是同一事件的证据不再追加，即使被另一轮复盘扫到，或先出现在会话、后来出现在 Git。不同事件同日可以各自保留证据，但只计一天。
   - 保留旧证据。只有能从原始来源核实事件日期和身份时，才将旧证据补全为可计数记录；日期或身份不明的证据不参与晋升计数。不要用旧 Seen 值补齐日期。
5. 将 Seen 设为去除重复事件后的不同已核实日期数，而不是对旧值加一。重复复盘没有新证据时，不重复追加或计数。
6. 写入后，仅当本次新增的已核实日期让条目从不足 3 达到 Seen >= 3 时，调用 lessons-promote 展示本次候选并等待用户确认。复盘不得写入 docs/code-standards.md 或移除候选；未获确认的条目保留，用户可之后主动要求晋升。
