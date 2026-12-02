---
name: kiro-spec-correctness
description: 当用户要根据设计中的正确性属性和对应的 EARS 验收标准生成或运行属性测试时使用。
---

# 需求正确性检查

开始前先读取 `../kiro-spec-shared/conventions.md` 和 `../kiro-spec-shared/ears.md`。共享目录缺失则停下，请用户先按仓库 README 安装。

1. 读取 `design.md` 的正确性属性（Design-First Low Level 见「关键函数与形式化说明」），对照 `tasks.md` 中标有属性标题和 `Validates: Requirements N.M` 的条目。
2. 用 `N.M` 回查 `requirements.md` 中对应的 EARS 验收标准，或 `bugfix.md` 的期望行为与不变行为。对 Bugfix，用 `1.x` 确认缺陷触发条件，用 `2.x` 和 `3.x` 确定修复及回归测试的预期。
3. 使用项目已有测试栈生成或运行属性测试，记录属性及对应编号，并报告通过与失败项。测试无法运行时，交付测试文件和运行方法，说明未验证项。引入新框架需用户明确要求。
4. 向用户说明：这是用属性测试核对实现与需求，不是形式化证明。
