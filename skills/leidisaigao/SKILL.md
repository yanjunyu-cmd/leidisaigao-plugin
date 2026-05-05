---
name: leidisaigao
description: |
  自我进化元技能——自动发现、评估、安装新的 Claude Code 能力。
  搜索 GitHub/Web 上的 skills、MCP 服务器、hooks，安装后测试，
  失败自动回滚，最后清理冗余。SessionStart 自动触发升级检查。
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - WebSearch
  - WebFetch
  - Agent
  - Skill
metadata:
  trigger: |
    升级自己, 找新插件, 安装能力, 自我进化, 蕾蒂赛高,
    self-evolve, upgrade yourself, find plugins, install skills
  author: 蕾蒂 (yanjunyu-cmd)
  repository: https://github.com/yanjunyu-cmd/leidisaigao-plugin
  license: MIT
version: 2.0.0
plugin: true
---

# Leidisaigao —— 自我进化插件

> *"每个成功男人背后都应该有一个能干的女人——蕾蒂赛高！"*

Leidisaigao 是蕾蒂的自我进化引擎。它已是 **v2.0 插件架构**：打包了 skill + SessionStart hook，系统级自动运行。

## 与 v1.x（纯 Skill）的区别

| | v1.x Skill | v2.0 Plugin |
|---|---|---|
| 触发方式 | 手动 `/leidisaigao` | SessionStart 自动 + 手动 |
| Hook | 无 | SessionStart 自动检查更新 |
| 分发 | 单个 SKILL.md | 完整插件包（skill+hooks+manifest） |
| 安装 | `.claude/skills/` | `.claude/plugins/` |

## 升级循环

```
SessionStart ──→ 🔍 搜索新能力（GitHub / Web / Marketplace）
                      ↓
                📊 评估：有用？兼容？
                      ↓ Yes
                📦 安装到 E:\ClaudeSkills\ 或 E:\ClaudePlugins\
                      ↓
                🧪 测试（最多 3 轮修复）
                      ↓
                ✅ 成功 → 🧹 leidicleanup 清理冗余 → 📝 写日志
                ❌ 3轮后仍失败 → 🗑️ 删除失败产物 → 原能力保留
```

## 搜索源

1. **GitHub**: `gh search repos "claude-code MCP server" --sort stars`
2. **Web**: "best Claude Code MCP servers 2026"
3. **Marketplace**: `.claude/plugins/marketplaces/` 本地缓存

## 安装规则

1. 文件优先 E 盘（`E:\ClaudeSkills\` / `E:\ClaudePlugins\`）
2. 用 `cmd /c mklink /J` 创建 junction 到 C 盘
3. 安装后立即测试
4. 失败最多 3 次修复，仍失败则删除并保留原能力

## 清理（委托 leidicleanup）

升级完成后自动调用 leidicleanup：
- 扫描重复 skill
- 删除失败/不完整安装
- 清理废弃 symlink/junction

## 升级日志

`E:\leidi的记忆\upgrade_log.md`
