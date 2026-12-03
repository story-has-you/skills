---
name: kiro-spec-new
description: 当用户要为新功能创建规格、按 Requirements-First 或 Design-First 推进需求、设计、任务，或继续已有功能规格的下一阶段时使用。不用于修 bug、Quick Spec 或只做计划。
---

# 新建或推进功能规格

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`、`ears.md`，以及 `templates/` 下的对应模板。

给出继续、分析或实现已有规格的调用提示时，带上规格名称。

## 新建

1. 根据用户的功能描述给出 kebab-case 名称和标题。目录已存在则停下询问是否复用或换名。
2. 请用户选择 Requirements-First，或 Design-First 的 High Level / Low Level。用户未选定时不要擅自选定。
3. 在项目根目录创建 `.codex/specs/<名称>/` 并写入 `spec.yaml`。Requirements-First 先写 `requirements.md`，包含术语表、用户故事和使用 EARS 的有序验收标准。Design-First 先写 `design.md`，High Level 用七段模板，Low Level 用共用约定中的节顺序。
4. 把首份文件全文交给用户，在回复末尾按工作流提示批准对象和下一步，然后停下。未获明确批准前不进入下一阶段。
   - Requirements-First：请用户明确批准 `requirements.md`。批准后再次调用 `$kiro-spec-new` 写设计。若要先交叉检查需求，可调用 `$kiro-spec-analyze`。
   - Design-First：请用户明确批准首份 `design.md`。批准后再次调用 `$kiro-spec-new` 反推需求。

## 继续已有规格

1. 读取该规格的 `spec.yaml` 和已有正式文件。若工作流是 Quick Spec 或 Bugfix，停下并分别提示用 `$kiro-spec-quick` 或 `$kiro-spec-bugfix` 继续。若这不是功能规格，停下并按用户要做的事指向对应技能。
2. 确认上一阶段已批准并将批准状态写入 `spec.yaml`。未批准时处理用户对当前文件的修改意见，改完再次确认，并按当前阶段提示下一步。
3. 按工作流推进。Requirements-First 在需求获批后用七段模板写设计，设计获批后写任务。Design-First 在首份设计获批后反推需求。需求获批后核对设计，若需调整设计以对齐需求，交出修改后的设计重新批准。设计与需求对齐且获批后写任务。设计和嵌套任务按 `N.M` 引用验收标准。
4. 把新文件全文或修改后的完整 diff 交给用户，在回复末尾按当前阶段提示批准对象和下一步，然后停下。未获明确批准前不进入下一阶段。
   - 首份需求或设计待批准时，沿用「新建」中的对应提示。
   - Design-First 反推的需求待批准时，请用户明确批准 `requirements.md`。批准后再次调用 `$kiro-spec-new` 核对设计。若设计已对齐且获批，则写任务。若需调整，则交出对齐后的设计待批。若要先交叉检查需求，可调用 `$kiro-spec-analyze`。
   - Requirements-First 的设计或 Design-First 对齐后的设计待批准时，请用户明确批准 `design.md`。批准后再次调用 `$kiro-spec-new` 写任务。
   - 任务待批准时，请用户明确批准 `tasks.md`。可用 `$kiro-spec-new 继续 <名称>，我批准 tasks.md` 记录批准，再调用 `$kiro-spec-run` 开始实现。

任务获批后，告诉用户用 `$kiro-spec-run` 开始实现，不要在本技能里直接改代码。

不得更改已有规格的工作流。用户要换工作流时，说明须新建另一份规格。
