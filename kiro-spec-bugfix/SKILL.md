---
name: kiro-spec-bugfix
description: 当用户要用规格方式修 bug，先写当前错误、期望行为和不变行为，再出设计和任务时使用。
---

# Bugfix 规格

开始前检查相对本技能目录的 `../kiro-spec-shared/`。安装后共享目录须与本技能同层，常见位置为项目内的 `./.agents/skills/kiro-spec-shared/` 和 Codex 全局的 `~/.agents/skills/kiro-spec-shared/`。若该相对路径下缺少共享目录或所需文件，停下并请用户按仓库 README 安装整套 `kiro-spec-*`（须包含 `kiro-spec-shared`），不要凭记忆继续。

从该相对路径读取 `conventions.md`、`ears.md`，以及 `templates/` 中的 `bugfix.md`、`design-bugfix.md`、`tasks.md` 和 `spec.yaml`。

给出继续、实现或验证已有规格的调用提示时，带上规格名称。

## 新建

1. 在 `.codex/specs/<名称>/` 写入 `spec.yaml`（`workflow: bugfix`）和 `bugfix.md`。在简介说明影响与线索，在缺陷分析用 `1.x` 写当前行为（`WHEN … THEN the system …`），用 `2.x` 写相同复现条件下的期望行为（`SHALL`），用 `3.x` 写不变行为（`SHALL CONTINUE TO`）。
2. 把 `bugfix.md` 全文交给用户，在回复末尾请用户明确批准 `bugfix.md`，说明批准后再次调用 `$kiro-spec-bugfix` 写设计，然后停下。

## 继续

1. 确认 `spec.yaml` 的工作流是 `bugfix`。若不是，停下并指向对应技能。Requirements-First 或 Design-First 用 `$kiro-spec-new`，Quick Spec 用 `$kiro-spec-quick`。用户明确批准当前文件后，先把批准写入 `spec.yaml`，再进入下一阶段。
2. `bugfix.md` 获批后用 `design-bugfix.md` 模板写入 `design.md`，将修复和回归属性关联到 `2.x`、`3.x` 条目。设计获批后写 `tasks.md`，按 `N.M` 追踪，用属性标题和 `Validates: Requirements N.M` 标明属性测试。每次交付后停下，在回复末尾请用户明确批准当前文件，并提示下一步。
   - 交出 `design.md` 时，说明批准后再次调用 `$kiro-spec-bugfix` 写任务。
   - 交出 `tasks.md` 时，说明可用 `$kiro-spec-bugfix 继续 <名称>，我批准 tasks.md` 记录批准，再调用 `$kiro-spec-run` 开始实现。需要生成或运行属性测试时，可调用 `$kiro-spec-correctness`。
3. 任务获批后，告诉用户用 `$kiro-spec-run` 开始实现，需要属性测试时可调用 `$kiro-spec-correctness`。不要在本技能里直接改代码。

不能把本规格改成功能规格，也不能改 `spec.yaml` 中的工作流。若根因指向一个大功能，说明原因并建议另开 `$kiro-spec-new`，不要在本规格里扩张范围。
