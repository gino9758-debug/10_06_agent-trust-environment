# agent-trust-environment

智能体高信任环境 - 10_06_agent-trust-environment（把 agent 从「盯着用」扩到「放手并行」的环境搭建方法论）

## 这个技能做什么

智能体「高信任环境」搭建方法论。当用户感觉自己是瓶颈、只能盯着 1-5 个智能体、想让多个 agent 并行跑、被 PR / 变更洪峰淹没、智能体反复犯同一个错、想把资深经验沉淀成可复用资产、或者要给智能体补验证工具与技能库时使用。把信任拆成可施工的三类资产（验证技能、技能库、代码库契约）、四级约束强度（结构性不可能 > 静态分析 > 规则与技能 > 风格指南）、一个角色（园丁）和一个闭环（外环自动化），并给出每类资产的落地模板与验收标准。适用于代码仓库，也适用于个人 Agent 工作台 / Skill 仓库。

## 安装

把本仓库整个目录放进你的 agent 技能目录（agent 读取 `SKILL.md` 的目录）：

```
<你的技能目录>/
└── agent-trust-environment/
    ├── SKILL.md
    └── ...
```

常见位置：Claude Code 的 `~/.claude/skills/`，豆包 Agent 模式的 `.user_skills/`。放好后重开一轮对话即可被识别。

## 目录结构

```
agent-trust-environment/
  ├── references/
  │   └── templates.md
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── SKILL.md
  └── repo-name.txt
```

## 说明

- `references/`：细则与模板，`SKILL.md` 会按需引用。

## 使用

不需要记命令：在对话里描述任务，agent 命中 `SKILL.md` 里的触发条件后会自动按其中流程执行。
也可以直接点名使用本技能。

## 许可

MIT
