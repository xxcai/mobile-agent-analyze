# DroidRun 项目架构分析

## 一、项目概述

DroidRun 是一个 MIT 许可的框架，用于通过 LLM 代理控制 Android 和 iOS 设备，实现自然语言命令的移动端自动化。

- **Python 版本**：3.11–3.13（不支持 3.14）
- **包管理**：uv 或 pip
- **CLI 入口**：`droidrun` 命令

---

## 二、核心组件

### 1. Agent 框架 (Workflow)

| 组件 | 路径 | 功能 |
|------|------|------|
| **DroidAgent** | `droidrun/agent/droid/droid_agent.py` | 主协调器，基于 llama-index Workflow 实现，支持 reasoning 模式（Manager+Executor）和直接执行模式（CodeAct） |
| **ManagerAgent** | `droidrun/agent/manager/manager_agent.py` | 任务规划和推理，分析设备状态、创建计划、跟踪进度 |
| **ExecutorAgent** | `droidrun/agent/executor/executor_agent.py` | 动作执行，根据子目标选择并执行原子操作 |
| **CodeActAgent** | `droidrun/agent/codeact/codeact_agent.py` | 直接执行模式，生成和执行 Python 代码 |
| **ScripterAgent** | `droidrun/agent/scripter/scripter_agent.py` | 设备外计算，执行复杂计算任务 |
| **StructuredOutputAgent** | `droidrun/agent/oneflows/structured_output_agent.py` | 结构化数据提取 |

### 2. LLM 调用层

| 组件 | 路径 | 功能 |
|------|------|------|
| **llm_loader** | `droidrun/agent/utils/llm_loader.py` | 加载多个 LLM 实例（manager/executor/fast_agent/scripter 等） |
| **inference** | `droidrun/agent/utils/inference.py` | LLM 调用封装，包含重试、超时，流式输出逻辑 |
| **llm_picker** | `droidrun/agent/utils/llm_picker.py` | LLM 工厂，支持 OpenAI/Anthropic/Gemini/Ollama/DeepSeek/OpenRouter |

### 3. 事件驱动机制

| 组件 | 路径 | 功能 |
|------|------|------|
| **llama-index Workflow** | 外部依赖 | 基于 `Context`、`StartEvent`、`StopEvent`、`step` 装饰器实现工作流 |
| **common/events** | `droidrun/agent/common/events.py` | 通用事件：ScreenshotEvent、RecordUIStateEvent、ToolExecutionEvent |
| **droid/events** | `droidrun/agent/droid/events.py` | DroidAgent 专用事件流 |
| **manager/events** | `droidrun/agent/manager/events.py` | Manager 专用事件 |
| **executor/events** | `droidrun/agent/executor/events.py` | Executor 专用事件 |

### 4. 状态管理

| 组件 | 路径 | 功能 |
|------|------|------|
| **DroidAgentState** | `droidrun/agent/droid/state.py` | Pydantic 模型，跨 Agent 共享状态（instruction、plan、action_history、message_history 等） |
| **ActionContext** | `droidrun/agent/action_context.py` | 执行上下文，包含 driver、ui、shared_state、state_provider、credential_manager |
| **UIState** | `droidrun/tools/ui/state.py` | UI 状态快照（elements、formatted_text、focused_text、phone_state） |

### 5. 工具注册和执行

| 组件 | 路径 | 功能 |
|------|------|------|
| **ToolRegistry** | `droidrun/agent/tool_registry.py` | 工具注册表，管理原子操作（click、type、swipe 等），支持动态注册/禁用 |
| **ATOMIC_ACTION_SIGNATURES** | `droidrun/agent/utils/signatures.py` | 原子操作签名定义 |
| **actions** | `droidrun/agent/utils/actions.py` | 原子操作实现（click、type、swipe、open_app、remember、complete 等） |
| **ActionResult** | `droidrun/agent/action_result.py` | 操作结果封装 |

### 6. 设备驱动层

| 组件 | 路径 | 功能 |
|------|------|------|
| **DeviceDriver** | `droidrun/tools/driver/base.py` | 设备驱动基类，定义抽象接口 |
| **AndroidDriver** | `droidrun/tools/driver/android.py` | ADB + Portal 实现，封装 tap/swipe/input_text/start_app/screenshot 等 |
| **PortalClient** | `droidrun/tools/android/portal_client.py` | 与 Portal APK 通信（TCP/Content Provider） |
| **IOSDriver** | `droidrun/tools/driver/ios.py` | iOS 设备驱动 |

### 7. UI 状态提供者

| 组件 | 路径 | 功能 |
|------|------|------|
| **StateProvider** | `droidrun/tools/ui/provider.py` | UI 状态提供者基类 |
| **AndroidStateProvider** | `droidrun/tools/ui/provider.py` | 从 Driver 获取原始 UI 树，应用过滤器和格式化器 |
| **TreeFilter** | `droidrun/tools/filters/` | UI 树过滤器（ConciseFilter、DetailedFilter） |
| **TreeFormatter** | `droidrun/tools/formatters/` | UI 树格式化器，生成文本描述 |

---

## 三、组件依赖关系图

```
DroidAgent (Workflow)
├── ManagerAgent (LLM + ToolRegistry + ActionContext)
│   ├── LLM (via llm_loader)
│   ├── ActionContext
│   │   ├── AndroidDriver
│   │   │   └── PortalClient (与 Portal APK 通信)
│   │   ├── StateProvider
│   │   │   ├── TreeFilter
│   │   │   └── TreeFormatter
│   │   └── DroidAgentState
│   └── ToolRegistry
│       └── 原子操作 (click, type, swipe...)
├── ExecutorAgent (LLM + ToolRegistry + ActionContext)
│   └── 同上
├── CodeActAgent (LLM + ToolRegistry + ActionContext + SimpleCodeExecutor)
│   └── 代码执行器
└── TrajectoryWriter (异步持久化)
```

---

## 四、推理模式详解

### 两种模式对比

| 模式 | 配置 | 适用场景 |
|------|------|---------|
| **reasoning=True** | Manager/Executor 模式 | 复杂任务、多步骤规划、需要错误恢复 |
| **reasoning=False** | CodeAct/FastAgent 直接执行 | 简单任务、快速执行、确定性操作 |

### 何时使用推理模式

- **复杂任务**：需要多步骤规划和推理（如"帮我订一杯咖啡"）
- **需要规划**：任务可以分解为多个子目标
- **错误恢复**：需要在失败时重新规划策略

### 何时使用直接模式

- **简单任务**：单步或少量操作（如"点击这个按钮"）
- **速度优先**：跳过规划步骤，执行更快
- **代码生成**：需要直接生成 Python 代码控制设备

---

## 五、A11y 与截图

### 数据类型对比

| 数据类型 | 用途 | 获取方式 |
|---------|------|---------|
| **A11y Tree** | 理解 UI 结构、元素定位 | `driver.get_ui_tree()` → Portal 服务 |
| **Screenshot** | 视觉理解、验证界面渲染 | `driver.screenshot()` |

### Vision 模式

通过配置启用：
```yaml
agent:
  fast_agent:
    vision: true    # 启用视觉模式
```

### 独立性

**A11y 和截图是独立的**：
- 截图获取失败 → A11y 仍然可用
- 未开启无障碍服务 → A11Y 失败，截图可能正常
