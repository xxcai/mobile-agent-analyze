# nanobot 项目分析

## 1. 项目简介

nanobot 是一个超轻量级（约 4,000 行代码）的**个人 AI 助手框架**，支持多种聊天平台集成。它使用 LiteLLM 进行 LLM provider 抽象，并支持 MCP（Model Context Protocol）。

## 2. 项目技术栈

| 类别 | 技术 |
|------|------|
| **编程语言** | Python |
| **LLM 抽象层** | LiteLLM |
| **协议支持** | MCP (Model Context Protocol) |
| **配置管理** | Pydantic |
| **CLI 框架** | Typer |

**支持的聊天平台**: Telegram、Discord、WhatsApp、Feishu、QQ、DingTalk、Slack、Email、Matrix、Mochat

## 3. 部署与使用

```bash
# 安装
pip install -e .

# 初始化
nanobot onboard

# 启动 gateway（连接所有 channel）
nanobot gateway

# 与 agent 对话
nanobot agent -m "你好"
```

## 4. 文件结构与功能划分

```
nanobot/
├── agent/          # 核心 AI 逻辑
│   ├── loop.py     # Agent 循环
│   ├── context.py  # 提示词构建
│   ├── memory.py   # 持久化记忆
│   ├── skills.py   # Skills 加载器
│   └── tools/      # 内置工具
├── channels/       # 聊天平台集成
├── providers/      # LLM providers (LiteLLM)
├── bus/            # 消息队列
├── session/        # 会话管理
├── config/         # 配置 schema
├── cli/            # CLI 命令
├── skills/         # 内置 skills
├── cron/           # 定时任务
└── heartbeat/      # 周期性任务
```

## 5. 核心工作流

### 5.1 消息处理流程

```mermaid
flowchart LR
    subgraph Input
    A[用户消息] --> B[Channel 接收]
    B --> C[权限检查]
    end

    C -->|允许| D[构建 InboundMessage]
    D --> E[MessageBus 队列]

    subgraph Agent
    E --> F[AgentLoop 消费]
    F --> G[构建提示词]
    G --> H[调用 LLM]
    H --> I{返回内容?}
    end

    I -->|文本| J[提取回复]
    I -->|工具调用| K[执行工具]
    K --> H

    J --> L[保存会话]
    L --> M[构建 OutboundMessage]
    M --> N[ChannelManager 分发]
    N --> O[发送消息]
```

### 5.2 Gateway 启动流程

```mermaid
flowchart TD
    A[gateway 启动] --> B[加载配置]
    B --> C[创建 MessageBus]
    C --> D[创建 Provider]
    D --> E[创建 SessionManager]
    E --> F[创建 AgentLoop]
    F --> G[创建 ChannelManager]
    G --> H[初始化 Channels]
    H --> I[并发启动]
    I --> J[agent.run]
    I --> K[channels.start_all]
```

### 5.3 Agent 循环

```mermaid
flowchart TD
    A[接收消息] --> B[构建提示词]
    B --> C[LLM 调用]
    C --> D{返回类型?}
    D -->|文本| E[返回回复]
    D -->|tool_calls| F[执行工具]
    F --> C
```

## 6. 工具系统

### 6.1 工具架构

nanobot 使用 **ToolRegistry** 统一管理所有工具，位于 `nanobot/agent/tools/registry.py`。

```mermaid
flowchart TB
    subgraph ToolRegistry
    A[ToolRegistry] --> B[register]
    A --> C[execute]
    A --> D[get_definitions]
    end

    subgraph 工具类型
    E[内置工具] --> F[filesystem]
    E --> G[shell]
    E --> H[message]
    E --> I[web]
    E --> J[cron]
    E --> K[spawn]
    L[MCP工具] --> M[MCPToolWrapper]
    end
```

### 6.2 内置工具列表

| 工具名称 | 文件 | 功能描述 |
|----------|------|----------|
| **read_file** | filesystem.py | 读取文件内容 |
| **write_file** | filesystem.py | 写入文件内容 |
| **edit_file** | filesystem.py | 编辑文件（替换文本） |
| **list_dir** | filesystem.py | 列出目录内容 |
| **exec** | shell.py | 执行 Shell 命令 |
| **message** | message.py | 发送消息给用户 |
| **web_search** | web.py | Web 搜索（Brave API） |
| **web_fetch** | web.py | 获取网页内容（Readability） |
| **cron** | cron.py | 定时任务管理 |
| **spawn** | spawn.py | 创建后台子 agent |

### 6.3 工具注册流程

```mermaid
sequenceDiagram
    participant AgentLoop
    participant ToolRegistry
    participant LLM

    AgentLoop->>AgentLoop: __init__
    AgentLoop->>AgentLoop: _register_default_tools()
    AgentLoop->>ToolRegistry: register(ReadFileTool)
    AgentLoop->>ToolRegistry: register(WriteFileTool)
    AgentLoop->>ToolRegistry: register(ExecTool)
    AgentLoop->>ToolRegistry: register(WebSearchTool)
    AgentLoop->>ToolRegistry: register(WebFetchTool)
    AgentLoop->>ToolRegistry: register(MessageTool)
    AgentLoop->>ToolRegistry: register(CronTool)
    AgentLoop->>ToolRegistry: register(SpawnTool)

    Note over AgentLoop,LLM: 运行时动态注册 MCP 工具

    AgentLoop->>LLM: chat(tools=get_definitions())
    LLM-->>AgentLoop: tool_calls
    AgentLoop->>ToolRegistry: execute(tool_name, params)
    ToolRegistry-->>AgentLoop: result
```

### 6.4 工具执行流程

```mermaid
flowchart TD
    A[LLM 返回 tool_calls] --> B[遍历每个 tool_call]
    B --> C[ToolRegistry.execute]
    C --> D{工具存在?}
    D -->|否| E[返回错误]
    D -->|是| F[参数验证]
    F --> G{验证通过?}
    G -->|否| H[返回错误]
    G -->|是| I[Tool.execute]
    I --> J[返回结果]
    J --> K[继续 LLM 循环]
```

### 6.5 MCP 工具集成

nanobot 支持通过 MCP（Model Context Protocol）扩展工具：

1. 在配置中定义 MCP 服务器
2. 启动时连接 MCP 服务器
3. MCP 服务器的工具被包装为 `MCPToolWrapper`
4. 注册到 ToolRegistry（工具名前缀为 `mcp_{server_name}_{tool_name}`）

### 6.6 工具安全机制

- **exec 工具**: 内置危险命令拦截（`rm -rf`, `fork bomb` 等）
- **文件系统工具**: 支持限制在 workspace 目录内
- **参数验证**: 基于 JSON Schema 的参数校验

## 7. Skills 系统

### 7.1 Skills 架构

Skills 是** Markdown 文件（SKILL.md）**，用于扩展 agent 的能力，通过 `SkillsLoader` 加载。

```mermaid
flowchart TB
    subgraph SkillsLoader
    A[SkillsLoader] --> B[list_skills]
    A --> C[load_skill]
    A --> D[build_skills_summary]
    end

    subgraph Skill 来源
    E[workspace/skills/] --> F[用户自定义]
    G[nanobot/skills/] --> H[内置 Skills]
    end
```

### 7.2 内置 Skills

| Skill | 描述 |
|-------|------|
| github | 使用 gh CLI 与 GitHub 交互 |
| weather | 查询天气信息 |
| summarize | 文本摘要 |
| tmux | tmux 会话管理 |
| cron | 定时任务管理 |
| memory | 长期记忆管理 |
| skill-creator | 创建新 skill |
| clawhub | 远程 Claw 会话 |

### 7.3 Skills 触发方式

```mermaid
flowchart TD
    A[构建 System Prompt] --> B[获取 always=true 的 skills]
    B --> C{有 always skills?}
    C -->|是| D[加载 skill 内容到上下文中]
    C -->|否| E[生成 skills 摘要]
    D --> F[返回完整 System Prompt]
    E --> F
    F --> G[发送给 LLM]
    G --> H{LLM 需要使用 skill?}
    H -->|是| I[用 read_file 读取 SKILL.md]
    H -->|否| J[正常对话]
```

**两种触发模式**：
1. **自动加载**: frontmatter 中标记 `always: true` 的 skill 会自动加载到每次对话中
2. **按需读取**: 其他 skills 会在 system prompt 中列出摘要，agent 可自行用 `read_file` 读取具体内容

### 7.4 用户自定义 Skill

用户可以在 workspace 目录下创建自定义 skill：

```
~/.nanobot/workspace/skills/my-skill/SKILL.md
```

**SKILL.md 格式**：

```yaml
---
name: my-skill
description: "技能描述"
metadata: {"nanobot":{"always": false, "requires":{"bins":["命令"]}}}
---

# My Skill

使用说明...
```

**配置选项**：
- `always`: 是否自动加载（默认 false）
- `requires.bins`: 依赖的 CLI 命令
- `requires.env`: 依赖的环境变量
- `install`: 自动安装说明

---

项目通过 MessageBus 解耦消息的生产者（channels）和消费者（agent），实现简洁的架构分离。
