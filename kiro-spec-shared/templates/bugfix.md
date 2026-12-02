# 缺陷需求文档

## 简介

<用几句话说明缺陷、影响范围和已知线索。>

## 缺陷分析

### 当前行为（缺陷）

1.1 WHEN <复现条件> THEN the system <实际错误行为，不加 SHALL>

1.2 WHEN <...> THEN the system <...>

### 期望行为（正确）

2.1 WHEN <同一条件> THEN the system SHALL <正确行为>

2.2 WHEN <...> THEN the system SHALL <...>

### 不变行为（回归防护）

3.1 WHEN <相关条件> THEN the system SHALL CONTINUE TO <不能被这次修复破坏的行为>

3.2 WHEN <...> THEN the system SHALL CONTINUE TO <...>
