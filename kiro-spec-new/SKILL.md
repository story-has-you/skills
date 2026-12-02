---
name: kiro-spec-new
description: 当用户要为新功能创建规格、按 Requirements-First 或 Design-First 推进需求、设计、任务，或继续已有功能规格的下一阶段时使用。不用于修 bug、Quick Spec 或只做计划。
---

# 新建或推进功能规格

开始前先读取 `../kiro-spec-shared/conventions.md`、`../kiro-spec-shared/ears.md`，以及 `../kiro-spec-shared/templates/` 下的对应模板。共享目录安装后位于 `~/.agents/skills/kiro-spec-shared/`。若缺失，停下告诉用户先按仓库 README 安装，不要凭记忆继续。

## 新建

1. 根据用户的功能描述给出 kebab-case 名称和标题。目录已存在则停下询问是否复用或换名。
2. 请用户选择 Requirements-First，或 Design-First 的 High Level / Low Level。用户未选定时不要擅自选定。
3. 在项目根目录创建 `.codex/specs/<名称>/`，写入 `spec.yaml`，并按所选工作流写第一份正式文件：Requirements-First 写 `requirements.md`，Design-First 写 `design.md`。
4. 把该文件全文交给用户确认，然后停下。未获明确批准前不进入下一阶段。

## 继续已有规格

1. 读取该规格的 `spec.yaml` 和已有正式文件。若工作流是 Quick Spec、Bugfix 或这不是功能规格，停下并指向对应技能。
2. 确认上一阶段已批准。未批准则只处理用户对当前文件的修改意见，改完再次停下确认。
3. 上一阶段已批准后，写下一阶段文件：需求之后做设计，设计之后做任务。写设计前，提醒用户可以先用 `$kiro-spec-analyze`（或 Claude Code 的 `/kiro-spec-analyze`）检查需求；用户要求先分析则不要写设计。
4. 把新文件全文交给用户确认，然后停下。任务获批后，告诉用户用 `$kiro-spec-run` 开始实现，不要在本技能里直接改代码。

不得更改已有规格的工作流。用户要换工作流时，说明须新建另一份规格。
