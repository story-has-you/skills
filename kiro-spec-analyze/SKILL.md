---
name: kiro-spec-analyze
description: 当用户要在进入设计之前，交叉检查功能规格的需求是否一致、完整、有无歧义时使用。不用于 Bugfix，也不在设计已批准后当作替代审阅。
---

# 分析需求

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md` 和 `ears.md`。

需要确认修改或下一步时，按共用约定检查当前会话的工具列表，有对应工具就必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出选项卡。改用文字确认时，续接提示带上规格名称，例如 `$kiro-spec-analyze 继续 <名称>`。

1. 只处理功能规格（Requirements-First、Design-First、Quick Spec）。若是 Bugfix，停下说明本技能不适用。用户若要继续缺陷规格，提示用 `$kiro-spec-bugfix` 并带上规格名称。
2. 读取 `requirements.md`。若没有需求文件，停下并指出缺失的文件。Requirements-First 或 Design-First 可带上规格名称用 `$kiro-spec-new` 继续到需求阶段。若设计已批准且用户只是想审设计，说明本技能检查的是需求，不是设计审阅。
3. 检查术语表、用户故事和有序验收标准是否齐全，术语与行为是否一致。检查歧义、缺口、重复、不可验收的句子和 EARS 用法，确认每条标准只描述一个行为。用 `N.M` 定位有问题的验收标准，先给用户问题清单和修改建议。
4. 交付结论后，有修改建议时提供「按建议修改」「保留需求并继续」「先到这里」。只有适合继续原工作流时才提供继续项。用户同意后再改 `requirements.md`。涉及库、框架、平台 API、配置或示例的大幅改动，按共用约定用可用的 Context7 MCP 查文档。
5. 先交出修改后的完整 diff，再提供「批准并同步」或「批准并继续规格」，另提供「需要修改」「先到这里」。批准的对象是修改后的需求，按共用约定先写入 `spec.yaml`。若已有任务或相关设计需要同步，在本会话按 `kiro-spec-sync` 的规则继续。无需同步时，按原工作流推进。

分析无修改建议且需要用户决定是否推进时，交付结论后提供「继续规格」「先到这里」。选继续时，在本会话按以下规则推进。

- Requirements-First 或 Design-First 按 `kiro-spec-new` 的规则继续，需求仍待批准时先处理需求批准。
- Quick Spec 的任务已获有效批准且同步已完成时，可按 `kiro-spec-run` 的规则开始实现。仍待批准时，按 `kiro-spec-quick` 的规则确认能否开始实现。

可以把分析说明写到 `.codex/specs/<名称>/requirements-analysis.md` 备查，但须在用户可见的回复里给出完整结论，不能只写文件不说明。
