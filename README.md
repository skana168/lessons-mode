<sub>🌐 <b>中文</b> · <a href="README.en.md">English</a></sub>

<div align="center">

# lessons-mode

> *「让 Agent 把同一个坑只踩一次」*
> *"Let your agent fall into the same pitfall only once."*

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![Agent-Agnostic](https://img.shields.io/badge/Agent-Agnostic-blueviolet)](https://skills.sh) [![Skills](https://img.shields.io/badge/skills.sh-Compatible-green)](https://skills.sh)


<img src="assets/banner.png" width="100%" alt="lessons-mode：错题不会自己消失。初始化、复盘计数、满 3 次晋升，构成自动闭环">

<br>
<br>

**面向 AI 编程 Agent 的 `LESSONS.md` 自我演进技能套件。**

<br>

这套工作流灵感来自 [yetone/magpie](https://github.com/yetone/magpie)，**lessons-mode** 把它做成了四个可直接安装的技能：用 `LESSONS.md` 记录返工与教训，用 `docs/code-standards.md` 沉淀永久规则。


```
npx skills add skana168/lessons-mode
```

跨 agent 通用 —— Claude Code、Cursor、Windsurf、OpenCode 等支持 `SKILL.md` 规范的工具都能装。


[技能套件清单](#技能套件清单) · [日常工作流](#日常工作流)
</div>

---


## 技能套件清单

| 技能名称 | 职责说明 | 典型触发词 |
| :--- | :--- | :--- |
| **`lessons-mode`** | **智能路由总控**。自动探测项目环境与用户意图，调度下方三个原子技能。 | `/lessons-mode`、“运行错题本”、“帮我复盘” |
| **`lessons-init`** | **安全初始化与迁移**。交互式确认入口配置（`CLAUDE.md` / `AGENTS.md`），前置注入约束，并支持旧格式无损迁移。 | `/lessons-init`、“初始化错题本” |
| **`lessons-review`** | **代码复盘与沉淀**。扫描近期 Git 提交或当前会话 Bug，过滤噪音，提取可执行红线写入 `LESSONS.md` 并去重计数。 | `/lessons-review`、“复盘今日提交”、“记录教训” |
| **`lessons-promote`** | **规则晋升与清理**。提出晋升与清理建议；经用户确认后，将获准晋升的教训写入 `docs/code-standards.md`。 | `/lessons-promote`、“晋升编码规范”、“整理错题本” |

## 日常工作流

1. **新项目冷启动**：
   在目标项目中向 AI 发送：`用 lessons-mode 初始化当前项目的错题本`。
   AI 会询问你希望采用 `CLAUDE.md`、`AGENTS.md` 还是组合引用模式，并安全地前置写入规则。
2. **日常踩坑沉淀 / 每日复盘**：
   每次解决棘手 Bug 或每日开发结束时，发送：`运行 lessons-mode 复盘最近的代码提交`。
   AI 会自动检查**返工（Rework）**、**越界修改（Scope Creep）**与**验证缺失（Weak Verification）**，按证据去重，并用不同的已核实发生日期更新 `LESSONS.md` 的 `Seen` 计数；同一天最多计一次。
3. **规则晋升（`Seen >= 3`）**：
   复盘让某条教训从不足 3 天达到至少 3 个已核实的不同日期时，自动提出晋升建议。只有你确认后，才写入 `docs/code-standards.md`；写入成功后才从 `LESSONS.md` 移除。
