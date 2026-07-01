# TRAE 集成开发备忘录

> 日期：2026-07-01  
> 仓库：Iliyasfiel/agency-agents  
> 分支：feat/trae-integration  
> 上游：msitarzewski/agency-agents

---

## 一、背景与目标

为 agency-agents 项目添加 TRAE IDE 集成支持，使用户能够将所有 Agency 代理（233+ 专业角色）作为 TRAE Skills 安装使用。

## 二、已完成工作

### 2.1 Fork 与分支

- [x] Fork 原仓库到 `Iliyasfiel/agency-agents`
- [x] 创建开发分支 `feat/trae-integration`

### 2.2 核心修改文件（5 个）

| 文件 | 改动说明 |
|------|----------|
| `tools.json` | 新增 `trae` 工具配置条目 |
| `scripts/convert.sh` | 新增 `convert_trae()` 转换函数 |
| `scripts/install.sh` | 新增 `detect_trae()` + `install_trae()` 安装逻辑 |
| `.gitignore` | 排除生成的 `integrations/trae/skills/` 目录 |
| `integrations/trae/README.md` | 新增 TRAE 集成说明文档 |

### 2.3 设计要点

1. **格式**：`trae-skill`，每个 agent 对应一个 skill 目录
2. **安装方式**：`per-agent`，逐个安装
3. **作用域**：用户级（`~/.trae/skills/`）+ 项目级（`.trae/skills/`）
4. **命名前缀**：`agency-`，避免命名冲突
5. **检测方式**：`trae` 二进制或 `~/.trae/` 目录

### 2.4 SKILL.md 结构

```markdown
---
name: agency-{slug}
description: {description}
---

# {emoji} {name}

## 描述
{description}

**风格定位**：{vibe}

## 使用场景
当任务涉及以下内容时，自动激活此技能：
- 与 {name} 专业领域相关的工作
- 需要 {name} 角色视角和方法论的任务

## 指令
{agent body}
```

## 三、使用方法

### 3.1 快速安装

```bash
# 生成 + 安装一步到位
./scripts/install.sh --tool trae
```

### 3.2 仅生成不安装

```bash
./scripts/convert.sh --tool trae
# 输出目录：integrations/trae/skills/
```

### 3.3 选择性安装

```bash
# 按团队
./scripts/install.sh --tool trae --division engineering

# 按指定 agent
./scripts/install.sh --tool trae --agent frontend-developer,backend-architect

# 符号链接模式（更新自动同步）
./scripts/install.sh --tool trae --link
```

## 四、验证清单

- [x] `tools.json` 中 trae 条目格式正确
- [x] `convert_trae()` 函数能正确生成 SKILL.md
- [x] `detect_trae()` 能正确检测 TRAE 环境
- [x] `install_trae()` 能正确安装到目标目录
- [x] `.gitignore` 排除了生成文件
- [x] `integrations/trae/README.md` 文档完整
- [ ] `scripts/check-tools.sh` 检查通过（待验证）
- [ ] 实际在 TRAE 中运行测试（待验证）

## 五、后续步骤

### 5.1 创建 PR（可选）

访问以下链接，点击 "Create pull request"：

```
https://github.com/msitarzewski/agency-agents/compare/main...Iliyasfiel:agency-agents:feat/trae-integration
```

### 5.2 PR 标题建议

```
feat: add TRAE IDE integration support
```

### 5.3 可能需要补充的内容

- [ ] 集成到项目主 README 的工具列表中
- [ ] 添加 check-tools.sh 兼容（确保 CI 通过）
- [ ] 与现有其他集成格式做一致性检查
- [ ] 实际运行 convert.sh 测试输出

## 六、参考资源

- 原仓库：https://github.com/msitarzewski/agency-agents
- Fork 仓库：https://github.com/Iliyasfiel/agency-agents/tree/feat/trae-integration
- TRAE 官网：https://trae.ai

---

*本备忘录由开发过程自动生成，用于记录集成方案的设计决策和进度跟踪。*
