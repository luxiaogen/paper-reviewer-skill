# 📝 Paper Reviewer Skill

> **严格审稿人四问审读** — 以 Reviewer 视角拆解任何一篇学术论文

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill Type](https://img.shields.io/badge/Skill-Instruction--Only-blue.svg)](#)
[![Language](https://img.shields.io/badge/Language-中文%20%7C%20English-green.svg)](#)

## 🎯 这个 Skill 做什么？

将一篇学术论文拆解为 **四个核心维度**，产出一份结构化的批判性审读报告：

| 维度 | 问题 | 目的 |
|------|------|------|
| 🔍 Research Gap | 真正想解决的问题是什么？ | 剥离修辞包装，找到实质 |
| 📦 Contributions | 声称的贡献是什么？ | 逐条评估含金量 |
| ⚔️ Weaknesses | 最可能被 Reviewer 攻击的地方？ | 按致命程度排序，给出攻击逻辑 |
| 📖 Reading Guide | 精读哪部分，跳过哪部分？ | 为同方向研究生定制策略 |

### 适用场景

- 🎓 **组会预读**：30 分钟内吃透一篇论文的核心弱点
- ✍️ **投稿前自检**：用审稿人视角预演自己论文可能被攻击的点
- 📚 **研究生精读训练**：学习如何批判性地阅读论文
- 🤝 **审稿辅助**：快速产出审稿框架，再补充个人专业判断

### 不适用场景

- ❌ 论文总结/解读 → 请使用 `paper-analyzer`
- ❌ 论文可视化/方法图解 → 请使用 `paper-comic`
- ❌ 文献综述/系统性检索 → 请使用 `deep-research`

---

## 📦 安装

### 方式一：一键自动安装（极简推荐）

直接复制以下指令发送给你的 AI 助手，它会自动读取说明并帮你在合适的位置克隆并安装此 Skill：
```
请读取下面这个仓库的 README，并帮我自动安装这个 skill：
https://github.com/luxiaogen/paper-reviewer-skill.git
```

---

### 方式二：Antigravity / Gemini CLI

```bash
# 全局安装（所有项目可用）
git clone https://github.com/luxiaogen/paper-reviewer-skill.git ~/.gemini/config/skills/paper-reviewer

# 项目级安装（仅当前项目可用）
git clone https://github.com/luxiaogen/paper-reviewer-skill.git .agents/skills/paper-reviewer
```

### 方式三：Claude Code

```bash
# 全局安装
git clone https://github.com/luxiaogen/paper-reviewer-skill.git ~/.claude/skills/paper-reviewer

# 项目级安装
git clone https://github.com/luxiaogen/paper-reviewer-skill.git .claude/skills/paper-reviewer
```

### 方式四：Codex / OpenCode

```bash
# Codex 全局
git clone https://github.com/luxiaogen/paper-reviewer-skill.git ~/.agents/skills/paper-reviewer

# OpenCode 全局
git clone https://github.com/luxiaogen/paper-reviewer-skill.git ~/.config/opencode/skills/paper-reviewer
```

### 方式五：手动安装

1. 下载本仓库的 ZIP 文件
2. 解压到你的 AI Agent 的 skills 目录下
3. 确保目录名为 `paper-reviewer`，且其中包含 `SKILL.md`

### 验证安装

安装完成后，在 Agent 对话中输入以下内容来验证：

```
审读这篇论文 @your_paper.pdf
```

如果 Skill 被正确加载，Agent 会按照六轮工作流产出结构化审读报告。

---

## 🚀 使用方法

### 基本用法

```
# PDF 文件
审读这篇论文 @paper.pdf

# arxiv 链接
以严格审稿人视角审读 https://arxiv.org/abs/2401.xxxxx

# 粘贴文本
用 reviewer 视角分析以下论文内容：[粘贴全文]
```

### 触发词

以下关键词会自动触发本 Skill：

| 中文 | English |
|------|---------|
| 审稿、审读论文、论文弱点 | review paper, critique paper |
| 严格审稿、四问审稿 | strict review, paper weakness |
| 论文攻击点、reviewer 视角 | reviewer perspective |

### 输出示例

Skill 会产出结构化的 Markdown 审读报告，包含：

```markdown
# 严格审稿人视角：逐问拆解

**论文**: [标题]
**发表/投稿**: [会议/期刊]

## 1. 真正想解决的问题
> 在 [context] 下，解决 [problem]，核心挑战是 [challenge]

## 2. 声称的贡献
| # | 声称 | 实际内涵 | 含金量 |
|---|------|---------|--------|
| 1 | ...  | ...     | ⭐⭐⭐  |

## 3. 最可能被 Reviewer 攻击的地方
### 🔴 攻击点 1：[标题]
**致命程度**: ⭐⭐⭐⭐⭐
...

## 4. 精读/跳过建议
| 类型 | 部分 | 原因 |
|------|------|------|
| ✅ 必须精读 | Section 4.2 | ... |
| ⏭️ 可跳过   | Section 2   | ... |

## 整体判断
[一句话总结 + 研究启示]
```

完整输出示例请参见 [examples/sample_review.md](examples/sample_review.md)。

---

## 📂 目录结构

```
paper-reviewer-skill/
├── SKILL.md                    # 核心指令文件（Agent 读取此文件）
├── README.md                   # 本文件（人类阅读）
├── LICENSE                     # MIT 许可证
├── examples/
│   └── sample_review.md        # 输出示例
└── references/
    └── review_checklist.md     # 审稿检查清单参考
```

---

## ⚙️ 工作流概览

```
Round 1: 获取论文全文（PDF/URL/文本）
    ↓
Round 2: 结构化精读（内部笔记，不展示）
    ↓
Round 3: 四问分析（核心产出）
    ↓
Round 4: 确认输出语言
    ↓
Round 5: 写作输出 Markdown 报告
    ↓
Round 6: 自我审查（逐项检查质量）
```

---

## 🤝 与其他 Skill 配合

| 组合 | 用途 |
|------|------|
| `paper-analyzer` → `paper-reviewer` | 先全面理解论文，再做批判性审读 |
| `paper-reviewer` → `deep-research` | 审读发现弱点后，查文献验证你的判断 |
| `paper-reviewer` → `academic-paper` | 审读竞争论文后，指导自己论文的写作策略 |

---

## 📄 License

[MIT](LICENSE) — 自由使用、修改和分发。
