# 上机考试系统设计文档（修订版）

> 本版基于原始草案，并依据对真实题库 `笔试题.doc` 的解析结果与四项关键决策修订。
> 修订日期：2026-05-29

## 1. 项目概述

### 1.1 目标
构建一个基于 Web 的上机考试系统，支持扫码进入考试、自动判分、后台管理。

### 1.2 需求来源
题库文件：`笔试题.doc`

### 1.3 题库实况（解析自 `笔试题.doc`）
| 题型 | 题库总量 | 说明 |
|------|----------|------|
| 单选 | 325 道 | 顶格 `数字、` 编号 |
| 多选 | 110 道 | — |
| 判断 | 47 道 | 选项为"正确/错误" |
| **合计** | **482 道** | — |

**关键事实：正确答案以黄色高亮（`background-color:#ffff00`）内嵌在 `.doc` 中。** 经 `textutil` 转 HTML 解析，约 **72%（347/484）** 的题可程序化提取答案，其余约 137 题无高亮，需人工补录。处理方案见第 4 节。

高亮存在三种格式，提取脚本均需处理：
- 高亮整行选项文本（如 `B:alias`）
- 只高亮答案字母（如裸 `B`）
- 判断题高亮 `正确` / `错误`

### 1.4 单套试卷题型分布
| 题型 | 数量 | 分值 | 小计 |
|------|------|------|------|
| 单选 | 30 道 | 2 分/道 | 60 分 |
| 多选 | 10 道 | 3 分/道 | 30 分 |
| 判断 | 10 道 | 1 分/道 | 10 分 |
| **合计** | **50 道** | — | **100 分** |

---

## 2. 关键决策（本版核心）

| # | 议题 | 决策 |
|---|------|------|
| D1 | 答案来源 | 答案以黄色高亮内嵌于 `.doc` → **脚本提取高亮答案（~347 题）+ 人工补录无高亮的 ~137 题**。不使用 LLM。未补全答案的题不可入卷。 |
| D2 | 组卷方式 | **预先准备 6 套固定试卷**，考生开考时随机抽中一套。 |
| D3 | 健壮性范围 | 保留**后端定时自动交卷** + **防重复考试**。 |
| D4 | 简化范围 | **不做**题目/选项乱序；**不做**断网重连恢复 UX（但保留每题实时保存，作为自动交卷的数据基础）。 |

---

## 3. 技术选型

| 层级 | 技术 | 说明 |
|------|------|------|
| 前端 | Vue 3 + Vite | 考生端 + 管理后台 |
| 后端 | FastAPI | Python Web 框架 |
| 数据库 | SQLite | 轻量级，无需额外安装 |
| 定时任务 | FastAPI 启动期挂 `asyncio` 后台循环（或 APScheduler） | 不引入额外中间件 |
| 扫码 | 模拟扫码 | 生成专属链接 / 二维码图片 |
| 题库导入 | 离线脚本（`textutil` 转 HTML + 解析高亮） | 跑一次，提取答案入库；缺口待人工补 |

---

## 4. 题库导入与答案提取流程（D1）

```
笔试题.doc
    │  backend/scripts/import_questions.py
    ▼
textutil -convert html → 解析
    │  · 按题分段，识别题型分区（单选/多选/判断）
    │  · 提取黄底 #ffff00 span → 映射回答案字母
    │  · 判断题"正确/错误" → answer 映射为 "true"/"false"
    ▼
导入 question_bank
    │  有高亮：answer 已填，answer_source='highlight'，verified=1（可入卷）
    │  无高亮：answer 空，verified=0（不可入卷，待人工补）
    ▼
管理员在后台"题库补录"页对 verified=0 的题（~137）补录答案
    │  补录后置 answer_source='manual'，verified=1
    ▼
只有 verified=1 的题可被抽入试卷
```

- 脚本可重复运行，幂等导入（按题干内容去重）。
- 高亮提取的答案默认信任（`verified=1`），但后台支持抽查修正。
- 三种高亮格式的解析逻辑见 §1.3；映射时需将"高亮整行选项"还原为选项字母。
- 一次性人工成本仅为补录 ~137 题，远低于逐题校对 482 题。

---

## 5. 数据模型

### 5.1 题库表 (question_bank)
```sql
CREATE TABLE question_bank (
    id INTEGER PRIMARY KEY,
    type TEXT NOT NULL,            -- single/multiple/truefalse
    content TEXT NOT NULL,         -- 题干
    options TEXT,                  -- 选项 JSON，如 ["A.xxx","B.xxx"]
    answer TEXT,                   -- 标准答案："A" / "ABD" / "true" / "false"；无高亮时为空待补
    answer_source TEXT,            -- 'highlight'（提取自高亮）| 'manual'（人工补录）
    verified INTEGER DEFAULT 0,    -- 0 答案未确定 / 1 已确定（仅 1 可入卷）
    score REAL NOT NULL,           -- 该题型默认分值
    created_at TIMESTAMP
);
```

### 5.2 试卷表 (exam_paper)
```sql
CREATE TABLE exam_paper (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,            -- 如"试卷一"
    status TEXT DEFAULT 'active',  -- active/inactive
    rule TEXT,                     -- 抽题规则快照 JSON，如 {"single":30,"multiple":10,"truefalse":10}
    created_at TIMESTAMP
);
```
预先准备 6 套（D2），考生开考随机分配一套 `active` 试卷。

### 5.3 试卷-题目关联表 (paper_question)
```sql
CREATE TABLE paper_question (
    id INTEGER PRIMARY KEY,
    paper_id INTEGER NOT NULL,
    bank_id INTEGER NOT NULL,         -- 来源题库题
    seq INTEGER NOT NULL,             -- 题序
    snapshot_content TEXT NOT NULL,   -- 组卷时锁定的题干快照
    snapshot_options TEXT,            -- 选项快照
    snapshot_answer TEXT NOT NULL,    -- 答案快照
    snapshot_score REAL NOT NULL,     -- 分值快照
    FOREIGN KEY (paper_id) REFERENCES exam_paper(id),
    FOREIGN KEY (bank_id) REFERENCES question_bank(id)
);
```
**快照设计**：组卷后试卷内容/答案锁定，后续修改题库不影响已生成的试卷与历史成绩。

### 5.4 考生记录表 (exam_record)
```sql
CREATE TABLE exam_record (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,                -- 考生姓名
    token TEXT UNIQUE,                 -- 考试凭证
    paper_id INTEGER,                  -- 随机分配的试卷
    answers TEXT,                      -- 考生答案 JSON，如 {"1":"A","2":"BC","3":"true"}
    score REAL,                        -- 得分
    start_time TIMESTAMP,
    submit_time TIMESTAMP,
    status TEXT DEFAULT 'ongoing',     -- ongoing/submitted/auto_submitted
    FOREIGN KEY (paper_id) REFERENCES exam_paper(id)
);
```

### 5.5 管理员表 (admin)
```sql
CREATE TABLE admin (
    id INTEGER PRIMARY KEY,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL
);
```

### 5.6 字段约定
- `type`: single（单选）、multiple（多选）、truefalse（判断）
- `answer`: 单选 `"A"`，多选 `"ABD"`（按字母升序），判断 `"true"`/`"false"`
- `exam_record.answers`: 键为 `paper_question.seq`，值为考生作答

---

## 6. 组卷流程（D2）

```
管理员定义规则（各题型抽几道）
        │
        ▼
从 question_bank 中 verified=1 的题按题型随机抽取
        │  单选×30 + 多选×10 + 判断×10
        ▼
落成 1 套 exam_paper + 50 条 paper_question 快照
        │
        ▼
重复直至准备好 6 套
        │
        ▼
6 套均置 status='active'，考生开考随机分配一套
```
- 若某题型 `verified=1` 的题不足，组卷报错并提示先校对。
- 6 套之间题目可重叠（题库够大时可去重，MVP 不强制）。

---

## 7. 系统架构

```
┌─────────────┐     ┌─────────────┐
│  考生前端    │     │  管理后台    │
│  (Vue 3)    │     │  (Vue 3)    │
└──────┬──────┘     └──────┬──────┘
       └──────────┬────────┘
              ┌────▼────┐
              │ FastAPI  │
              │  后端    │
              └────┬────┘
        ┌──────────┼──────────┐
   ┌────▼───┐ ┌────▼────┐ ┌───▼────┐
   │ SQLite │ │ 二维码   │ │ 定时任务│
   │ 数据库 │ │ 生成     │ │ 自动交卷│
   └────────┘ └─────────┘ └────────┘
```

### 7.1 目录结构
```
SnapExam/
├── frontend/
│   ├── src/
│   │   ├── views/         # 页面组件
│   │   ├── components/    # 公共组件
│   │   ├── api/           # API 请求
│   │   └── router/        # 路由
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── models/        # 数据模型
│   │   ├── routers/       # API 路由
│   │   ├── services/      # 业务逻辑（判分、组卷、自动交卷）
│   │   └── utils/         # 工具（二维码、doc 解析）
│   ├── scripts/
│   │   └── import_questions.py    # 解析 .doc 高亮 → 导入题库 + 提取答案
│   └── requirements.txt
└── data/                  # SQLite 数据库文件
```

---

## 8. 页面设计

### 8.1 考生端
| 页面 | 功能 |
|------|------|
| 扫码入口页 | 扫码进入，填写姓名，开始考试 |
| 考试页面 | 显示题目、选项、计时器、答题卡、提交 |
| 结束页 | "考试已结束，请等待成绩公布" |

**响应式**：手机端默认每屏 1 题，左右切换；电脑端可切换显示数量（1/5/10/全部）。

```
┌────────────────────────────────────────────┐
│  试卷名称              剩余时间: 43:25      │
├────────────────────────────────────────────┤
│  1. 在Unix中，用户可以用...                │
│  ○ A: xargs   ○ B: alias                   │
│  ○ C: setenv  ○ D: exec                    │
│  ◀ 上一题     1/50     下一题 ▶            │
├────────────────────────────────────────────┤
│  [答题卡]   [提交试卷]                      │
└────────────────────────────────────────────┘
```

### 8.2 管理后台
| 页面 | 功能 |
|------|------|
| 登录页 | 账号密码登录 |
| 仪表盘 | 考试人数、平均分、各试卷统计 |
| 题库补录 | 筛选 verified=0 的题补录答案；对已提取答案抽查修正 |
| 试卷管理 | 按规则生成 6 套试卷、启用/禁用、查看试卷题目 |
| 成绩列表 | 姓名、试卷、分数、用时、状态，支持筛选 |
| 成绩详情 | 某考生每题作答 vs 正确答案 |

---

## 9. API 设计

### 9.1 考生端
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/exam/start` | 填写姓名 → 随机分配一套试卷，返回 token |
| GET | `/api/exam/questions` | 获取当前试卷题目（不含答案） |
| POST | `/api/exam/answer` | 保存单题答案（实时保存） |
| POST | `/api/exam/submit` | 提交试卷 |
| GET | `/api/exam/status` | 考试状态（剩余时间等） |

### 9.2 管理后台
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/admin/login` | 登录 |
| GET | `/api/admin/dashboard` | 仪表盘 |
| GET | `/api/admin/bank` | 题库列表（支持按 verified / answer_source 筛选） |
| PUT | `/api/admin/bank/:id` | 补录/修正答案，置 verified |
| GET/POST | `/api/admin/papers` | 试卷列表 / 按规则生成试卷 |
| PUT | `/api/admin/papers/:id` | 启用/禁用 |
| GET | `/api/admin/papers/:id/questions` | 查看试卷题目 |
| POST | `/api/admin/papers/:id/qrcode` | 生成考试链接 + 二维码 |
| GET | `/api/admin/records` | 成绩列表（支持筛选） |
| GET | `/api/admin/records/:id` | 成绩详情 |

---

## 10. 考试流程（D3 / D4）

```
管理员准备 6 套试卷 + 生成链接/二维码
        │
        ▼
考生扫码 → 填写姓名 → 随机分配一套试卷
        │
        ▼
45 分钟倒计时，答题（每题实时保存到后端）
        │
   ┌────┼────────────┐
   ▼    ▼            ▼
手动交卷  前端到点自动交卷  后端定时兜底交卷
   │    │            │
   └────┴─────┬──────┘
             ▼
       后台自动判分并记录 → 结束页
```

### 10.1 防重复考试（D3）
- 同一 token 只能考一次。
- 同一姓名 + 试卷只能提交一次。

### 10.2 答案保存（D4）
- 考生每切换/作答一题，自动保存到 `exam_record.answers`。
- 这是后端自动交卷有意义的数据基础；重新进入会加载已保存答案接着答（不做断网重连/冲突合并等复杂恢复）。

### 10.3 自动交卷（D3）
- 前端：计时器归零自动调用 `/api/exam/submit`。
- 后端：定时循环每分钟扫描 `status='ongoing'` 且超过 45 分钟的记录，标记 `auto_submitted` 并判分。

### 10.4 简化项（D4）
- 不做题目/选项乱序。
- 不做断网重连恢复 UX。

---

## 11. 评分规则

| 题型 | 规则 |
|------|------|
| 单选 | 答对得 2 分，答错 0 分 |
| 多选 | 全对得 3 分，错选/漏选 0 分 |
| 判断 | 答对得 1 分，答错 0 分 |

判分时按 `paper_question.snapshot_answer` 与考生作答比对（多选答案先按字母升序归一再比对）。

---

## 12. 扫码方案

采用**模拟扫码**：生成专属链接 + 二维码图片，扫码进入填写姓名页。无需真实微信接口，后续可扩展为真实微信登录。

---

## 13. 部署方案

### 方案一：本地（Miniconda3）
```bash
conda create -n exam-system python=3.11
conda activate exam-system

cd backend && pip install -r requirements.txt
python scripts/import_questions.py     # 首次：解析 .doc 高亮 → 导入题库 + 提取答案
uvicorn app.main:app --reload

cd frontend && npm install && npm run dev
```

### 方案二：Docker
```bash
docker-compose up -d
docker-compose logs -f
docker-compose down
```
`docker-compose.yml`：backend(8000) + frontend(80, Nginx 静态)，`./data` 卷持久化 SQLite。
后端 `Dockerfile` 用 `python:3.11-slim`；前端多阶段构建后用 `nginx:alpine`。

### 生产建议
- 后端：Gunicorn + Uvicorn workers（注意：定时任务避免多 worker 重复执行，单独跑或加锁）。
- 数据库：SQLite 通过 volume 持久化，定期备份 `data/`。
- 日志：Docker 日志或挂载日志目录。

---

## 14. 已知约束与后续可扩展

- **SQLite 并发**：考试同时在线人数大时写入有锁竞争；MVP 规模（内部笔试）可接受，超大规模再换 PostgreSQL。
- **定时任务与多 worker**：生产多 worker 部署时需保证自动交卷任务只在一个实例运行。
- **后续可加**：题目/选项乱序、断网续考、真实微信登录、Excel 批量导入题库、试卷难度均衡组卷。
