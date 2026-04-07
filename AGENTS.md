# Codex 入口规则

## 开始前必读
1. 先读 `docs/product/*`
2. 再读 `docs/ux/export-index.md`
3. 如任务涉及 UI、页面、组件或设计输入，再读 `docs/ux/figma-links.md`
4. 如仓库已有设计系统规则，再读 `rules/design-system-rules.md`
5. 如任务涉及对应设计输入，再读 `design/figma-export/` 下相关目录

## 任务流程
1. 新功能和较大改动必须先做 `brainstorming`
2. 规格写入 `docs/superpowers/specs/`
3. 计划写入 `docs/superpowers/plans/`
4. 规格与计划未获批准前，不得实现

## UI 与设计输入规则
1. `design/figma-export/` 下的内容是参考实现输入，不是生产真源
2. 正式实现仍应进入项目自己的 `src/` 或明确的正式实现目录
3. 除非明确要求刷新导出，否则不要直接修改导出原始文件
4. 优先复用项目现有组件、token、样式、路由和状态管理约定

## 实现约束
1. 实现阶段使用 Codex App 的 Worktree 线程
2. 一个 Worktree 只负责一个 task group
3. 完成前必须验证
4. 合并前必须 review