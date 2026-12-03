# kiro-spec 共用约定

本套技能参考官方 Kiro Specs 文档，供 Codex 和 Claude Code 使用。正文格式、生成路径和阶段门遵循本仓库的约定。见 [Kiro Specs](https://kiro.dev/docs/specs/)。

## 产物位置

所有正式规格写在当前项目根目录下的 `.codex/specs/<名称>/`。`<名称>` 由规格标题转写为 kebab-case。一仓可以有多份规格，每份一个子目录。规格应和代码一起纳入版本库，敏感信息和生产配置留在各自的管理位置。

- 功能规格（Requirements-First、Design-First、Quick Spec）生成 `requirements.md`、`design.md`、`tasks.md`。
- 缺陷规格生成 `bugfix.md`、`design.md`、`tasks.md`。

每份规格另有本地阶段门元数据 `spec.yaml`，记录名称、标题、工作流、当前阶段和批准状态。

Kiro 的 `.config.kiro` 常见字段为 `specId`（UUID）、`workflowType`（`requirements-first` 或 `design-first`）和 `specType`（`feature` 或 `bugfix`）。它与 `spec.yaml` 中的工作流信息有对应关系，但不记录本地 `phase` 和 `approval`。少数扩展配置出现过 `designArtifacts`，本套技能无需该字段。生成规格时省略 `.config.kiro` 和 `tasks.meta.json`。

Plan mode 的计划只在用户要求留档时写到 `.codex/plans/<名称>.md`，放在规格目录之外。

若用户只用名称引用规格，在 `.codex/specs/` 下查找同名目录。唯一匹配时继续，有多个候选时列出请用户选择，找不到时询问。

## 工作流与不可切换

创建规格时选定一种工作流并写入 `spec.yaml`。需要换工作流时，另建一份规格。

| `workflow` | 写作顺序和阶段门 | Kiro 配置中的对应值 |
| --- | --- | --- |
| `requirements-first` | 需求、设计、任务，逐阶段确认 | `workflowType: requirements-first`，`specType: feature` |
| `design-first-high` / `design-first-low` | 先写所选层级的设计，再反推可行需求，最后写任务，逐阶段确认 | 均为 `workflowType: design-first`，`specType: feature` |
| `quick-spec` | 澄清后一次写完三件套，中间无审批门，正文终态与 Requirements-First 相同 | 官方配置中未见 `workflowType: quick-spec`，此值用于本套技能路由 |
| `bugfix` | 缺陷需求、设计、任务，逐阶段确认。根因指向大功能时另开功能规格 | 实产使用 `workflowType: requirements-first`，`specType: bugfix` |

Plan mode 先澄清并只读查看代码，写出计划，等用户批准后再实现。

## 阶段门

除 Quick Spec 的中间阶段外，每写完或改完一份正式文件，把全文或本次完整 diff 交给用户确认，等待明确批准。只收到「继续」且无法确定是否批准该文件时，先问清。批准后先更新 `spec.yaml` 再推进。直接在对话里收集修改意见，改完后再次确认。

每次向用户交付文件或 diff 并停下时，必须在用户可见的回复末尾用短句说清当前在等什么（例如明确批准哪份文件），以及下一步要调用的 `$技能名` 和用途。调用涉及已有规格时，提示须带上规格的 kebab-case 名称，例如 `$kiro-spec-new 继续 csv-export`、`$kiro-spec-run 实现 csv-export` 或 `$kiro-spec-analyze 检查 csv-export 的需求`。用户只提供规格名称时，仍按「产物位置」的规则在 `.codex/specs/` 下查找。

任务获批后才能开始按规格改代码。Quick Spec 一次写完三份文件后，等用户确认可以开始实现。用户明确要求接着执行时即可进入实现。

部署、修改生产配置和推送到远程均需用户明确要求。

## 需求与编号

功能规格按「需求 N」组织，每条需求包含用户故事和「验收标准」，术语统一收在术语表中。用户故事使用自然语言，EARS 只用于验收标准的有序列表。列表显示 `1.`、`2.` 等序号，设计和任务使用 `N.M` 追踪，其中 `N` 是需求号，`M` 是该需求下的验收标准序号。

缺陷规格在「简介」说明影响和已知线索，需要限定范围时也写在简介里。「缺陷分析」按 `1.x`、`2.x`、`3.x` 记录当前行为、期望行为、不变行为。当前行为用复现条件和实际结果描述，期望行为用 `SHALL`，不变行为用 `SHALL CONTINUE TO`。设计和任务直接引用这些编号。句式见 [ears.md](ears.md)。

## 设计结构

规格中的 `design.md` 记录技术方案。前端工作涉及视觉设计时，另按项目与全局的 `DESIGN.md` 执行。

- Requirements-First、Quick Spec 和 Design-First High Level 使用七段模板，顺序为概述、架构、组件与接口、数据模型、正确性属性、错误处理、测试策略。确有被拒绝的方案时，可在概述交代理由，或另增「已考虑但未采用的方案」。见 [design.md 模板](templates/design.md)。
- Design-First Low Level 依次写概述、主算法/工作流（时序图）、核心接口与类型、关键函数与形式化说明、算法摘要、使用示例。将正确性属性和对应验收标准纳入「关键函数与形式化说明」，便于转成测试。High Level 和 Low Level 都写入同名 `design.md`。
- Bugfix 写入同名 `design.md`，按缺陷条件、期望行为、根因、正确性属性、修复实现和测试策略展开。见 [缺陷设计模板](templates/design-bugfix.md)。

Design-First 的设计早于需求时，先注明属性对应的行为。在反推需求时补齐 `N.M` 引用，并核对设计与需求一致后再编写任务。

## 任务与执行

在 `tasks.md` 用顶级复选任务 `1.`、`2.` 和嵌套子任务 `1.1`、`1.2` 表达实施顺序与依赖。实现子任务用 `_Requirements: N.M_` 追踪验收标准。属性测试任务写明 `**属性 1：<标题>**` 和 `**Validates: Requirements N.M**`，与设计中的正确性属性对齐。可选项写成 `- [ ]* 1.2`。见 [tasks.md 模板](templates/tasks.md)。

`kiro-spec-run` 默认按顶级任务序号分波，每波内按子任务序号执行，可选的 `*` 任务仅在用户要求执行时纳入。波次从任务列表推导。完成或失败时写回任务状态。失败时报告原因和已完成项，等待处理。

## 分析、同步与正确性

`kiro-spec-analyze` 交叉检查功能规格的 `requirements.md`。Requirements-First 在进入设计前检查。Design-First 在反推需求后、写任务前检查。Quick Spec 可在三份文件生成后检查，若改动需求，先同步再实现。发现问题先交给用户确认。

需求或设计改动后，使用 `kiro-spec-sync` 同步相关设计和任务中的要求引用及正确性属性，先给出完整 diff，确认后写入。保留仍然适用的已完成任务状态。

`kiro-spec-correctness` 对照设计中的正确性属性和任务里标明的属性测试，用对应 `N.M` 条目的 EARS 行为核对测试预期，并在项目已有测试栈中运行。项目没有可用测试栈时，提供测试文件和运行方法。引入新测试框架需用户明确要求。

## 语言

与用户沟通、规格正文用简体中文，EARS 关键字保留英文。代码、标识符和仓库约定跟随当前项目。Kiro 实产可随用户语言变化，本套技能的正文统一使用简体中文。
