---
name: kiro-spec-run
description: 当用户要按已批准的 tasks.md 实现规格，并按顶级任务序号分波执行时使用。
---

# 按规格执行任务

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`。

给出记录批准、继续实现或验证的调用提示时，带上规格名称。

1. 定位目标规格，读取 `spec.yaml` 和 `tasks.md`。若任务尚未批准，停下说明需先明确批准 `tasks.md`。提示按工作流回到 `$kiro-spec-new`、`$kiro-spec-bugfix` 或 `$kiro-spec-quick` 记录批准，再次调用 `$kiro-spec-run` 开始实现。任务获批前不要改代码。
2. 默认每个顶级任务为一波，按顶级任务序号推进。同一顶级任务下按子任务序号执行。带 `*` 的可选任务在用户要求执行时才纳入必做波次。波次由列表层级和序号推导。
3. 跳过已完成的工作，按 `_Requirements: N.M_` 核对实现目标。即使父任务已勾选，也要检查本次选中的子任务是否仍待执行。当前波次选中的任务完成后再开始下一波。子任务完成即勾选，父任务在本波选中的子任务及自身工作完成后勾选。失败项保持未勾选并记录失败原因。检查点执行列出的验证。
4. 任一任务失败则停下，在回复里报告原因和已完成项，并提示修复问题后再次调用 `$kiro-spec-run` 继续。只有用户明确要求时才跳过失败项继续后续波次。
5. 所有纳入的任务完成后更新 `spec.yaml` 的 `phase`，汇总实施和验收结果。若有属性测试，在回复末尾提示可调用 `$kiro-spec-correctness`，依据设计属性和任务中的 `Validates: Requirements N.M` 生成或运行属性测试。

只做 `tasks.md` 中的任务，不顺手重构或扩大范围。
