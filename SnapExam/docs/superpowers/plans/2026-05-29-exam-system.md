# 上机考试系统 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个 Web 上机考试系统：扫码进入、从题库预备的 6 套试卷中随机分配一套、45 分钟限时答题、自动判分、后台管理。

**Architecture:** 后端 FastAPI + SQLAlchemy + SQLite，三层题目模型（题库 `question_bank` → 试卷 `exam_paper` → 试卷题目快照 `paper_question`）。题库由一次性本地脚本从 `笔试题.doc` 解析黄色高亮提取答案导入。前端 Vue 3（考生端 + 管理后台两套路由）。后端启动期挂 asyncio 循环做超时自动交卷兜底。

**Tech Stack:** Python 3.11 / FastAPI / SQLAlchemy 2.0 / Pydantic v2 / PyJWT / passlib[bcrypt] / qrcode / pytest + httpx；Vue 3 / Vite / vue-router / pinia / axios / Vitest。

**关键约束：** 题库导入脚本依赖 macOS `textutil`，是一次性本地步骤，产出 `data/exam.db`，后续通过 Docker volume 持久化（Linux 容器内不跑导入）。

---

## 阶段总览

- **Phase 0** 项目骨架与依赖
- **Phase 1** 题库导入脚本（解析高亮 → 提取答案）★逻辑核心，全程 TDD
- **Phase 2** 后端数据层与模型
- **Phase 3** 后端：管理员认证
- **Phase 4** 后端：题库与组卷 API
- **Phase 5** 后端：考试 API + 判分 ★逻辑核心
- **Phase 6** 后端：超时自动交卷兜底
- **Phase 7** 前端考生端
- **Phase 8** 前端管理后台
- **Phase 9** Docker 部署

---

## 文件结构

```
SnapExam/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI 应用入口、路由注册、启动钩子
│   │   ├── config.py            # 配置（DB 路径、JWT 密钥、考试时长、试卷数）
│   │   ├── db.py                # SQLAlchemy engine / session / Base
│   │   ├── models.py            # ORM 模型：QuestionBank/ExamPaper/PaperQuestion/ExamRecord/Admin
│   │   ├── schemas.py           # Pydantic 请求/响应模型
│   │   ├── security.py          # 密码哈希、JWT 签发/校验、依赖项
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── exam.py          # 考生端 API
│   │   │   └── admin.py         # 管理后台 API
│   │   └── services/
│   │       ├── __init__.py
│   │       ├── scoring.py       # 判分逻辑
│   │       ├── paper.py         # 组卷逻辑
│   │       └── auto_submit.py   # 超时自动交卷
│   ├── scripts/
│   │   └── import_questions.py  # 解析 .doc 高亮 → 导入题库
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── test_import_parser.py
│   │   ├── test_scoring.py
│   │   ├── test_paper_service.py
│   │   ├── test_auth.py
│   │   ├── test_exam_api.py
│   │   ├── test_admin_api.py
│   │   └── test_auto_submit.py
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── main.js
│   │   ├── App.vue
│   │   ├── router/index.js
│   │   ├── api/client.js        # axios 实例
│   │   ├── api/exam.js
│   │   ├── api/admin.js
│   │   ├── stores/exam.js       # pinia 考试状态
│   │   ├── stores/auth.js       # pinia 管理员登录态
│   │   ├── views/exam/Entry.vue
│   │   ├── views/exam/Exam.vue
│   │   ├── views/exam/Finished.vue
│   │   ├── views/admin/Login.vue
│   │   ├── views/admin/Dashboard.vue
│   │   ├── views/admin/Bank.vue
│   │   ├── views/admin/Papers.vue
│   │   ├── views/admin/Records.vue
│   │   ├── views/admin/RecordDetail.vue
│   │   ├── components/QuestionCard.vue
│   │   ├── components/Timer.vue
│   │   └── components/AnswerSheet.vue
│   ├── tests/
│   │   ├── timer.spec.js
│   │   └── scoring-display.spec.js
│   ├── vite.config.js
│   ├── package.json
│   ├── nginx.conf
│   └── Dockerfile
├── data/                        # SQLite（gitignore）
├── docker-compose.yml
└── 笔试题.doc
```

---

## Phase 0：项目骨架与依赖

### Task 0.1：后端依赖与目录

**Files:**
- Create: `backend/requirements.txt`
- Create: `backend/__init__.py`（空）
- Create: `backend/app/__init__.py`（空）
- Create: `backend/app/routers/__init__.py`（空）
- Create: `backend/app/services/__init__.py`（空）
- Create: `backend/scripts/__init__.py`（空）
- Create: `.gitignore`

- [ ] **Step 1: 写 requirements.txt**

```
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy==2.0.34
pydantic==2.9.2
pydantic-settings==2.5.2
PyJWT==2.9.0
passlib[bcrypt]==1.7.4
qrcode[pil]==7.4.2
python-multipart==0.0.9
pytest==8.3.3
httpx==0.27.2
```

- [ ] **Step 2: 创建空 `__init__.py`**

五个空文件，使 `backend` 及其子目录成为可导入的包（测试与脚本均以 `backend.app.*` / `backend.scripts.*` 导入，命令统一在仓库根目录执行）：
`backend/__init__.py`、`backend/app/__init__.py`、`backend/app/routers/__init__.py`、`backend/app/services/__init__.py`、`backend/scripts/__init__.py`。

- [ ] **Step 3: 写 .gitignore**

```
data/*.db
__pycache__/
*.pyc
.venv/
node_modules/
frontend/dist/
.DS_Store
```

- [ ] **Step 4: 创建 conda 环境并安装**

```bash
conda create -y -n exam-system python=3.11
conda run -n exam-system pip install -r backend/requirements.txt
```
Expected: 安装成功，无报错。

- [ ] **Step 5: Commit**

```bash
git add backend/requirements.txt backend/app .gitignore
git commit -m "chore: 后端依赖与目录骨架"
```

---

## Phase 1：题库导入脚本（★ 逻辑核心）

解析逻辑已在设计阶段验证：`textutil -convert html` 后，黄底 span 的 class 在 `<style>` 中含 `background-color:#ffff00`。脚本职责：按题分段 → 判定题型 → 提取每题高亮文本 → 映射回答案字母 → 写入 SQLite。

本阶段先把**纯解析逻辑**做成可单测的纯函数（输入 HTML 字符串，输出题目列表），再做 DB 写入薄壳。

### Task 1.1：HTML → 题目结构的纯解析函数

**Files:**
- Create: `backend/scripts/import_questions.py`
- Test: `backend/tests/test_import_parser.py`

- [ ] **Step 1: 写失败测试**

```python
# backend/tests/test_import_parser.py
from backend.scripts.import_questions import parse_html

YELLOW_HTML = """
<html><head><style>
p.p1 {margin:0}
span.s1 {background-color: #ffff00}
span.s2 {font-weight: normal}
</style></head><body>
<p class="p1"><span class="s2">一、单选：</span></p>
<p class="p1"><span class="s2">1、在Unix中可用_命令</span></p>
<p class="p1"><span class="s2">A:xargs </span><span class="s1">B:alias</span><span class="s2"> C:setenv D:exec</span></p>
<p class="p1"><span class="s2">二、多选题</span></p>
<p class="p1"><span class="s2">1、下列正确的有</span></p>
<p class="p1"><span class="s1">A.chmod 100 /www</span></p>
<p class="p1"><span class="s1">C.chmod u+x /www</span></p>
<p class="p1"><span class="s2">B.错的</span></p>
<p class="p1"><span class="s2">三、判断题</span></p>
<p class="p1"><span class="s2">1、Linux用fsck检查文件系统</span></p>
<p class="p1"><span class="s1">正确</span></p>
<p class="p1"><span class="s2">错误</span></p>
</body></html>
"""

def test_parse_single_choice_highlight_to_letter():
    qs = parse_html(YELLOW_HTML)
    single = [q for q in qs if q["type"] == "single"]
    assert single[0]["content"].startswith("在Unix中")
    assert single[0]["answer"] == "B"
    assert single[0]["verified"] == 1

def test_parse_multiple_choice_sorted_letters():
    qs = parse_html(YELLOW_HTML)
    multi = [q for q in qs if q["type"] == "multiple"]
    assert multi[0]["answer"] == "AC"  # 升序

def test_parse_truefalse_maps_to_bool_string():
    qs = parse_html(YELLOW_HTML)
    tf = [q for q in qs if q["type"] == "truefalse"]
    assert tf[0]["answer"] == "true"

def test_question_without_highlight_unverified():
    html = YELLOW_HTML.replace('<span class="s1">B:alias</span>', '<span class="s2">B:alias</span>')
    qs = parse_html(html)
    single = [q for q in qs if q["type"] == "single"]
    assert single[0]["answer"] == ""
    assert single[0]["verified"] == 0
```

- [ ] **Step 2: 运行测试确认失败**

Run: `conda run -n exam-system python -m pytest backend/tests/test_import_parser.py -v`
Expected: FAIL（`parse_html` 未定义 / ImportError）

- [ ] **Step 3: 实现 parse_html**

```python
# backend/scripts/import_questions.py
"""解析 笔试题.doc 的黄色高亮答案并导入 SQLite。

一次性本地脚本（依赖 macOS textutil）。用法：
    python -m backend.scripts.import_questions [doc_path]
"""
import re
import sys
import subprocess
from pathlib import Path

SECTION_MARKERS = [
    ("single", re.compile(r"单选")),
    ("multiple", re.compile(r"多选")),
    ("truefalse", re.compile(r"判断")),
]
QNUM_RE = re.compile(r"^\s*(\d+)\s*[、\.]\s*(.*)$", re.S)
# 选项行：以 字母 + 分隔符(:.、) 起头，或字母后跟空格
OPTION_RE = re.compile(r"^\s*([A-DＡ-Ｄ])\s*[\.:：、\)]?\s*(.*)$", re.S)
SCORES = {"single": 2.0, "multiple": 3.0, "truefalse": 1.0}


def _strip_tags(frag: str) -> str:
    text = re.sub(r"<[^>]+>", "", frag)
    return (text.replace("&amp;", "&").replace("&lt;", "<")
                .replace("&gt;", ">").replace("&nbsp;", " ")).strip()


def _yellow_classes(html: str) -> set[str]:
    styles = dict(re.findall(r"\.?(s\d+)\s*\{([^}]*)\}", html))
    return {c for c, v in styles.items() if "ffff00" in v.lower()}


def _para_highlight_text(frag: str, yellow: set[str]) -> str:
    """返回该段中被黄底 span 包裹的纯文本拼接（无则空串）。"""
    out = []
    for cls, inner in re.findall(r'<span class="(s\d+)"[^>]*>(.*?)</span>', frag, re.S):
        if cls in yellow:
            out.append(_strip_tags(inner))
    return " ".join(out).strip()


def _letter_from_highlight(hl: str) -> str:
    """从高亮文本里抽出选项字母。高亮可能是 'B:alias' / 裸 'B' / 'A.chmod...'。"""
    m = OPTION_RE.match(hl)
    if m and m.group(1):
        return m.group(1).strip().upper()[:1]
    return ""


def parse_html(html: str) -> list[dict]:
    yellow = _yellow_classes(html)
    body = html.split("<body", 1)[-1]
    paras = re.findall(r"<p[^>]*>(.*?)</p>", body, re.S)

    questions: list[dict] = []
    section = "single"
    cur: dict | None = None

    def finalize(q: dict):
        if q["type"] == "truefalse":
            # 高亮"正确/错误" → true/false
            hl = q.pop("_hl_texts", [])
            joined = " ".join(hl)
            if "正确" in joined:
                q["answer"] = "true"
            elif "错误" in joined:
                q["answer"] = "false"
            else:
                q["answer"] = ""
        else:
            letters = sorted({c for c in q.pop("_letters", []) if c})
            q["answer"] = "".join(letters)
        q["verified"] = 1 if q["answer"] else 0
        q["score"] = SCORES[q["type"]]
        q["options"] = q.pop("_options", [])

    for p in paras:
        text = _strip_tags(p)
        if not text:
            continue
        # 分区标题（短行且含题型词）
        sec_hit = next((s for s, rx in SECTION_MARKERS if rx.search(text)), None)
        if sec_hit and len(text) <= 12 and not QNUM_RE.match(text):
            section = sec_hit
            continue
        hl = _para_highlight_text(p, yellow)
        m = QNUM_RE.match(text)
        if m:
            if cur:
                finalize(cur)
                questions.append(cur)
            cur = {"type": section, "content": m.group(2).strip(),
                   "_letters": [], "_hl_texts": [], "_options": []}
            if section == "truefalse":
                if hl:
                    cur["_hl_texts"].append(hl)
            else:
                if hl:
                    cur["_letters"].append(_letter_from_highlight(hl))
            continue
        if cur is None:
            continue
        # 选项 / 续行
        if section == "truefalse":
            if hl:
                cur["_hl_texts"].append(hl)
            cur["_options"].append(text)
        else:
            cur["_options"].append(text)
            if hl:
                cur["_letters"].append(_letter_from_highlight(hl))
    if cur:
        finalize(cur)
        questions.append(cur)
    return questions


def doc_to_html(doc_path: str) -> str:
    return subprocess.check_output(
        ["textutil", "-convert", "html", "-stdout", doc_path],
        text=True,
    )
```

- [ ] **Step 4: 运行测试确认通过**

Run: `conda run -n exam-system python -m pytest backend/tests/test_import_parser.py -v`
Expected: 4 passed

- [ ] **Step 5: Commit**

```bash
git add backend/scripts/import_questions.py backend/tests/test_import_parser.py
git commit -m "feat: 题库高亮答案解析纯函数 + 测试"
```

### Task 1.2：真实文档冒烟校验（非单测，人工核对覆盖率）

**Files:**
- Modify: `backend/scripts/import_questions.py`（追加 `if __name__` 入口，见下个 Task 的 DB 写入后合并）

- [ ] **Step 1: 临时跑解析统计覆盖率**

Run:
```bash
conda run -n exam-system python -c "
from backend.scripts.import_questions import doc_to_html, parse_html
qs = parse_html(doc_to_html('笔试题.doc'))
from collections import Counter
tot=Counter(); ans=Counter()
for q in qs:
    tot[q['type']]+=1
    if q['answer']: ans[q['type']]+=1
for t in ['single','multiple','truefalse']:
    print(t, '题数', tot[t], '有答案', ans[t])
print('合计', sum(tot.values()), '有答案', sum(ans.values()))
"
```
Expected: 合计 ≈ 482，有答案 ≈ 347（与设计文档 §1.3 一致；偏差 ±少量可接受）。若覆盖率明显偏低（<300），回到 Task 1.1 调试 `_letter_from_highlight` / 分段逻辑。

- [ ] **Step 2: 记录无答案题数**

确认无答案题约 130~140 道，这些将由后台人工补录（Phase 4 / Phase 8）。无需改代码，记录即可。

---

## Phase 2：后端数据层与模型

### Task 2.1：配置与数据库会话

**Files:**
- Create: `backend/app/config.py`
- Create: `backend/app/db.py`

- [ ] **Step 1: 写 config.py**

```python
# backend/app/config.py
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    db_path: str = "data/exam.db"
    jwt_secret: str = "change-me-in-prod"
    jwt_algorithm: str = "HS256"
    jwt_expire_minutes: int = 480
    exam_duration_minutes: int = 45
    paper_count: int = 6  # 预备试卷套数

    class Config:
        env_prefix = "EXAM_"


settings = Settings()
```

- [ ] **Step 2: 写 db.py**

```python
# backend/app/db.py
from pathlib import Path
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base, sessionmaker
from .config import settings

Path(settings.db_path).parent.mkdir(parents=True, exist_ok=True)
engine = create_engine(
    f"sqlite:///{settings.db_path}",
    connect_args={"check_same_thread": False},
)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)
Base = declarative_base()


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

- [ ] **Step 3: Commit**

```bash
git add backend/app/config.py backend/app/db.py
git commit -m "feat: 后端配置与数据库会话"
```

### Task 2.2：ORM 模型

**Files:**
- Create: `backend/app/models.py`

- [ ] **Step 1: 写 models.py**

```python
# backend/app/models.py
from datetime import datetime
from sqlalchemy import (Column, Integer, String, Text, Float, DateTime,
                        ForeignKey)
from sqlalchemy.orm import relationship
from .db import Base


class QuestionBank(Base):
    __tablename__ = "question_bank"
    id = Column(Integer, primary_key=True)
    type = Column(String, nullable=False)          # single/multiple/truefalse
    content = Column(Text, nullable=False)
    options = Column(Text)                          # JSON 字符串
    answer = Column(Text, default="")               # "A"/"ABD"/"true"/"false"/""
    answer_source = Column(String)                  # highlight/manual
    verified = Column(Integer, default=0)
    score = Column(Float, nullable=False)


class ExamPaper(Base):
    __tablename__ = "exam_paper"
    id = Column(Integer, primary_key=True)
    name = Column(String, nullable=False)
    status = Column(String, default="active")
    rule = Column(Text)                             # JSON 抽题规则快照
    created_at = Column(DateTime, default=datetime.utcnow)
    questions = relationship("PaperQuestion", back_populates="paper")


class PaperQuestion(Base):
    __tablename__ = "paper_question"
    id = Column(Integer, primary_key=True)
    paper_id = Column(Integer, ForeignKey("exam_paper.id"), nullable=False)
    bank_id = Column(Integer, ForeignKey("question_bank.id"), nullable=False)
    seq = Column(Integer, nullable=False)
    snapshot_content = Column(Text, nullable=False)
    snapshot_options = Column(Text)
    snapshot_answer = Column(Text, nullable=False)
    snapshot_score = Column(Float, nullable=False)
    paper = relationship("ExamPaper", back_populates="questions")


class ExamRecord(Base):
    __tablename__ = "exam_record"
    id = Column(Integer, primary_key=True)
    name = Column(String, nullable=False)
    token = Column(String, unique=True, nullable=False)
    paper_id = Column(Integer, ForeignKey("exam_paper.id"))
    answers = Column(Text, default="{}")            # JSON {seq: ans}
    score = Column(Float)
    start_time = Column(DateTime, default=datetime.utcnow)
    submit_time = Column(DateTime)
    status = Column(String, default="ongoing")      # ongoing/submitted/auto_submitted


class Admin(Base):
    __tablename__ = "admin"
    id = Column(Integer, primary_key=True)
    username = Column(String, unique=True, nullable=False)
    password_hash = Column(String, nullable=False)
```

- [ ] **Step 2: 验证模型可建表**

Run:
```bash
conda run -n exam-system python -c "
from backend.app.db import Base, engine
from backend.app import models
Base.metadata.create_all(engine)
print('tables:', list(Base.metadata.tables.keys()))
"
```
Expected: `tables: ['question_bank', 'exam_paper', 'paper_question', 'exam_record', 'admin']`

- [ ] **Step 3: Commit**

```bash
git add backend/app/models.py
git commit -m "feat: ORM 模型（题库/试卷/快照/记录/管理员）"
```

### Task 2.3：完成导入脚本 DB 写入

**Files:**
- Modify: `backend/scripts/import_questions.py`（追加 main 与写库）

- [ ] **Step 1: 追加导入入口**

在 `import_questions.py` 末尾追加：

```python
import json


def import_to_db(questions: list[dict]):
    from backend.app.db import Base, engine, SessionLocal
    from backend.app.models import QuestionBank
    Base.metadata.create_all(engine)
    db = SessionLocal()
    try:
        existing = {q.content for q in db.query(QuestionBank.content).all()}
        added = 0
        for q in questions:
            if q["content"] in existing:
                continue
            db.add(QuestionBank(
                type=q["type"], content=q["content"],
                options=json.dumps(q["options"], ensure_ascii=False),
                answer=q["answer"],
                answer_source="highlight" if q["answer"] else None,
                verified=q["verified"], score=q["score"],
            ))
            added += 1
        db.commit()
        return added
    finally:
        db.close()


if __name__ == "__main__":
    doc = sys.argv[1] if len(sys.argv) > 1 else "笔试题.doc"
    qs = parse_html(doc_to_html(doc))
    n = import_to_db(qs)
    print(f"解析 {len(qs)} 题，新增入库 {n} 题，"
          f"有答案 {sum(1 for q in qs if q['answer'])} 题")
```

- [ ] **Step 2: 运行真实导入**

Run: `conda run -n exam-system python -m backend.scripts.import_questions 笔试题.doc`
Expected: 打印 `解析 ~482 题，新增入库 ~482 题，有答案 ~347 题`，生成 `data/exam.db`。

- [ ] **Step 3: 抽查数据库**

Run:
```bash
conda run -n exam-system python -c "
from backend.app.db import SessionLocal
from backend.app.models import QuestionBank
db=SessionLocal()
print('总数', db.query(QuestionBank).count())
print('已确定答案', db.query(QuestionBank).filter(QuestionBank.verified==1).count())
print('样例', db.query(QuestionBank).first().content[:30], '答案', db.query(QuestionBank).first().answer)
"
```
Expected: 总数 ~482，已确定 ~347。

- [ ] **Step 4: Commit**

```bash
git add backend/scripts/import_questions.py
git commit -m "feat: 题库导入入库（幂等去重 + 高亮答案）"
```

---

## Phase 3：后端管理员认证

### Task 3.1：密码哈希与 JWT

**Files:**
- Create: `backend/app/security.py`
- Test: `backend/tests/test_auth.py`
- Create: `backend/tests/conftest.py`

- [ ] **Step 1: 写 conftest（内存 DB 夹具）**

```python
# backend/tests/conftest.py
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from backend.app.db import Base
from backend.app import models  # noqa: F401 确保模型注册


@pytest.fixture
def db_session():
    engine = create_engine("sqlite:///:memory:",
                           connect_args={"check_same_thread": False})
    Base.metadata.create_all(engine)
    Session = sessionmaker(bind=engine)
    s = Session()
    yield s
    s.close()
```

- [ ] **Step 2: 写失败测试**

```python
# backend/tests/test_auth.py
from backend.app.security import hash_password, verify_password, create_token, decode_token


def test_password_roundtrip():
    h = hash_password("secret123")
    assert h != "secret123"
    assert verify_password("secret123", h) is True
    assert verify_password("wrong", h) is False


def test_jwt_roundtrip():
    token = create_token({"sub": "admin"})
    payload = decode_token(token)
    assert payload["sub"] == "admin"
```

- [ ] **Step 3: 运行确认失败**

Run: `conda run -n exam-system python -m pytest backend/tests/test_auth.py -v`
Expected: FAIL（ImportError）

- [ ] **Step 4: 实现 security.py**

```python
# backend/app/security.py
from datetime import datetime, timedelta
import jwt
from passlib.context import CryptContext
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from .config import settings

pwd_ctx = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2 = OAuth2PasswordBearer(tokenUrl="/api/admin/login")


def hash_password(p: str) -> str:
    return pwd_ctx.hash(p)


def verify_password(p: str, h: str) -> bool:
    return pwd_ctx.verify(p, h)


def create_token(data: dict) -> str:
    payload = data.copy()
    payload["exp"] = datetime.utcnow() + timedelta(minutes=settings.jwt_expire_minutes)
    return jwt.encode(payload, settings.jwt_secret, algorithm=settings.jwt_algorithm)


def decode_token(token: str) -> dict:
    return jwt.decode(token, settings.jwt_secret, algorithms=[settings.jwt_algorithm])


def require_admin(token: str = Depends(oauth2)) -> str:
    try:
        payload = decode_token(token)
        return payload["sub"]
    except Exception:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED,
                            detail="无效或过期的令牌")
```

- [ ] **Step 5: 运行确认通过**

Run: `conda run -n exam-system python -m pytest backend/tests/test_auth.py -v`
Expected: 2 passed

- [ ] **Step 6: Commit**

```bash
git add backend/app/security.py backend/tests/conftest.py backend/tests/test_auth.py
git commit -m "feat: 密码哈希与 JWT 认证"
```

---

## Phase 4：后端题库与组卷 API

### Task 4.1：组卷服务（★ 逻辑核心，TDD）

**Files:**
- Create: `backend/app/services/paper.py`
- Test: `backend/tests/test_paper_service.py`

- [ ] **Step 1: 写失败测试**

```python
# backend/tests/test_paper_service.py
import json
import pytest
from backend.app.models import QuestionBank, ExamPaper, PaperQuestion
from backend.app.services.paper import generate_paper, InsufficientQuestions


def _seed(db, type_, n, verified=1):
    for i in range(n):
        db.add(QuestionBank(type=type_, content=f"{type_}-{i}",
                            options=json.dumps(["A.x", "B.y"]),
                            answer="A", answer_source="highlight",
                            verified=verified, score=1.0))
    db.commit()


def test_generate_paper_snapshots_questions(db_session):
    _seed(db_session, "single", 40)
    _seed(db_session, "multiple", 15)
    _seed(db_session, "truefalse", 15)
    rule = {"single": 30, "multiple": 10, "truefalse": 10}
    paper = generate_paper(db_session, "试卷一", rule)
    qs = db_session.query(PaperQuestion).filter_by(paper_id=paper.id).all()
    assert len(qs) == 50
    assert sorted(q.seq for q in qs) == list(range(1, 51))
    # 快照不为空
    assert all(q.snapshot_answer for q in qs)


def test_generate_paper_insufficient_raises(db_session):
    _seed(db_session, "single", 5)
    with pytest.raises(InsufficientQuestions):
        generate_paper(db_session, "试卷一",
                       {"single": 30, "multiple": 10, "truefalse": 10})


def test_generate_paper_only_uses_verified(db_session):
    _seed(db_session, "single", 30, verified=1)
    _seed(db_session, "single", 30, verified=0)
    _seed(db_session, "multiple", 10)
    _seed(db_session, "truefalse", 10)
    paper = generate_paper(db_session, "p",
                           {"single": 30, "multiple": 10, "truefalse": 10})
    bank_ids = [q.bank_id for q in
                db_session.query(PaperQuestion).filter_by(paper_id=paper.id)
                .filter(PaperQuestion.snapshot_content.like("single-%"))]
    rows = db_session.query(QuestionBank).filter(QuestionBank.id.in_(bank_ids)).all()
    assert all(r.verified == 1 for r in rows)
```

- [ ] **Step 2: 运行确认失败**

Run: `conda run -n exam-system python -m pytest backend/tests/test_paper_service.py -v`
Expected: FAIL（ImportError）

- [ ] **Step 3: 实现 paper.py**

```python
# backend/app/services/paper.py
import json
import random
from sqlalchemy.orm import Session
from ..models import QuestionBank, ExamPaper, PaperQuestion


class InsufficientQuestions(Exception):
    pass


def generate_paper(db: Session, name: str, rule: dict[str, int]) -> ExamPaper:
    """按题型规则从 verified=1 题库随机抽题，落成一套试卷快照。"""
    paper = ExamPaper(name=name, status="active", rule=json.dumps(rule))
    db.add(paper)
    db.flush()  # 取 paper.id

    seq = 1
    for qtype, count in rule.items():
        pool = (db.query(QuestionBank)
                .filter(QuestionBank.type == qtype, QuestionBank.verified == 1)
                .all())
        if len(pool) < count:
            db.rollback()
            raise InsufficientQuestions(
                f"题型 {qtype} 需 {count} 题，可用 {len(pool)} 题")
        for q in random.sample(pool, count):
            db.add(PaperQuestion(
                paper_id=paper.id, bank_id=q.id, seq=seq,
                snapshot_content=q.content, snapshot_options=q.options,
                snapshot_answer=q.answer, snapshot_score=q.score))
            seq += 1
    db.commit()
    db.refresh(paper)
    return paper
```

- [ ] **Step 4: 运行确认通过**

Run: `conda run -n exam-system python -m pytest backend/tests/test_paper_service.py -v`
Expected: 3 passed

- [ ] **Step 5: Commit**

```bash
git add backend/app/services/paper.py backend/tests/test_paper_service.py
git commit -m "feat: 组卷服务（按题型抽 verified 题 + 快照）"
```

### Task 4.2：Pydantic schemas

**Files:**
- Create: `backend/app/schemas.py`

- [ ] **Step 1: 写 schemas.py**

```python
# backend/app/schemas.py
from pydantic import BaseModel, Field


# ---- 考生端 ----
class ExamStartIn(BaseModel):
    name: str = Field(min_length=1, max_length=50)


class ExamStartOut(BaseModel):
    token: str
    paper_id: int
    paper_name: str
    duration_minutes: int


class QuestionOut(BaseModel):
    seq: int
    type: str
    content: str
    options: list[str]


class AnswerIn(BaseModel):
    seq: int
    answer: str


class StatusOut(BaseModel):
    status: str
    remaining_seconds: int


# ---- 管理端 ----
class LoginOut(BaseModel):
    access_token: str
    token_type: str = "bearer"


class BankItemOut(BaseModel):
    id: int
    type: str
    content: str
    options: list[str]
    answer: str
    answer_source: str | None
    verified: int


class BankUpdateIn(BaseModel):
    answer: str


class PaperRuleIn(BaseModel):
    name: str
    rule: dict[str, int] = {"single": 30, "multiple": 10, "truefalse": 10}


class RecordOut(BaseModel):
    id: int
    name: str
    paper_id: int | None
    score: float | None
    status: str
    duration_seconds: int | None
```

- [ ] **Step 2: 验证可导入**

Run: `conda run -n exam-system python -c "import backend.app.schemas; print('ok')"`
Expected: `ok`

- [ ] **Step 3: Commit**

```bash
git add backend/app/schemas.py
git commit -m "feat: Pydantic 请求/响应 schemas"
```

### Task 4.3：管理后台路由（登录/题库/组卷/成绩）

**Files:**
- Create: `backend/app/routers/admin.py`

- [ ] **Step 1: 写 admin.py**

```python
# backend/app/routers/admin.py
import json
from datetime import datetime
from fastapi import APIRouter, Depends, HTTPException
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy.orm import Session
from ..db import get_db
from ..models import Admin, QuestionBank, ExamPaper, PaperQuestion, ExamRecord
from ..security import verify_password, create_token, require_admin
from ..services.paper import generate_paper, InsufficientQuestions
from ..schemas import (LoginOut, BankItemOut, BankUpdateIn, PaperRuleIn,
                       RecordOut)

router = APIRouter(prefix="/api/admin", tags=["admin"])


@router.post("/login", response_model=LoginOut)
def login(form: OAuth2PasswordRequestForm = Depends(), db: Session = Depends(get_db)):
    admin = db.query(Admin).filter_by(username=form.username).first()
    if not admin or not verify_password(form.password, admin.password_hash):
        raise HTTPException(401, "用户名或密码错误")
    return LoginOut(access_token=create_token({"sub": admin.username}))


@router.get("/dashboard", dependencies=[Depends(require_admin)])
def dashboard(db: Session = Depends(get_db)):
    records = db.query(ExamRecord).filter(ExamRecord.score.isnot(None)).all()
    scores = [r.score for r in records]
    return {
        "exam_count": db.query(ExamRecord).count(),
        "submitted_count": len(scores),
        "avg_score": round(sum(scores) / len(scores), 2) if scores else 0,
        "paper_count": db.query(ExamPaper).count(),
        "bank_total": db.query(QuestionBank).count(),
        "bank_verified": db.query(QuestionBank).filter_by(verified=1).count(),
    }


@router.get("/bank", response_model=list[BankItemOut],
            dependencies=[Depends(require_admin)])
def list_bank(verified: int | None = None, db: Session = Depends(get_db)):
    q = db.query(QuestionBank)
    if verified is not None:
        q = q.filter_by(verified=verified)
    return [BankItemOut(id=b.id, type=b.type, content=b.content,
                        options=json.loads(b.options or "[]"), answer=b.answer or "",
                        answer_source=b.answer_source, verified=b.verified)
            for b in q.limit(1000).all()]


@router.put("/bank/{bank_id}", dependencies=[Depends(require_admin)])
def update_bank(bank_id: int, body: BankUpdateIn, db: Session = Depends(get_db)):
    b = db.query(QuestionBank).get(bank_id)
    if not b:
        raise HTTPException(404, "题目不存在")
    b.answer = body.answer
    b.answer_source = "manual"
    b.verified = 1 if body.answer else 0
    db.commit()
    return {"ok": True}


@router.get("/papers", dependencies=[Depends(require_admin)])
def list_papers(db: Session = Depends(get_db)):
    return [{"id": p.id, "name": p.name, "status": p.status,
             "question_count": len(p.questions)}
            for p in db.query(ExamPaper).all()]


@router.post("/papers", dependencies=[Depends(require_admin)])
def create_paper(body: PaperRuleIn, db: Session = Depends(get_db)):
    try:
        paper = generate_paper(db, body.name, body.rule)
    except InsufficientQuestions as e:
        raise HTTPException(400, str(e))
    return {"id": paper.id, "name": paper.name}


@router.get("/papers/{paper_id}/questions", dependencies=[Depends(require_admin)])
def paper_questions(paper_id: int, db: Session = Depends(get_db)):
    rows = (db.query(PaperQuestion).filter_by(paper_id=paper_id)
            .order_by(PaperQuestion.seq).all())
    return [{"seq": r.seq, "content": r.snapshot_content,
             "options": json.loads(r.snapshot_options or "[]"),
             "answer": r.snapshot_answer, "score": r.snapshot_score}
            for r in rows]


@router.get("/records", response_model=list[RecordOut],
            dependencies=[Depends(require_admin)])
def list_records(status: str | None = None, db: Session = Depends(get_db)):
    q = db.query(ExamRecord)
    if status:
        q = q.filter_by(status=status)
    out = []
    for r in q.all():
        dur = (int((r.submit_time - r.start_time).total_seconds())
               if r.submit_time and r.start_time else None)
        out.append(RecordOut(id=r.id, name=r.name, paper_id=r.paper_id,
                             score=r.score, status=r.status, duration_seconds=dur))
    return out


@router.get("/records/{record_id}", dependencies=[Depends(require_admin)])
def record_detail(record_id: int, db: Session = Depends(get_db)):
    r = db.query(ExamRecord).get(record_id)
    if not r:
        raise HTTPException(404, "记录不存在")
    answers = json.loads(r.answers or "{}")
    rows = (db.query(PaperQuestion).filter_by(paper_id=r.paper_id)
            .order_by(PaperQuestion.seq).all())
    detail = [{"seq": pq.seq, "content": pq.snapshot_content,
               "options": json.loads(pq.snapshot_options or "[]"),
               "correct": pq.snapshot_answer,
               "given": answers.get(str(pq.seq), ""),
               "score": pq.snapshot_score} for pq in rows]
    return {"name": r.name, "score": r.score, "status": r.status, "detail": detail}
```

- [ ] **Step 2: Commit**

```bash
git add backend/app/routers/admin.py
git commit -m "feat: 管理后台路由（登录/题库/组卷/成绩）"
```

### Task 4.4：考试入口二维码（模拟扫码）

由于试卷是开考时随机分配，考试入口是**单一公开 URL**（考生端根路径），无需按试卷区分。该端点把入口 URL 编码为二维码 PNG（base64）返回，后台展示/下载。

**Files:**
- Modify: `backend/app/routers/admin.py`（追加端点）

- [ ] **Step 1: 追加二维码端点**

在 `admin.py` 顶部 import 区加入 `import io, base64, qrcode`，并追加路由：

```python
@router.get("/exam-qrcode", dependencies=[Depends(require_admin)])
def exam_qrcode(base_url: str = "http://localhost"):
    """把考试入口 URL 编码为二维码 PNG（base64）。"""
    img = qrcode.make(base_url + "/")
    buf = io.BytesIO()
    img.save(buf, format="PNG")
    b64 = base64.b64encode(buf.getvalue()).decode()
    return {"url": base_url + "/", "qrcode_png_base64": b64}
```

- [ ] **Step 2: 冒烟验证**

Run:
```bash
conda run -n exam-system python -c "
import qrcode, io, base64
img = qrcode.make('http://localhost/')
buf = io.BytesIO(); img.save(buf, format='PNG')
print('png bytes:', len(buf.getvalue()))
"
```
Expected: 打印 PNG 字节数（>0），确认 qrcode 依赖可用。

- [ ] **Step 3: Commit**

```bash
git add backend/app/routers/admin.py
git commit -m "feat: 考试入口二维码端点（模拟扫码）"
```

---

## Phase 5：后端考试 API + 判分（★ 逻辑核心）

### Task 5.1：判分服务（TDD）

**Files:**
- Create: `backend/app/services/scoring.py`
- Test: `backend/tests/test_scoring.py`

- [ ] **Step 1: 写失败测试**

```python
# backend/tests/test_scoring.py
from backend.app.services.scoring import score_one, normalize


def test_normalize_sorts_letters():
    assert normalize("BCA") == "ABC"
    assert normalize("true") == "TRUE"


def test_single_correct():
    assert score_one("single", "A", "A", 2.0) == 2.0
    assert score_one("single", "B", "A", 2.0) == 0.0


def test_multiple_all_or_nothing():
    assert score_one("multiple", "AC", "CA", 3.0) == 3.0   # 顺序无关
    assert score_one("multiple", "A", "AC", 3.0) == 0.0    # 漏选
    assert score_one("multiple", "ABC", "AC", 3.0) == 0.0  # 多选


def test_truefalse():
    assert score_one("truefalse", "true", "true", 1.0) == 1.0
    assert score_one("truefalse", "false", "true", 1.0) == 0.0


def test_empty_answer_zero():
    assert score_one("single", "", "A", 2.0) == 0.0
```

- [ ] **Step 2: 运行确认失败**

Run: `conda run -n exam-system python -m pytest backend/tests/test_scoring.py -v`
Expected: FAIL（ImportError）

- [ ] **Step 3: 实现 scoring.py**

```python
# backend/app/services/scoring.py
import json
from sqlalchemy.orm import Session


def normalize(ans: str) -> str:
    """归一化：去空白、字母升序、统一大写。"""
    return "".join(sorted(ans.strip().upper()))


def score_one(qtype: str, given: str, correct: str, score: float) -> float:
    if not given:
        return 0.0
    return score if normalize(given) == normalize(correct) else 0.0


def grade_record(db: Session, record) -> float:
    """对一条 ExamRecord 判分并写回 score。"""
    from ..models import PaperQuestion
    answers = json.loads(record.answers or "{}")
    rows = db.query(PaperQuestion).filter_by(paper_id=record.paper_id).all()
    total = 0.0
    for pq in rows:
        given = answers.get(str(pq.seq), "")
        total += score_one(pq_type(pq, db), given,
                           pq.snapshot_answer, pq.snapshot_score)
    record.score = round(total, 2)
    db.commit()
    return record.score


def pq_type(pq, db) -> str:
    from ..models import QuestionBank
    bank = db.query(QuestionBank).get(pq.bank_id)
    return bank.type if bank else "single"
```

- [ ] **Step 4: 运行确认通过**

Run: `conda run -n exam-system python -m pytest backend/tests/test_scoring.py -v`
Expected: 5 passed

- [ ] **Step 5: Commit**

```bash
git add backend/app/services/scoring.py backend/tests/test_scoring.py
git commit -m "feat: 判分服务（单选/多选全对/判断 + 归一化）"
```

### Task 5.2：考生端路由

**Files:**
- Create: `backend/app/routers/exam.py`

- [ ] **Step 1: 写 exam.py**

```python
# backend/app/routers/exam.py
import json
import secrets
import random
from datetime import datetime
from fastapi import APIRouter, Depends, HTTPException, Header
from sqlalchemy.orm import Session
from ..db import get_db
from ..config import settings
from ..models import ExamPaper, PaperQuestion, ExamRecord
from ..services.scoring import grade_record
from ..schemas import ExamStartIn, ExamStartOut, QuestionOut, AnswerIn, StatusOut

router = APIRouter(prefix="/api/exam", tags=["exam"])


def _record_by_token(db: Session, token: str) -> ExamRecord:
    rec = db.query(ExamRecord).filter_by(token=token).first()
    if not rec:
        raise HTTPException(401, "无效的考试凭证")
    return rec


@router.post("/start", response_model=ExamStartOut)
def start(body: ExamStartIn, db: Session = Depends(get_db)):
    papers = db.query(ExamPaper).filter_by(status="active").all()
    if not papers:
        raise HTTPException(400, "暂无可用试卷")
    paper = random.choice(papers)
    # 防重复：同姓名 + 试卷已存在则拒绝
    dup = db.query(ExamRecord).filter_by(name=body.name, paper_id=paper.id).first()
    if dup:
        raise HTTPException(409, "该姓名已在此试卷考过")
    token = secrets.token_urlsafe(16)
    rec = ExamRecord(name=body.name, token=token, paper_id=paper.id,
                     answers="{}", start_time=datetime.utcnow(), status="ongoing")
    db.add(rec)
    db.commit()
    return ExamStartOut(token=token, paper_id=paper.id, paper_name=paper.name,
                        duration_minutes=settings.exam_duration_minutes)


@router.get("/questions", response_model=list[QuestionOut])
def questions(x_exam_token: str = Header(...), db: Session = Depends(get_db)):
    rec = _record_by_token(db, x_exam_token)
    rows = (db.query(PaperQuestion).filter_by(paper_id=rec.paper_id)
            .order_by(PaperQuestion.seq).all())
    out = []
    for pq in rows:
        bank_type = _bank_type(db, pq.bank_id)
        out.append(QuestionOut(seq=pq.seq, type=bank_type,
                               content=pq.snapshot_content,
                               options=json.loads(pq.snapshot_options or "[]")))
    return out


def _bank_type(db, bank_id):
    from ..models import QuestionBank
    b = db.query(QuestionBank).get(bank_id)
    return b.type if b else "single"


@router.post("/answer")
def save_answer(body: AnswerIn, x_exam_token: str = Header(...),
                db: Session = Depends(get_db)):
    rec = _record_by_token(db, x_exam_token)
    if rec.status != "ongoing":
        raise HTTPException(409, "考试已结束")
    answers = json.loads(rec.answers or "{}")
    answers[str(body.seq)] = body.answer
    rec.answers = json.dumps(answers, ensure_ascii=False)
    db.commit()
    return {"ok": True}


@router.post("/submit")
def submit(x_exam_token: str = Header(...), db: Session = Depends(get_db)):
    rec = _record_by_token(db, x_exam_token)
    if rec.status != "ongoing":
        return {"status": rec.status, "score": rec.score}
    rec.status = "submitted"
    rec.submit_time = datetime.utcnow()
    grade_record(db, rec)
    return {"status": rec.status, "score": rec.score}


@router.get("/status", response_model=StatusOut)
def status(x_exam_token: str = Header(...), db: Session = Depends(get_db)):
    rec = _record_by_token(db, x_exam_token)
    elapsed = (datetime.utcnow() - rec.start_time).total_seconds()
    remaining = max(0, settings.exam_duration_minutes * 60 - int(elapsed))
    return StatusOut(status=rec.status, remaining_seconds=remaining)
```

- [ ] **Step 2: Commit**

```bash
git add backend/app/routers/exam.py
git commit -m "feat: 考生端路由（start/questions/answer/submit/status + 防重复）"
```

### Task 5.3：应用入口 + 端到端 API 测试

**Files:**
- Create: `backend/app/main.py`
- Test: `backend/tests/test_exam_api.py`
- Test: `backend/tests/test_admin_api.py`

- [ ] **Step 1: 写 main.py**

```python
# backend/app/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from .db import Base, engine, SessionLocal
from . import models
from .models import Admin
from .security import hash_password
from .routers import exam, admin
from .services.auto_submit import auto_submit_loop
import asyncio


def _ensure_default_admin():
    db = SessionLocal()
    try:
        if not db.query(Admin).first():
            db.add(Admin(username="admin", password_hash=hash_password("admin123")))
            db.commit()
    finally:
        db.close()


@asynccontextmanager
async def lifespan(app: FastAPI):
    Base.metadata.create_all(engine)
    _ensure_default_admin()
    task = asyncio.create_task(auto_submit_loop())
    yield
    task.cancel()


app = FastAPI(title="上机考试系统", lifespan=lifespan)
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"],
                   allow_headers=["*"])
app.include_router(exam.router)
app.include_router(admin.router)


@app.get("/api/health")
def health():
    return {"status": "ok"}
```

- [ ] **Step 2: 写考试 API 测试**

```python
# backend/tests/test_exam_api.py
import json
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from backend.app.db import Base, get_db
from backend.app import models
from backend.app.models import QuestionBank, ExamPaper, PaperQuestion
from backend.app.main import app


@pytest.fixture
def client():
    engine = create_engine("sqlite:///:memory:",
                           connect_args={"check_same_thread": False})
    Base.metadata.create_all(engine)
    Session = sessionmaker(bind=engine)

    def override():
        db = Session()
        try:
            yield db
        finally:
            db.close()

    app.dependency_overrides[get_db] = override
    # 播种一套试卷
    db = Session()
    paper = ExamPaper(name="试卷一", status="active")
    db.add(paper); db.flush()
    db.add(PaperQuestion(paper_id=paper.id, bank_id=1, seq=1,
                         snapshot_content="题1", snapshot_options=json.dumps(["A.x", "B.y"]),
                         snapshot_answer="A", snapshot_score=2.0))
    db.add(QuestionBank(id=1, type="single", content="题1",
                        options=json.dumps(["A.x", "B.y"]), answer="A",
                        verified=1, score=2.0))
    db.commit(); db.close()
    yield TestClient(app)
    app.dependency_overrides.clear()


def test_full_exam_flow(client):
    r = client.post("/api/exam/start", json={"name": "张三"})
    assert r.status_code == 200
    token = r.json()["token"]
    h = {"X-Exam-Token": token}

    qs = client.get("/api/exam/questions", headers=h).json()
    assert qs[0]["seq"] == 1 and "answer" not in qs[0]

    assert client.post("/api/exam/answer", json={"seq": 1, "answer": "A"},
                       headers=h).status_code == 200
    sub = client.post("/api/exam/submit", headers=h).json()
    assert sub["status"] == "submitted"
    assert sub["score"] == 2.0


def test_duplicate_name_rejected(client):
    client.post("/api/exam/start", json={"name": "李四"})
    # 同姓名再考（唯一一套试卷）→ 409
    r2 = client.post("/api/exam/start", json={"name": "李四"})
    assert r2.status_code == 409
```

- [ ] **Step 3: 写管理 API 测试**

```python
# backend/tests/test_admin_api.py
import json
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from backend.app.db import Base, get_db
from backend.app import models
from backend.app.models import Admin, QuestionBank
from backend.app.security import hash_password
from backend.app.main import app


@pytest.fixture
def client():
    engine = create_engine("sqlite:///:memory:",
                           connect_args={"check_same_thread": False})
    Base.metadata.create_all(engine)
    Session = sessionmaker(bind=engine)

    def override():
        db = Session()
        try:
            yield db
        finally:
            db.close()

    app.dependency_overrides[get_db] = override
    db = Session()
    db.add(Admin(username="admin", password_hash=hash_password("admin123")))
    for i in range(60):
        t = "single" if i < 30 else ("multiple" if i < 45 else "truefalse")
        db.add(QuestionBank(type=t, content=f"q{i}",
                            options=json.dumps(["A.x", "B.y"]), answer="A",
                            answer_source="highlight", verified=1, score=1.0))
    db.commit(); db.close()
    yield TestClient(app)
    app.dependency_overrides.clear()


def _login(client):
    r = client.post("/api/admin/login",
                    data={"username": "admin", "password": "admin123"})
    return {"Authorization": f"Bearer {r.json()['access_token']}"}


def test_login_and_dashboard(client):
    h = _login(client)
    d = client.get("/api/admin/dashboard", headers=h).json()
    assert d["bank_verified"] == 60


def test_create_paper(client):
    h = _login(client)
    r = client.post("/api/admin/papers",
                    json={"name": "试卷一",
                          "rule": {"single": 30, "multiple": 10, "truefalse": 10}},
                    headers=h)
    assert r.status_code == 200
    qs = client.get(f"/api/admin/papers/{r.json()['id']}/questions", headers=h).json()
    assert len(qs) == 50


def test_unauthorized_blocked(client):
    assert client.get("/api/admin/dashboard").status_code == 401
```

- [ ] **Step 4: 运行全部后端测试**

Run: `conda run -n exam-system python -m pytest backend/tests/ -v`
Expected: 全部 passed（import/auth/scoring/paper/exam_api/admin_api）

- [ ] **Step 5: Commit**

```bash
git add backend/app/main.py backend/tests/test_exam_api.py backend/tests/test_admin_api.py
git commit -m "feat: 应用入口 + 默认管理员 + 端到端 API 测试"
```

---

## Phase 6：超时自动交卷兜底

### Task 6.1：自动交卷服务（TDD）

**Files:**
- Create: `backend/app/services/auto_submit.py`
- Test: `backend/tests/test_auto_submit.py`

- [ ] **Step 1: 写失败测试**

```python
# backend/tests/test_auto_submit.py
import json
from datetime import datetime, timedelta
from backend.app.models import ExamPaper, PaperQuestion, ExamRecord, QuestionBank
from backend.app.services.auto_submit import sweep_expired


def _setup(db):
    p = ExamPaper(name="p", status="active"); db.add(p); db.flush()
    db.add(QuestionBank(id=1, type="single", content="q", answer="A",
                        options="[]", verified=1, score=2.0))
    db.add(PaperQuestion(paper_id=p.id, bank_id=1, seq=1, snapshot_content="q",
                         snapshot_options="[]", snapshot_answer="A", snapshot_score=2.0))
    db.commit()
    return p


def test_sweep_marks_expired_and_grades(db_session):
    p = _setup(db_session)
    old = datetime.utcnow() - timedelta(minutes=46)
    rec = ExamRecord(name="超时", token="t1", paper_id=p.id,
                     answers=json.dumps({"1": "A"}), start_time=old, status="ongoing")
    db_session.add(rec); db_session.commit()

    n = sweep_expired(db_session, duration_minutes=45)
    db_session.refresh(rec)
    assert n == 1
    assert rec.status == "auto_submitted"
    assert rec.score == 2.0


def test_sweep_ignores_active_records(db_session):
    p = _setup(db_session)
    rec = ExamRecord(name="进行中", token="t2", paper_id=p.id,
                     answers="{}", start_time=datetime.utcnow(), status="ongoing")
    db_session.add(rec); db_session.commit()
    assert sweep_expired(db_session, duration_minutes=45) == 0
    db_session.refresh(rec)
    assert rec.status == "ongoing"
```

- [ ] **Step 2: 运行确认失败**

Run: `conda run -n exam-system python -m pytest backend/tests/test_auto_submit.py -v`
Expected: FAIL（ImportError）

- [ ] **Step 3: 实现 auto_submit.py**

```python
# backend/app/services/auto_submit.py
import asyncio
from datetime import datetime, timedelta
from sqlalchemy.orm import Session
from ..models import ExamRecord
from ..services.scoring import grade_record
from ..config import settings


def sweep_expired(db: Session, duration_minutes: int) -> int:
    """将超时未交的 ongoing 记录标记 auto_submitted 并判分。返回处理条数。"""
    cutoff = datetime.utcnow() - timedelta(minutes=duration_minutes)
    expired = (db.query(ExamRecord)
               .filter(ExamRecord.status == "ongoing",
                       ExamRecord.start_time < cutoff).all())
    for rec in expired:
        rec.status = "auto_submitted"
        rec.submit_time = datetime.utcnow()
        grade_record(db, rec)
    return len(expired)


async def auto_submit_loop():
    """后台循环，每分钟扫描一次。"""
    from ..db import SessionLocal
    while True:
        try:
            db = SessionLocal()
            try:
                sweep_expired(db, settings.exam_duration_minutes)
            finally:
                db.close()
        except Exception as e:  # 防止循环因偶发异常退出
            print(f"[auto_submit] error: {e}")
        await asyncio.sleep(60)
```

- [ ] **Step 4: 运行确认通过**

Run: `conda run -n exam-system python -m pytest backend/tests/test_auto_submit.py -v`
Expected: 2 passed

- [ ] **Step 5: 跑全量后端测试 + 启动冒烟**

Run: `conda run -n exam-system python -m pytest backend/tests/ -v`
Expected: 全绿。

Run: `cd backend && conda run -n exam-system uvicorn app.main:app --port 8000 &` 然后 `curl localhost:8000/api/health`
Expected: `{"status":"ok"}`，停止服务。

- [ ] **Step 6: Commit**

```bash
git add backend/app/services/auto_submit.py backend/tests/test_auto_submit.py
git commit -m "feat: 超时自动交卷兜底（每分钟扫描）"
```

---

## Phase 7：前端考生端

### Task 7.1：前端骨架与依赖

**Files:**
- Create: `frontend/package.json`、`frontend/vite.config.js`、`frontend/index.html`
- Create: `frontend/src/main.js`、`frontend/src/App.vue`、`frontend/src/router/index.js`
- Create: `frontend/src/api/client.js`

- [ ] **Step 1: 初始化项目**

```bash
cd frontend
npm create vite@latest . -- --template vue
npm install vue-router@4 pinia axios
npm install -D vitest @vue/test-utils jsdom
```

- [ ] **Step 2: 写 api/client.js**

```javascript
// frontend/src/api/client.js
import axios from 'axios'

const client = axios.create({
  baseURL: import.meta.env.VITE_API_BASE || '/api',
})

export default client
```

- [ ] **Step 3: 写 router/index.js**

```javascript
// frontend/src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  { path: '/', component: () => import('../views/exam/Entry.vue') },
  { path: '/exam', component: () => import('../views/exam/Exam.vue') },
  { path: '/finished', component: () => import('../views/exam/Finished.vue') },
  { path: '/admin/login', component: () => import('../views/admin/Login.vue') },
  { path: '/admin', component: () => import('../views/admin/Dashboard.vue') },
  { path: '/admin/bank', component: () => import('../views/admin/Bank.vue') },
  { path: '/admin/papers', component: () => import('../views/admin/Papers.vue') },
  { path: '/admin/records', component: () => import('../views/admin/Records.vue') },
  { path: '/admin/records/:id', component: () => import('../views/admin/RecordDetail.vue') },
]

export default createRouter({ history: createWebHistory(), routes })
```

- [ ] **Step 4: 写 main.js / App.vue**

```javascript
// frontend/src/main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'

createApp(App).use(createPinia()).use(router).mount('#app')
```

```vue
<!-- frontend/src/App.vue -->
<template>
  <router-view />
</template>
```

- [ ] **Step 5: 配置 vite 代理**

```javascript
// frontend/vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: { proxy: { '/api': 'http://localhost:8000' } },
  test: { environment: 'jsdom' },
})
```

- [ ] **Step 6: Commit**

```bash
git add frontend/
git commit -m "chore: 前端骨架（Vite/Vue3/router/pinia/axios）"
```

### Task 7.2：考试状态 store + 考试 API

**Files:**
- Create: `frontend/src/api/exam.js`
- Create: `frontend/src/stores/exam.js`

- [ ] **Step 1: 写 api/exam.js**

```javascript
// frontend/src/api/exam.js
import client from './client'

const tokenHeader = (token) => ({ headers: { 'X-Exam-Token': token } })

export const startExam = (name) => client.post('/exam/start', { name })
export const getQuestions = (token) => client.get('/exam/questions', tokenHeader(token))
export const saveAnswer = (token, seq, answer) =>
  client.post('/exam/answer', { seq, answer }, tokenHeader(token))
export const submitExam = (token) => client.post('/exam/submit', {}, tokenHeader(token))
export const getStatus = (token) => client.get('/exam/status', tokenHeader(token))
```

- [ ] **Step 2: 写 stores/exam.js**

```javascript
// frontend/src/stores/exam.js
import { defineStore } from 'pinia'
import * as api from '../api/exam'

export const useExamStore = defineStore('exam', {
  state: () => ({
    token: localStorage.getItem('exam_token') || '',
    paperName: '',
    questions: [],
    answers: {},          // { seq: answer }
    remaining: 0,
  }),
  actions: {
    async start(name) {
      const { data } = await api.startExam(name)
      this.token = data.token
      this.paperName = data.paper_name
      this.remaining = data.duration_minutes * 60
      localStorage.setItem('exam_token', this.token)
    },
    async loadQuestions() {
      const { data } = await api.getQuestions(this.token)
      this.questions = data
    },
    async answer(seq, value) {
      this.answers = { ...this.answers, [seq]: value }
      await api.saveAnswer(this.token, seq, value)
    },
    async submit() {
      await api.submitExam(this.token)
      localStorage.removeItem('exam_token')
    },
    async refreshStatus() {
      const { data } = await api.getStatus(this.token)
      this.remaining = data.remaining_seconds
      return data.status
    },
  },
})
```

- [ ] **Step 3: Commit**

```bash
git add frontend/src/api/exam.js frontend/src/stores/exam.js
git commit -m "feat: 考试 API 封装与 pinia store"
```

### Task 7.3：Timer 组件（含单测）

**Files:**
- Create: `frontend/src/components/Timer.vue`
- Test: `frontend/tests/timer.spec.js`

- [ ] **Step 1: 写失败测试**

```javascript
// frontend/tests/timer.spec.js
import { describe, it, expect } from 'vitest'
import { formatTime } from '../src/components/Timer.vue'

describe('formatTime', () => {
  it('formats seconds to mm:ss', () => {
    expect(formatTime(2605)).toBe('43:25')
    expect(formatTime(0)).toBe('00:00')
    expect(formatTime(5)).toBe('00:05')
  })
})
```

- [ ] **Step 2: 运行确认失败**

Run: `cd frontend && npx vitest run tests/timer.spec.js`
Expected: FAIL（formatTime 未导出）

- [ ] **Step 3: 写 Timer.vue**

```vue
<!-- frontend/src/components/Timer.vue -->
<script>
export function formatTime(totalSeconds) {
  const m = Math.floor(totalSeconds / 60).toString().padStart(2, '0')
  const s = (totalSeconds % 60).toString().padStart(2, '0')
  return `${m}:${s}`
}
</script>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({ seconds: { type: Number, required: true } })
const emit = defineEmits(['timeup'])
const remaining = ref(props.seconds)
let timer = null

watch(() => props.seconds, (v) => { remaining.value = v })

onMounted(() => {
  timer = setInterval(() => {
    if (remaining.value <= 0) { clearInterval(timer); emit('timeup'); return }
    remaining.value -= 1
  }, 1000)
})
onUnmounted(() => clearInterval(timer))
</script>

<template>
  <span class="timer">剩余时间: {{ formatTime(remaining) }}</span>
</template>
```

- [ ] **Step 4: 运行确认通过**

Run: `cd frontend && npx vitest run tests/timer.spec.js`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add frontend/src/components/Timer.vue frontend/tests/timer.spec.js
git commit -m "feat: 倒计时组件 Timer + formatTime 单测"
```

### Task 7.4：QuestionCard 与 AnswerSheet 组件

**Files:**
- Create: `frontend/src/components/QuestionCard.vue`
- Create: `frontend/src/components/AnswerSheet.vue`

- [ ] **Step 1: 写 QuestionCard.vue**

```vue
<!-- frontend/src/components/QuestionCard.vue -->
<script setup>
const props = defineProps({
  question: { type: Object, required: true }, // {seq,type,content,options}
  value: { type: String, default: '' },
})
const emit = defineEmits(['update'])

function letter(opt) { return opt.trim().charAt(0).toUpperCase() }

function toggleSingle(opt) { emit('update', letter(opt)) }

function toggleMultiple(opt) {
  const set = new Set((props.value || '').split(''))
  const l = letter(opt)
  set.has(l) ? set.delete(l) : set.add(l)
  emit('update', [...set].sort().join(''))
}

function chooseTF(v) { emit('update', v) }
</script>

<template>
  <div class="question-card">
    <p class="content">{{ question.seq }}. {{ question.content }}</p>

    <template v-if="question.type === 'single'">
      <label v-for="opt in question.options" :key="opt" class="option">
        <input type="radio" :checked="value === letter(opt)" @change="toggleSingle(opt)" />
        {{ opt }}
      </label>
    </template>

    <template v-else-if="question.type === 'multiple'">
      <label v-for="opt in question.options" :key="opt" class="option">
        <input type="checkbox" :checked="(value || '').includes(letter(opt))"
               @change="toggleMultiple(opt)" />
        {{ opt }}
      </label>
    </template>

    <template v-else>
      <label class="option">
        <input type="radio" :checked="value === 'true'" @change="chooseTF('true')" /> 正确
      </label>
      <label class="option">
        <input type="radio" :checked="value === 'false'" @change="chooseTF('false')" /> 错误
      </label>
    </template>
  </div>
</template>
```

- [ ] **Step 2: 写 AnswerSheet.vue**

```vue
<!-- frontend/src/components/AnswerSheet.vue -->
<script setup>
defineProps({
  total: { type: Number, required: true },
  answers: { type: Object, required: true }, // {seq: ans}
})
const emit = defineEmits(['jump'])
</script>

<template>
  <div class="answer-sheet">
    <button v-for="n in total" :key="n"
            :class="{ done: answers[n] }" @click="emit('jump', n)">
      {{ n }}
    </button>
  </div>
</template>

<style scoped>
.answer-sheet button.done { background: #4caf50; color: #fff; }
</style>
```

- [ ] **Step 3: Commit**

```bash
git add frontend/src/components/QuestionCard.vue frontend/src/components/AnswerSheet.vue
git commit -m "feat: 题目卡片与答题卡组件"
```

### Task 7.5：考生端三个页面

**Files:**
- Create: `frontend/src/views/exam/Entry.vue`
- Create: `frontend/src/views/exam/Exam.vue`
- Create: `frontend/src/views/exam/Finished.vue`

- [ ] **Step 1: 写 Entry.vue**

```vue
<!-- frontend/src/views/exam/Entry.vue -->
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useExamStore } from '../../stores/exam'

const name = ref('')
const error = ref('')
const router = useRouter()
const store = useExamStore()

async function begin() {
  if (!name.value.trim()) { error.value = '请输入姓名'; return }
  try {
    await store.start(name.value.trim())
    router.push('/exam')
  } catch (e) {
    error.value = e.response?.data?.detail || '开始考试失败'
  }
}
</script>

<template>
  <div class="entry">
    <h2>上机考试</h2>
    <input v-model="name" placeholder="请输入姓名" />
    <button @click="begin">开始考试</button>
    <p v-if="error" class="error">{{ error }}</p>
  </div>
</template>
```

- [ ] **Step 2: 写 Exam.vue**

```vue
<!-- frontend/src/views/exam/Exam.vue -->
<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useExamStore } from '../../stores/exam'
import Timer from '../../components/Timer.vue'
import QuestionCard from '../../components/QuestionCard.vue'
import AnswerSheet from '../../components/AnswerSheet.vue'

const store = useExamStore()
const router = useRouter()
const idx = ref(0)
const pageSize = ref(1)   // 电脑端可调 1/5/10/全部

onMounted(async () => {
  if (!store.token) { router.push('/'); return }
  await store.loadQuestions()
})

const current = computed(() => store.questions.slice(idx.value, idx.value + pageSize.value))

async function onUpdate(seq, value) { await store.answer(seq, value) }
function jump(n) { idx.value = Math.floor((n - 1) / pageSize.value) * pageSize.value }
function prev() { idx.value = Math.max(0, idx.value - pageSize.value) }
function next() { idx.value = Math.min(store.questions.length - 1, idx.value + pageSize.value) }

async function doSubmit() {
  if (!confirm('确认提交试卷？')) return
  await store.submit()
  router.push('/finished')
}
async function onTimeup() { await store.submit(); router.push('/finished') }
</script>

<template>
  <div class="exam">
    <header>
      <span>{{ store.paperName }}</span>
      <Timer :seconds="store.remaining" @timeup="onTimeup" />
      <select v-model.number="pageSize">
        <option :value="1">每页1题</option>
        <option :value="5">每页5题</option>
        <option :value="10">每页10题</option>
        <option :value="store.questions.length">全部</option>
      </select>
    </header>

    <QuestionCard v-for="q in current" :key="q.seq" :question="q"
                  :value="store.answers[q.seq] || ''"
                  @update="(v) => onUpdate(q.seq, v)" />

    <div class="nav">
      <button @click="prev">上一题</button>
      <span>{{ idx + 1 }}/{{ store.questions.length }}</span>
      <button @click="next">下一题</button>
    </div>

    <AnswerSheet :total="store.questions.length" :answers="store.answers" @jump="jump" />
    <button class="submit" @click="doSubmit">提交试卷</button>
  </div>
</template>
```

- [ ] **Step 3: 写 Finished.vue**

```vue
<!-- frontend/src/views/exam/Finished.vue -->
<template>
  <div class="finished">
    <h2>考试已结束</h2>
    <p>请等待成绩公布。</p>
  </div>
</template>
```

- [ ] **Step 4: 手动冒烟**

Run: 后端 `uvicorn app.main:app --port 8000` + 前端 `npm run dev`，浏览器走 `/` → 填姓名 → 答题 → 提交 → `/finished`。
Expected: 全流程通畅，答案实时保存（Network 可见 `/api/exam/answer`）。

- [ ] **Step 5: Commit**

```bash
git add frontend/src/views/exam/
git commit -m "feat: 考生端页面（入口/考试/结束）"
```

---

## Phase 8：前端管理后台

### Task 8.1：认证 store + admin API + 登录页

**Files:**
- Create: `frontend/src/api/admin.js`
- Create: `frontend/src/stores/auth.js`
- Create: `frontend/src/views/admin/Login.vue`
- Modify: `frontend/src/api/client.js`（注入 Authorization）

- [ ] **Step 1: 改 client.js 注入 token**

```javascript
// frontend/src/api/client.js
import axios from 'axios'

const client = axios.create({
  baseURL: import.meta.env.VITE_API_BASE || '/api',
})

client.interceptors.request.use((config) => {
  const t = localStorage.getItem('admin_token')
  if (t && config.url.startsWith('/admin') && !config.url.endsWith('/login')) {
    config.headers.Authorization = `Bearer ${t}`
  }
  return config
})

export default client
```

- [ ] **Step 2: 写 api/admin.js**

```javascript
// frontend/src/api/admin.js
import client from './client'

export const login = (username, password) => {
  const form = new URLSearchParams({ username, password })
  return client.post('/admin/login', form)
}
export const getDashboard = () => client.get('/admin/dashboard')
export const getBank = (verified) =>
  client.get('/admin/bank', { params: verified === undefined ? {} : { verified } })
export const updateBank = (id, answer) => client.put(`/admin/bank/${id}`, { answer })
export const getPapers = () => client.get('/admin/papers')
export const createPaper = (name, rule) => client.post('/admin/papers', { name, rule })
export const getPaperQuestions = (id) => client.get(`/admin/papers/${id}/questions`)
export const getRecords = (status) =>
  client.get('/admin/records', { params: status ? { status } : {} })
export const getRecordDetail = (id) => client.get(`/admin/records/${id}`)
```

- [ ] **Step 3: 写 stores/auth.js + Login.vue**

```javascript
// frontend/src/stores/auth.js
import { defineStore } from 'pinia'
import * as api from '../api/admin'

export const useAuthStore = defineStore('auth', {
  state: () => ({ token: localStorage.getItem('admin_token') || '' }),
  actions: {
    async login(u, p) {
      const { data } = await api.login(u, p)
      this.token = data.access_token
      localStorage.setItem('admin_token', this.token)
    },
    logout() { this.token = ''; localStorage.removeItem('admin_token') },
  },
})
```

```vue
<!-- frontend/src/views/admin/Login.vue -->
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '../../stores/auth'

const u = ref(''); const p = ref(''); const error = ref('')
const router = useRouter(); const auth = useAuthStore()

async function doLogin() {
  try { await auth.login(u.value, p.value); router.push('/admin') }
  catch (e) { error.value = e.response?.data?.detail || '登录失败' }
}
</script>

<template>
  <div class="login">
    <h2>管理后台登录</h2>
    <input v-model="u" placeholder="用户名" />
    <input v-model="p" type="password" placeholder="密码" />
    <button @click="doLogin">登录</button>
    <p v-if="error" class="error">{{ error }}</p>
  </div>
</template>
```

- [ ] **Step 4: 路由守卫**

在 `frontend/src/router/index.js` 末尾追加：

```javascript
router.beforeEach((to) => {
  if (to.path.startsWith('/admin') && to.path !== '/admin/login') {
    if (!localStorage.getItem('admin_token')) return '/admin/login'
  }
})
```

- [ ] **Step 5: Commit**

```bash
git add frontend/src/api/admin.js frontend/src/api/client.js frontend/src/stores/auth.js frontend/src/views/admin/Login.vue frontend/src/router/index.js
git commit -m "feat: 管理后台认证（登录/token 注入/路由守卫）"
```

### Task 8.2：仪表盘、题库补录、试卷管理页

**Files:**
- Create: `frontend/src/views/admin/Dashboard.vue`
- Create: `frontend/src/views/admin/Bank.vue`
- Create: `frontend/src/views/admin/Papers.vue`

- [ ] **Step 1: 写 Dashboard.vue**

```vue
<!-- frontend/src/views/admin/Dashboard.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { getDashboard } from '../../api/admin'
const data = ref({})
onMounted(async () => { data.value = (await getDashboard()).data })
</script>

<template>
  <div class="dashboard">
    <h2>仪表盘</h2>
    <ul>
      <li>考试人数：{{ data.exam_count }}</li>
      <li>已交卷：{{ data.submitted_count }}</li>
      <li>平均分：{{ data.avg_score }}</li>
      <li>试卷套数：{{ data.paper_count }}</li>
      <li>题库总数：{{ data.bank_total }}（已确定答案 {{ data.bank_verified }}）</li>
    </ul>
    <nav>
      <router-link to="/admin/bank">题库补录</router-link> |
      <router-link to="/admin/papers">试卷管理</router-link> |
      <router-link to="/admin/records">成绩列表</router-link>
    </nav>
  </div>
</template>
```

- [ ] **Step 2: 写 Bank.vue（重点：补录 verified=0 的题）**

```vue
<!-- frontend/src/views/admin/Bank.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { getBank, updateBank } from '../../api/admin'

const items = ref([])
const onlyUnverified = ref(true)

async function load() {
  items.value = (await getBank(onlyUnverified.value ? 0 : undefined)).data
}
onMounted(load)

async function save(item) {
  await updateBank(item.id, item.answer)
  await load()
}
</script>

<template>
  <div class="bank">
    <h2>题库补录</h2>
    <label><input type="checkbox" v-model="onlyUnverified" @change="load" /> 仅显示未确定答案</label>
    <div v-for="q in items" :key="q.id" class="bank-item">
      <p>[{{ q.type }}] {{ q.content }}</p>
      <ul><li v-for="o in q.options" :key="o">{{ o }}</li></ul>
      <input v-model="q.answer" placeholder="答案如 A / ABD / true" />
      <button @click="save(q)">保存</button>
      <span :class="q.verified ? 'ok' : 'pending'">
        {{ q.verified ? '已确定' : '待补录' }}（{{ q.answer_source || '无' }}）
      </span>
    </div>
  </div>
</template>
```

- [ ] **Step 3: 写 Papers.vue（生成 6 套）**

```vue
<!-- frontend/src/views/admin/Papers.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { getPapers, createPaper } from '../../api/admin'

const papers = ref([])
const error = ref('')
const rule = { single: 30, multiple: 10, truefalse: 10 }

async function load() { papers.value = (await getPapers()).data }
onMounted(load)

async function generate() {
  error.value = ''
  try {
    await createPaper(`试卷${papers.value.length + 1}`, rule)
    await load()
  } catch (e) { error.value = e.response?.data?.detail || '生成失败' }
}
</script>

<template>
  <div class="papers">
    <h2>试卷管理（目标 6 套）</h2>
    <p>规则：单选30 + 多选10 + 判断10 = 100 分</p>
    <button @click="generate">生成一套</button>
    <p v-if="error" class="error">{{ error }}</p>
    <table>
      <tr><th>ID</th><th>名称</th><th>题数</th><th>状态</th></tr>
      <tr v-for="p in papers" :key="p.id">
        <td>{{ p.id }}</td><td>{{ p.name }}</td>
        <td>{{ p.question_count }}</td><td>{{ p.status }}</td>
      </tr>
    </table>
  </div>
</template>
```

- [ ] **Step 4: Commit**

```bash
git add frontend/src/views/admin/Dashboard.vue frontend/src/views/admin/Bank.vue frontend/src/views/admin/Papers.vue
git commit -m "feat: 管理后台仪表盘/题库补录/试卷管理页"
```

### Task 8.3：成绩列表与详情页

**Files:**
- Create: `frontend/src/views/admin/Records.vue`
- Create: `frontend/src/views/admin/RecordDetail.vue`

- [ ] **Step 1: 写 Records.vue**

```vue
<!-- frontend/src/views/admin/Records.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { getRecords } from '../../api/admin'

const records = ref([])
const filter = ref('')
async function load() { records.value = (await getRecords(filter.value)).data }
onMounted(load)

function fmt(sec) {
  if (sec == null) return '-'
  const m = Math.floor(sec / 60); const s = sec % 60
  return `${m}分${s}秒`
}
</script>

<template>
  <div class="records">
    <h2>成绩列表</h2>
    <select v-model="filter" @change="load">
      <option value="">全部</option>
      <option value="submitted">已提交</option>
      <option value="auto_submitted">超时自动交卷</option>
      <option value="ongoing">进行中</option>
    </select>
    <table>
      <tr><th>姓名</th><th>试卷</th><th>得分</th><th>用时</th><th>状态</th><th></th></tr>
      <tr v-for="r in records" :key="r.id">
        <td>{{ r.name }}</td><td>{{ r.paper_id }}</td>
        <td>{{ r.score ?? '-' }}</td><td>{{ fmt(r.duration_seconds) }}</td>
        <td>{{ r.status }}</td>
        <td><router-link :to="`/admin/records/${r.id}`">详情</router-link></td>
      </tr>
    </table>
  </div>
</template>
```

- [ ] **Step 2: 写 RecordDetail.vue**

```vue
<!-- frontend/src/views/admin/RecordDetail.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { getRecordDetail } from '../../api/admin'

const route = useRoute()
const data = ref({ detail: [] })
onMounted(async () => { data.value = (await getRecordDetail(route.params.id)).data })

function correct(item) {
  const norm = (s) => (s || '').toUpperCase().split('').sort().join('')
  return norm(item.given) === norm(item.correct)
}
</script>

<template>
  <div class="record-detail">
    <h2>{{ data.name }} — 得分 {{ data.score ?? '-' }}</h2>
    <div v-for="it in data.detail" :key="it.seq"
         :class="['item', correct(it) ? 'right' : 'wrong']">
      <p>{{ it.seq }}. {{ it.content }}</p>
      <ul><li v-for="o in it.options" :key="o">{{ o }}</li></ul>
      <p>考生答案：<b>{{ it.given || '未作答' }}</b>　正确答案：<b>{{ it.correct }}</b>　
         得分：{{ correct(it) ? it.score : 0 }}</p>
    </div>
  </div>
</template>

<style scoped>
.item.right { border-left: 4px solid #4caf50; }
.item.wrong { border-left: 4px solid #f44336; }
</style>
```

- [ ] **Step 3: 手动冒烟**

Run: 登录后台（admin/admin123）→ 题库补录 → 生成 6 套试卷 → 考生考一次 → 成绩列表/详情查看。
Expected: 全链路通畅，详情页对错标色正确。

- [ ] **Step 4: Commit**

```bash
git add frontend/src/views/admin/Records.vue frontend/src/views/admin/RecordDetail.vue
git commit -m "feat: 管理后台成绩列表与详情页"
```

---

## Phase 9：Docker 部署

### Task 9.1：后端 Dockerfile

**Files:**
- Create: `backend/Dockerfile`

- [ ] **Step 1: 写 Dockerfile**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- [ ] **Step 2: Commit**

```bash
git add backend/Dockerfile
git commit -m "chore: 后端 Dockerfile"
```

### Task 9.2：前端 Dockerfile + nginx

**Files:**
- Create: `frontend/nginx.conf`
- Create: `frontend/Dockerfile`

- [ ] **Step 1: 写 nginx.conf**

```nginx
server {
    listen 80;
    location /api/ { proxy_pass http://backend:8000; }
    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }
}
```

- [ ] **Step 2: 写 Dockerfile**

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

- [ ] **Step 3: Commit**

```bash
git add frontend/nginx.conf frontend/Dockerfile
git commit -m "chore: 前端 Dockerfile + nginx 配置"
```

### Task 9.3：docker-compose 与首次数据准备

**Files:**
- Create: `docker-compose.yml`

- [ ] **Step 1: 写 docker-compose.yml**

```yaml
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./data:/app/data
    environment:
      - EXAM_JWT_SECRET=please-change-this
    restart: always

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend
    restart: always
```

- [ ] **Step 2: 准备题库数据（本地一次性）**

Run: `conda run -n exam-system python -m backend.scripts.import_questions 笔试题.doc`
Expected: 生成 `data/exam.db`（含 ~482 题）。该文件经 volume 挂载进容器。

- [ ] **Step 3: 启动并验证**

Run: `docker-compose up -d --build` 然后 `curl localhost/api/health`
Expected: `{"status":"ok"}`；浏览器访问 `localhost` 进考生端、`localhost/admin/login` 进后台。

- [ ] **Step 4: Commit**

```bash
git add docker-compose.yml
git commit -m "chore: docker-compose 一键部署"
```

---

## 完成标准

- [ ] 后端全部 pytest 通过（import/auth/scoring/paper/exam_api/admin_api/auto_submit）
- [ ] 题库 ~482 题导入，~347 题自动带答案，其余可后台补录
- [ ] 管理员能生成 6 套试卷
- [ ] 考生扫码 → 答题 → 自动判分全流程跑通
- [ ] 超时记录被后端兜底自动交卷
- [ ] `docker-compose up` 一键起服务

## 已知后续项（不在本计划）
- 题目/选项乱序、断网重连恢复 UX、真实微信登录、Excel 批量导入、试卷难度均衡。
- 生产多 worker 时自动交卷任务需加分布式锁或单独进程。
