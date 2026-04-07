# Codex 入口规则

## 开始前必读

1. 先读 `docs/product/*`。
2. 再读 `docs/ux/export-index.md`。
3. 如任务涉及对应设计输入，再读 `design/figma-export/` 下相关目录。

## 任务流程

1. 新功能和较大改动必须先做 `brainstorming`。
2. 规格写入 `docs/superpowers/specs/`。
3. 计划写入 `docs/superpowers/plans/`。
4. 规格与计划未获批准前，不得实现。

## 实现约束

1. 实现阶段使用 Codex App 的 Worktree 线程。
2. 一个 Worktree 只负责一个 task group。
3. 完成前必须验证。
4. 合并前必须 review。
