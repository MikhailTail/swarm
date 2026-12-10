# Mutark Swarm Module

从 [Mutark](https://github.com/MikhailTail/Mutark) 项目中抽离的自研多 Agent Swarm 协作模块，包含后端运行时调度与前端蜂巢可视化面板。

## 目录结构

- `runtime/swarm/`：Swarm 运行时核心（`SwarmManager.ts`、共享留言板 `board.ts`、成员生命周期 `memberRuntime.ts`、`@` 唤醒 `mentions.ts`、工作区隔离 `workspace.ts`、工具集 `swarmTools.ts` 等）
- `desktop/features/swarm/`：React 前端可视化界面（蜂巢关系图 `HiveGraph.tsx` / `SwarmGraph.tsx`、留言板 `SwarmBoard.tsx`、回放与 GIF 导出 `gifExport.ts` 等）

## 说明

本仓库为模块级源码抽离，直接保留了原有 TypeScript / TSX 结构。如需独立运行或集成到其他项目，请参考原仓库 `Mutark` 的运行时依赖与事件协议。
