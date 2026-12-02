# EARS 句式

写需求和不变行为时使用下面的句式。关键字保持英文，条件与行为用简体中文。

- 事件驱动：`WHEN <条件> THE SYSTEM SHALL <行为>`
- 状态驱动：`WHILE <状态> THE SYSTEM SHALL <行为>`
- 带前提的事件：`WHEN <条件> IF <前提> THEN THE SYSTEM SHALL <行为>`
- 不变行为（主要用于 Bugfix）：`THE SYSTEM SHALL CONTINUE TO <行为>`
- 不受欢迎的行为：`THE SYSTEM SHALL NOT <行为>`

编号示例：

- **REQ-1** WHEN 用户上传银行流水 PDF THE SYSTEM SHALL 在页面上给出解析进度
- **REQ-1.1** WHEN 解析成功 THE SYSTEM SHALL 提供 Excel 或 CSV 下载
- **REQ-1.2** THE SYSTEM SHALL NOT 在未完成解析时提供下载
- **REQ-2** THE SYSTEM SHALL CONTINUE TO 拒绝超过大小限制的文件

一条需求只写一个行为。验收标准拆成子编号，不要把多条行为写进同一句 SHALL。Bugfix 里，当前错误和复现步骤用普通叙述；期望行为和不变行为必须用 EARS。
