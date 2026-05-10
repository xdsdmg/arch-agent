# arch-agent 技术设计文档

## 1. 技术栈

| 层级 | 技术选型 | 选型理由 |
|------|---------|---------|
| 语言 | Python 3.12+ | LLM/AI 生态最丰富，Anthropic SDK 原生支持，适合快速迭代 |
| Web 框架 | FastAPI | 原生 async、自动 OpenAPI 文档、类型安全，适合 AI 应用的高并发长连接场景 |
| LLM | Anthropic Claude (API) | 按需求指定，Claude 在长文本理解和结构化输出方面表现优异 |
| 前端 | React + TypeScript | 生态成熟，适合构建复杂交互界面 |
| 数据库 | SQLite (CLI) / PostgreSQL (Web) | CLI 单机场景零依赖，Web 多用户场景用 PG 保证并发和数据安全 |
| ORM | SQLAlchemy 2.0 + Alembic | 支持多数据库后端，async 支持好，迁移管理成熟 |
| 任务队列 | 内置 asyncio（CLI）/ Celery + Redis（Web） | CLI 场景无需外部依赖；Web 场景 LLM 长耗时调用需要异步任务 |
| 向量存储（可选） | ChromaDB | 用于领域知识的语义检索，轻量级无需外部服务 |
| CLI 框架 | Click / Prompt Toolkit | Click 处理命令参数，Prompt Toolkit 提供交互式对话体验 |
| 包管理 | uv | 快速、可靠，替代 pip + venv |

## 2. 系统架构

```
┌─────────────────────────────────────────────────────┐
│                    CLI Mode                          │
│  (Click + Prompt Toolkit → 直接调用 Core Service)     │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│                  Web Mode                            │
│  ┌─────────────────────────────────────────────┐    │
│  │  Frontend (React + TypeScript)              │    │
│  └──────────────────┬──────────────────────────┘    │
│                     │ HTTP / WebSocket               │
│  ┌──────────────────┴──────────────────────────┐    │
│  │  Backend (FastAPI)                          │    │
│  │  ┌──────────┐ ┌──────────┐ ┌─────────────┐ │    │
│  │  │ REST API │ │ WebSocket│ │ Task Queue  │ │    │
│  │  └────┬─────┘ └────┬─────┘ └──────┬──────┘ │    │
│  └───────┼────────────┼──────────────┼────────┘    │
└──────────┼────────────┼──────────────┼──────────────┘
           │            │              │
┌──────────┴────────────┴──────────────┴──────────────┐
│                  Core Service Layer                   │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │ Conversation │  │ Architecture │  │ Knowledge │  │
│  │   Engine     │  │   Designer   │  │   Manager │  │
│  └──────┬───────┘  └──────┬───────┘  └─────┬─────┘  │
│         │                 │                 │        │
│  ┌──────┴─────────────────┴─────────────────┴─────┐  │
│  │              LLM Adapter                        │  │
│  │  (Anthropic SDK + Prompt Template Engine)       │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────┬───────────────────────┘
                               │
┌──────────────────────────────┴───────────────────────┐
│                    Data Layer                         │
│  ┌──────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │ Database │  │ File Storage │  │ Vector Store   │  │
│  │ (PG/SQL) │  │ (Markdown/   │  │ (领域知识       │  │
│  │          │  │  PDF 导出)   │  │  语义检索)      │  │
│  └──────────┘  └──────────────┘  └────────────────┘  │
└──────────────────────────────────────────────────────┘
```

## 3. 核心模块设计

### 3.1 Conversation Engine（对话引擎）

对话引擎是整个系统的调度中枢，管理对话状态机和流程编排。

**职责：**
- 管理多轮对话的上下文和状态
- 驱动 PRD 完善 → 架构设计的流程流转
- 将领域知识注入 LLM 上下文
- 控制对话节奏（每次聚焦关键问题）

**对话状态机：**

```
IDLE → PRD_RECEIVED → ANALYZING → PRD_REFINING → DESIGNING → REFINING → COMPLETED
                         │                          ↑            │
                         └── PRD 不完整 ─────────────┘            │
                                     │                            │
                                     └── 用户追问 ────────────────┘
```

**核心类：**

```python
class ConversationEngine:
    """对话引擎，管理对话流程和状态"""

    async def process_message(self, session_id: str, user_input: str) -> EngineResponse:
        """处理用户消息，返回引擎响应"""
        ...

    async def evaluate_prd(self, session: Session) -> PRDEvaluation:
        """基于 PRD 质量评估框架分析 PRD 完整性"""
        ...

    def _build_context(self, session: Session) -> list[Message]:
        """构建 LLM 上下文（对话历史 + 领域知识 + 评估结果）"""
        ...
```

**PRDEvaluation 数据结构：**

```python
@dataclass
class PRDEvaluation:
    completeness_score: float          # 0-1 完整度评分
    missing_dimensions: list[MissingDimension]  # 缺失维度
    sufficient_dimensions: list[str]   # 已覆盖的维度
    next_questions: list[str]          # 建议的补充问题（1-2个）

@dataclass
class MissingDimension:
    dimension: str                     # 维度名称
    description: str                   # 为什么需要这个信息
    impact: str                        # 缺失对架构设计的影响
    suggested_questions: list[str]     # 引导性问题
```

### 3.2 Architecture Designer（架构设计器）

将完善后的 PRD 转化为结构化架构方案。

**职责：**
- 编排架构设计的生成流程（分步生成各模块，而非一次性输出）
- 管理架构方案的版本迭代
- 处理用户对架构方案的追问和细化请求

**架构方案数据结构：**

```python
@dataclass
class ArchitectureDesign:
    id: str
    project_id: str
    version: int
    prd_summary: str                   # 关联的 PRD 摘要
    overview: SystemOverview           # 系统概述
    architecture: ArchitectureDiagram  # 整体架构
    tech_stack: TechStack              # 技术选型
    data_model: DataModel              # 数据模型
    api_design: APIDesign              # API 设计
    deployment: DeploymentPlan         # 部署架构
    risks: list[RiskAndTradeoff]       # 风险与权衡
    raw_markdown: str                  # 完整的 Markdown 输出
    created_at: datetime
```

**分步生成策略：**

架构设计不通过单次 LLM 调用生成，而是分步生成以控制质量：

```
Step 1: 系统概述与设计原则
Step 2: 整体架构（分层、模块划分、组件关系）
Step 3: 技术选型（带理由）
Step 4: 数据模型设计
Step 5: API 设计
Step 6: 部署架构
Step 7: 风险与权衡分析
```

每步的输出会作为后续步骤的上下文，确保整体方案的一致性。每步完成后允许用户提出修改意见，修改意见会注入后续步骤的生成。

### 3.3 Knowledge Manager（知识管理器）

管理业务领域知识的存储、检索和注入。

**职责：**
- 加载和维护领域知识库
- 根据当前对话上下文检索相关知识
- 将相关知识格式化注入 LLM prompt

**领域知识结构：**

```yaml
# 示例：领域知识配置文件
metadata:
  name: "电商系统"
  version: "1.0"
  description: "电商领域架构设计最佳实践"

tech_stack:
  preferred: ["Java/Spring Boot", "MySQL", "Redis", "Kafka", "Elasticsearch"]
  constraints:
    - "必须支持千万级商品SKU"
    - "订单系统需要强一致性"

patterns:
  - name: "订单状态机"
    description: "电商订单的典型状态流转"
    content: |
      待支付 → 已支付 → 待发货 → 已发货 → 已完成
                ↓          ↓
              已取消      退款中 → 已退款

best_practices:
  - topic: "高并发秒杀"
    content: "使用 Redis 预扣库存 + MQ 异步下单 + 限流熔断"
  - topic: "商品搜索"
    content: "ES 分词搜索 + 热搜缓存 + 个性化排序"

compliance:
  - "支付数据需 PCI DSS 合规"
  - "用户隐私数据需脱敏存储"
```

**知识注入策略：**

不是将所有领域知识一次性塞入 prompt，而是根据对话阶段和当前话题**按需检索**：
- PRD 完善阶段：注入与缺失维度相关的行业实践，帮助生成更精准的补充问题
- 架构设计阶段：注入技术选型约束、推荐模式、合规要求

### 3.4 LLM Adapter（LLM 适配层）

封装与 Anthropic Claude API 的交互，管理 prompt 模板和调用策略。

**职责：**
- 管理所有 prompt 模板（system prompt、few-shot 示例、输出格式指令）
- 统一处理 API 调用（重试、限流、token 管理）
- 提供流式输出支持

**Prompt 架构：**

```
System Prompt
├── 角色定义（高级架构师）
├── 能力说明（PRD 分析、架构设计）
├── 输出格式约束（结构化 Markdown）
└── 行为规范（先分析后建议、避免过度设计）

Dynamic Context（每次请求动态拼接）
├── 对话历史（最近 N 轮，带上文摘要压缩）
├── 当前阶段指令（PRD 分析 / 架构生成 Step X）
├── 领域知识（按需注入）
├── PRD 内容（完整 + 已补充的信息）
└── 已生成的架构部分（分步生成时作为上下文）

Output Schema（结构化输出指令）
└── 针对不同阶段的 JSON Schema 约束
```

**Token 管理策略：**

- 对话历史超过阈值时，对早期对话进行摘要压缩，保留关键信息
- 领域知识设置 token 预算上限，超出时按相关性截断
- 分步生成架构时，已完成的步骤以摘要形式保留在上下文中

## 4. 数据模型

### 4.1 核心实体

```
Project（项目）
├── id: UUID
├── name: str
├── prd_content: text          # 原始 PRD
├── prd_evaluation: JSON       # PRD 评估结果
├── domain_knowledge_id: FK    # 关联的领域知识
├── status: enum               # draft / designing / completed
└── created_at / updated_at

Conversation（对话）
├── id: UUID
├── project_id: FK
├── stage: enum                # prd_refining / designing / completed
└── created_at

Message（消息）
├── id: UUID
├── conversation_id: FK
├── role: enum                 # user / assistant / system
├── content: text
├── metadata: JSON             # 附加信息（如评估结果、引用的知识片段）
└── created_at

DesignVersion（架构版本）
├── id: UUID
├── project_id: FK
├── version: int
├── content: JSON              # 结构化架构方案
├── diff_from_previous: JSON   # 与上一版本的 diff
├── summary: text              # 版本变更摘要
└── created_at

DomainKnowledge（领域知识）
├── id: UUID
├── name: str
├── content: JSON              # 知识库内容
├── version: int
└── created_at / updated_at

DesignTemplate（设计模板）
├── id: UUID
├── name: str
├── description: text
├── template_content: JSON     # 模板结构定义
├── is_builtin: bool
└── created_at
```

## 5. API 设计（Web 模式）

### 5.1 REST API

```
# 项目管理
POST   /api/projects                    # 创建项目（传入 PRD）
GET    /api/projects                    # 项目列表
GET    /api/projects/{id}               # 项目详情
DELETE /api/projects/{id}               # 删除项目

# 对话
POST   /api/projects/{id}/messages      # 发送消息
GET    /api/projects/{id}/messages      # 获取对话历史
GET    /api/projects/{id}/evaluation    # 获取 PRD 评估结果

# 架构版本
GET    /api/projects/{id}/designs       # 版本列表
GET    /api/projects/{id}/designs/{v}   # 指定版本详情
GET    /api/projects/{id}/designs/diff  # 版本间 diff（?from=v1&to=v2）

# 导出
POST   /api/projects/{id}/export        # 导出（?format=markdown|pdf）

# 领域知识
GET    /api/knowledge                   # 知识库列表
POST   /api/knowledge                   # 创建知识库
PUT    /api/knowledge/{id}              # 更新知识库
DELETE /api/knowledge/{id}              # 删除知识库

# 模板
GET    /api/templates                   # 模板列表
POST   /api/templates                   # 创建模板
```

### 5.2 WebSocket

```
WS /api/projects/{id}/ws

# 消息格式
→ { "type": "message", "content": "..." }        # 用户发送消息
← { "type": "stream_start" }                      # 开始流式输出
← { "type": "stream_chunk", "content": "..." }    # 流式内容片段
← { "type": "stream_end" }                        # 输出结束
← { "type": "evaluation", "data": {...} }         # PRD 评估结果
← { "type": "design_update", "data": {...} }      # 架构方案更新
← { "type": "error", "message": "..." }           # 错误
```

## 6. CLI 设计

```
# 启动交互式对话
arch-agent

# 从文件加载 PRD 启动
arch-agent --file prd.md

# 指定领域知识
arch-agent --knowledge ecommerce.yaml

# 导出最近一次架构方案
arch-agent export --format markdown --output design.md

# 管理领域知识
arch-agent knowledge list
arch-agent knowledge add ecommerce.yaml
arch-agent knowledge remove ecommerce

# 管理设计模板
arch-agent template list
```

**交互流程示例：**

```
$ arch-agent --file product-prd.md --knowledge fintech.yaml

🚀 arch-agent — AI 架构设计助手

📄 已加载 PRD: product-prd.md
📚 已加载领域知识: fintech.yaml

正在分析 PRD 完整性...

📊 PRD 完整度: 62%

✅ 已覆盖:
  • 产品定位与目标
  • 功能需求
  • 用户画像与场景

⚠️ 建议补充:
  1. [重要] 非功能性需求 — 缺少性能指标和 SLA 要求，这会直接影响技术选型和架构模式
  2. [重要] 数据需求 — 缺少核心数据实体和量级预估，影响存储方案设计

> 请补充系统的预期性能指标（如并发用户数、响应时间要求、数据量级等）。

👤 用户输入: 预期日活 10 万，峰值 QPS 500，核心接口响应 < 200ms...

（继续对话...）

📊 PRD 完整度: 92%

✅ PRD 信息已足够完整，可以开始架构设计。
> 是否现在开始生成架构方案？(Y/n)

👤 用户输入: Y

🏗️ 正在生成架构设计方案...

Step 1/7: 系统概述与设计原则 ✓
Step 2/7: 整体架构 ✓
Step 3/7: 技术选型 ✓
...

✅ 架构设计方案已生成！
> 你可以对方案提出修改意见，或输入 "export" 导出方案。

👤 用户输入: 数据库这块能展开说说分库分表的策略吗？

（针对特定模块深入展开...）
```

## 7. 前端设计（Web 模式）

### 7.1 页面结构

```
/                        # 项目列表页
/project/{id}            # 项目工作台（核心页面）
  ├── 左侧边栏
  │   ├── 对话历史
  │   └── 架构版本列表
  ├── 中间主区域
  │   ├── 对话面板（PRD 完善阶段）
  │   └── 架构方案展示（设计阶段，Markdown 渲染）
  └── 右侧面板（可折叠）
      ├── PRD 评估看板（各维度完成度可视化）
      └── 领域知识参考
/knowledge                # 领域知识管理页
/templates                # 模板管理页
```

### 7.2 核心交互

- **流式输出**：架构生成过程实时展示，提升等待体验
- **架构方案渲染**：Markdown 渲染 + 架构图可视化（Mermaid）
- **版本对比**：并排展示两个版本的架构方案，diff 高亮差异
- **PRD 评估看板**：雷达图展示各维度完成度，点击可跳转到对应对话

## 8. 项目目录结构

```
arch-agent/
├── pyproject.toml                # 项目配置与依赖
├── src/
│   └── arch_agent/
│       ├── __init__.py
│       ├── cli/                  # CLI 模式
│       │   ├── __init__.py
│       │   ├── main.py           # CLI 入口，Click 命令定义
│       │   ├── console.py        # 交互式对话界面
│       │   └── exporter.py       # 导出为 Markdown/PDF
│       ├── core/                 # 核心业务逻辑（CLI/Web 共用）
│       │   ├── __init__.py
│       │   ├── engine.py         # ConversationEngine 对话引擎
│       │   ├── designer.py       # ArchitectureDesigner 架构设计器
│       │   ├── evaluator.py      # PRD 评估器
│       │   ├── models.py         # 数据模型定义
│       │   └── state_machine.py  # 对话状态机
│       ├── knowledge/            # 领域知识管理
│       │   ├── __init__.py
│       │   ├── manager.py        # 知识管理器
│       │   ├── loader.py         # YAML/JSON 知识文件加载
│       │   └── retriever.py      # 知识检索（按需注入）
│       ├── llm/                  # LLM 适配层
│       │   ├── __init__.py
│       │   ├── adapter.py        # Claude API 封装
│       │   ├── prompts/          # Prompt 模板
│       │   │   ├── system.py     # System prompt
│       │   │   ├── prd_eval.py   # PRD 评估 prompt
│       │   │   ├── design/       # 架构设计各步骤 prompt
│       │   │   │   ├── overview.py
│       │   │   │   ├── architecture.py
│       │   │   │   ├── tech_stack.py
│       │   │   │   ├── data_model.py
│       │   │   │   ├── api.py
│       │   │   │   ├── deployment.py
│       │   │   │   └── risks.py
│       │   │   └── refinement.py # 追问与迭代 prompt
│       │   └── token_manager.py  # Token 管理与上下文压缩
│       ├── web/                  # Web 模式
│       │   ├── __init__.py
│       │   ├── app.py            # FastAPI 应用入口
│       │   ├── api/              # REST API 路由
│       │   │   ├── projects.py
│       │   │   ├── messages.py
│       │   │   ├── designs.py
│       │   │   ├── knowledge.py
│       │   │   └── templates.py
│       │   ├── ws.py             # WebSocket 处理
│       │   └── tasks.py          # 异步任务（Celery）
│       ├── db/                   # 数据访问层
│       │   ├── __init__.py
│       │   ├── database.py       # 数据库连接配置
│       │   ├── models.py         # ORM 模型
│       │   └── repositories.py   # 数据访问封装
│       └── config.py             # 全局配置
├── frontend/                     # Web 前端
│   ├── package.json
│   ├── src/
│   │   ├── App.tsx
│   │   ├── pages/
│   │   ├── components/
│   │   └── hooks/
│   └── ...
├── data/                         # 内置数据
│   ├── knowledge/                # 预置领域知识示例
│   │   └── ecommerce.yaml
│   └── templates/                # 预置架构模板
│       └── microservice.yaml
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
└── docs/
    ├── goal.md
    └── tech.md
```

## 9. 开发阶段规划

### Phase 1: 核心引擎（MVP）

目标：CLI 模式下跑通完整流程

- [ ] 搭建项目骨架，配置 uv、pyproject.toml
- [ ] 实现 LLM Adapter（Claude API 调用 + prompt 模板）
- [ ] 实现 PRD 评估器（基于质量框架的 PRD 分析）
- [ ] 实现对话引擎（状态机 + 多轮对话 + 上下文管理）
- [ ] 实现架构设计器（分步生成架构方案）
- [ ] 实现 CLI 交互界面（Click + Prompt Toolkit）
- [ ] 实现 Markdown 导出
- [ ] 端到端测试：PRD 输入 → 完善 → 架构输出

### Phase 2: 领域知识

目标：支持领域知识配置，提升架构方案的专业性

- [ ] 设计领域知识 YAML Schema
- [ ] 实现知识加载与解析
- [ ] 实现基于上下文的知识检索与注入
- [ ] CLI 支持 `--knowledge` 参数
- [ ] 提供预置领域知识示例（电商、SaaS）

### Phase 3: Web 模式

目标：提供完整的 Web 交互界面

- [ ] 搭建 FastAPI 后端（REST API + WebSocket）
- [ ] 数据库设计与 ORM 实现
- [ ] 前端项目搭建（React + TypeScript）
- [ ] 实现项目工作台页面（对话 + 架构展示）
- [ ] 实现 PRD 评估看板（可视化）
- [ ] 实现架构版本管理 + diff 对比
- [ ] 实现领域知识管理页面
- [ ] 实现 Markdown/PDF 导出
