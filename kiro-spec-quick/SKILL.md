---
name: kiro-spec-quick
description: 当用户要用 Quick Spec 一次生成需求、设计和任务，中间不设审批门时使用。
---

# Quick Spec

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`、`ears.md`，以及 `templates/` 中的三份功能规格模板和 `spec.yaml`。

实现前按共用约定确认。当前会话的工具列表中有对应工具时，必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出选项卡。改用文字确认时，续接提示带上规格名称，例如 `$kiro-spec-quick 继续 <名称>`。

一次生成中的需求和设计，以及后续对 `requirements.md` 或 `design.md` 的大幅修改，凡涉及具体库、框架、平台 API、配置或示例，按共用约定用可用的 Context7 MCP 查阅对应版本的文档。查不到时说明未核实的信息并继续。

## 新建

1. 先提出澄清问题，等用户回答后再生成文件。不要在问题未澄清时直接写三份文件。
2. 在 `.codex/specs/<名称>/` 创建 `spec.yaml`（`workflow: quick-spec`），并一次写入 `requirements.md`、`design.md`、`tasks.md`。正文终态与 Requirements-First 相同，包含术语表、用户故事和 EARS 验收标准，设计用七段模板，任务用嵌套复选框并按 `N.M` 追踪。写作过程无中间审批门。
3. 生成后把三份文件全文交给用户，再提供「可开始实现」「需要修改」「先到这里」。选「需要修改」时先收集意见，改完交出完整 diff。改动需求或设计后，先按 `kiro-spec-sync` 的规则同步，再由 Quick Spec 确认能否开始实现。

## 继续已有规格

按名称定位规格，读取 `spec.yaml` 和已有正式文件。若工作流不是 Quick Spec，停下并指向对应技能。Requirements-First 或 Design-First 用 `$kiro-spec-new`，Bugfix 用 `$kiro-spec-bugfix`。续接时沿用已有规格文件，先完成所需同步，再处理实现确认。若仍待确认，先交付当前文件全文或修改后的完整 diff，再提供开始实现的选项。用户选「可开始实现」或明确要求接着执行时，将任务在 `spec.yaml` 中标为已批准，再在本会话按 `kiro-spec-run` 的规则实现。

不要把 Quick Spec 与 Vibe 式直接改代码混用：本技能必须把正式文件写入 `.codex/specs/<名称>/`。
