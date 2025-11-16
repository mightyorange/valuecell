# CLAUDE.md - ValueCell 代码库指南

> **面向 AI 助手的全面开发指南**
> 本文档旨在帮助 AI 助手（如 Claude）快速理解 ValueCell 代码库的结构、工作流程和关键约定。

---

## 📋 目录

1. [项目概述](#项目概述)
2. [核心架构](#核心架构)
3. [代码库结构](#代码库结构)
4. [多智能体协作机制](#多智能体协作机制)
5. [开发工作流程](#开发工作流程)
6. [关键约定与最佳实践](#关键约定与最佳实践)
7. [数据源与集成](#数据源与集成)
8. [常见开发任务](#常见开发任务)
9. [测试与质量保证](#测试与质量保证)
10. [配置系统](#配置系统)

---

## 🎯 项目概述

**ValueCell** 是一个社区驱动的多智能体金融应用平台，致力于构建全球最大的去中心化金融智能体社区。

### 核心特性

- **多智能体系统**：多个专业 AI 智能体协同工作，各司其职
- **实时交易能力**：支持 OKX 和 Binance 加密货币交易
- **智能研究分析**：基于 RAG + LanceDB 向量数据库的深度研究
- **人工干预系统**：支持 HITL (Human-In-The-Loop) 关键决策
- **流式响应处理**：实时流式输出，提供即时反馈
- **多语言支持**：支持 5 种语言（英语、简体中文、繁体中文、日语、韩语）
- **多 LLM 提供商**：集成 6 个 LLM 提供商（OpenRouter、OpenAI、Google、Azure、SiliconFlow、自定义兼容端点）
- **跨平台桌面应用**：基于 Tauri 的跨平台支持

### 技术栈概览

| 层级 | 技术栈 |
|------|--------|
| **前端** | React 19 + TypeScript + Vite + Tailwind CSS + Zustand + TanStack |
| **桌面应用** | Tauri 2.9 |
| **后端** | Python 3.12+ + FastAPI + Uvicorn |
| **AI 框架** | Agno 2.x + A2A SDK |
| **数据库** | SQLAlchemy + SQLite + LanceDB (向量数据库) |
| **数据源** | yfinance, akshare, ccxt, SEC EDGAR, Finnhub |
| **包管理器** | uv (Python), Bun (前端) |

---

## 🏗️ 核心架构

ValueCell 采用**多层异步编排架构**，实现了智能体之间的松耦合协作。

### 架构设计原则

1. **异步优先**：所有 I/O 操作都是异步的
2. **事件驱动**：通过事件流进行通信
3. **解耦设计**：智能体通过 A2A 协议通信，位置透明
4. **流式处理**：实时流式响应，提供即时反馈
5. **持久化状态**：会话和任务状态持久化到 SQLite

### 核心组件关系图

```
┌─────────────────────────────────────────────────────────────┐
│                        UI / Client                          │
│                    (React + TypeScript)                     │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      │ HTTP/SSE
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   FastAPI Backend                           │
│                   (valuecell.server)                        │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  Orchestrator 编排器                        │
│              (coordinate/orchestrator.py)                   │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Super Agent  │→│   Planner    │→│Task Executor │    │
│  │   (分流)      │  │   (计划)     │  │  (执行)      │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                             │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      │ A2A Protocol
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  Remote Agents (智能体)                      │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Research     │  │ Auto Trading │  │   News       │    │
│  │   Agent      │  │    Agent     │  │   Agent      │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  External Services                          │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ LLM Providers│  │ Market Data  │  │  Exchanges   │    │
│  │ (OpenRouter) │  │ (yfinance)   │  │ (OKX/Binance)│    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 代码库结构

```
valuecell/
├── frontend/                    # React 前端应用
│   ├── src/
│   │   ├── app/                # 路由和页面 (agent, home, market, setting)
│   │   ├── components/         # UI 组件
│   │   │   ├── ui/            # Radix UI 基础组件
│   │   │   └── valuecell/      # 业务组件 (charts, renderer)
│   │   ├── api/                # 后端 API 调用
│   │   ├── hooks/              # React Hooks
│   │   ├── store/              # Zustand 状态管理
│   │   ├── types/              # TypeScript 类型定义
│   │   └── constants/          # 常量定义
│   ├── src-tauri/              # Tauri 桌面应用配置
│   └── package.json            # 前端依赖
│
├── python/                      # Python 后端
│   ├── valuecell/
│   │   ├── agents/             # 智能体实现 ⭐
│   │   │   ├── auto_trading_agent/  # 自动交易智能体
│   │   │   ├── research_agent/      # 研究智能体
│   │   │   ├── strategy_agent/      # 策略智能体
│   │   │   └── news_agent/          # 新闻智能体
│   │   │
│   │   ├── core/               # 核心编排系统 ⭐⭐⭐
│   │   │   ├── coordinate/      # 编排器和服务
│   │   │   ├── super_agent/     # 超级智能体（分流）
│   │   │   ├── plan/            # 计划器 (含 HITL)
│   │   │   ├── task/            # 任务执行器
│   │   │   ├── event/           # 事件路由和缓冲
│   │   │   ├── conversation/    # 会话管理
│   │   │   ├── agent/           # 智能体基础类和流处理
│   │   │   └── types.py         # 核心类型定义
│   │   │
│   │   ├── server/              # FastAPI 服务器 ⭐
│   │   │   ├── api/             # REST API 端点
│   │   │   ├── services/        # 业务服务层
│   │   │   ├── db/              # 数据库连接
│   │   │   └── config/          # 服务配置
│   │   │
│   │   ├── adapters/            # 适配器层
│   │   │   ├── models/          # LLM 模型适配
│   │   │   ├── assets/          # 数据源适配
│   │   │   └── db/              # 数据库适配
│   │   │
│   │   ├── config/              # 配置管理
│   │   ├── utils/               # 工具函数
│   │   └── tests/               # 单元测试
│   │
│   ├── configs/                 # 配置文件 ⭐
│   │   ├── agents/              # 智能体配置 YAML
│   │   ├── providers/           # LLM 提供商配置
│   │   ├── agent_cards/         # 智能体卡片 JSON
│   │   ├── locales/             # 国际化资源
│   │   └── config.yaml          # 全局配置
│   │
│   ├── scripts/                 # 启动和构建脚本
│   └── pyproject.toml           # Python 项目配置
│
├── docs/                        # 文档
│   ├── CORE_ARCHITECTURE.md     # 核心架构文档
│   ├── CONTRIBUTE_AN_AGENT.md   # 智能体开发指南
│   ├── CONFIGURATION_GUIDE.md   # 配置指南
│   └── OKX_SETUP.md             # 交易所配置
│
├── .env.example                 # 环境变量模板
├── AGENTS.md                    # Python 编程指南
├── README.md                    # 项目说明（多语言）
├── Makefile                     # 开发命令
└── start.sh / start.ps1         # 启动脚本
```

### 关键目录说明

#### `python/valuecell/core/` - 核心编排系统 ⭐⭐⭐

这是整个系统的"大脑"，负责协调所有智能体的工作：

- **`coordinate/orchestrator.py`**: 主编排器，处理用户输入并协调整个流程
- **`super_agent/`**: 快速分流，决定直接回答还是交给计划器
- **`plan/`**: 计划器，将自然语言转换为可执行计划，支持 HITL
- **`task/executor.py`**: 任务执行器，调用远程智能体执行任务
- **`event/`**: 事件路由和响应缓冲，处理流式输出
- **`conversation/`**: 会话和历史管理，支持持久化
- **`agent/`**: 智能体基础类和工具

#### `python/valuecell/agents/` - 智能体实现

每个智能体是一个独立的模块，负责特定领域：

- **`research_agent/`**: 自动检索和分析财报、研究报告
- **`auto_trading_agent/`**: 实时自动交易执行
- **`strategy_agent/`**: 多策略智能交易管理
- **`news_agent/`**: 个性化定时新闻推送

#### `python/configs/` - 配置文件

- **`agents/*.yaml`**: 智能体配置（模型、参数等）
- **`providers/*.yaml`**: LLM 提供商配置
- **`agent_cards/*.json`**: 智能体能力声明卡片
- **`locales/*.json`**: 国际化资源

---

## 🤖 多智能体协作机制

**这是 ValueCell 的核心创新！** 不同于简单的"预测涨跌"，ValueCell 实现了真正的多智能体协作投研平台。

### 协作流程详解

```mermaid
sequenceDiagram
    participant U as 用户
    participant O as Orchestrator<br/>(编排器)
    participant SA as Super Agent<br/>(分流)
    participant P as Planner<br/>(计划器)
    participant TE as Task Executor<br/>(执行器)
    participant RA as Research Agent<br/>(研究)
    participant TA as Trading Agent<br/>(交易)
    participant NA as News Agent<br/>(新闻)

    U->>O: "帮我分析 AAPL 的投资价值"
    O->>SA: 分析用户意图

    alt 简单问题
        SA-->>O: 直接回答
        O-->>U: 返回结果
    else 复杂任务
        SA->>P: 移交增强查询
        P->>P: 生成执行计划

        opt 需要人工确认
            P-->>U: 请求确认/补充信息
            U->>P: 提供反馈
        end

        P->>TE: 执行计划（3 个任务）

        par 并行执行
            TE->>RA: 任务1: 获取财务数据
            RA-->>TE: 财报分析结果
        and
            TE->>TA: 任务2: 技术指标分析
            TA-->>TE: 技术分析结果
        and
            TE->>NA: 任务3: 获取相关新闻
            NA-->>TE: 新闻摘要
        end

        TE->>TE: 聚合所有结果
        TE-->>O: 综合分析报告
        O-->>U: 流式返回结果
    end
```

### 关键机制解析

#### 1. **Super Agent 智能分流**

位置：`python/valuecell/core/super_agent/core.py`

```python
class SuperAgent:
    """智能分流器：快速判断是否需要复杂编排"""

    async def run(self, query: str) -> SuperAgentOutcome:
        """
        决策逻辑：
        - ANSWER: 简单问题，直接回答（如"什么是PE?"）
        - HANDOFF_TO_PLANNER: 复杂任务，交给计划器（如"帮我做投资组合分析"）
        """
```

**特点**：
- 轻量级 LLM 调用，快速响应
- 可以丰富/规范化用户查询
- 记录决策理由以便审计

#### 2. **Planner 任务规划（含 HITL）**

位置：`python/valuecell/core/plan/planner.py`

```python
class ExecutionPlanner:
    """将自然语言转换为可执行计划"""

    async def create_plan(self, query: str) -> ExecutionPlan:
        """
        功能：
        1. 理解用户目标
        2. 识别所需智能体和能力
        3. 检测缺失参数和风险操作
        4. 生成结构化执行计划
        """
```

**HITL (Human-In-The-Loop) 支持**：
- 检测到缺失信息时暂停
- 检测到风险操作时请求确认
- 用户反馈后继续执行

#### 3. **Task Executor 任务执行**

位置：`python/valuecell/core/task/executor.py`

```python
class TaskExecutor:
    """执行计划中的任务，调用远程智能体"""

    async def execute_plan(self, plan: ExecutionPlan):
        """
        功能：
        1. 遍历计划中的任务
        2. 通过 A2A 协议调用远程智能体
        3. 流式处理智能体响应
        4. 聚合和持久化结果
        """
```

**特点**：
- 异步并发执行独立任务
- 流式输出实时反馈
- 失败重试和补偿机制
- 支持定时任务

#### 4. **A2A 协议 - 智能体通信**

位置：`python/valuecell/core/agent/`

**Agent2Agent (A2A) 协议**实现了智能体之间的位置透明通信：

```python
# 智能体可以：
# 1. 本地运行
# 2. 远程运行（通过 HTTP）
# 3. 动态替换（无需修改编排器）

# 示例：调用远程智能体
response_stream = await agent_client.send_message(
    agent_url="http://localhost:10010",
    query="分析 AAPL",
    conversation_id="conv_123",
    task_id="task_456"
)

# 流式接收响应
async for event in response_stream:
    # 处理 MESSAGE_CHUNK, TOOL_CALL, COMPONENT 等事件
    yield event
```

#### 5. **Event Router & Response Buffer - 流式处理**

位置：`python/valuecell/core/event/`

```python
# 响应路由器：将 A2A 事件映射为类型化响应
router = ResponseRouter()
responses = await router.route(task_status_event)

# 响应缓冲器：聚合流式输出，分配稳定 ID
buffer = ResponseBuffer()
annotated = await buffer.annotate(responses)

# 特点：
# - 稳定的 item ID，支持部分聚合
# - 自动持久化到会话存储
# - 解耦流式输出和客户端连接
```

### 多智能体协作示例

**场景**：用户问"帮我分析比特币的投资机会"

1. **Super Agent 分流**
   - 判断：复杂任务，需要多个智能体协作
   - 增强查询："分析 BTC 的投资机会，包括技术面、基本面和新闻面"

2. **Planner 制定计划**
   ```python
   plan = ExecutionPlan(
       tasks=[
           Task(agent="ResearchAgent", goal="获取 BTC 基本面数据"),
           Task(agent="AutoTradingAgent", goal="分析 BTC 技术指标"),
           Task(agent="NewsAgent", goal="获取 BTC 最新新闻"),
       ]
   )
   ```

3. **Task Executor 并行执行**
   - 任务 1：Research Agent → 获取链上数据、市场数据
   - 任务 2：Auto Trading Agent → 计算 RSI、MACD、布林带
   - 任务 3：News Agent → 抓取 24h 内相关新闻

4. **聚合结果**
   - 编排器收集所有智能体的输出
   - 生成综合投资分析报告
   - 流式返回给用户

### 智能体间的"会议"机制

ValueCell 的智能体协作就像一个**投研团队开会**：

- **主持人（Orchestrator）**：协调会议流程
- **秘书（Super Agent）**：记录和分流问题
- **项目经理（Planner）**：分配任务
- **专家成员（各智能体）**：
  - **数据分析师（Research Agent）**：获取和分析数据
  - **量化交易员（Auto Trading Agent）**：技术分析和执行交易
  - **新闻编辑（News Agent）**：收集市场情报
  - **策略师（Strategy Agent）**：制定和回测策略

每个智能体：
1. 接收自己负责的任务
2. 调用专业工具（如 yfinance、akshare、SEC EDGAR）
3. 使用 LLM 进行推理和分析
4. 返回结构化结果
5. 所有结果由编排器汇总成最终报告

---

## 🔧 开发工作流程

### 环境设置

```bash
# 1. 克隆仓库
git clone https://github.com/ValueCell-ai/valuecell.git
cd valuecell

# 2. 复制环境变量模板
cp .env.example .env

# 3. 编辑 .env，配置 API 密钥
# 最低要求：
# - OPENROUTER_API_KEY 或 SILICONFLOW_API_KEY（至少一个）
# - SEC_EMAIL（用于 SEC EDGAR 数据）
```

### 启动应用

```bash
# Linux/macOS
bash start.sh

# Windows PowerShell
.\start.ps1

# 访问 Web UI
# http://localhost:1420
```

### 开发模式

```bash
# 后端开发
cd python
uv sync                          # 安装依赖
uv run -m valuecell.server.main  # 启动后端服务器

# 前端开发
cd frontend
bun install                      # 安装依赖
bun dev                          # 启动前端开发服务器

# 智能体开发
cd python
uv run -m valuecell.agents.research_agent  # 单独启动某个智能体
```

### Git 分支策略

- **main**: 主分支，稳定版本
- **feature/***: 功能分支
- **fix/***: 修复分支
- **docs/***: 文档分支

### 提交规范

使用约定式提交（Conventional Commits）：

```bash
feat: 添加新功能
fix: 修复 bug
docs: 文档更新
refactor: 重构代码
test: 添加测试
chore: 构建/工具链更新
```

---

## 📐 关键约定与最佳实践

### Python 编程规范

详见 `AGENTS.md`，核心原则：

#### 1. **异步优先设计**

```python
# ✅ 推荐：异步 API
async def fetch_data(url: str) -> dict:
    async with httpx.AsyncClient() as client:
        resp = await client.get(url)
        return resp.json()

# ❌ 避免：同步 API（除非必要）
def fetch_data_sync(url: str) -> dict:
    return requests.get(url).json()
```

#### 2. **类型提示**

```python
# ✅ 推荐：完整类型提示
async def process_items(
    items: list[str],
    timeout: float = 10.0
) -> dict[str, int]:
    ...

# ❌ 避免：缺少类型提示
async def process_items(items, timeout=10.0):
    ...
```

#### 3. **日志记录**

```python
from loguru import logger

# ✅ 推荐：使用 {} 占位符
logger.info("Processing {count} items", count=len(items))

# ❌ 避免：使用 % 格式化
logger.info("Processing %d items" % len(items))

# ✅ 预期错误用 warning
try:
    await notify_service(msg)
except NetworkError as exc:
    logger.warning("Notification failed: {err}", err=str(exc))

# ✅ 意外错误用 exception
try:
    await critical_operation()
except Exception:
    logger.exception("Critical operation failed")
    raise
```

#### 4. **错误处理**

```python
# ✅ 推荐：捕获具体异常
try:
    data = json.loads(raw)
except json.JSONDecodeError as exc:
    logger.info("Invalid JSON: {err}", err=str(exc))
    return {}

# ❌ 避免：捕获所有异常
try:
    data = json.loads(raw)
except Exception:
    return {}
```

#### 5. **导入规范**

```python
# ✅ 推荐：TYPE_CHECKING 用于类型提示导入
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from valuecell.core.types import AgentConfig

# ✅ 推荐：超过 3 个名称时使用限定导入
import pathlib
path = pathlib.Path(...)

# ❌ 避免：导入过多名称
from pathlib import Path, PurePath, PurePosixPath, ...
```

### 智能体开发规范

详见 `docs/CONTRIBUTE_AN_AGENT.md`

#### 智能体基本结构

```python
# file: valuecell/agents/hello_agent/core.py
from typing import AsyncGenerator, Optional, Dict
from valuecell.core.types import BaseAgent, StreamResponse
from valuecell.core.agent import streaming
from valuecell.utils.model import get_model_for_agent

class HelloAgent(BaseAgent):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        # 自动加载 hello_agent.yaml 配置
        self.model = get_model_for_agent("hello_agent")

    async def stream(
        self,
        query: str,
        conversation_id: str,
        task_id: str,
        dependencies: Optional[Dict] = None,
    ) -> AsyncGenerator[StreamResponse, None]:
        """处理用户查询，返回流式响应"""

        # 1. 发送消息块
        yield streaming.message_chunk("正在思考...")

        # 2. 调用 LLM
        response = await self.model.generate(query)
        yield streaming.message_chunk(response)

        # 3. 发送组件（如图表）
        yield streaming.component_generator(
            component_type="filtered_line_chart",
            content={"title": "价格趋势", "data": [...]}
        )

        # 4. 标记完成
        yield streaming.done()
```

#### 事件类型

智能体可以发送的事件：

- `MESSAGE_CHUNK`: 文本消息块
- `REASONING`: 推理过程（内部思考）
- `TOOL_CALL_STARTED`: 工具调用开始
- `TOOL_CALL_COMPLETED`: 工具调用完成
- `COMPONENT_GENERATOR`: 富组件（图表、报告等）
- `DONE`: 完成标记

#### 组件类型

- `report`: 研究报告
- `profile`: 公司/股票档案
- `filtered_line_chart`: 交互式折线图
- `filtered_card_push_notification`: 通知卡片
- `scheduled_task_controller`: 定时任务控制器
- `scheduled_task_result`: 定时任务结果

### 前端开发规范

#### 代码检查工具

使用 Biome 替代 ESLint + Prettier：

```bash
# 前端格式化和检查
cd frontend
bun run format    # 格式化代码
bun run lint      # 检查代码
```

#### 状态管理

使用 Zustand 进行状态管理：

```typescript
// store/conversationStore.ts
import { create } from 'zustand'

interface ConversationState {
  conversations: Conversation[]
  currentId: string | null
  setCurrentId: (id: string) => void
}

export const useConversationStore = create<ConversationState>((set) => ({
  conversations: [],
  currentId: null,
  setCurrentId: (id) => set({ currentId: id }),
}))
```

#### API 调用

使用 TanStack Query 进行数据获取：

```typescript
// hooks/useConversation.ts
import { useQuery } from '@tanstack/react-query'
import { getConversation } from '../api/conversation'

export function useConversation(id: string) {
  return useQuery({
    queryKey: ['conversation', id],
    queryFn: () => getConversation(id),
  })
}
```

---

## 🔌 数据源与集成

### 金融数据源

| 数据源 | 用途 | 覆盖市场 |
|--------|------|----------|
| **yfinance** | 股票行情、历史数据 | 美股、港股、A股 |
| **akshare** | 中国市场数据 | A股、期货、基金 |
| **ccxt** | 加密货币数据 | 200+ 交易所 |
| **SEC EDGAR** | 美股财报、文件 | 美国上市公司 |
| **Finnhub** | 实时新闻、数据 | 全球市场 |

### LLM 提供商

| 提供商 | 推荐用途 | 配置项 |
|--------|----------|--------|
| **OpenRouter** | 主要推荐，多模型聚合 | `OPENROUTER_API_KEY` |
| **OpenAI** | GPT 系列 | `OPENAI_API_KEY` |
| **Google Gemini** | Gemini 系列 | `GOOGLE_API_KEY` |
| **SiliconFlow** | 中国本地模型 | `SILICONFLOW_API_KEY` |
| **Azure OpenAI** | 企业方案 | `AZURE_OPENAI_API_KEY` |

### 交易所集成

| 交易所 | 支持类型 | 配置 |
|--------|----------|------|
| **OKX** | 纸面交易 + 实盘 | `OKX_API_KEY`, `OKX_SECRET_KEY`, `OKX_PASSPHRASE` |
| **Binance** | 纸面交易 + 实盘 | `BINANCE_API_KEY`, `BINANCE_SECRET_KEY` |

---

## 📚 常见开发任务

### 1. 创建新智能体

详见 `docs/CONTRIBUTE_AN_AGENT.md`

**快速开始**：

```bash
# 1. 创建目录结构
mkdir -p python/valuecell/agents/hello_agent
touch python/valuecell/agents/hello_agent/{__init__.py,__main__.py,core.py}

# 2. 实现核心逻辑（core.py）
# 3. 添加入口点（__main__.py）
# 4. 创建配置文件（python/configs/agents/hello_agent.yaml）
# 5. 创建智能体卡片（python/configs/agent_cards/hello_agent.json）
# 6. 注册到启动脚本（python/scripts/launch.py）

# 7. 测试运行
cd python
uv run -m valuecell.agents.hello_agent
```

### 2. 修改现有智能体

**示例：修改 Research Agent 的提示词**

```bash
# 1. 定位智能体代码
cd python/valuecell/agents/research_agent

# 2. 查找提示词文件（通常在 prompts.py 或配置中）
# 3. 修改提示词
# 4. 重启智能体测试

uv run -m valuecell.agents.research_agent
```

### 3. 添加新工具到智能体

```python
# 在智能体的 core.py 中
from agno.agent import Agent

def fetch_stock_price(ticker: str) -> float:
    """
    获取股票实时价格

    Args:
        ticker: 股票代码（如 "AAPL"）

    Returns:
        当前价格
    """
    import yfinance as yf
    stock = yf.Ticker(ticker)
    return stock.info.get('currentPrice', 0.0)

class MyAgent(BaseAgent):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.inner = Agent(
            model=get_model_for_agent("my_agent"),
            tools=[fetch_stock_price],  # 注册工具
        )
```

### 4. 添加新的 API 端点

```python
# file: python/valuecell/server/api/my_endpoint.py
from fastapi import APIRouter, Depends
from valuecell.server.services.my_service import MyService

router = APIRouter(prefix="/my-endpoint", tags=["my-endpoint"])

@router.get("/data")
async def get_data(service: MyService = Depends()):
    """获取数据"""
    return await service.fetch_data()
```

```python
# file: python/valuecell/server/main.py
from valuecell.server.api import my_endpoint

# 注册路由
app.include_router(my_endpoint.router)
```

### 5. 修改配置

**三层优先级**：

1. **环境变量**（最高优先级）
   ```bash
   export RESEARCH_AGENT_MODEL_ID="anthropic/claude-3.5-sonnet"
   ```

2. **`.env` 文件**（中等优先级）
   ```bash
   RESEARCH_AGENT_MODEL_ID=anthropic/claude-3.5-sonnet
   ```

3. **YAML 文件**（最低优先级）
   ```yaml
   # python/configs/agents/research_agent.yaml
   models:
     primary:
       model_id: "google/gemini-2.5-flash"
   ```

### 6. 调试智能体

```bash
# 启用调试模式
export AGENT_DEBUG_MODE=true

# 运行智能体
uv run -m valuecell.agents.research_agent

# 调试模式会输出：
# - 完整提示词
# - 工具调用详情
# - 中间推理步骤
# - LLM 响应元数据
```

⚠️ **警告**：调试模式可能记录敏感信息，仅在开发环境使用！

### 7. 运行测试

```bash
# Python 测试
cd python
make test              # 运行所有测试
uv run pytest tests/   # 运行特定测试

# 前端测试
cd frontend
bun test
```

---

## ✅ 测试与质量保证

### Python 测试

#### 测试结构

```
python/valuecell/
├── core/
│   ├── agent/
│   │   ├── tests/
│   │   │   ├── test_card.py
│   │   │   ├── test_client.py
│   │   │   └── test_decorator.py
│   └── ...
└── tests/
    └── ...
```

#### 运行测试

```bash
cd python

# 运行所有测试
make test
# 或
uv run pytest

# 运行特定测试文件
uv run pytest valuecell/core/agent/tests/test_card.py

# 运行特定测试函数
uv run pytest valuecell/core/agent/tests/test_card.py::test_load_agent_card

# 显示详细输出
uv run pytest -v

# 显示打印语句
uv run pytest -s
```

#### 编写测试

```python
# file: tests/test_my_feature.py
import pytest
from valuecell.my_module import my_function

@pytest.mark.asyncio
async def test_my_async_function():
    """测试异步函数"""
    result = await my_function("input")
    assert result == "expected_output"

def test_my_sync_function():
    """测试同步函数"""
    result = my_function("input")
    assert result == "expected_output"

@pytest.fixture
async def setup_data():
    """测试夹具"""
    return {"key": "value"}

async def test_with_fixture(setup_data):
    """使用夹具的测试"""
    assert setup_data["key"] == "value"
```

### 代码质量工具

#### Python

```bash
cd python

# 代码格式化
make format
# 或
uv run ruff format .

# 代码检查
make lint
# 或
uv run ruff check .

# 自动修复
uv run ruff check --fix .
```

#### 前端

```bash
cd frontend

# 格式化和检查
bun run format
bun run lint
```

### CI/CD 工作流

GitHub Actions 自动运行：

- **Python CI** (`.github/workflows/python.yml`)
  - 运行测试
  - 类型检查
  - 代码检查

- **Frontend CI** (`.github/workflows/frontend.yml`)
  - 运行测试
  - 构建检查
  - 代码检查

---

## ⚙️ 配置系统

### 配置优先级

```
环境变量 > .env 文件 > YAML 配置文件
   ↑           ↑             ↑
 最高优先级   中等优先级    最低优先级
```

### 全局配置

**文件**: `python/configs/config.yaml`

```yaml
# 模型提供商配置
models:
  primary_provider: "openrouter"

  providers:
    openrouter:
      config_file: "providers/openrouter.yaml"
      api_key_env: "OPENROUTER_API_KEY"

    siliconflow:
      config_file: "providers/siliconflow.yaml"
      api_key_env: "SILICONFLOW_API_KEY"

# 智能体配置
agents:
  research_agent:
    config_file: "agents/research_agent.yaml"

  auto_trading_agent:
    config_file: "agents/auto_trading_agent.yaml"
```

### 智能体配置

**文件**: `python/configs/agents/research_agent.yaml`

```yaml
name: "Research Agent"
enabled: true

# 模型配置
models:
  # 主模型（用于推理和生成）
  primary:
    model_id: "google/gemini-2.5-flash"
    provider: "openrouter"
    # 提供商特定的模型映射（用于回退）
    provider_models:
      siliconflow: "Qwen/Qwen3-235B-A22B-Thinking-2507"
      google: "gemini-2.5-flash"
    parameters:
      temperature: 0.7
      max_tokens: 8192

  # 嵌入模型（用于向量数据库）
  embedding:
    model_id: "Qwen/Qwen3-Embedding-4B"
    provider: "siliconflow"
    provider_models:
      google: "gemini-embedding-001"
    parameters:
      dimensions: 2560

# 环境变量覆盖映射
env_overrides:
  RESEARCH_AGENT_MODEL_ID: "models.primary.model_id"
  RESEARCH_AGENT_PROVIDER: "models.primary.provider"
  EMBEDDER_MODEL_ID: "models.embedding.model_id"
```

### 智能体卡片

**文件**: `python/configs/agent_cards/research_agent.json`

```json
{
  "name": "ResearchAgent",
  "url": "http://localhost:10010",
  "description": "自动检索和分析财务文档",
  "capabilities": {
    "streaming": true,
    "push_notifications": false
  },
  "default_input_modes": ["text"],
  "default_output_modes": ["text", "component"],
  "version": "1.0.0",
  "skills": [
    {
      "id": "research",
      "name": "深度研究",
      "description": "分析财报、SEC 文件等",
      "tags": ["research", "financial"]
    }
  ]
}
```

### 环境变量清单

#### 应用设置

```bash
APP_NAME=valuecell
APP_ENVIRONMENT=development
API_DEBUG=false
```

#### API 服务

```bash
API_HOST=0.0.0.0
API_PORT=8000
API_I18N_ENABLED=true
```

#### 语言和时区

```bash
LANG=en-US
TIMEZONE=America/New_York
PYTHONIOENCODING=utf-8
```

#### LLM 提供商（至少配置一个）

```bash
OPENROUTER_API_KEY=sk-or-...
OPENAI_API_KEY=sk-...
GOOGLE_API_KEY=...
AZURE_OPENAI_API_KEY=...
SILICONFLOW_API_KEY=sk-...
```

#### 数据源

```bash
SEC_EMAIL=your-email@example.com  # 必需，用于 SEC EDGAR
FINNHUB_API_KEY=...               # 可选，用于新闻
```

#### 交易所（仅交易功能需要）

```bash
# OKX
OKX_API_KEY=...
OKX_SECRET_KEY=...
OKX_PASSPHRASE=...
OKX_NETWORK=demo        # demo 或 live
OKX_ALLOW_LIVE_TRADING=false

# Binance
BINANCE_API_KEY=...
BINANCE_SECRET_KEY=...
```

#### 调试

```bash
AGENT_DEBUG_MODE=false  # true 启用详细日志
```

---

## 📝 常见问题解答（FAQ）

### 1. 如何添加新的 LLM 提供商？

创建新的提供商配置文件：

```yaml
# file: python/configs/providers/my_provider.yaml
name: "My Provider"
enabled: true

api:
  base_url: "https://api.myprovider.com/v1"
  api_key_env: "MY_PROVIDER_API_KEY"

models:
  primary: "my-model-v1"
  embedding: "my-embedding-v1"
```

### 2. 智能体响应太慢怎么办？

- 检查模型选择（较小模型更快）
- 检查网络连接
- 启用调试模式查看瓶颈
- 考虑使用本地模型提供商

### 3. 如何禁用某个智能体？

在配置文件中设置 `enabled: false`：

```yaml
# python/configs/agents/news_agent.yaml
name: "News Agent"
enabled: false  # 禁用此智能体
```

### 4. 如何查看完整的 LLM 调用详情？

```bash
export AGENT_DEBUG_MODE=true
uv run -m valuecell.agents.research_agent
```

### 5. 数据库文件在哪里？

- **SQLite 数据库**: `valuecell.db`（项目根目录）
- **LanceDB 向量数据库**: `lancedb/`（项目根目录）
- **知识库**: `.knowledgebase/`（项目根目录）

### 6. 如何重置数据库？

```bash
# 删除数据库文件
rm -rf valuecell.db lancedb/ .knowledgebase/

# 重新启动应用（会自动创建新数据库）
bash start.sh
```

### 7. 支持哪些市场的数据？

- **美国市场**: 通过 yfinance, SEC EDGAR
- **中国市场**: 通过 akshare（A股、港股）
- **加密货币**: 通过 ccxt（200+ 交易所）
- **全球新闻**: 通过 Finnhub

---

## 🚀 性能优化建议

### 后端优化

1. **使用连接池**：数据库和 HTTP 连接
2. **异步并发**：独立任务并行执行
3. **缓存策略**：频繁访问的数据缓存
4. **流式响应**：大数据集分块返回

### 前端优化

1. **代码分割**：按路由分割打包
2. **懒加载**：组件和路由懒加载
3. **虚拟滚动**：长列表使用虚拟滚动
4. **状态优化**：避免不必要的重渲染

### LLM 调用优化

1. **选择合适模型**：简单任务用小模型
2. **流式输出**：启用 streaming
3. **批处理**：多个请求合并
4. **缓存结果**：相似查询缓存

---

## 📖 扩展阅读

### 项目文档

- [核心架构](docs/CORE_ARCHITECTURE.md) - 深入了解编排系统
- [智能体开发指南](docs/CONTRIBUTE_AN_AGENT.md) - 创建新智能体
- [配置指南](docs/CONFIGURATION_GUIDE.md) - 完整配置说明
- [OKX 配置](docs/OKX_SETUP.md) - 交易所 API 设置
- [Python 编程指南](AGENTS.md) - Python 最佳实践

### 外部文档

- [Agno 文档](https://docs.agno.com/) - AI 框架
- [A2A 协议](https://github.com/anthropics/a2a-sdk) - 智能体通信协议
- [FastAPI 文档](https://fastapi.tiangolo.com/) - Web 框架
- [React Router](https://reactrouter.com/) - 前端路由
- [Zustand](https://zustand-demo.pmnd.rs/) - 状态管理

---

## 🤝 贡献指南

详见 [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md)

**快速开始贡献**：

1. Fork 仓库
2. 创建功能分支：`git checkout -b feature/my-feature`
3. 提交更改：`git commit -m "feat: add my feature"`
4. 推送分支：`git push origin feature/my-feature`
5. 创建 Pull Request

---

## 📞 获取帮助

- **Discord**: https://discord.com/invite/84Kex3GGAh
- **Email**: public@valuecell.ai
- **GitHub Issues**: 报告 bug 或请求功能

---

## 📄 许可证

Apache License 2.0 - 详见 [LICENSE](LICENSE) 文件

---

**祝你使用 ValueCell 开发愉快！** 🚀

如有任何问题或需要帮助，请随时通过上述渠道联系我们。
