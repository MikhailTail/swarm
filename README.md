# swarm（通用多 Agent 协作插件）

通用多 Agent Swarm 协作插件，兼容 **cc-haha**、**Claude Code** 与 **Mutark** 插件体系，提供 Swarm 协作技能规范、运行时调度源码与蜂巢可视化面板源码。

## 插件结构

```text
swarm/
├── .claude-plugin/
│   ├── plugin.json              # 标准插件清单
│   └── marketplace.json         # Marketplace 索引（支持从 GitHub 仓库直接安装）
├── skills/
│   └── swarm-orchestration/
│       └── SKILL.md             # Swarm 多 Agent 协作技能
├── runtime/swarm/               # Swarm 运行时核心源码
└── desktop/features/swarm/      # React 蜂巢可视化面板源码
```

## 安装方式

### 在 cc-haha 中安装
1. **通过 GitHub 仓库安装**：在 cc-haha 插件管理中添加本仓库 `https://github.com/MikhailTail/swarm`（内置 `.claude-plugin/marketplace.json` 可直接识别 `swarm` 插件）。
2. **本地安装**：克隆到 cc-haha 插件目录即可生效。

### 在 Mutark 中安装
```powershell
git clone https://github.com/MikhailTail/swarm.git "$env:USERPROFILE\.mutark\plugins\installed\swarm"
```
