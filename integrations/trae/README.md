# TRAE Integration

Converts the full Agency roster into TRAE Skill format. Each agent becomes a
separate skill directory under `.trae/skills/` with a `SKILL.md` file.

TRAE skills are **on-demand** — TRAE scans all skill descriptions at startup
and only loads the full content when a task matches. This keeps your context
window clean while making all 233+ specialists available.

## Install

### Quick install (recommended)

```bash
# Generate + install in one step
./scripts/install.sh --tool trae
```

This installs all skills globally to `~/.trae/skills/` so they're available
across all your projects.

### Project-level install

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool trae
```

Skills install to `.trae/skills/` in your project root.

### Manual generation

```bash
# Just generate files, don't install
./scripts/convert.sh --tool trae

# Output goes to integrations/trae/skills/
```

## How It Works

### Skill structure

Each agent becomes a skill directory:

```
~/.trae/skills/
├── agency-frontend-developer/
│   └── SKILL.md
├── agency-backend-architect/
│   └── SKILL.md
├── agency-ux-researcher/
│   └── SKILL.md
└── ...
```

### SKILL.md format

```markdown
---
name: agency-frontend-developer
description: Expert frontend developer specializing in modern web technologies...
---

# 🖥️ Frontend Developer

## 描述

Expert frontend developer specializing in modern web technologies...

**风格定位**：Builds responsive, accessible web apps with pixel-perfect precision.

## 使用场景

当任务涉及以下内容时，自动激活此技能：
- 与 Frontend Developer 专业领域相关的工作
- 需要 Frontend Developer 角色视角和方法论的任务

## 指令

[Full agent persona content]
```

## Using Skills in TRAE

TRAE automatically activates skills based on your task. You don't need to
manually call them — just describe what you need, and TRAE loads the
relevant skill.

### Examples that trigger skills

| What you say | Likely activated skill |
|---|---|
| "Optimize this React component's performance" | agency-frontend-developer |
| "Design a secure API architecture" | agency-backend-architect, agency-security-engineer |
| "Create a product launch plan" | agency-product-manager, agency-growth-hacker |
| "Review this code for security issues" | agency-security-engineer, agency-code-reviewer |
| "Plan a marketing campaign" | agency-marketing-strategist, agency-content-creator |

### Selective installation

You don't need all 233+ skills. Install only the teams you use:

```bash
# Just engineering
./scripts/install.sh --tool trae --division engineering

# Engineering + design
./scripts/install.sh --tool trae --division engineering,design

# Specific agents only
./scripts/install.sh --tool trae --agent frontend-developer,backend-architect,ux-researcher
```

### Symlink mode

Use `--link` so updates to the repo propagate automatically:

```bash
./scripts/install.sh --tool trae --link
```

## Regenerate

```bash
./scripts/convert.sh --tool trae
```
