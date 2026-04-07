# 标准仓库骨架设计规格

## 1. 任务名称

建立一个适用于中型项目的标准仓库骨架，使仓库从创建之初就适配以下协作与交付流程：

1. 产品定义文档在仓库内长期维护。
2. Figma 导出代码与参考资源进入仓库，作为实现输入而非生产真源。
3. Codex + Superpowers 基于仓库文档先产出规格，再产出实施计划，再进入 Worktree 执行。
4. `AGENTS.md` 作为 Codex 的统一入口说明文件。
5. 当前阶段不绑定任何具体技术栈，不直接生成业务代码。

## 2. 背景与目标

当前目录为空目录，且尚未初始化为 Git 仓库。目标不是搭建某个具体框架项目，而是先建立一套稳定、清晰、可持续维护的仓库骨架，让人类协作者、Codex、Superpowers 后续都能围绕同一套文档入口和执行纪律开展工作。

这套骨架需要同时解决四类问题：

1. 产品信息放在哪里，如何长期维护。
2. Figma 设计输入和导出参考如何进入仓库且不被误当作正式代码。
3. Codex 在开始任务时应先读哪些内容，按什么顺序推进。
4. 后续真正进入实现阶段时，如何通过 spec、plan、Worktree 把过程管起来。

## 3. 非目标

本任务明确不包含以下内容：

1. 不建立任何前端、后端、桌面端、移动端或服务端技术栈。
2. 不创建 `package.json`、`pyproject.toml`、`Cargo.toml`、`go.mod` 等技术栈入口文件。
3. 不安装依赖，不配置运行时环境，不生成示例业务代码。
4. 不在本阶段创建具体功能模块、页面、接口、数据库结构或测试用例。
5. 不在本阶段创建额外 Worktree，也不要求提交 commit。

## 4. 设计原则

### 4.1 文档先于实现

仓库必须优先承载产品定义、设计输入、执行规范，而不是先承载代码框架。任何真实功能开发，都应基于仓库已有文档进入 spec、plan、execution 流程。

### 4.2 输入与正式实现分离

Figma 导出代码、截图、链接、节点信息都属于参考输入，不能与项目正式实现目录混放。正式代码未来只能进入项目自己的 `src/` 等正式目录。

### 4.3 对 Codex 可读、可执行

仓库结构需要让 Codex 能通过少量固定入口理解上下文：

1. 先看 `AGENTS.md` 知道规则。
2. 再看 `docs/product/*` 理解产品目标和约束。
3. 再看 `docs/ux/*` 理解设计索引和 Figma 链接。
4. 如有必要，再看 `design/figma-export/` 下的参考输入。
5. 再开始 `brainstorming -> spec -> plan -> Worktree execution`。

### 4.4 技术栈中立

骨架必须不预设 React、Vue、Node、Python、Rust、Electron 等实现栈。所有目录与模板应围绕协作流程设计，而不是围绕某种框架设计。

### 4.5 模板必须可直接使用

模板文档不能只是空文件。每个模板必须为后续填写提供明确章节、填写说明和使用边界，避免仓库看似齐全但实际上不可用。

## 5. 推荐方案

本规格采用“文档优先的标准骨架”方案。

该方案将仓库划分为六类区域：

1. 根目录入口区：`README.md`、`AGENTS.md`、`.gitignore`
2. 产品真源区：`docs/product/*`
3. UX 与设计索引区：`docs/ux/*`
4. Superpowers 过程资产区：`docs/superpowers/specs/`、`docs/superpowers/plans/`
5. 设计参考输入区：`design/figma-export/`
6. 规则与未来实现区：`rules/`、`src/`、`tests/`、`scripts/`、`.codex/`

选择该方案的原因：

1. 与目标工作流完全一致。
2. 对人类协作者和 Codex 都容易理解。
3. 便于未来接入任意技术栈，而不需要重做仓库基础结构。
4. 既能保证规范性，又不会在起步阶段过度治理。

## 6. 目标仓库信息架构

### 6.1 根目录职责

根目录保留最少但最关键的入口：

1. `README.md` 说明仓库定位、推荐工作流、首次使用步骤。
2. `AGENTS.md` 说明 Codex 执行入口与强制规则。
3. `.gitignore` 只保留通用、保守的忽略规则。

根目录不承载冗长 PRD、设计细节或具体技术实现说明，避免入口文件膨胀。

### 6.2 产品文档区职责

`docs/product/` 作为产品真源，承载长期维护的产品信息：

1. `vision.md` 说明产品愿景、目标用户、核心价值。
2. `prd.md` 说明需求范围、用户场景、验收口径。
3. `non-goals.md` 说明当前阶段明确不做的内容。
4. `constraints.md` 说明业务、协作、设计、合规、性能等边界。
5. `decision-log.md` 记录关键决策及原因。

该区域是后续 Codex 做任何产品相关任务时的首要阅读对象。

### 6.3 UX 文档区职责

`docs/ux/` 负责把设计输入“结构化索引化”，而不是直接堆原始导出物：

1. `export-index.md` 记录功能到 Figma 导出目录、正式实现目录、当前状态、备注的映射关系。
2. `figma-links.md` 记录精确的 Figma 文件、页面、节点链接。
3. `screenshots/` 只做截图占位目录。

该区域的作用是帮助人和 Codex 快速定位设计输入，不承担正式实现职责。

### 6.4 Figma 导出参考区职责

`design/figma-export/` 专门存放 Figma 导出代码或其他参考资源。该目录中的内容被定义为“参考实现输入”：

1. 可以阅读、引用、比对。
2. 不能默认视为项目正式代码。
3. 除非明确要求刷新导出，否则不应直接修改原始导出文件。
4. 正式实现仍应进入项目自己的 `src/`。

### 6.5 Superpowers 过程资产区职责

`docs/superpowers/` 用于沉淀任务执行过程中的正式中间产物：

1. `specs/` 存放经 `brainstorming` 产出的规格文档。
2. `plans/` 存放经 `writing-plans` 产出的实施计划。

该区域是实现前置门禁的一部分。对于新功能和较大改动，必须先有 spec，再有 plan，经过批准后才能进入实现。

### 6.6 规则与未来实现区职责

1. `rules/design-system-rules.md` 用于沉淀设计系统规则。
2. `src/` 为未来正式实现目录。
3. `tests/` 为未来测试目录。
4. `scripts/` 为未来脚本目录。
5. `.codex/README.md` 说明 Codex App 中 Local environments、setup script、actions 的定位与后续配置方式。

这些区域在本任务中只建立边界和说明，不引入任何具体技术栈。

## 7. AGENTS.md 的设计要求

`AGENTS.md` 必须保持简短、明确、可执行，只承担“统一入口和执行规则”职责，不承担 PRD、架构说明或知识库全集职责。

其核心规则必须覆盖：

1. 开始任务前先读 `docs/product/*`。
2. 再读 `docs/ux/export-index.md`。
3. 如任务涉及对应设计输入，再读 `design/figma-export/` 下相关目录。
4. 新功能和较大改动必须先走 `brainstorming`。
5. spec 写入 `docs/superpowers/specs/`。
6. plan 写入 `docs/superpowers/plans/`。
7. spec 和 plan 在未批准前不得实现。
8. 实现阶段使用 Codex App 的 Worktree 线程。
9. 一个 Worktree 只负责一个 task group。
10. 完成前必须验证，合并前必须 review。

## 8. 模板文件设计要求

### 8.1 README.md

需要承担四个职责：

1. 说明这是一个中型项目标准仓库。
2. 说明推荐工作流：
   1. GPT 产产品文档。
   2. Figma 导出源码放到 `design/figma-export/`。
   3. Codex + Superpowers 基于仓库文档做 spec、plan、execution。
   4. 真正功能开发使用 Codex App Worktree。
3. 说明首次使用步骤。
4. 帮助新成员快速理解“哪些目录放什么”。

### 8.2 docs/product/*

每个文件都必须是真正可填写、可维护的模板：

1. 有明确章节标题。
2. 有填写说明或示例提示。
3. 能支撑后续迭代，而不是一次性文档。
4. 不出现空白文件或无意义占位。

### 8.3 docs/ux/*

必须强调“索引化”和“精确引用”：

1. `export-index.md` 面向功能与目录映射。
2. `figma-links.md` 面向精确链接沉淀。
3. `screenshots/` 仅做占位，不在当前阶段塞样例图。

### 8.4 design/figma-export/README.md

必须明确三件事：

1. 这里存放 Figma 导出代码或参考资源。
2. 这些内容是“参考实现输入”，不是生产真源。
3. 除非明确要求刷新导出，否则不要直接修改导出原始文件。

### 8.5 rules/design-system-rules.md

必须作为可长期维护的规则模板，至少包含：

1. 颜色与 token
2. 间距与排版
3. 组件复用原则
4. 禁止硬编码的规则
5. 何时允许偏离设计系统

### 8.6 .codex/README.md

必须只写说明，不伪造配置文件，并明确：

1. 真正的 Local environments 通过 Codex App 设置面板配置。
2. `setup script` 适用于新 Worktree 的初始化。
3. `actions` 适用于 Run、Test、Build 等常用命令。
4. 后续由人通过 Codex App Settings 生成真实配置。

## 9. 目录与文件边界

本任务最终实现阶段应创建并填充以下结构：

```text
README.md
AGENTS.md
.gitignore
docs/product/vision.md
docs/product/prd.md
docs/product/non-goals.md
docs/product/constraints.md
docs/product/decision-log.md
docs/ux/export-index.md
docs/ux/figma-links.md
docs/ux/screenshots/.gitkeep
docs/superpowers/specs/.gitkeep
docs/superpowers/plans/.gitkeep
design/figma-export/README.md
design/figma-export/.gitkeep
rules/design-system-rules.md
src/.gitkeep
tests/.gitkeep
scripts/.gitkeep
.codex/README.md
```

说明：

1. 该清单是本任务目标骨架的正式范围。
2. `src/`、`tests/`、`scripts/` 只建立目录占位，不生成代码。
3. 不额外引入栈相关目录和配置。

## 10. Git 与执行约束

由于当前目录尚未初始化为 Git 仓库，真正进入执行阶段并获得“批准执行”后，应先执行 Git 初始化，再创建仓库骨架。

执行阶段必须遵守：

1. 不安装依赖。
2. 不生成栈配置文件。
3. 不生成业务代码。
4. 不提交 commit，除非用户明确要求“提交”。
5. 不开启额外 Worktree；本任务先在当前线程完成标准仓库搭建。
6. 后续真实功能开发再使用原生 Worktree 线程。

## 11. 验收标准

当进入执行阶段后，本任务应满足以下验收标准：

1. 所有指定目录和文件被创建。
2. 所有模板文件都有明确用途和可填写结构。
3. `README.md` 能让新成员理解仓库定位和首轮使用方式。
4. `AGENTS.md` 能让 Codex 按统一顺序读取文档并执行流程。
5. `design/figma-export/README.md` 明确区分参考输入与正式实现。
6. `rules/design-system-rules.md` 可直接作为设计系统规则维护入口。
7. `.codex/README.md` 明确说明真实配置由 Codex App Settings 管理。
8. 整个仓库不引入任何具体技术栈假设。

## 12. 风险与控制

### 风险 1：模板写成空壳

如果模板只有标题没有填写引导，仓库表面完整，实际无法支撑后续协作。

控制方式：

1. 每个模板都提供明确章节。
2. 每个模板都能直接用于首次填写。
3. 不使用无意义占位语。

### 风险 2：Figma 导出被误当作正式代码

如果目录边界和说明不明确，后续实现可能直接建立在导出文件之上，导致维护混乱。

控制方式：

1. 将 Figma 导出单独放入 `design/figma-export/`。
2. 在 `README.md`、`AGENTS.md`、`design/figma-export/README.md` 中重复强调其“参考输入”身份。

### 风险 3：流程规则只写在对话里，不写进仓库

如果 spec、plan、approval、Worktree 的规则只存在于一次聊天中，后续线程会丢失上下文。

控制方式：

1. 把规则固化到 `AGENTS.md`。
2. 把过程资产位置固化到 `docs/superpowers/`。
3. 把首次使用流程固化到 `README.md`。

### 风险 4：仓库骨架偷偷带入技术栈偏见

如果在骨架阶段加入某种框架目录或命令，后续会把团队带向未确认的实现路线。

控制方式：

1. 只保留通用目录。
2. 只写流程与边界，不写具体框架入口。

## 13. 后续衔接

本规格获批后，下一步不是直接实现，而是编写实施计划文件：

`docs/superpowers/plans/2026-04-07-standard-repo-bootstrap.md`

该计划需要：

1. 细化每个文件的创建步骤。
2. 标明精确路径。
3. 说明每个文件的职责。
4. 区分模板文件与正式入口文件。
5. 在获得“批准执行”前，不落地任何仓库骨架文件。
