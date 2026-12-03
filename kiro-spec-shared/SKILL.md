---
name: kiro-spec-shared
description: 提供 kiro-spec 套件的共享约定、EARS 句式和正文模板，仅供其他 kiro-spec-* 技能通过相对路径引用，请勿单独调用。创建功能规格、生成 Quick Spec、按规格修 bug、写计划、按任务实现、分析需求、同步任务或做属性测试时，请分别使用 kiro-spec-new、kiro-spec-quick、kiro-spec-bugfix、kiro-spec-plan、kiro-spec-run、kiro-spec-analyze、kiro-spec-sync 或 kiro-spec-correctness。
---

# kiro-spec 共用资料

其他 `kiro-spec-*` 技能通过 `../kiro-spec-shared/` 读取所需文件。同目录下有 [共享约定](conventions.md)、[EARS 句式](ears.md)、[正文模板](templates/) 和 [使用指南](usage.md)。

安装后，本目录须与 8 个可调用技能位于同一父目录，例如项目内的 `./.agents/skills/` 或 Codex 全局的 `~/.agents/skills/`。

请按任务调用 `$kiro-spec-new`、`$kiro-spec-quick`、`$kiro-spec-bugfix`、`$kiro-spec-plan`、`$kiro-spec-run`、`$kiro-spec-analyze`、`$kiro-spec-sync` 或 `$kiro-spec-correctness`。Claude Code 将 `$` 换成 `/`。请勿单独调用本技能。
