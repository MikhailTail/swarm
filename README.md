# mutark-swarm（Mutark 插件）

从 [Mutark](https://github.com/MikhailTail/Mutark) 项目抽离并封装的 **Mutark 标准插件**，提供多 Agent Swarm 协作能力（含运行时调度、前端蜂巢可视化源码与配套技能）。

## 插件结构

```text
mutark-swarm/
├── .claude-plugin/
│   └── plugin.json              # Mutark / Claude 插件清单
├── skills/
│   └── swarm-orchestration/
│       └── SKILL.md             # 配套 Swarm 协作技能
├── runtime/swarm/               # Swarm 运行时核心源码
└── desktop/features/swarm/      # React 蜂巢可视化面板源码
```

## 作为 Mutark 插件安装

将本仓库克隆或复制到 Mutark 插件安装目录：

```powershell
git clone https://github.com/MikhailTail/swarm.git "$env:USERPROFILE\.mutark\plugins\installed\mutark-swarm"
```

重启 Mutark 或在「设置 -> 插件」中刷新即可识别加载。
