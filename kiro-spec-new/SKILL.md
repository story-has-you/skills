---
name: kiro-spec-new
description: 当用户要为新功能创建规格、按 Requirements-First 或 Design-First 推进需求、设计、任务，或继续已有功能规格的下一阶段时使用。不用于修 bug、Quick Spec 或只做计划。
---

# 新建或推进功能规格

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`、`ears.md`，以及 `templates/` 下的对应模板。

需要用户选择或批准时，按共用约定检查当前会话的工具列表，有对应工具就必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出选项卡。改用文字确认时，续接提示带上规格名称，例如 `$kiro-spec-new 继续 <名称>`。

撰写或大幅修改 `requirements.md` 或 `design.md` 时，涉及具体库、框架、平台 API、配置或示例，按共用约定用可用的 Context7 MCP 查阅对应版本的文档。查不到时说明未核实的信息并继续。

## 新建

1. 根据用户的功能描述给出 kebab-case 名称和标题。目录已存在则停下询问是否复用或换名。
2. 用户尚未指定工作流时，调用上述内置工具，由客户端弹出选项卡，提供 Requirements-First、Design-First High Level、Design-First Low Level 三项，说明各自的产物顺序及两种设计层级的差异。仅当当前会话的工具列表中没有对应工具、调用被拒绝或调用失败时，才在回复中列出三个选项，请用户直接回复。选定后再创建规格。
3. 在项目根目录创建 `.codex/specs/<名称>/` 并写入 `spec.yaml`。Requirements-First 先写 `requirements.md`，包含术语表、用户故事和使用 EARS 的有序验收标准。Design-First 先写 `design.md`，High Level 用七段模板，Low Level 用共用约定中的节顺序。
4. 把首份文件全文交给用户，再按下节的阶段门确认。Requirements-First 在需求获批后写设计，也可选择批准后先分析需求。Design-First 在首份设计获批后反推需求。

## 继续已有规格

1. 读取该规格的 `spec.yaml` 和已有正式文件。若工作流是 Quick Spec 或 Bugfix，停下并分别提示用 `$kiro-spec-quick` 或 `$kiro-spec-bugfix` 继续。若这不是功能规格，停下并按用户要做的事指向对应技能。
2. 核对当前批准状态。仍待批准时，先处理用户已有的修改意见，再交出文件全文或完整 diff，按下节确认。获得明确批准时先写入 `spec.yaml`，再在本会话推进。
3. 按工作流推进。Requirements-First 在需求获批后用七段模板写设计，设计获批后写任务。Design-First 在首份设计获批后反推需求。需求获批后核对设计，若需调整设计以对齐需求，交出修改后的设计重新批准。设计与需求对齐且获批后写任务。设计和嵌套任务按 `N.M` 引用验收标准。
4. 每次先交出新文件全文或修改后的完整 diff，再按阶段门确认，等用户批准后推进。

## 阶段门

- `requirements.md` 交付后提供「批准并写设计」（Requirements-First）或「批准并核对设计」（Design-First），另提供「批准后先分析」和「需要修改」。选先分析时先记录需求批准，再在本会话按 `kiro-spec-analyze` 的规则检查。分析后按原工作流继续。
- `design.md` 交付后提供「批准并写需求」（Design-First 的首份设计）或「批准并写任务」（Requirements-First 或 Design-First 对齐后的设计），以及「需要修改」。
- `tasks.md` 交付后提供「批准并开始实现」「需要修改」「先到这里」。批准后先写入 `spec.yaml`，再在本会话按 `kiro-spec-run` 的规则实现。

不得更改已有规格的工作流。用户要换工作流时，说明须新建另一份规格。
