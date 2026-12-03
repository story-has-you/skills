---
name: kiro-spec-sync
description: 当功能或缺陷规格的需求或设计改动之后，需要同步更新 tasks.md（以及仍须与需求对齐的设计）时使用。
---

# 同步规格文件

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md` 和 `ears.md`。

同步前按共用约定确认。当前会话的工具列表中有对应工具时，必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出选项卡。改用文字确认时，续接提示带上规格名称，例如 `$kiro-spec-sync 继续 <名称>`。

1. 读取 `spec.yaml` 和全部已有正式文件。对照当前验收标准或 `bugfix.md` 的编号，检查设计属性和任务是否仍与行为一致，找出过时、缺失或不一致的任务，以及需要同步的设计段落。
2. 若需大幅修改 `design.md` 且涉及库、框架、平台 API、配置或示例，按共用约定用可用的 Context7 MCP 查文档。先把完整 diff 交给用户，说明哪些已完成任务会保留状态，哪些任务将新增、修改或删除。再提供「同步并继续」「仅同步」「暂不同步」。「同步并继续」的标签写明实际动作，例如「同步并确认任务」。选「暂不同步」时暂停写入，可收集修改意见，更新后重新交付 diff 确认。
3. 确认后写入，保持顶级任务和子任务的编号及嵌套关系符合实施顺序。验收标准重新编号时，按实际行为更新设计属性、`_Requirements: N.M_` 和 `**Validates: Requirements N.M**` 的引用，保留仍适用的完成状态和可选标记。同步的改动限于规格文件。
4. 核对并报告同步结果。选「仅同步」时在此停下。选「同步并继续」时，按写入后的规格状态在本会话推进。同步后的任务已有适用批准时，按 `kiro-spec-run` 的规则实现。仍有待批准文件时，按工作流回到 `kiro-spec-new`、`kiro-spec-bugfix` 或 `kiro-spec-quick` 处理对应阶段门，再继续。

不要在其他技能里悄悄重写 `tasks.md` 来代替本技能。
