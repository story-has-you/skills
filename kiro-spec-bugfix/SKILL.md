---
name: kiro-spec-bugfix
description: 当用户要用规格方式修 bug，先写当前错误、期望行为和不变行为，再出设计和任务时使用。
---

# Bugfix 规格

开始前先读取 `../kiro-spec-shared/conventions.md`、`../kiro-spec-shared/ears.md`，以及 `bugfix.md`、`design.md`、`tasks.md` 模板。共享目录缺失则停下，请用户先按仓库 README 安装。

## 新建

1. 在 `.codex/specs/<名称>/` 写入 `spec.yaml`（workflow 为 `bugfix`）和 `bugfix.md`：当前错误行为、复现步骤用普通叙述；期望行为与不变行为用 EARS，不变行为必须使用 `THE SYSTEM SHALL CONTINUE TO`。
2. 把 `bugfix.md` 全文交给用户确认，然后停下。

## 继续

1. 确认 `spec.yaml` 的工作流是 `bugfix`。不是则停下并指向对应技能。
2. `bugfix.md` 获批后写 `design.md`；设计获批后写 `tasks.md`。任务中为相关需求标记属性测试。每一阶段写完都要停下确认。
3. 任务获批后，告诉用户用 `$kiro-spec-run` 实现，并用 `$kiro-spec-correctness` 生成或运行属性测试。不要在本技能里直接改代码。

不能把本规格改成功能规格，也不能改 `spec.yaml` 中的工作流。若根因指向一个大功能，说明原因并建议另开 `$kiro-spec-new`，不要在本规格里扩张范围。
