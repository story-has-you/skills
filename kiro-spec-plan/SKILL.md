---
name: kiro-spec-plan
description: 当用户要用 Plan mode：先澄清并写出计划，批准后再改代码，且不生成正式三份规格文件时使用。适合大约一次可完成的中小改动。
---

# Plan mode

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`。

计划按共用约定确认。当前会话的工具列表中有对应工具时，必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出选项卡。改用文字确认时，以标题或留档名称指明计划，例如 `$kiro-spec-plan 继续 <计划名称>`。

1. 先提出澄清问题，并只读查看相关代码，不要在计划批准前改文件。技术方案涉及具体库、框架、平台 API、配置或示例时，按共用约定用可用的 Context7 MCP 查阅对应版本的文档。
2. 写出完整计划交给用户，包含实施步骤和验证方式。计划保留在对话里，正式规格三件套和阶段门元数据由相应规格技能生成。
3. 用户要求留档时，写到 `.codex/plans/<名称>.md`，放在 `.codex/specs/` 之外。
4. 先交出完整计划，再提供「批准并实现」「需要修改」「先到这里」。批准后在本会话按计划实施。若客户端仍处于只读模式，等切换到可实施的模式后沿用已获批准的计划。选「需要修改」时收集意见，修改后先交付新版再确认。未获明确批准前不改代码。
5. 若改动范围已明显超过一次可完成的中小改动，建议改用 `$kiro-spec-new` 或 `$kiro-spec-quick`，不要把正式三份文件悄悄写进本流程。
