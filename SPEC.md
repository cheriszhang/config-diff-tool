# SPEC: 游戏活动配置表智能 Diff 与校验工具 (Config Diff & Validator)

## 1. 项目概述
开发一个基于 Python 的后端服务与核心引擎，用于对比新旧两份游戏活动配置表（支持 `.csv` 和 `.xlsx`），自动完成：
1. **数据合法性校验**：基于 Pydantic v2 校验配置表每一行的字段类型、数值范围与业务规则，防止线上资损。
2. **结构化差异对比（Diff）**：以主键 `pack_id` 为基准，精确识别新增、删除和修改的条目及具体变更字段。
3. **高危变更预警**：自动标记涉及商业化风险的敏感变更（如价格大幅下调、限购次数取消等）。

---

## 2. 技术栈与目录结构
- **语言与包管理**：Python 3.11+，`uv`
- **核心框架**：FastAPI、Pydantic v2、Uvicorn
- **表格解析**：`openpyxl`（处理 `.xlsx`）+ Python 标准库 `csv`（保持依赖轻量，非必要不引入 pandas）
- **测试框架**：`pytest`、`httpx`（用于 FastAPI `TestClient`）

推荐目录结构：
```text
config-diff-tool/
├── AGENTS.md
├── SPEC.md
├── pyproject.toml
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI 入口与路由
│   ├── schemas.py       # Pydantic 数据模型（配置行、报错、Diff报告）
│   ├── parser.py        # CSV / XLSX 文件解析器
│   └── diff_engine.py   # 校验与 Diff 核心逻辑
└── tests/
    ├── test_engine.py   # 核心校验与 Diff 单元测试
    └── test_api.py      # FastAPI 接口集成测试
```

---

## 3. 配置表数据结构与校验规则

输入文件第一行为表头，必须包含以下字段：

| 字段名 | 类型 | 校验规则 |
| :--- | :--- | :--- |
| `pack_id` | `int` | 必填，正整数（`> 0`），**表内不可重复** |
| `name` | `str` | 必填，去除首尾空格后非空 |
| `price` | `float` | 必填，必须 `> 0` |
| `currency` | `str` | 必填，枚举值，仅允许 `"CNY"`, `"USD"`, `"GEM"` |
| `limit_count` | `int` | 必填，`>= 0`（`0` 代表不限购） |
| `start_time` | `datetime` | 必填，支持 `YYYY-MM-DD HH:MM:SS` 或 ISO 8601 格式 |
| `end_time` | `datetime` | 必填，必须严格晚于 `start_time`（`end_time > start_time`） |
| `reward_items` | `str` | 必填，格式必须为 `道具ID:数量` 用分号分隔，例如 `1001:5;1002:10`（ID 和数量均为正整数） |

---

## 4. 核心功能需求

### 4.1 文件解析 (`app/parser.py`)
- 支持 `.csv`（兼容 `utf-8` 和 `utf-8-sig` BOM 编码）和 `.xlsx`（默认读取第一个 Sheet）。
- 解析前先校验表头：若缺少上述 8 个必填列中的任意一个，抛出明确的业务异常并列出缺失的列名。
- 跳过完全为空的行，但保留原始行号（从第 2 行开始计数），以便精准定位报错位置。

### 4.2 数据校验与容错
- **单行错误不中断**：使用 Pydantic 逐行校验新表数据；某一行校验失败时，不直接崩溃，而是将错误收集到 `validation_errors` 列表中，包含：`row_number`（行号）、`pack_id`（若有）、`field`（出错字段）、`message`（错误原因）。
- **主键重复检测**：若新表中存在重复的 `pack_id`，同样记录到 `validation_errors` 中。

### 4.3 Diff 对比引擎 (`app/diff_engine.py`)
- 基于合法解析后的旧表与新表，以 `pack_id` 为 Key 进行对比：
  - `added`：新表有、旧表无的条目列表。
  - `removed`：旧表有、新表无的条目列表。
  - `modified`：两表均有、但至少有一个字段值发生变化的条目，需列出具体变更字段的 `{field, old_value, new_value}`。
- **高危预警规则（`risk_warnings`）**：在 `modified` 条目中自动检测以下高危操作并生成预警：
  1. `price` 降幅超过 50%（`new_price < old_price * 0.5`）。
  2. `limit_count` 从限购（`> 0`）改为不限购（`0`）。
  3. `reward_items` 发生变更（商业化产出变动提示）。

### 4.4 FastAPI 接口 (`app/main.py`)
- `GET /health`：返回 `{"status": "ok"}`。
- `POST /api/v1/diff`：
  - 请求方式：`multipart/form-data`，接收两个文件字段：`old_file` 和 `new_file`。
  - 响应模型（Pydantic `DiffReport`）：
    ```json
    {
      "summary": {
        "total_old": 10,
        "total_new": 11,
        "added_count": 2,
        "removed_count": 1,
        "modified_count": 1,
        "error_count": 1,
        "warning_count": 1
      },
      "validation_errors": [...],
      "risk_warnings": [...],
      "diff": {
        "added": [...],
        "removed": [...],
        "modified": [...]
      }
    }
    ```
  - 异常状态码：
    - 文件扩展名非 `.csv` / `.xlsx`：返回 `HTTP 400`。
    - 表头缺失必填列或文件无法解析：返回 `HTTP 422`。

---

## 5. 测试与验收标准
1. 在 `tests/` 中编写完备的 `pytest` 用例，覆盖：
   - 正常 `.csv` 和 `.xlsx` 的增、删、改对比。
   - 脏数据校验：负价格、非法币种、`end_time <= start_time`、非法 `reward_items` 格式、重复 `pack_id`。
   - 高危预警触发逻辑（价格腰斩、取消限购）。
   - 接口层异常测试（上传 `.txt` 文件、缺少表头列）。
2. 执行 `uv run pytest` 所有用例 100% 通过。
3. 启动服务 `uv run uvicorn app.main:app --reload`，通过 `/docs` Swagger 页面成功上传测试文件并获得结构化 JSON 响应。
