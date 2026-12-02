# 如何使用 kiro-spec

本套技能在 Codex 和 Claude Code 中复刻 [Kiro Specs](https://kiro.dev/docs/specs/) 的工作流与产物格式。共用约定见 [conventions.md](conventions.md)、[ears.md](ears.md) 和 [templates/](templates/)。

## 前提

1. 先按仓库根目录 [README.md](../README.md) 的说明，把技能软链到 `~/.agents/skills`（必须包含 `kiro-spec-shared`，不要单独调用它）。
2. 在**目标项目仓库**里新开一轮 Codex 或 Claude Code。Codex 用 `$技能名`，Claude Code 用 `/技能名`。
3. 正式规格写在当前项目根目录的 `.codex/specs/<名称>/`，不要写到 `.kiro/specs/`。

## 选哪个技能

|情景|技能|
| --- | --- |
|为新功能建规格，或推进已有功能规格的下一阶段（Requirements-First 或 Design-First）|`$kiro-spec-new`|
|一次生成需求、设计和任务，中间不设审批门|`$kiro-spec-quick`|
|用规格方式修 bug|`$kiro-spec-bugfix`|
|先出计划，批准后再改代码，不生成正式三份规格文件|`$kiro-spec-plan`|
|按已批准的 `tasks.md` 分波实现|`$kiro-spec-run`|
|进入设计前，交叉检查功能需求|`$kiro-spec-analyze`|
|需求或设计改动之后，同步 `tasks.md`|`$kiro-spec-sync`|
|按 EARS 需求生成或运行属性测试|`$kiro-spec-correctness`|

Claude Code 将 `$` 换成 `/` 即可，例如 `/kiro-spec-new`。

## 典型流程

### 标准功能（Requirements-First 或 Design-First）

```text
$kiro-spec-new 为导出 CSV 建一份 Requirements-First 规格
```

若未指定工作流，技能会请你在 Requirements-First、以及 Design-First 的 High Level / Low Level 之间选择，不会擅自选定。Requirements-First 先写 `requirements.md`，再写 `design.md`，再写 `tasks.md`。Design-First 先写设计，再反推可行需求，再写任务。

每一阶段写完后会停下，把全文交给你确认；明确批准后才进入下一阶段。写设计前可以先跑 `$kiro-spec-analyze`。任务获批后，用 `$kiro-spec-run` 开始实现。

已创建的规格不能中途换工作流。若要换，另开一份新规格。

### Quick Spec

```text
$kiro-spec-quick 为导出 CSV 一次生成需求、设计和任务
```

会先澄清问题，再一次写入三份正式文件，中间没有审批门。生成后仍可修改；改需求或设计后用 `$kiro-spec-sync` 同步任务。未确认可以开始实现前不要改代码。

### 修 bug

```text
$kiro-spec-bugfix 修复导出 CSV 时金额丢失精度
```

先写 `bugfix.md`（当前错误、复现步骤、期望行为与不变行为），再写设计和任务，每一阶段都要确认。不变行为使用 `THE SYSTEM SHALL CONTINUE TO`。不能把 Bugfix 规格直接改成功能规格；若根因是一个大功能，应另开 `$kiro-spec-new`。

### 只做计划

```text
$kiro-spec-plan 计划如何给导出增加进度提示
```

先澄清并只读查看代码，写出完整计划等你批准后再改代码。不写 `.codex/specs/` 下的正式三份文件。若要留档，写到 `.codex/plans/<名称>.md`。适合大约一次可完成的中小改动。

## 阶段门与执行

除 Quick Spec 的中间阶段外，每写完一份正式文件都要等你明确批准。只说「继续」但未说明批准该文件时，技能会先问清。任务未批准前不会开始改代码。

`$kiro-spec-run` 按 `tasks.md` 中的依赖分波执行，同一波可以并行推进互不依赖的任务，波与波之间按顺序。失败会停下报告，不擅自跳过。

改完需求或设计后，不要默默改 `tasks.md`，应使用 `$kiro-spec-sync`。

## 产物说明

- 功能规格：`requirements.md`、`design.md`、`tasks.md`
- 修 bug：`bugfix.md`、`design.md`、`tasks.md`
- 每份规格还有 `spec.yaml`，记录工作流、阶段和批准状态
- 这里的 `design.md` 是技术方案，不是视觉设计。若项目或全局另有视觉 `DESIGN.md`，做前端时先读那份文件
- 需求使用 EARS 句式，关键字用英文，描述用简体中文，见 [ears.md](ears.md)
- 规格应和代码一起纳入版本库；一仓可以有多份规格
