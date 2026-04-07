# Standard Repo Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在不绑定任何具体技术栈、不生成业务代码的前提下，为当前目录建立一套可直接投入产品文档维护、Figma 参考输入管理、Codex + Superpowers 协作执行的标准仓库骨架。

**Architecture:** 先初始化 Git 仓库并建立文档优先的目录边界，再分别创建根入口文件、产品模板、UX 索引、设计输入说明、规则模板与未来实现占位目录。所有文档以中文为主，通过 `README.md`、`AGENTS.md` 和 `docs/` 目录把“输入在哪里、过程产物在哪里、实现应如何受控”明确下来。

**Tech Stack:** Git、Markdown、纯文本目录骨架、Codex App 工作流约定；不引入任何前后端或运行时技术栈。

---

## 文件结构映射

### 正式入口文件

- `README.md`
  - 类型：正式入口
  - 职责：说明仓库定位、推荐工作流、首次使用步骤、目录分工。
- `AGENTS.md`
  - 类型：正式入口
  - 职责：作为 Codex 的统一入口，定义阅读顺序、spec/plan 审批门禁、Worktree 使用边界、验证与 review 要求。
- `.gitignore`
  - 类型：正式入口
  - 职责：提供通用且保守的忽略规则，不带技术栈偏见。

### 产品文档模板

- `docs/product/vision.md`
  - 类型：模板
  - 职责：沉淀产品愿景、目标用户、核心价值、阶段目标。
- `docs/product/prd.md`
  - 类型：模板
  - 职责：沉淀功能范围、用户场景、关键流程、验收标准。
- `docs/product/non-goals.md`
  - 类型：模板
  - 职责：明确当前阶段不做的内容，约束范围蔓延。
- `docs/product/constraints.md`
  - 类型：模板
  - 职责：记录业务、协作、设计、技术、合规等边界。
- `docs/product/decision-log.md`
  - 类型：模板
  - 职责：记录关键决策、背景、结论、影响范围与变更时间。

### UX 与设计输入索引

- `docs/ux/export-index.md`
  - 类型：模板
  - 职责：维护功能模块与 Figma 导出目录、正式实现目录、状态、备注的对应关系。
- `docs/ux/figma-links.md`
  - 类型：模板
  - 职责：沉淀精确的 Figma 文件、页面、节点链接与用途说明。
- `docs/ux/screenshots/.gitkeep`
  - 类型：占位目录文件
  - 职责：保留截图目录结构，不放样例资源。

### Superpowers 过程资产

- `docs/superpowers/specs/.gitkeep`
  - 类型：占位目录文件
  - 职责：保证规格文档目录进入版本控制。
- `docs/superpowers/plans/.gitkeep`
  - 类型：占位目录文件
  - 职责：保证实施计划目录进入版本控制。

### 设计参考输入

- `design/figma-export/README.md`
  - 类型：正式说明
  - 职责：说明导出代码和资源是“参考实现输入”，不是正式代码，并限制直接修改原始导出文件。
- `design/figma-export/.gitkeep`
  - 类型：占位目录文件
  - 职责：保留导出目录进入版本控制。

### 规则与未来实现区

- `rules/design-system-rules.md`
  - 类型：模板
  - 职责：维护设计系统规则，覆盖颜色与 token、间距与排版、组件复用、硬编码禁令、允许偏离条件。
- `src/.gitkeep`
  - 类型：占位目录文件
  - 职责：保留未来正式实现目录，不引入技术栈入口。
- `tests/.gitkeep`
  - 类型：占位目录文件
  - 职责：保留未来测试目录，不引入测试框架。
- `scripts/.gitkeep`
  - 类型：占位目录文件
  - 职责：保留未来脚本目录，不预设脚本语言。
- `.codex/README.md`
  - 类型：正式说明
  - 职责：说明 Codex App 中 Local environments、setup script、actions 的真实配置入口与用途，不伪造本地配置文件。

## Task 1: 初始化 Git 并建立基础目录

**Files:**
- Create: `.git/`（由 `git init` 生成）
- Create: `docs/product/`
- Create: `docs/ux/screenshots/`
- Create: `docs/superpowers/specs/`
- Create: `docs/superpowers/plans/`
- Create: `design/figma-export/`
- Create: `rules/`
- Create: `src/`
- Create: `tests/`
- Create: `scripts/`
- Create: `.codex/`

- [ ] **Step 1: 确认当前目录仍不是 Git 仓库**

Run: `git status --short --branch`
Expected: 输出 `fatal: not a git repository`，证明初始化尚未发生。

- [ ] **Step 2: 初始化 Git 仓库**

Run: `git init`
Expected: 输出 `Initialized empty Git repository` 或同等含义提示。

- [ ] **Step 3: 建立执行所需目录**

Run:

```bash
mkdir -p \
  docs/product \
  docs/ux/screenshots \
  docs/superpowers/specs \
  docs/superpowers/plans \
  design/figma-export \
  rules \
  src \
  tests \
  scripts \
  .codex
```

Expected: 命令成功返回，无报错。

- [ ] **Step 4: 复查目录骨架**

Run: `find . -maxdepth 3 -type d | sort`
Expected: 输出中包含 `docs/product`、`docs/ux/screenshots`、`docs/superpowers/specs`、`docs/superpowers/plans`、`design/figma-export`、`rules`、`src`、`tests`、`scripts`、`.codex`。

## Task 2: 创建根目录正式入口文件

**Files:**
- Create: `README.md`
- Create: `AGENTS.md`
- Create: `.gitignore`

- [ ] **Step 1: 写入 `README.md`**

文件必须包含以下内容结构与要点：

```text
# 仓库标题

## 1. 仓库定位
- 明确这是“中型项目标准仓库”
- 明确当前仓库优先承载文档、流程和设计输入
- 明确当前阶段不绑定技术栈、不直接承载业务代码

## 2. 推荐工作流
1. GPT 产产品文档
2. Figma 导出源码放入 design/figma-export/
3. Codex + Superpowers 基于仓库文档产出 spec / plan / execution
4. 真正功能开发使用 Codex App Worktree

## 3. 首次使用步骤
1. 先填写 docs/product/*
2. 再补充 docs/ux/export-index.md 与 docs/ux/figma-links.md
3. 如有 Figma 导出，放入 design/figma-export/
4. 再由 Codex 基于文档进入 brainstorming、spec、plan
5. 批准后再在 Worktree 执行实现

## 4. 目录说明
- 根目录入口文件用途
- docs/product/ 用途
- docs/ux/ 用途
- docs/superpowers/ 用途
- design/figma-export/ 用途
- rules/ 用途
- src/ tests/ scripts/ 的未来职责
```

要求：全文中文；措辞简洁；读者是新加入项目的人和新开的 Codex 线程。

- [ ] **Step 2: 写入 `AGENTS.md`**

文件必须包含以下规则，保持简短、明确、可执行：

```text
# Codex 入口规则

## 开始前必读
1. 先读 docs/product/*
2. 再读 docs/ux/export-index.md
3. 如任务涉及对应设计输入，再读 design/figma-export/ 下相关目录

## 任务流程
1. 新功能和较大改动必须先做 brainstorming
2. spec 写入 docs/superpowers/specs/
3. plan 写入 docs/superpowers/plans/
4. spec 与 plan 未获批准前不得实现

## 实现约束
1. 实现阶段使用 Codex App 的 Worktree 线程
2. 一个 Worktree 只负责一个 task group
3. 完成前必须验证
4. 合并前必须 review
```

要求：不要把 PRD 内容塞进这个文件；不要超过“入口说明”所需篇幅。

- [ ] **Step 3: 写入 `.gitignore`**

文件必须只包含通用、保守的忽略规则，建议覆盖：

```text
# 操作系统垃圾文件
.DS_Store
Thumbs.db
Desktop.ini

# 编辑器和临时文件
.idea/
.vscode/
*.swp
*.swo
*~

# 日志与通用本地输出
*.log
tmp/
temp/

# 环境变量与本地私密配置
.env
.env.*

# 常见缓存目录
.cache/
```

要求：不要加入明显偏向某个技术栈的大段忽略模板。

- [ ] **Step 4: 校验根目录文件存在**

Run: `ls -la README.md AGENTS.md .gitignore`
Expected: 三个文件都存在并可读。

## Task 3: 创建产品文档模板

**Files:**
- Create: `docs/product/vision.md`
- Create: `docs/product/prd.md`
- Create: `docs/product/non-goals.md`
- Create: `docs/product/constraints.md`
- Create: `docs/product/decision-log.md`

- [ ] **Step 1: 写入 `docs/product/vision.md`**

文件结构必须包含：

```text
# 产品愿景

## 1. 产品一句话定义
## 2. 目标用户
## 3. 用户核心问题
## 4. 我们提供的核心价值
## 5. 当前阶段目标
## 6. 长期演进方向
## 7. 不应偏离的产品原则
```

每节下方给出简短填写提示，帮助首次填写。

- [ ] **Step 2: 写入 `docs/product/prd.md`**

文件结构必须包含：

```text
# 产品需求文档

## 1. 需求背景
## 2. 目标与成功标准
## 3. 用户角色
## 4. 关键使用场景
## 5. 范围定义
## 6. 详细需求列表
## 7. 验收标准
## 8. 依赖与风险
## 9. 版本记录
```

要求：让后续任务可以直接引用此文档做 spec 输入。

- [ ] **Step 3: 写入 `docs/product/non-goals.md`**

文件结构必须包含：

```text
# 非目标

## 1. 当前阶段明确不做的事项
## 2. 容易被误加进来的内容
## 3. 以后也不一定要做的内容
## 4. 为什么这些内容暂时不做
```

要求：帮助团队控制范围蔓延。

- [ ] **Step 4: 写入 `docs/product/constraints.md`**

文件结构必须包含：

```text
# 约束条件

## 1. 业务约束
## 2. 协作流程约束
## 3. 设计输入约束
## 4. 技术与平台约束
## 5. 合规与安全约束
## 6. 交付节奏约束
```

要求：明确写出“当前阶段不预设具体技术栈”的边界。

- [ ] **Step 5: 写入 `docs/product/decision-log.md`**

文件结构必须包含：

```text
# 决策记录

## 使用方式
- 每条决策记录一行或一段
- 记录日期、主题、结论、原因、影响范围

## 决策表
| 日期 | 主题 | 结论 | 原因 | 影响范围 |
```

要求：开箱即可记录项目关键决策。

- [ ] **Step 6: 校验产品模板文件存在**

Run: `find docs/product -maxdepth 1 -type f | sort`
Expected: 输出中包含五个 Markdown 文件。

## Task 4: 创建 UX 索引与链接模板

**Files:**
- Create: `docs/ux/export-index.md`
- Create: `docs/ux/figma-links.md`
- Create: `docs/ux/screenshots/.gitkeep`

- [ ] **Step 1: 写入 `docs/ux/export-index.md`**

文件结构必须包含：

```text
# Figma 导出索引

## 使用说明
- 每个功能模块一条记录
- 标明设计输入目录与正式实现目录的映射关系

## 索引表
| 功能模块 | Figma 导出目录 | 正式实现目录 | 当前状态 | 备注 |
```

要求：状态栏支持填写“未导出、已导出待整理、可作为参考输入、已完成正式实现”等清晰状态。

- [ ] **Step 2: 写入 `docs/ux/figma-links.md`**

文件结构必须包含：

```text
# Figma 链接记录

## 使用说明
- 记录精确文件链接、页面链接、节点链接
- 为每个链接标明用途和关联功能

## 链接表
| 功能模块 | Figma 文件 / 页面 / 节点 | 用途说明 | 关联导出目录 | 备注 |
```

要求：强调要保留精确节点链接，而不是只写模糊的文件首页链接。

- [ ] **Step 3: 创建 `docs/ux/screenshots/.gitkeep`**

Run: `touch docs/ux/screenshots/.gitkeep`
Expected: 文件创建成功。

- [ ] **Step 4: 校验 UX 区域结构**

Run: `find docs/ux -maxdepth 2 \\( -type f -o -type d \\) | sort`
Expected: 输出中包含两个 Markdown 文件和 `screenshots/.gitkeep`。

## Task 5: 创建 Superpowers 占位文件

**Files:**
- Create: `docs/superpowers/specs/.gitkeep`
- Create: `docs/superpowers/plans/.gitkeep`

- [ ] **Step 1: 创建 `docs/superpowers/specs/.gitkeep`**

Run: `touch docs/superpowers/specs/.gitkeep`
Expected: 文件创建成功。

- [ ] **Step 2: 创建 `docs/superpowers/plans/.gitkeep`**

Run: `touch docs/superpowers/plans/.gitkeep`
Expected: 文件创建成功。

- [ ] **Step 3: 校验 Superpowers 目录结构**

Run: `find docs/superpowers -maxdepth 2 \\( -type f -o -type d \\) | sort`
Expected: 输出中包含 `specs/.gitkeep`、`plans/.gitkeep`，以及已存在的规格与计划文档。

## Task 6: 创建设计参考输入说明

**Files:**
- Create: `design/figma-export/README.md`
- Create: `design/figma-export/.gitkeep`

- [ ] **Step 1: 写入 `design/figma-export/README.md`**

文件必须包含以下内容：

```text
# Figma 导出参考目录

## 1. 目录用途
- 存放 Figma 导出代码或参考资源

## 2. 重要边界
- 这些内容是“参考实现输入”
- 它们不是生产真源
- 正式实现必须进入项目自己的 src/

## 3. 修改规则
- 除非明确要求刷新导出，否则不要直接修改导出原始文件
- 如需整理理解，应优先在 docs/ux/ 中补索引或备注

## 4. 建议组织方式
- 按功能模块或页面建立子目录
- 保持导出来源可追溯
```

要求：这份说明必须足够明确，防止团队把导出代码当成正式代码继续开发。

- [ ] **Step 2: 创建 `design/figma-export/.gitkeep`**

Run: `touch design/figma-export/.gitkeep`
Expected: 文件创建成功。

- [ ] **Step 3: 校验设计参考输入目录**

Run: `find design/figma-export -maxdepth 2 \\( -type f -o -type d \\) | sort`
Expected: 输出中包含 `README.md` 和 `.gitkeep`。

## Task 7: 创建设计系统规则模板

**Files:**
- Create: `rules/design-system-rules.md`

- [ ] **Step 1: 写入 `rules/design-system-rules.md`**

文件结构必须包含：

```text
# 设计系统规则

## 1. 使用说明
## 2. 颜色与 token
## 3. 间距与排版
## 4. 组件复用原则
## 5. 禁止硬编码的规则
## 6. 允许偏离设计系统的条件
## 7. 变更记录
```

每节下方要有可直接填写的指导语，例如：
- 颜色与 token：记录命名方式、语义层级、禁止直接写裸色值的条件
- 间距与排版：记录字号、字重、行高、间距等级与使用边界
- 组件复用原则：记录优先复用、何时扩展、何时新建
- 允许偏离条件：记录业务紧急例外、实验功能例外、设计确认前提

- [ ] **Step 2: 校验规则文件存在**

Run: `ls -la rules/design-system-rules.md`
Expected: 文件存在并可读。

## Task 8: 创建未来实现占位目录与 Codex 说明

**Files:**
- Create: `src/.gitkeep`
- Create: `tests/.gitkeep`
- Create: `scripts/.gitkeep`
- Create: `.codex/README.md`

- [ ] **Step 1: 创建 `src/.gitkeep`、`tests/.gitkeep`、`scripts/.gitkeep`**

Run:

```bash
touch src/.gitkeep tests/.gitkeep scripts/.gitkeep
```

Expected: 三个文件创建成功。

- [ ] **Step 2: 写入 `.codex/README.md`**

文件结构必须包含：

```text
# Codex 配置说明

## 1. 目的
- 说明本目录用于记录 Codex App 配置约定

## 2. Local environments
- 说明真正的 Local environments 通过 Codex App 设置面板配置
- 本仓库不手写伪配置文件冒充真实环境配置

## 3. Setup script
- 说明 setup script 适用于新 Worktree 初始化
- 可用于安装依赖、生成本地缓存、准备开发环境
- 当前仓库骨架阶段暂不提供真实脚本

## 4. Actions
- 说明 actions 适用于 Run / Test / Build 等常用命令
- 当前仓库骨架阶段暂不固化技术栈命令

## 5. 后续维护方式
- 说明后续由人通过 Codex App Settings 生成真实配置
```

要求：只写说明，不创建 `.codex` 下的伪配置文件。

- [ ] **Step 3: 校验占位目录与 Codex 说明**

Run: `find src tests scripts .codex -maxdepth 2 \\( -type f -o -type d \\) | sort`
Expected: 输出中包含三个 `.gitkeep` 文件和 `.codex/README.md`。

## Task 9: 全量验证仓库骨架

**Files:**
- Verify: `README.md`
- Verify: `AGENTS.md`
- Verify: `.gitignore`
- Verify: `docs/product/vision.md`
- Verify: `docs/product/prd.md`
- Verify: `docs/product/non-goals.md`
- Verify: `docs/product/constraints.md`
- Verify: `docs/product/decision-log.md`
- Verify: `docs/ux/export-index.md`
- Verify: `docs/ux/figma-links.md`
- Verify: `docs/ux/screenshots/.gitkeep`
- Verify: `docs/superpowers/specs/.gitkeep`
- Verify: `docs/superpowers/plans/.gitkeep`
- Verify: `design/figma-export/README.md`
- Verify: `design/figma-export/.gitkeep`
- Verify: `rules/design-system-rules.md`
- Verify: `src/.gitkeep`
- Verify: `tests/.gitkeep`
- Verify: `scripts/.gitkeep`
- Verify: `.codex/README.md`

- [ ] **Step 1: 输出目录树**

Run:

```bash
find . -maxdepth 4 \\( -type f -o -type d \\) | sed 's#^./##' | sort
```

Expected: 输出中完整包含规格中定义的目标结构，且不出现 `package.json`、`pyproject.toml`、`Cargo.toml`、`go.mod` 等栈文件。

- [ ] **Step 2: 扫描是否误引入技术栈入口文件**

Run:

```bash
find . -maxdepth 2 \\( \
  -name 'package.json' -o \
  -name 'pyproject.toml' -o \
  -name 'Cargo.toml' -o \
  -name 'go.mod' -o \
  -name 'pom.xml' -o \
  -name 'build.gradle' \
\\)
```

Expected: 没有任何输出。

- [ ] **Step 3: 校验文档中是否出现不应保留的占位语**

Run:

```bash
rg -n 'TODO|TBD|待补充|稍后补充|实现细节待定' \
  README.md AGENTS.md docs rules design .codex || true
```

Expected: 没有命中；如果命中，必须立刻修正文档内容。

- [ ] **Step 4: 人工抽查关键边界**

逐项确认：
- `README.md` 明确写出推荐工作流和首次使用步骤
- `AGENTS.md` 明确写出阅读顺序、spec/plan 审批门禁、Worktree 规则
- `design/figma-export/README.md` 明确写出“参考实现输入”身份
- `.codex/README.md` 明确写出真实配置来自 Codex App Settings
- `rules/design-system-rules.md` 覆盖五类规则主题

- [ ] **Step 5: 准备交付说明，不提交**

交付时只输出：
- 实际创建的目录树
- 每个关键文件的用途
- 建议先修改的文件
- 一段用于启动第一个真实功能需求的总控线程中文提示词

要求：不执行 `git add`、`git commit`、`git push`，除非用户后续明确要求“提交”。

## 自检结论

### Spec 覆盖检查

- 规格中的根目录入口要求，已由 Task 2 覆盖。
- 规格中的产品模板要求，已由 Task 3 覆盖。
- 规格中的 UX 索引要求，已由 Task 4 覆盖。
- 规格中的 Superpowers 目录要求，已由 Task 5 覆盖。
- 规格中的 Figma 参考输入边界，已由 Task 6 覆盖。
- 规格中的设计系统规则模板要求，已由 Task 7 覆盖。
- 规格中的 `.codex/README.md` 要求和未来实现占位目录要求，已由 Task 8 覆盖。
- 规格中的 Git 初始化、技术栈中立、无业务代码、无提交约束，已由 Task 1 和 Task 9 覆盖。

### 占位语扫描结论

本计划未使用 `TODO`、`TBD`、`待补充`、`实现细节待定` 等未完成占位语。文中的“占位目录文件”仅表示 `.gitkeep` 的目录保留用途，不表示计划内容未完成。

### 一致性检查结论

- 所有文件路径与规格一致。
- 所有文件都已明确标注“模板”“正式入口”“正式说明”或“占位目录文件”属性。
- 计划没有引入任何技术栈依赖，也没有要求在批准执行前生成业务代码。
