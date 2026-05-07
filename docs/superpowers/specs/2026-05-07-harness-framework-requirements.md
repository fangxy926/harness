# Harness Agent Runtime 框架 — v1 MVP 需求清单

**版本**：v0.2（MVP 精简版）
**日期**：2026-05-07
**状态**：v1 需求确认阶段

---

## 1. 项目定位

**Harness 是 Skill 与 Agent 的运行时（Runtime）** —— 一个可嵌入到任意 Python 进程的 agent 执行引擎。

类比：
- JVM 是 Java 程序的 runtime
- Python interpreter 是 Python 代码的 runtime
- **Harness 是 Skill/Agent 的 runtime**

工程师写 skill（markdown 知识）和 agent 配置（YAML 装配），Runtime 负责把它们加载、解析、执行成一个会与 LLM 和 MCP 工具互动的智能体。

应用方（基于 runtime 构建产品的人）通过 SDK 把 runtime 嵌入到自己的产品里（Web 平台、API 服务、IM bot、CLI 工具、批处理 worker、Notebook 等）。**Runtime 本身不规定应用形态**。

```
        应用层（基于 runtime 构建的产品）
   ┌──────────────────────────────────────────┐
   │ Web UI │ HTTP API │ IM Bot │ CLI │ ...   │
   └──────────────────────────────────────────┘
                    ▼ 通过 SDK 嵌入
   ┌──────────────────────────────────────────┐
   │            Harness Runtime               │
   │  Skill 系统 / Agent 装配 / 执行内核       │
   │  LLM 适配 / MCP 集成 / 观测              │
   └──────────────────────────────────────────┘
                    ▼ 加载与执行
   ┌──────────────────────────────────────────┐
   │  工程师产出：Skill (md) + Agent (yaml)   │
   └──────────────────────────────────────────┘
```

---

## 2. 核心抽象

| 抽象 | 谁产出 | 形态 | 内容 |
|---|---|---|---|
| **Skill** | 工程师 | markdown + frontmatter | 业务流程/知识，不含代码，frontmatter 声明依赖的 MCP server |
| **Agent** | 工程师 | 轻量配置（YAML） | 系统提示词 + skill 列表 + LLM 配置 |
| **MCP Server** | 工程师 / 平台运维 | 独立进程或服务 | 提供具体工具能力 |
| **Runtime** | 框架本身 | Python 对象/进程内组件 | 加载 skill/agent，调度 agent 循环执行 |

---

## 3. v1 核心能力需求

### 3.0 Runtime 核心

- **R-1** 可嵌入：runtime 是一个 Python 对象 / 进程内组件，可被嵌入任意 Python 程序，不强制 HTTP 服务形态
- **R-2** 生命周期管理：
  - 启动：加载 skill 库、加载 agent 注册表、连接 MCP server pool
  - 关闭：优雅关闭进行中任务、释放资源、清理 MCP 连接
- **R-3** 执行调度（三种范式共存）：
  - 同步：`runtime.execute(agent, message, session)` → 等待完整结果
  - 流式：`runtime.stream(...)` → 实时事件迭代器
  - 异步任务：`runtime.submit(...)` → task handle，后续查询/取消
- **R-4** 会话状态管理：维护单会话内的对话上下文与执行状态
- **R-5** 标准化事件流：runtime 内部所有关键动作（agent loop step、tool call、token chunk）通过统一事件流暴露给观测和应用层
- **R-6** 基础并发控制：限制单 runtime 内并发任务数，防止资源耗尽

### 3.1 Skill 系统

- **F-1** 从指定目录加载 markdown skill
- **F-2** 解析 frontmatter（name、description、依赖的 MCP server 等）
- **F-3** 加载时校验配置合法性
- **F-4** 按 agent 装配的 skill 列表注入 prompt

### 3.2 Agent 装配

- **F-5** 一个 agent 声明多个 skill（多对多复用）
- **F-6** Agent 注册表：应用层可枚举所有已注册 agent
- **F-7** 每个 agent 暴露元数据（display_name、description）给应用层

### 3.3 Agent 执行内核

- **F-8** 标准 agent 循环：模型 → 工具调用 → 结果 → 模型 → ... → 终止
- **F-9** 工具调用兼容：处理不同模型的 tool call 格式差异

### 3.4 LLM 后端

- **F-10** 支持商业 API（OpenAI、Anthropic、国内大厂等）
- **F-11** 支持自部署模型（vLLM、Ollama 等）
- **F-12** 统一接口抽象，避免供应商锁定
- **F-13** 每个 agent 可配置自己的模型/后端

### 3.5 MCP 集成

- **F-14** 原生 MCP 客户端
- **F-15** 支持 stdio 和 HTTP 两种 server 形态
- **F-16** 按需连接：依据 agent 加载的 skill 动态连接需要的 MCP server
- **F-17** 全局 MCP server 注册表

### 3.6 会话上下文

- **F-18** 同一会话内消息累积进上下文窗口；会话结束/超时即清空
- **F-19** 上下文窗口超限时进行裁剪或摘要

### 3.7 观测能力

- **O-1** 框架产生标准化 trace 数据（输入、思考、tool call、结果、耗时、token、上下文快照）
- **O-2** Trace 中标记每次调用的来源 skill（调用归因）
- **O-3** 至少对接一种开源观测产品（默认建议 LangFuse），不自研后台
- **O-4** 应用层可订阅 trace 事件流，用于自建监控

### 3.8 工程师本地开发体验

- **F-20** 本地 CLI 即可起 agent 调试
- **F-21** 本地调试时实时打印完整 trace
- **F-22** 配置校验工具（skill / agent / MCP 语法）

### 3.9 暴露给应用层的 SDK

- **F-23** Python SDK：应用方 import 后即可创建 runtime
- **F-24** 同步 / 流式 / 异步三种执行 API
- **F-25** Agent 列举 API
- **F-26** 文档与示例齐全，新应用方 1 天能跑通最小集成

---

## 4. 非功能需求

- **N-1** 主语言 Python（吃满 LLM/MCP 生态）
- **N-2** SDK 友好：应用方代码量最小化
- **N-3** 可嵌入：框架本身不强制 HTTP 服务、不强制 Web UI——这些是应用方的事
- **N-4** 可扩展：加新 LLM、新 MCP transport 不需要改核心

---

## 5. v1 参考应用

每个参考应用都是**"如何 host 一个 harness runtime"**的样例：

- **参考应用 1（HTTP API）**：FastAPI 进程内嵌入 runtime，把同步/流式/异步 API 翻译成 HTTP 接口
- **参考应用 2（CLI）**：CLI 进程内嵌入 runtime，REPL 形态调用 `runtime.stream`，工程师本地调试用

⚠️ **边界说明**：之前讨论的"公司内部业务 agent 平台"本质上是基于参考应用 1 拼装的一个产品。它不是框架的需求。

---

## 6. v1 明确不做（避免范围蔓延）

以下需求**不在 v1 范围**，仅作为后续演进备忘：

- 用户级长期记忆（跨会话）
- 工作流持久化（长任务挂起恢复）
- 多 runtime 实例 / 多租户隔离
- 沙箱隔离强化（agent 之间互不影响、tool 错误不污染其他任务）
- 热更新（修改 skill/agent 后 runtime 内重载，v1 重启进程即可）
- 资源池统一管控（LLM / MCP 连接池高级调度，v1 仅基础并发限制）
- 评估集（Evals）/ 用户反馈回路
- 用户身份/权限模型 / 鉴权（由应用层处理）
- GitOps 流水线 / Web UI 参考应用

---

## 7. 待后续设计阶段决定

实现层面的选型留待"设计阶段"，包括但不限于：

- 引擎库选型：基于 OpenHarness / Hermes Agent / OpenClaw 改造，还是基于 Pydantic AI / LangGraph 自研壳
- LLM 抽象层选型：自封装 vs LiteLLM vs OpenAI 协议兼容
- 观测产品选型：LangFuse / Phoenix / 自建 OTel
- 异步任务的具体实现机制（runtime 内置 vs 应用层解决）

---

## 8. 修订记录

| 版本 | 日期 | 变更 |
|---|---|---|
| v0.1 | 2026-05-07 | 初稿，基于 11 轮需求澄清问答 |
| v0.2 | 2026-05-07 | MVP 精简：删除所有 v2 项；将"待评估""分级声明"等冗余条目移除；R-9/R-10/F-19/F-20/F-21 等并入"v1 不做"；F-25 热更新降级；R-7 多实例下沉；条目重新编号 |
