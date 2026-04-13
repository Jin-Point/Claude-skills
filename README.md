# Claude Skills

个人 Claude Code Skills 合集。

---

## 什么是 Claude Skill？

Claude Skill 是放在 `~/.claude/commands/` 目录下的提示词文件，在 Claude Code 中输入 `/skill名称` 时自动触发，让 Claude 按预设工作流执行任务。

---

## 安装

```bash
# 安装单个 skill
cp -r obsidian-knowledge-saver ~/.claude/commands/

# 或克隆全部
git clone https://github.com/Jin-Point/Claude-skills.git
cp -r Claude-skills/<skill名称> ~/.claude/commands/
```

---

## Skills 列表

| Skill | 触发方式 | 用途 |
|-------|---------|------|
| [obsidian-knowledge-saver](./obsidian-knowledge-saver/) | `/obsidian-knowledge-saver` 或说「帮我沉淀」 | 将对话整理为原子笔记写入 Obsidian 知识库，支持 Save / Ingest / Lint 三种模式 |

---

## 目录结构

每个 skill 独立一个文件夹：

```
Claude-skills/
├── README.md
├── obsidian-knowledge-saver/
│   └── SKILL.md
└── <下一个skill>/
    └── SKILL.md
```
