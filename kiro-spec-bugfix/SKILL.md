---
name: kiro-spec-bugfix
description: 当用户要用规格方式修 bug，先写当前错误、期望行为和不变行为，再出设计和任务时使用。
---

# Bugfix 规格

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`、`ears.md`，以及 `templates/` 中的 `bugfix.md`、`design-bugfix.md`、`tasks.md` 和 `spec.yaml`。

阶段门按共用约定确认。当前会话的工具列表中有对应工具时，必须调用 Codex 内置的 `request_user_input` 或 Claude Code 内置的 `AskUserQuestion`，由客户端弹出选项卡。改用文字确认时，续接提示带上规格名称，例如 `$kiro-spec-bugfix 继续 <名称>`。

撰写或大幅修改 `bugfix.md` 或 `design.md` 时，涉及具体库、框架、平台 API、配置或示例，按共用约定用可用的 Context7 MCP 查阅对应版本的文档。查不到时说明未核实的信息并继续。

## 新建

1. 在 `.codex/specs/<名称>/` 写入 `spec.yaml`（`workflow: bugfix`）和 `bugfix.md`。在简介说明影响与线索，在缺陷分析用 `1.x` 写当前行为（`WHEN … THEN the system …`），用 `2.x` 写相同复现条件下的期望行为（`SHALL`），用 `3.x` 写不变行为（`SHALL CONTINUE TO`）。
2. 把 `bugfix.md` 全文交给用户，再提供「批准并写设计」「需要修改」「先到这里」。

## 继续

1. 确认 `spec.yaml` 的工作流是 `bugfix`。若不是，停下并指向对应技能。Requirements-First 或 Design-First 用 `$kiro-spec-new`，Quick Spec 用 `$kiro-spec-quick`。续接时读取现有文件，从当前阶段继续。仍待批准时，先处理修改意见，再交付全文或完整 diff 并确认。用户明确批准当前文件后，先把批准写入 `spec.yaml`，再进入下一阶段。
2. `bugfix.md` 获批后在本会话用 `design-bugfix.md` 模板写入 `design.md`，将修复和回归属性关联到 `2.x`、`3.x` 条目。交出设计全文或修改后的完整 diff，再提供「批准并写任务」「需要修改」「先到这里」。
3. 设计获批后在本会话写 `tasks.md`，按 `N.M` 追踪，用属性标题和 `Validates: Requirements N.M` 标明属性测试。交出任务全文或修改后的完整 diff，再提供「批准并开始实现」「需要修改」「先到这里」。任务获批后先写入 `spec.yaml`，再在本会话按 `kiro-spec-run` 的规则实现。

不能把本规格改成功能规格，也不能改 `spec.yaml` 中的工作流。若根因指向一个大功能，说明原因并建议另开 `$kiro-spec-new`，不要在本规格里扩张范围。
