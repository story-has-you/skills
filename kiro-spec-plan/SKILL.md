---
name: kiro-spec-plan
description: 当用户要用 Plan mode：先澄清并写出计划，批准后再改代码，且不生成正式三份规格文件时使用。适合大约一次可完成的中小改动。
---

# Plan mode

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`。

1. 先提出澄清问题，并只读查看相关代码，不要在计划批准前改文件。
2. 写出完整计划交给用户，包含实施步骤和验证方式。计划保留在对话里，正式规格三件套和阶段门元数据由相应规格技能生成。
3. 用户要求留档时，写到 `.codex/plans/<名称>.md`，放在 `.codex/specs/` 之外。
4. 每次交出计划时，在回复末尾请用户明确批准当前计划，说明批准后再次调用 `$kiro-spec-plan` 开始按计划实现。提示中用标题或留档名称指明该计划。未获明确批准前不改代码。若用户要求修改计划，先改计划并再次停下确认。
5. 若改动范围已明显超过一次可完成的中小改动，建议改用 `$kiro-spec-new` 或 `$kiro-spec-quick`，不要把正式三份文件悄悄写进本流程。
