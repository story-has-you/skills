# 如何使用 kiro-spec

本套技能在 Codex 和 Claude Code 中提供 Kiro 风格的规格工作流。见 [共用约定](conventions.md)、[EARS 句式](ears.md) 和 [正文模板](templates/)。

## 前提

1. 在目标项目的仓库根目录安装整套技能，保留 `'kiro-spec-*'` 的引号。

   ```sh
   pnpx skills add https://github.com/story-has-you/skills --skill 'kiro-spec-*'
   ```

   `npx skills` 同样可用。项目级安装会把 `kiro-spec-shared` 和 8 个可调用技能放在 `./.agents/skills/` 下的同层目录，供各技能通过 `../kiro-spec-shared/` 读取共享文件。请勿只安装 `.../tree/master/kiro-spec-shared` 或该子目录的本地路径，这样会漏装 8 个可调用技能。请勿单独调用 `kiro-spec-shared`。

   如需安装到 Codex 的 `~/.agents/skills/`，可附加 `-g -a codex`。已克隆本仓库时，也可使用软链接。详见仓库根目录的 [README.md](https://github.com/story-has-you/skills#安装与使用)。

2. 在**目标项目仓库**里新开一轮 Codex 或 Claude Code。Codex 用 `$技能名`，Claude Code 用 `/技能名`。
3. 正式规格写在当前项目根目录的 `.codex/specs/<名称>/`，不要写到 `.kiro/specs/`。

## 选哪个技能

|情景|技能|
| --- | --- |
|为新功能建规格，或推进已有功能规格的下一阶段（Requirements-First 或 Design-First）|`$kiro-spec-new`|
|一次生成需求、设计和任务，中间不设审批门|`$kiro-spec-quick`|
|用规格方式修 bug|`$kiro-spec-bugfix`|
|先出计划，批准后再改代码，不生成正式三份规格文件|`$kiro-spec-plan`|
|按已批准的 `tasks.md` 执行，按顶级任务序号分波|`$kiro-spec-run`|
|交叉检查功能需求|`$kiro-spec-analyze`|
|需求或设计改动之后，同步 `tasks.md`|`$kiro-spec-sync`|
|按设计的正确性属性、任务测试条目及对应 EARS 行为生成或运行属性测试|`$kiro-spec-correctness`|

Claude Code 将 `$` 换成 `/` 即可，例如 `/kiro-spec-new`。

## 典型流程

### 标准功能（Requirements-First 或 Design-First）

```text
$kiro-spec-new 为导出 CSV 建一份 Requirements-First 规格
```

若未指定工作流，技能会请你在 Requirements-First 和 Design-First 的 High Level / Low Level 之间选择。Requirements-First 按需求、设计、任务的顺序写。Design-First 先写设计，再反推可行需求，最后写任务。High Level 与 Low Level 的设计节结构不同，产物均为 `design.md`。见 [设计结构](conventions.md#设计结构)。

每一阶段写完后会停下，把全文交给你确认。明确批准后，按回复提示再次调用并写上规格名称。例如，批准需求后用 `$kiro-spec-new 继续 csv-export`。任务获批并记录后，用 `$kiro-spec-run 实现 csv-export`。

Requirements-First 可在写设计前分析需求，Design-First 可在反推需求后、写任务前分析，例如 `$kiro-spec-analyze 检查 csv-export 的需求`。

已创建的规格不能中途换工作流。若要换，另开一份新规格。

### Quick Spec

```text
$kiro-spec-quick 为导出 CSV 一次生成需求、设计和任务
```

会先澄清问题，再一次写入与 Requirements-First 终态相同的三件套，中间无审批门。生成后可带上规格名称用 `$kiro-spec-analyze` 检查需求。改动需求或设计后，用 `$kiro-spec-sync` 同步。准备开始实现时，可用 `$kiro-spec-quick 确认开始实现 csv-export` 记录批准，再用 `$kiro-spec-run 实现 csv-export`。

### 修 bug

```text
$kiro-spec-bugfix 修复导出 CSV 时金额丢失精度
```

先写 `bugfix.md`，用 `1.x` 记录复现条件下的当前行为，用 `2.x` 写期望行为（`SHALL`），用 `3.x` 写不变行为（`SHALL CONTINUE TO`）。再按缺陷设计模板写 `design.md`，最后写 `tasks.md`，每一阶段都要确认。批准后按回复提示带上规格名称，用 `$kiro-spec-bugfix` 继续。任务批准记入后，用 `$kiro-spec-run` 实现。若根因指向大功能，另用 `$kiro-spec-new` 建功能规格。见 [缺陷设计模板](templates/design-bugfix.md)。

### 只做计划

```text
$kiro-spec-plan 计划如何给导出增加进度提示
```

先澄清并只读查看代码，写出完整计划等你批准。批准后再次调用 `$kiro-spec-plan`，指明计划后开始实施。计划默认留在对话里，需要留档时写到 `.codex/plans/<名称>.md`。适合大约一次可完成的中小改动。

## 阶段门与执行

除 Quick Spec 的中间阶段外，每写完一份正式文件都要等你明确批准。只说「继续」但未说明批准该文件时，技能会先问清。任务未批准前不会开始改代码。交付回复的末尾会告诉你当前需要确认什么，以及下一步用哪个技能、带哪个规格名称、做什么。

`$kiro-spec-run` 从 `tasks.md` 的顶级任务序号推导波次，并按序执行该波的子任务。可选的 `*` 条目默认跳过。要一起执行时，可以说 `$kiro-spec-run 实现 csv-export，包含可选任务`。失败会停下报告。

改完需求或设计后，可以说 `$kiro-spec-sync 同步 csv-export 的任务`，更新任务及相关设计引用。要验证属性时，可以说 `$kiro-spec-correctness 为 csv-export 运行任务里标出的属性测试`。

## 产物说明

- 功能规格包括 `requirements.md`、`design.md`、`tasks.md`。功能需求有术语表和用户故事，EARS 只用于有序验收标准，例如「需求 1」下的第 2 条用 `1.2` 引用。见 [EARS 句式](ears.md)。
- 缺陷规格包括 `bugfix.md`、`design.md`、`tasks.md`。
- 每份规格另有 `spec.yaml`，记录工作流、阶段和批准状态。
- `design.md` 记录技术方案与正确性属性。前端视觉设计遵循适用的项目与全局 `DESIGN.md`。
- `tasks.md` 用顶级任务和嵌套子任务表示顺序及依赖。实现任务用 `_Requirements: 1.2_` 引用验收标准，属性测试用属性标题与 `**Validates: Requirements 1.2**`；可选条目用 `- [ ]* 1.2`。见 [任务模板](templates/tasks.md)。
- 规格正文用简体中文，EARS 关键字用英文。规格应和代码一起纳入版本库，一仓可以有多份规格。
