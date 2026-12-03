---
name: kiro-spec-analyze
description: 当用户要在进入设计之前，交叉检查功能规格的需求是否一致、完整、有无歧义时使用。不用于 Bugfix，也不在设计已批准后当作替代审阅。
---

# 分析需求

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md` 和 `ears.md`。

1. 只处理功能规格（Requirements-First、Design-First、Quick Spec）。若是 Bugfix，停下说明本技能不适用。用户若要继续缺陷规格，提示用 `$kiro-spec-bugfix` 并带上规格名称。
2. 读取 `requirements.md`。若没有需求文件，停下并指出缺失的文件。Requirements-First 或 Design-First 可带上规格名称用 `$kiro-spec-new` 继续到需求阶段。若设计已批准且用户只是想审设计，说明本技能检查的是需求，不是设计审阅。
3. 检查术语表、用户故事和有序验收标准是否齐全，术语与行为是否一致。检查歧义、缺口、重复、不可验收的句子和 EARS 用法，确认每条标准只描述一个行为。用 `N.M` 定位有问题的验收标准，先给用户问题清单和修改建议。
4. 用户同意后再改 `requirements.md`，并再次交出 diff 确认。

交出分析结论或修改后的 diff 时，在回复末尾说明下一步，调用提示带上规格名称。有修改建议时，说明当前等用户同意修改还是确认 diff。若需要同步任务或尚未批准的设计，提示确认 diff 后先用 `$kiro-spec-sync`。无需同步时，按工作流提示确认分析结论或 diff 后怎么继续。

- Requirements-First 或 Design-First 用 `$kiro-spec-new` 继续下一阶段。
- Quick Spec 确认可以开始实现且批准已写入 `spec.yaml` 后用 `$kiro-spec-run`。尚待记录批准时，先用 `$kiro-spec-quick` 处理开始实现前的确认。

可以把分析说明写到 `.codex/specs/<名称>/requirements-analysis.md` 备查，但须在用户可见的回复里给出完整结论，不能只写文件不说明。
