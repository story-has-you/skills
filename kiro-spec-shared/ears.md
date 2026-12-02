# EARS 句式

功能规格中，用户故事用自然语言描述角色、能力和收益。EARS 只用于「验收标准」的有序列表。关键字保留英文，条件与行为用简体中文。主语可用术语表里的系统或组件名称，并与设计和任务保持一致。

- 事件驱动（功能规格常见）用 `WHEN <条件>, THE <主语> SHALL <行为>`，也可省略逗号。
- 事件驱动（官方文档和 Bugfix 更常见）用 `WHEN <条件> THEN THE <主语> SHALL <行为>`。
- 状态驱动用 `WHILE <状态> THE <主语> SHALL <行为>`。
- 带前提的行为用 `IF <前提> THEN THE <主语> SHALL <行为>`，也可和事件组合为 `WHEN <条件> IF <前提> THEN THE <主语> SHALL <行为>`。
- 禁止行为用 `THE <主语> SHALL NOT <行为>`。
- 不变行为用 `THE <主语> SHALL CONTINUE TO <行为>`。

「需求 1」的验收标准可以这样写。

1. WHEN 用户上传银行流水 PDF, THE 流水导入页 SHALL 显示解析进度
2. WHEN 流水解析成功 THEN THE 流水导入页 SHALL 提供 CSV 下载
3. IF 流水仍在解析 THEN THE 流水导入页 SHALL NOT 提供下载

每条验收标准只描述一个可验证的行为。「需求 1」下的列表项 `1.`、`2.`、`3.` 在设计和任务中分别引用为 `1.1`、`1.2`、`1.3`。

Bugfix 在「缺陷分析」中直接使用完整编号。当前与期望行为使用同一复现条件，不变行为描述需要保护的相关条件。

- 当前行为 `1.x` 常用 `WHEN <复现条件> THEN the system <错误行为>`，省略 `SHALL`。
- 期望行为 `2.x` 用 `WHEN <同一条件> THEN the system SHALL <正确行为>`。
- 不变行为 `3.x` 用 `WHEN <相关条件> THEN the system SHALL CONTINUE TO <不变行为>`。
