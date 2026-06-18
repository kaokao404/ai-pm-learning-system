---
name: sql-learning
description: SQL学习技能。当用户需要学习SQL、数据库查询、SQL入门、SQL练习、多表连接、聚合函数或讨论数据库相关问题时触发。如果用户提到"学SQL"、"帮我学习SQL"、"数据库查询"、"SELECT"、"JOIN"、"GROUP BY"、"今天学完了"且当前在SQL模块，使用本技能。
version: 1.0.0
---

# SQL 14天学习计划

> 目标：掌握 SELECT 查询、WHERE/GROUP BY/JOIN、聚合函数
> 书籍：`E:\书\SQL基础教程（第2版）.epub`
> SQL 文件目录：`D:\kimi work\ai产品实习生\学习笔记\SQL\`

## 模块定位

本技能覆盖 Day 29 - Day 42，属于 AI 产品经理学习系统的技术基础第一阶段。完成后应能：
- 编写独立 SELECT 查询
- 使用 WHERE 进行筛选
- 使用 GROUP BY 和聚合函数统计
- 使用 JOIN 进行多表查询
- 理解 SQL 与 Python（pandas/sqlite3）的联动

## 14天时间线（甘特图）

```
Week 5: SQL 基础查询与统计（Day 29-35）  [ ][ ][ ][ ][ ][ ][ ]
Week 6: SQL 进阶与 Python 联动（Day 36-42）[ ][ ][ ][ ][ ][ ][ ]
```

## 每周路线图

### Week 5：SQL 基础查询与统计（Day 29-35）

| 天数 | 主题 | 推荐章节 | 练习任务 | 状态 |
|------|------|---------|---------|------|
| Day 29 | 数据库与表、SELECT 基础 | Ch 1 | 查询用户表所有列，保存为 .sql | `[ ]` |
| Day 30 | WHERE 条件筛选 | Ch 2 | 查询年龄大于 18 的用户 | `[ ]` |
| Day 31 | 算术/比较/逻辑运算符 | Ch 2 | 组合多个条件查询订单 | `[ ]` |
| Day 32 | 聚合函数：COUNT/SUM/AVG/MAX/MIN | Ch 3 | 统计用户总数、平均年龄 | `[ ]` |
| Day 33 | GROUP BY 分组统计 | Ch 3 | 按城市统计用户数量 | `[ ]` |
| Day 34 | HAVING 与排序分页 | Ch 3-4 | 查询订单金额前 10 的客户 | `[ ]` |
| Day 35 | **周末验证** | - | 不看答案，写出查询+筛选+统计的完整 SQL | `[ ]` |

**Week 5 验证标准**：
- 能独立写 SELECT + WHERE
- 能使用聚合函数和 GROUP BY
- 能按需求组合多个子句

### Week 6：SQL 进阶与 Python 联动（Day 36-42）

| 天数 | 主题 | 推荐章节 | 练习任务 | 状态 |
|------|------|---------|---------|------|
| Day 36 | 多表查询与 JOIN | Ch 5 | 用户表 JOIN 订单表查订单 | `[ ]` |
| Day 37 | INNER/LEFT/RIGHT/FULL JOIN | Ch 5 | 对比不同 JOIN 的结果差异 | `[ ]` |
| Day 38 | 子查询 | Ch 6 | 用子查询找高于平均价格的商品 | `[ ]` |
| Day 39 | 视图与索引基础 | Ch 7 | 创建一个常用查询视图 | `[ ]` |
| Day 40 | Python + sqlite3 联动 | Python 文档 | 用 Python 执行 SQL 并读取结果 | `[ ]` |
| Day 41 | pandas + SQL 联动 | pandas 文档 | 用 pandas.read_sql 分析查询结果 | `[ ]` |
| Day 42 | **模块验证** | - | 用户表 JOIN 订单表，查出每个用户的订单总金额 | `[ ]` |

**Week 6 验证标准**：
- 熟练使用 JOIN 做多表查询
- 理解子查询和视图
- 能用 Python 执行 SQL 并用 pandas 分析结果

## 练习环境建议

1. **SQLite（推荐）**
   - 无需安装数据库服务器
   - 使用 DB Browser for SQLite 可视化操作
   - Python 内置 sqlite3 模块

2. **在线 SQL 练习平台**
   - SQLBolt
   - W3Schools SQL Tutorial
   - LeetCode 数据库题（简单难度）

3. **示例数据库结构**
   学习过程中建议使用以下表：
   ```sql
   CREATE TABLE users (
       user_id INTEGER PRIMARY KEY,
       name TEXT,
       city TEXT,
       age INTEGER
   );

   CREATE TABLE orders (
       order_id INTEGER PRIMARY KEY,
       user_id INTEGER,
       amount REAL,
       order_date TEXT
   );
   ```

## Python 联动说明

### sqlite3 执行 SQL
```python
import sqlite3
conn = sqlite3.connect('study.db')
cursor = conn.cursor()
cursor.execute("SELECT * FROM users WHERE age > 18")
rows = cursor.fetchall()
conn.close()
```

### pandas 读取 SQL
```python
import pandas as pd
import sqlite3
conn = sqlite3.connect('study.db')
df = pd.read_sql("SELECT * FROM users", conn)
print(df.describe())
conn.close()
```

## 学习建议

1. **先理解集合思维**：SQL 是对集合的操作，不是逐行处理
2. **每写一条 SQL 就执行看结果**，培养直觉
3. **保存所有练习 SQL 到** `D:\kimi work\ai产品实习生\学习笔记\SQL\`
4. **周末验证必须独立完成**，不看书、不看旧代码
5. **SQL 错误信息很直接**，认真读错误通常能自己解决

## 常见问题

**Q：JOIN 总是搞混怎么办？**
A：先画两个圈的韦恩图，确认你要的是交集（INNER）、左表全部（LEFT）还是全部（FULL）。

**Q：GROUP BY 和 WHERE 能一起用吗？**
A：可以。WHERE 在分组前筛选行，HAVING 在分组后筛选组。

**Q：AI 产品经理需要学到什么程度？**
A：能独立从数据库里把产品需要的数据取出来，并理解表结构就够了。不需要掌握调优和复杂存储过程。

## 进度指令

- **"时间线"**：输出上方 14 天甘特图
- **"今天学完了"**：标记当天 `[x]`，推荐下一天
- **"今天跳过"**：标记当天 `⏸`，顺延后续计划
- **"我学到Day X了"**：更新 Day 29 到 X-1 为 `[x]`，Day X 为 `[~]`
- **"验证"**：输出当前周的验证任务
