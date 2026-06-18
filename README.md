# AI 产品经理学习技能系统

一套面向 **0 基础转 AI 产品经理实习** 的学习技能系统，包含 Python 28 天计划、SQL 14 天计划，以及总入口路由。

## 适用对象

- 目标岗位：AI 产品经理 / FDE（Forward Deployed Engineer）实习
- 起点要求：零基础可跟学
- 每日投入：1-2 小时
- 配套书籍：
  - 《Python编程：从入门到实践（第3版）》
  - 《SQL基础教程（第2版）》

## 文件结构

```
ai-pm-learning-system/
├── ai-pm-learning/          # 总入口：路由 + 总体规划
│   └── SKILL.md
├── python-learning/         # Python 28 天学习计划
│   └── SKILL.md
└── sql-learning/            # SQL 14 天学习计划
    └── SKILL.md
```

## 安装方法

### Claude Code

将三个技能文件夹复制到 Claude Code 的技能目录：

```bash
# Windows
xcopy /E /I "ai-pm-learning" "%USERPROFILE%\.claude\skills\ai-pm-learning"
xcopy /E /I "python-learning" "%USERPROFILE%\.claude\skills\python-learning"
xcopy /E /I "sql-learning" "%USERPROFILE%\.claude\skills\sql-learning"

# macOS / Linux
cp -r ai-pm-learning python-learning sql-learning ~/.claude/skills/
```

重启或刷新 Claude Code 后，说"帮我学习Python"即可自动触发。

### Kimi / 其他支持 SKILL.md 的智能体

若你的智能体使用 `~/.kimi/skills/<skill-name>/SKILL.md` 或类似目录结构，直接复制到对应目录即可：

```bash
# Kimi Work 示例
cp -r ai-pm-learning python-learning sql-learning ~/.kimi/skills/
```

### 任意 LLM Agent

每个 `SKILL.md` 都是标准 Markdown 文件，包含 YAML frontmatter 和完整指令。即使你的 Agent 没有原生 skill 系统，也可以直接读取 `SKILL.md` 内容作为系统提示使用。

## 使用方法

| 你说的话 | 系统响应 |
|---------|---------|
| "帮我学习Python" | 加载 python-learning，输出 Day 1 计划 |
| "帮我学习SQL" | 加载 sql-learning，输出 Day 29 计划 |
| "时间线" | 输出当前模块的 28/14 天甘特图 |
| "查看进度" | 输出当前进度摘要 |
| "今天学完了" | 标记当天完成，推荐下一天 |
| "今天跳过" | 标记当天顺延 |
| "验证" | 输出当前周的验证任务 |

## 自定义路径

技能文件中的以下路径是作者本地路径，使用前请按你的实际环境修改：

- Python 书籍：`E:\书\Python编程：从入门到实践（第3版）.epub`
- SQL 书籍：`E:\书\SQL基础教程（第2版）.epub`
- 工作目录：`D:\kimi work\ai产品实习生\`

建议同步维护：
- `学习时间线.md`：6 周 42 天总日历
- `学习进度.md`：可编辑进度看板
- `学习笔记/Python/`、`学习笔记/SQL/`、`学习笔记/项目/`：学习产出目录

## 时间线标记规则

- `[ ]` = 未开始
- `[~]` = 进行中
- `[x]` = 已完成（通过验证）
- `⏸` = 顺延

## 验证机制

每周末有一次验证任务，通过后才能进入下周：

| 阶段 | 验证点 |
|------|--------|
| Python 第1周 | 不看书，独立写出 for 循环打印 1-10 的平方 |
| Python 第2周 | 创建 5 个用户信息字典，遍历输出所有信息 |
| Python 第3周 | 写一个函数，接收列表，返回平均值和最大值 |
| Python 第4周 | 用 pandas 读取 CSV，计算统计指标，画柱状图 |
| SQL 第1周 | 不看答案，写出查询+筛选+统计的完整 SQL |
| SQL 第2周 | 用户表 JOIN 订单表，查出每个用户的订单总金额 |

## 协议

MIT License — 可自由复制、修改和分发。
