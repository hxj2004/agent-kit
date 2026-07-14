# agent-kit 🛠

**AI Agent 开发辅助套件——搭项目骨架、写 Tool、调 Prompt、排故障、优化 RAG。**

做 AI Agent 开发时不用每次从零开始，一个命令搞定项目初始化、Tool 编写、问题排查。

## 功能

| 命令 | 说明 |
|------|------|
| `/agent-kit 搭一个 XX Agent 项目` | 生成完整项目骨架代码 |
| `/agent-kit 写一个 XX Tool` | 生成 Tool Calling 工具定义 |
| `/agent-kit 优化这个 Prompt` | 帮你改 System Prompt，让输出更稳定 |
| `/agent-kit 分析这段日志` | 排查 Agent 不按预期跑的原因 |
| `/agent-kit RAG 效果不好` | 给你检索优化方案 |

## 安装

```bash
# 克隆到本地
git clone https://github.com/<你的用户名>/agent-kit.git

# 创建软链接到 Claude Skills 目录
# macOS / Linux
ln -s "$(pwd)/agent-kit" ~/.claude/skills/agent-kit

# Windows（管理员 PowerShell）
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\agent-kit" -Target "$pwd\agent-kit"
```

## 使用示例

### 方式一：主动敲命令

```
/agent-kit 搭一个客服 Agent，需要查询订单和转人工功能
/agent-kit 写一个查询订单的 Tool
/agent-kit 优化这个 System Prompt
/agent-kit 分析这段 Agent 日志
```

### 方式二：聊天时自动触发

当你提到以下内容时，Claude 会主动建议使用本 Skill：
- "帮我搭一个 Agent"
- "写一个 Tool"
- "Agent 出问题了" / "不按预期跑"
- "RAG 效果不好"
- "帮我调一下 Prompt"

> ⚠️ 注意：Skill 安装后不会自动运行。Claude 检测到相关话题时会建议你使用，但需要你确认才会执行完整流程。

### 搭项目

```
/agent-kit 搭一个客服 Agent，需要查询订单和转人工功能
```

生成结构：

```
my-agent/
├── app/
│   ├── main.py
│   ├── config.py
│   ├── agents/
│   │   ├── base_agent.py
│   │   └── customer_agent.py
│   ├── tools/
│   │   └── tools_list.py
│   ├── rag/
│   │   ├── retriever.py
│   │   └── knowledge_base.py
│   └── api/
│       └── routes.py
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

### 写 Tool

```
/agent-kit 写一个查询订单的 Tool，根据订单号查物流状态
```

### 调 Prompt

```
/agent-kit 优化这个 System Prompt，Agent 总是调用错 Tool
```

### 排故障

```
/agent-kit 分析这段 Agent 日志，看看为什么没有调用 Tool
```

## 排查思路速查

Agent 出问题时按这个顺序查：

```
Prompt 问题？ → Tool 定义问题？ → 模型能力问题？ → 链路/网络问题？
```

| 现象 | 常见原因 | 解决方向 |
|------|----------|----------|
| 不调用 Tool | Prompt 没说明什么时候调 | 加明确的调用条件 |
| 调错 Tool | Tool 描述有歧义 | 简化 description |
| 重复循环 | 没有终止条件 | 加 Max Iterations |
| 输出格式乱 | 没给输出模板 | 加 Few-shot 示例 |
| RAG 不相关 | 分块策略不对 | 调整 chunk size + overlap |

## 文件结构

```
agent-kit/
├── README.md        # 本文件
├── SKILL.md         # Skill 核心逻辑
├── templates/       # 代码模板（后续扩展）
└── references/      # 参考文档（后续扩展）
```

## 许可

MIT
