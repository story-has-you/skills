---
name: kiro-spec-quick
description: 当用户要用 Quick Spec 一次生成需求、设计和任务，中间不设审批门时使用。
---

# Quick Spec

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`、`ears.md`，以及 `templates/` 中的三份功能规格模板和 `spec.yaml`。

给出确认、同步或实现已有规格的调用提示时，带上规格名称。

## 新建

1. 先提出澄清问题，等用户回答后再生成文件。不要在问题未澄清时直接写三份文件。
2. 在 `.codex/specs/<名称>/` 创建 `spec.yaml`（`workflow: quick-spec`），并一次写入 `requirements.md`、`design.md`、`tasks.md`。正文终态与 Requirements-First 相同，包含术语表、用户故事和 EARS 验收标准，设计用七段模板，任务用嵌套复选框并按 `N.M` 追踪。写作过程无中间审批门。
3. 生成后把三份文件全文交给用户。每次交出文件并停下时，在回复末尾说明可以在对话里直接提出修改。改需求或设计后，调用 `$kiro-spec-sync` 同步任务。请用户确认是否可以开始实现，可用 `$kiro-spec-quick 确认开始实现 <名称>` 确认。批准记入后用 `$kiro-spec-run` 开始实现。

## 继续已有规格

按名称定位规格，读取 `spec.yaml` 和已有正式文件。若工作流不是 Quick Spec，停下并指向对应技能。Requirements-First 或 Design-First 用 `$kiro-spec-new`，Bugfix 用 `$kiro-spec-bugfix`。处理实现确认时，沿用已有规格文件。用户确认可以开始实现或明确要求接着执行后，将任务在 `spec.yaml` 中标为已批准，再交由 `$kiro-spec-run`。

不要把 Quick Spec 与 Vibe 式直接改代码混用：本技能必须把正式文件写入 `.codex/specs/<名称>/`。
