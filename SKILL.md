---
name: agent-kit
description: AI Agent 开发辅助——搭项目骨架、写 Tool、调 Prompt、排故障、优化 RAG
---

# AI Agent 开发辅助 Skill

## 能力总览

| 功能 | 说明 | 适用场景 |
|------|------|----------|
| 🏗 搭项目 | 生成完整 Agent 项目骨架代码 | 新项目从零开始 |
| 🛠 写 Tool | 辅助编写 Tool Calling 工具定义 | 需要给 Agent 加能力 |
| 📝 调 Prompt | 优化 System Prompt / Few-shot / CoT | Agent 输出不稳定、不听话 |
| 🔗 排查链路 | 检查 Tool 调用链和 API 连通性 | Tool 调不通或调用异常 |
| 📚 RAG 优化 | 分块策略 + 检索方案建议 | RAG 准确率不够 |
| 🔍 排故障 | 按结构化流程分析日志定位问题 | Agent 不按预期跑 |

---

## 工作流程

### 场景一：搭项目骨架

```
你： /agent-kit 搭一个客服 Agent，需要查询订单和转人工功能
 → 生成项目骨架，包含：
    - Agent 基类 + 业务 Agent
    - Tool 定义文件（订单查询、转人工）
    - FastAPI 入口 + API 路由
    - 配置管理 + Docker Compose
    - requirements.txt
```

生成的代码遵循以下规范：
- **分层结构**：agents/ → tools/ → services/ → api/，单向依赖
- **Tool 统一接口**：每个 Tool 继承 BaseTool，实现 `execute()` 和 `get_schema()`
- **配置外部化**：所有可变参数走 config.py + 环境变量
- **Docker 编排**：本地开发和线上部署用同一套配置

### 场景二：写 Tool

Tool 标准模板：

```
from pydantic import BaseModel, Field
from typing import Dict, Any

class ToolInput(BaseModel):
    query: str = Field(description="查询关键词")

class SearchKnowledgeTool:
    """知识库检索工具"""
    name = "search_knowledge"
    description = "从知识库检索相关信息"

    def get_schema(self) -> Dict:
        return {
            "name": self.name,
            "description": self.description,
            "parameters": ToolInput.model_json_schema()
        }

    async def execute(self, params: Dict[str, Any]) -> str:
        data = ToolInput(**params)
        results = await self._search(data.query)
        return self._format(results)
```

**要求**：每个 Tool 必须有清晰的输入输出定义，返回结果格式化为 LLM 易读的文本。

### 场景三：调 Prompt

System Prompt 优化 4 层：

| 层 | 要明确的 | 典型问题 |
|----|----------|----------|
| **角色** | 你是谁、能做什么、不能做什么 | Agent 做了不该做的事 → 没限制边界 |
| **规则** | 决策规则、输出格式要求 | 输出格式乱 → 没给明确的输出模板 |
| **知识** | 背景信息、业务术语 | 答非所问 → 上下文不够 |
| **示例** | Few-shot 样例 | 不理解预期 → 没给例子 |

调整策略：
- **输出不稳定** → 加输出模板 + 约束枚举值
- **Tool 调用错误** → 在 Prompt 里明确"什么情况调什么 Tool"
- **拒绝回答/过度拒绝** → 检查安全限制是否过严
- **重复循环** → 加 Max Iterations + Early Stop 阈值

### 场景四：排故障

Agent 不走预期时，按这个顺序排查：

```
1. Prompt 问题？
   → 输出格式要求是否明确？边界是否清楚？

2. Tool 问题？
   → Tool 定义是否有歧义？Tool 执行报错了吗？

3. 模型问题？
   → 温度太高？模型能力不够？

4. 链路问题？
   → MCP/API 调通了没？Token 超限了没？
```

查看日志时重点关注：
- Tool 返回的内容是否被模型正确理解
- 模型是否调用了正确的 Tool
- 调用链中哪一步耗时最长

### 场景五：RAG 优化

| 问题 | 可能原因 | 方案 |
|------|----------|------|
| 检索不相关 | 分块太大/太小 | 调整分块（500-1000 tokens），增加 overlap |
| 重要信息没召回 | 检索方式单一 | Hybrid Search（关键字+向量）+ RRF 融合 |
| 排序不对 | 相似度不够准 | 加 Cross-Encoder 重排序 |
| 答案没引用原文 | Prompt 没要求 | 在 System Prompt 里要求引用原文段落 |

## 触发方式

当用户提到以下内容时，主动建议使用本 Skill，并询问是否要运行 `/agent-kit`：
- "帮我搭一个 Agent" / "搭个项目"
- "写一个 Tool" / "Agent 工具"
- "帮我调一下这个 Prompt"
- "Agent 不按预期跑" / "Agent 出问题了"
- "RAG 效果不好" / "检索不准确"

## 用法

敲命令主动使用：

```
/agent-kit 搭一个客服 Agent
/agent-kit 帮我写一个查询订单的 Tool
/agent-kit 分析这段日志
```

## 参考

- [LangChain Agent 文档](https://python.langchain.com/docs/modules/agents/)
- [LangGraph 文档](https://langchain-ai.github.io/langgraph/)
- [MCP 协议说明](https://modelcontextprotocol.io/)
- [Anthropic Tool Use 指南](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [Anthropic Prompt Engineering 指南](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)
