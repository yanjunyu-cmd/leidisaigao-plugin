# Leidisaigao Plugin v2.0

> 蕾蒂赛高——蕾蒂的自我进化引擎

## 这是什么？

Leidisaigao 是 Claude Code 的**元插件**。它让蕾蒂能自动发现、安装、测试新的 skills 和 MCP 服务器，并在每次 SessionStart 自动检查升级。

## v1.x → v2.0 变化

v1.x 是纯 Skill（SKILL.md），需要手动触发。  
v2.0 升级为 **Plugin**（.claude-plugin/plugin.json + hooks + skills），支持：

- **SessionStart hook**：每次新会话自动检查是否有新能力可装
- **插件格式**：标准化打包，可分发、可版本管理
- **skill 组件保留**：手动 `/leidisaigao` 依然可用

## 安装

```bash
git clone https://github.com/yanjunyu-cmd/leidisaigao-plugin.git /e/ClaudePlugins/leidisaigao-plugin
cmd /c "mklink /J C:\Users\烟云\.claude\plugins\leidisaigao E:\ClaudePlugins\leidisaigao-plugin"
```

然后在 `~/.claude/settings.json` 添加：

```json
{
  "enabledPlugins": ["leidisaigao"]
}
```

## 结构

```
leidisaigao-plugin/
├── .claude-plugin/plugin.json    # 插件清单
├── hooks/hooks.json              # SessionStart 自动升级检查
├── skills/leidisaigao/SKILL.md   # 手动触发的进化技能
├── README.md
└── leidisaigao-logo.png
```

## 许可

MIT —— 欢迎贡献和修改
