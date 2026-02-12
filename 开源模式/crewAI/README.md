# crewAI

## 项目简介

**crewAI** 是一个用于编排角色扮演、自主 AI 代理的 Python 框架。它通过培养协作智能，使代理能够无缝协作，处理复杂任务。

> "CrewAI is a lean, lightning-fast Python framework built entirely from scratch—completely **independent of LangChain or other agent frameworks**."

---

## 核心概念

### 1. Crews（团队）
具有真正自主性和代理权的 AI 代理团队，通过基于角色的协作共同完成复杂任务。

### 2. Flows（流程）
企业级和生产级架构，用于构建和部署多代理系统，提供细粒度、事件驱动的控制。

### 3. Agent（代理）
具有特定角色、目标和背景故事的自主 AI 实体，能够独立决策和执行任务。

### 4. Task（任务）
分配给代理的具体工作单元，包含明确的执行目标和预期输出。

---

## 主要功能

### 多代理编排与协作
- 支持多个 AI 代理协同工作
- 动态任务委派和决策
- 基于角色的专业化分工

### 企业级工作流控制
- 事件驱动的流程编排
- 条件分支和复杂业务逻辑
- 安全一致的状态管理

### 无缝集成能力
- 与现有企业系统集成
- 支持多种数据源和云基础设施
- 本地和云部署选项

---

## 应用场景

| 场景 | 说明 |
|------|------|
| **着陆页生成器** | 自动生成营销着陆页内容 |
| **职位描述撰写** | 智能生成招聘 JD |
| **旅行规划** | 多维度旅行方案规划 |
| **股票分析** | 市场数据分析和报告生成 |
| **业务流程自动化** | 企业级工作流自动化 |

---

## 核心特性

| 特性 | 说明 |
|------|------|
| **独立框架** | 完全独立于 LangChain 或其他代理框架，从头构建 |
| **高性能** | 针对速度和最小资源使用进行优化 |
| **灵活定制** | 从高级工作流到细粒度代理行为的完全自由定制 |
| **Crews + Flows 结合** | 平衡自主性与精确控制，处理复杂的真实场景 |
| **生产就绪** | 支持条件分支、安全一致的状态管理 |
| **强大社区** | 超过 100,000 名认证开发者 |

---

## 架构设计

### 双层架构

```
┌─────────────────────────────────────────┐
│              Flows 层                    │
│  - 企业级和生产级架构                      │
│  - 细粒度执行路径控制                      │
│  - 安全一致的状态管理                      │
│  - 支持复杂业务逻辑的条件分支               │
└─────────────────────────────────────────┘
                    ↕
┌─────────────────────────────────────────┐
│              Crews 层                    │
│  - 优化自主性和协作智能                    │
│  - 自然自主决策                           │
│  - 动态任务委派                           │
│  - 专业角色定义                           │
└─────────────────────────────────────────┘
```

### 协同工作方式

- Flows 原生支持 Crews
- 使用 `@start`、`@listen`、`@router` 装饰器创建复杂触发条件
- 支持 `or_` 和 `and_` 逻辑运算符组合多个条件
- 单 LLM 调用实现精确的任务编排

---

## 快速开始

### 安装

```bash
# 基础安装
uv pip install crewai

# 包含额外工具
uv pip install 'crewai[tools]'
```

### 创建项目

```bash
crewai create crew <project_name>
```

### 项目结构

```
my_project/
├── .gitignore
├── pyproject.toml
├── README.md
├── .env
└── src/
    └── my_project/
        ├── __init__.py
        ├── main.py
        ├── crew.py
        ├── tools/
        └── config/
            ├── agents.yaml
            └── tasks.yaml
```

---

## 使用示例

### 定义 Agent（agents.yaml）

```yaml
researcher:
  role: >
    {topic} Senior Data Researcher
  goal: >
    Uncover cutting-edge developments in {topic}
  backstory: >
    You're a seasoned researcher with a knack for uncovering the latest
    developments in {topic}...
```

### Crew + Flow 结合示例

```python
from crewai.flow.flow import Flow, listen, start, router, or_
from crewai import Crew, Agent, Task, Process

class AdvancedAnalysisFlow(Flow[MarketState]):
    @start()
    def fetch_market_data(self):
        self.state.sentiment = "analyzing"
        return {"sector": "tech", "timeframe": "1W"}

    @listen(fetch_market_data)
    def analyze_with_crew(self, market_data):
        analyst = Agent(role="Senior Market Analyst", ...)
        researcher = Agent(role="Data Researcher", ...)
        analysis_crew = Crew(agents=[analyst, researcher], ...)
        return analysis_crew.kickoff(inputs=market_data)
```

---

## Crew Control Plane（企业版功能）

- **追踪与可观测性**：实时监控 AI 代理和工作流
- **统一控制平面**：集中管理所有代理和流程
- **无缝集成**：与现有系统轻松对接
- **高级安全**：企业级安全保障
- **可操作的洞察**：数据驱动的决策支持
- **24/7 支持**：全天候技术支持

---

## 相关资源

- **GitHub**: https://github.com/crewAIInc/crewAI
- **官方文档**: https://docs.crewai.com
- **社区**: 超过 100,000 名认证开发者

---

## 总结

crewAI 是一个**独立、高性能、生产就绪**的多代理 AI 框架，通过 **Crews + Flows** 的双层架构，既保证了代理的自主性和协作能力，又提供了企业级的流程控制能力。它完全独立于 LangChain 等框架，从头构建，针对速度和资源优化，适合构建复杂的真实世界 AI 应用。
