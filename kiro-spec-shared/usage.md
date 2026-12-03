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

若未指定工作流，技能会按下文的工具调用规则请你一次选定 Requirements-First、Design-First High Level 或 Design-First Low Level。Requirements-First 按需求、设计、任务的顺序写。Design-First 先写设计，再反推可行需求，最后写任务。High Level 与 Low Level 的设计节结构不同，产物均为 `design.md`。见 [设计结构](conventions.md#设计结构)。

每一阶段先交付全文或完整 diff，再按下文的工具调用规则确认。选「批准并继续」后，技能先把批准写入 `spec.yaml`，再在同一会话写下一阶段文件。任务获批并记录后，在本会话按 `kiro-spec-run` 的规则实现。

需求确认时可选「批准后先分析」。Requirements-First 在写设计前分析需求，Design-First 在反推需求后、写任务前分析。也可单独调用 `$kiro-spec-analyze 检查 csv-export 的需求`。

已创建的规格不能中途换工作流。若要换，另开一份新规格。

### Quick Spec

```text
$kiro-spec-quick 为导出 CSV 一次生成需求、设计和任务
```

会先澄清问题，再一次写入与 Requirements-First 终态相同的三件套，中间无审批门。交付后可选「可开始实现」「需要修改」或「先到这里」。选开始实现后会记录任务批准，并在本会话按 `kiro-spec-run` 的规则执行。也可单独用 `$kiro-spec-analyze 检查 csv-export 的需求`。改动需求或设计后，先按 `kiro-spec-sync` 的规则同步。

### 修 bug

```text
$kiro-spec-bugfix 修复导出 CSV 时金额丢失精度
```

先写 `bugfix.md`，用 `1.x` 记录复现条件下的当前行为，用 `2.x` 写期望行为（`SHALL`），用 `3.x` 写不变行为（`SHALL CONTINUE TO`）。再按缺陷设计模板写 `design.md`，最后写 `tasks.md`。每一阶段交付后按下文的工具调用规则确认，批准记入后在本会话继续，任务获批后按 `kiro-spec-run` 的规则实现。若根因指向大功能，另用 `$kiro-spec-new` 建功能规格。见 [缺陷设计模板](templates/design-bugfix.md)。

### 只做计划

```text
$kiro-spec-plan 计划如何给导出增加进度提示
```

先澄清并只读查看代码，交付完整计划后按下文的工具调用规则确认。选「批准并实现」后在本会话按计划实施。计划默认留在对话里，需要留档时写到 `.codex/plans/<名称>.md`。适合大约一次可完成的中小改动。

## 阶段门与执行

除 Quick Spec 的中间阶段外，每写完一份正式文件都要等你明确批准。技能先交付全文或完整 diff。需要你选择或批准时，只要当前会话的工具列表中有对应工具，技能就必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出自己的选项卡。选「需要修改」后可在对话里或通过客户端提供的自由输入说明意见，修改后会再次交付 diff 并确认。选「先到这里」或结束会话时，规格会停在当前阶段。

仅当当前会话的工具列表中没有对应工具、调用被拒绝或调用失败时，技能才会在回复末尾说明原因，列出待确认事项和可选项，请你直接回复。例如「当前会话没有 Codex 的 `request_user_input`，请直接回复下列选项」。你可以直接在对话里明确批准 `requirements.md`，也可以按提示在批准需求后带上规格名称续接，例如输入 `$kiro-spec-new 继续 csv-export`。只说「继续」且批准对象不明确时，技能会先确认。任务获批后才开始实现。

`$kiro-spec-run` 从 `tasks.md` 的顶级任务序号推导波次，并按序执行该波的子任务。可选的 `*` 条目默认跳过。要一起执行时，可以说 `$kiro-spec-run 实现 csv-export，包含可选任务`。任务失败会先报告，再询问是否修复后继续。若有待验证的属性，实施完成后可选择在本会话运行验证。

改完需求或设计后，可以说 `$kiro-spec-sync 同步 csv-export 的任务`，更新任务及相关设计引用。要验证属性时，可以说 `$kiro-spec-correctness 为 csv-export 运行任务里标出的属性测试`。

需求或设计涉及具体库、框架、平台 API、配置或示例时，技能会用可用的 Context7 MCP 按项目适用的版本查文档。工具不可用或查不到时，会说明未核实的信息并继续。见 [查阅技术文档](conventions.md#查阅技术文档)。

## 产物说明

- 功能规格包括 `requirements.md`、`design.md`、`tasks.md`。功能需求有术语表和用户故事，EARS 只用于有序验收标准，例如「需求 1」下的第 2 条用 `1.2` 引用。见 [EARS 句式](ears.md)。
- 缺陷规格包括 `bugfix.md`、`design.md`、`tasks.md`。
- 每份规格另有 `spec.yaml`，记录工作流、阶段和批准状态。
- `design.md` 记录技术方案与正确性属性。前端视觉设计遵循适用的项目与全局 `DESIGN.md`。
- `tasks.md` 用顶级任务和嵌套子任务表示顺序及依赖。实现任务用 `_Requirements: 1.2_` 引用验收标准，属性测试用属性标题与 `**Validates: Requirements 1.2**`；可选条目用 `- [ ]* 1.2`。见 [任务模板](templates/tasks.md)。
- 规格正文用简体中文，EARS 关键字用英文。规格应和代码一起纳入版本库，一仓可以有多份规格。
