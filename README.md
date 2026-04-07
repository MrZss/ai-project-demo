# 中型项目标准仓库

## 仓库定位

这是一个面向中型项目的标准仓库骨架。

它优先承载三类内容：

1. 产品定义文档
2. Figma 设计输入与参考资源
3. Codex + Superpowers 的规范化执行流程

当前阶段的目标是先建立统一的仓库结构、文档入口和协作边界，不预设具体技术栈，不直接生成业务代码。

## 推荐工作流

建议按以下顺序使用本仓库：

1. 先由 GPT 或人工补齐 `docs/product/` 下的产品文档。
2. 将 Figma 导出代码或参考资源放入 `design/figma-export/`。
3. 在 `docs/ux/` 中补齐导出索引、Figma 链接和相关说明。
4. 由 Codex + Superpowers 基于仓库文档先做 `brainstorming`，再写 `spec`，再写 `plan`。
5. 在规格和计划获得批准后，再进入 Codex App 的 Worktree 线程执行真实功能开发。

## 首次使用步骤

1. 阅读本文件与 `AGENTS.md`，先理解仓库的使用方式。
2. 填写 `docs/product/vision.md`、`docs/product/prd.md`、`docs/product/non-goals.md`、`docs/product/constraints.md`、`docs/product/decision-log.md`。
3. 如果已经有设计稿或导出代码，先补齐 `docs/ux/export-index.md`、`docs/ux/figma-links.md`，并把参考输入放入 `design/figma-export/`。
4. 准备启动新功能或较大改动时，先让 Codex 读取 `docs/product/*` 与 `docs/ux/*`，进入 `brainstorming`。
5. 将规格写入 `docs/superpowers/specs/`，将计划写入 `docs/superpowers/plans/`。
6. 只有在规格和计划都获得批准后，才进入 Worktree 执行实现。

## 目录说明

- `README.md`：仓库定位、推荐工作流、首次使用说明。
- `AGENTS.md`：Codex 的统一入口规则。
- `docs/product/`：产品真源，长期维护产品愿景、需求、边界与决策。
- `docs/ux/`：设计输入索引区，记录导出目录映射、Figma 精确链接、截图占位。
- `docs/superpowers/specs/`：规格文档目录。
- `docs/superpowers/plans/`：实施计划目录。
- `design/figma-export/`：Figma 导出代码与参考资源目录，仅作为参考实现输入。
- `rules/`：跨功能共享的规则入口，例如设计系统规则。
- `src/`：未来正式实现目录。
- `tests/`：未来测试目录。
- `scripts/`：未来脚本目录。
- `.codex/`：Codex App 配置说明目录，不直接伪造本地环境配置文件。

## 当前阶段的边界

当前仓库骨架阶段明确不做以下事情：

1. 不绑定 React、Vue、Python、Node、Rust、Electron 等具体技术栈。
2. 不生成 `package.json`、`pyproject.toml`、`Cargo.toml` 等栈配置文件。
3. 不安装依赖，不生成业务代码，不提前建立框架结构。
4. 不把 Figma 导出代码当成正式生产代码继续开发。

## 建议的协作节奏

1. 先补文档，再开任务。
2. 先出规格，再出计划。
3. 先批准，再实现。
4. 实现放在 Worktree，合并前完成验证与 review。
