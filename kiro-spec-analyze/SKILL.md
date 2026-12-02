---
name: kiro-spec-analyze
description: 当用户要在进入设计之前，交叉检查功能规格的需求是否一致、完整、有无歧义时使用。不用于 Bugfix，也不在设计已批准后当作替代审阅。
---

# 分析需求

开始前先读取 `../kiro-spec-shared/conventions.md` 和 `../kiro-spec-shared/ears.md`。共享目录缺失则停下，请用户先按仓库 README 安装。

1. 只处理功能规格（Requirements-First、Design-First、Quick Spec）。若是 Bugfix，停下说明本技能不适用。
2. 读取 `requirements.md`。若没有需求文件，停下。若设计已批准且用户只是想审设计，说明本技能检查的是需求，不是设计审阅。
3. 检查术语表、用户故事和有序验收标准是否齐全，术语与行为是否一致。检查歧义、缺口、重复、不可验收的句子和 EARS 用法，确认每条标准只描述一个行为。用 `N.M` 定位有问题的验收标准，先给用户问题清单和修改建议。
4. 用户同意后再改 `requirements.md`，并再次交出 diff 确认。若因此需要同步任务或尚未批准的设计，提醒使用 `$kiro-spec-sync`。

可以把分析说明写到 `.codex/specs/<名称>/requirements-analysis.md` 备查，但须在用户可见的回复里给出完整结论，不能只写文件不说明。
