---
name: kiro-spec-correctness
description: 当用户要根据规格中的 EARS 需求生成或运行属性测试，核对实现是否符合需求时使用。
---

# 需求正确性检查

开始前先读取 `../kiro-spec-shared/conventions.md` 和 `../kiro-spec-shared/ears.md`。共享目录缺失则停下，请用户先按仓库 README 安装。

1. 从目标规格的 `requirements.md` 或 `bugfix.md` 收集 EARS 需求，尤其是期望行为和 `SHALL CONTINUE TO`。
2. 按项目已有测试栈生成属性测试，并在测试中注明对应的需求编号。不要引入新的测试框架，除非用户明确要求。
3. 项目能够运行这些测试时，运行并报告通过与失败项，以及失败对应哪一条需求。不能运行时，只提交测试文件并说明运行方法，不要假装已经验证。
4. 向用户说明：这是用属性测试核对实现与需求，不是形式化证明。
