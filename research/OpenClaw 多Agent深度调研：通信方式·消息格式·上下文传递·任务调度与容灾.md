# 📄 OpenClaw 多 Agent 深度调研：通信方式 · 消息格式 · 上下文传递 · 任务调度与容灾

> **调研基准版本**：OpenClaw 2026-04-05 (Video Native Support Release)
>
> **调研方法**：直接阅读 OpenClaw 开源仓库核心模块源码 (`src/routing`, `src/gateway`, `src/agents`, `src/tasks`, `src/context-engine`, `src/channels`, `src/sessions`)
>

---

## 一、四大核心维度深度拆解

当我们从源码层面审视一个多 Agent 协作系统时，面对的并非单一的"消息传递"问题，而是一组环环相扣的工程挑战。本文选取以下四个维度进行逐层递进的深度拆解，其选取逻辑遵循**一条消息从诞生到落地的完整生命线**：

| 维度 | 核心问题 | 一句话概括 |
|---|---|---|
| **维度 1：通信方式** | 消息怎么找到正确的 Agent？ | 8 层 Binding 零 Token 路由 + `sessions_spawn` 子任务下发（默认：进程内；ACP 路径：跨进程远程） |
| **维度 2：消息格式** | Agent 之间说的是什么"语言"？ | Schema-Driven 强类型 JSON 契约 + 生命周期事件流 |
| **维度 3：上下文传递** | 每个 Agent 看到多少信息？ | Context Engine 可插拔引擎 + 物理级沙箱隔离 |
| **维度 4：任务调度与容灾** | 任务崩了怎么办？谁还活着？ | 三层状态机 + SQLite 持久化 + 局部断点续传 |

这四个维度从外到内、从"通路"到"内容"到"记忆"再到"容灾"，恰好覆盖了一条 AIGC 视频自动化流水线在工业级投产中必须回答的全部核心架构问题。

---

## 二、业务场景定义与端到端架构流转

### 2.1 用户路径

编导在企微/Slack 中输入一段 1000 字的故事大纲，附带一句指令 `/make_film`。

### 2.2 前置条件：业务 Agent 预配置

在阅读后续架构图前需要明确：图中的「导演 Agent」、「视频 Agent」与「音效 Agent」并**不是硬编码写死在 OpenClaw 源码中**的特化组件，而是业务侧预先定义的实例。这是 OpenClaw 作为“底层数字员工操作系统”的核心解耦设计：

- **底层框架能力 (Framework) Built-in**：OpenClaw 提供调度核心（路由引擎、`sessions_spawn` 管控、SQLite 状态持久化）以及标准化工具箱（如 `video-generate-tool` 包含了对 Sora / Nadou Pro 视频生成下层 API 的封装）。
- **业务 Agent 实例 (Instance) Pre-configured**：
  - **`agentId: "director"` (导演)**：被配置了分镜拆解的认知 Prompt，且通过白名单被授予了跨 Agent 派发任务的系统权限。
  - **`agentId: "video-gen"` (视频生成)**：一个被挂载了前述底层 `video-generate-tool` 能力的执行节点。

正是底层的纯粹性与业务层的高度可配置性，共同支撑起了接下来的高度自治运转。
但从工程实现看，`sessions_spawn` 在 OpenClaw 中有两条可切换的执行路径：默认 `runtime="subagent"`（同 Gateway 进程内调度）与 `runtime="acp"`（独立子进程，可选远端 Gateway）。这两条路径在**进程边界、故障域、链路时延**上的差异足够大，如果只画一张图会把关键语义混在一起，因此 2.3 节按 runtime 分成两张核心流程图。

#### OpenClaw 里如何把上述「实例」落到配置

业务上的「导演 / 视频 / 音效」在工程上由 **`openclaw.json`（默认 `~/.openclaw/openclaw.json`）+ 工作区文件 + 路由绑定** 拼出来，而不是改 OpenClaw 源码：

1. **`agents.list`**：为每个逻辑 Agent 声明一条记录，至少包含 **`id`**（即路由与 `sessions_spawn` 里使用的 `agentId`，例如 `director`、`video-gen`）。还可配置 **`name`**、**`workspace`**、**`agentDir`**、**`model`**、**`tools`**、**`skills`**、**`subagents.allowAgents`**（父 Agent 允许把子任务派发到哪些 `agentId`）等。类型与字段语义见仓库 `src/config/types.agents.ts`（`AgentConfig`）。
2. **`agents.defaults`**：所有 Agent 共用的默认值（默认 workspace、模型、沙箱、技能等）。与运行时工作区契约、首回合注入的 `AGENTS.md` / `SOUL.md` 等说明见 `docs/concepts/agent.md`。
3. **CLI（多 Agent 时常用）**：`openclaw agents list`、`openclaw agents add <name> --workspace <dir>`、`openclaw agents bind --agent <id> --bind <channel[:accountId]>` 等，用于增删 Agent 与把渠道流量钉到指定 `id`。完整子命令与绑定语义见 `docs/cli/agents.md`。
4. **工作区内的「人设 / 流程」**：在对应 **`workspace`** 目录下维护 `AGENTS.md`、`SOUL.md`、`TOOLS.md` 等，由 Gateway 在会话中注入上下文；**「会拆镜的导演」与「只负责渲染的视频工位」** 的差异主要来自不同 workspace 的文案与工具策略，再配合 `agents.list[].tools` / `skills` 做能力白名单。
5. **`sessions_spawn` 与配置的关系**：每次派发时的目标由参数里的 **`agentId`** 指定；父会话能否派发到该 id，受 **`subagents.allowAgents`** 等安全字段约束（见 `src/config/types.agents.ts` 中 `subagents`）。

配置修改可直接编辑 JSON，或使用 **`openclaw config set …`** 写入对应键（与运维文档中远程改配方式一致）。

### 2.3 核心流转过程

为方便阅读，先给一个对照视角：
- **图一（subagent）**：关注“最低链路开销”的默认落地方式，突出进程内调度与快速回传。
- **图二（acp）**：关注“进程隔离 + 跨机分布式”扩展方式，新增 `AcpClient/AcpServer/AcpGatewayAgent` 与远端 Gateway 路径。

`sessions_spawn` 支持两种 `runtime`，进程边界完全不同，下面分别展开。

#### 图一：默认路径（`runtime="subagent"`）— 所有参与者共享同一 Gateway 进程

```mermaid
%%{init: {'themeVariables': {'fontSize': '16px', 'edgeLabelBackground': '#fff'}, 'flowchart': {'nodeSpacing': 30, 'rankSpacing': 60}}}%%
flowchart LR
    subgraph GWP["Gateway 单进程（导演 Agent + 子 Agent 均在此进程内）"]
        A["👤 编导发送消息"] --> B["🔀 Gateway 路由引擎<br/>8 层 Binding 匹配"]
        B --> C["🎬 导演 Agent<br/>自主推理·剧本拆解"]
        C -->|"同一轮 tool_use<br/>发出多个 sessions_spawn"| D["⚙️ Gateway 控制面<br/>安全管控 + 会话创建"]
        D --> E1["🎥 视频 Agent #1<br/>分镜 1~3"]
        D --> E2["🎥 视频 Agent #2<br/>分镜 4~6"]
        D --> E3["🎵 音效配乐 Agent<br/>BGM + SFX"]
        D --> E4["🎥 视频 Agent #3<br/>分镜 7~10"]
    end
    E1 & E2 & E3 & E4 -->|"frozenResultText 自动推送"| F["🎬 导演 Agent<br/>汇总全部结果"]
    F --> G["📤 推送最终成片<br/>给编导"]

    style A fill:#3498db,color:white
    style B fill:#e67e22,color:white
    style C fill:#2ecc71,color:white
    style D fill:#e67e22,color:white
    style E1 fill:#9b59b6,color:white
    style E2 fill:#9b59b6,color:white
    style E3 fill:#1abc9c,color:white
    style E4 fill:#9b59b6,color:white
    style F fill:#2ecc71,color:white
    style G fill:#3498db,color:white
```

> **默认路径特点**：调度路径为 `spawnSubagentDirect → callSubagentGateway`，全程进程内完成，延迟最低；代价是 **Gateway 崩溃时导演 Agent 与所有子 Agent 一并终止**。

#### 图二：ACP 路径（`runtime="acp"`）— 独立子进程 + 可选远端 Gateway

```mermaid
%%{init: {'themeVariables': {'fontSize': '16px', 'edgeLabelBackground': '#fff'}, 'flowchart': {'nodeSpacing': 40, 'rankSpacing': 70}}}%%
flowchart LR
    subgraph LOCAL["本地 Gateway 进程"]
        A2["👤 编导发送消息"] --> B2["🔀 路由引擎"]
        B2 --> C2["🎬 导演 Agent<br/>自主推理·剧本拆解"]
        C2 -->|"sessions_spawn<br/>runtime='acp'"| D2["⚙️ Gateway 控制面"]
        D2 --> ACPC["🔌 AcpClient<br/>Gateway 侧"]
    end

    subgraph ACPPROC["独立 OS 子进程（Gateway 崩溃后仍可存活）"]
        ACPS["🔧 AcpServer<br/>+ AcpGatewayAgent<br/>stdio ↔ WebSocket 桥接"]
    end

    subgraph REMOTE["远端 Gateway 进程（可选·跨机分布式）"]
        RGW["⚙️ Remote Gateway<br/>控制面"]
        RGW --> F1["🎥 子 Agent #1<br/>分镜 1~3"]
        RGW --> F2["🎥 子 Agent #2<br/>分镜 4~6"]
        RGW --> F3["🎵 子 Agent #3<br/>BGM + SFX"]
    end

    ACPC -->|"NDJSON over stdio"| ACPS
    ACPS -->|"WebSocket wss://"| RGW
    F1 & F2 & F3 -->|"frozenResultText"| RGW
    RGW -->|"via WebSocket"| ACPS
    ACPS -->|"via stdio"| ACPC
    ACPC -->|"结果注入父 Agent"| C2
    C2 --> OUT2["📤 推送最终成片<br/>给编导"]

    style A2 fill:#3498db,color:white
    style B2 fill:#e67e22,color:white
    style C2 fill:#2ecc71,color:white
    style D2 fill:#e67e22,color:white
    style ACPC fill:#f39c12,color:white
    style ACPS fill:#d35400,color:white
    style RGW fill:#e67e22,color:white
    style F1 fill:#9b59b6,color:white
    style F2 fill:#9b59b6,color:white
    style F3 fill:#1abc9c,color:white
    style OUT2 fill:#3498db,color:white
```

> **ACP 路径特点**：`AcpClient`（本地 Gateway 侧）通过 **NDJSON over stdio** 与独立子进程 `AcpServer` 通信；`AcpServer` 内置 `AcpGatewayAgent`，可进一步通过 **WebSocket（`wss://`）** 连接远端 Gateway，将子 Agent 的实际执行卸载到另一台机器。本地 Gateway 崩溃后，独立子进程不受影响（但 stdio 通道断裂需外部守护恢复）。适合跨机分布式或需要进程隔离的场景，详见 §3.4.1。

> 💡 **概念解析：什么是 `sessions_spawn`？**
> `sessions_spawn` 是 OpenClaw 提供给 Agent 的**内置核心层级工具（Tool）**，充当了 Agent 间"子任务分发"的 RPC 调度机制。"并行"并非框架自动编排的，而是导演 Agent **自主推理**后决定在同一轮回复中发出**多个 `sessions_spawn` tool_use 调用**，Gateway 分别执行——Agent 是自主决策者，Gateway 是忠实执行者。
> - **发起**：父 Agent 在推理时主动调用该工具下发任务（`task`）。
> - **中继**：Gateway 拦截此 tool_use，完成安全校验（层级深度、沙箱限制等）后生成专属的 `childSessionKey`。默认路径在进程内直接创建子 Agent；ACP 路径通过 `AcpClient` 转发给独立子进程 `AcpServer`，可进一步路由到远端 Gateway。
> - **闭环**：目标子 Agent 异步执行完毕后，系统将结果以 `frozenResultText` 的形式**自动推送（Push）**回父 Agent，无需父 Agent 轮询（Poll）等待。

### 2.4 场景痛点

- **极高的 API 算力成本**: 单次视频生成 API 调用可能消耗数十美元的计算资源
- **长达数小时的异步渲染**: 子 Agent 的 `runTimeoutSeconds` 配置可达 600 秒甚至更长
- **多 Agent 之间的 prompt 传递极易走样**: 自然语言逐层传递导致信息衰减（详见维度 2）
- **局部失败的连锁反应**: 10 个分镜中某一个渲染失败不应拖垮整条流水线（详见维度 4）

### 2.5 端到端时序流转图

```mermaid
sequenceDiagram
    autonumber
    actor User as 编导 (Slack/企微)
    
    box rgba(41,128,185,0.15) Gateway Process [OpenClaw Gateway · 独立 OS 进程]
        participant Router as Routing Engine<br/>(8 层 Binding 优先级)
        participant GW as Gateway 控制面<br/>(会话管理 + 状态持久化)<br/>默认路径: 子Agent同进程<br/>ACP路径: 崩溃不影响子进程
    end
    
    box rgba(46,204,113,0.15) 导演Agent [默认与Gateway同进程 · ACP路径时独立]
        participant Director as 导演 Agent<br/>(默认: Gateway进程内会话调度<br/>ACP: 独立OS进程·可远程)
    end
    
    box rgba(155,89,182,0.15) 子Agent [默认与Gateway同进程 · ACP路径时独立进程]
        participant VideoA as 视频生成 Agent<br/>(默认: Gateway进程内<br/>ACP: 独立进程·NDJSON over stdio)
    end

    User->>Router: 发送 "/make_film [1000字故事.txt]"
    
    Note over Router: 【维度1: 通信方式】<br/>零 Token Binding 规则命中<br/>8 层优先级: binding.peer → ... → default
    Router->>GW: 路由结果: agentId="director"<br/>matchedBy="binding.peer"
    GW->>GW: 分配 SessionKey<br/>agent:director:slack:channel:c0123film
    
    rect rgb(255, 243, 205)
        Note over GW, Director: 【维度3: 上下文传递】 Context Engine 按 tokenBudget 组装
        GW->>Director: 通过 method:"agent" 帧<br/>将故事文本挂载到 Director 上下文
        Director->>Director: LLM 推理: 分析故事结构,<br/>规划 10 个分镜的 Prompt
    end
    
    Note over Director: 【关键】Agent 自主决策:<br/>在同一轮 tool_use 中<br/>发出多个 sessions_spawn 调用

    loop 导演进程内 sessions_spawn 执行 (spawnSubagentDirect)
        Director->>Director: 安全管控: 深度/并发/权限/沙箱<br/>生成 childSessionKey<br/>agent:video-gen:subagent:{uuid}
        Director->>GW: sessions.patch (子会话元数据)
        Director->>GW: method:"agent" (启动子运行, deliver/lane 等)
        Director->>Director: registerSubagentRun<br/>SubagentRunRecord → runs.json<br/>TaskRecord 状态 → SQLite
        GW->>VideoA: 子 Agent 运行帧<br/>携带裁剪后的单分镜 Prompt
        Note over Director: tool_result 返回 LLM:<br/>{status:"accepted", childSessionKey, runId}
    end
    
    Note over VideoA: 【进程架构特性（取决于 runtime）】<br/>默认路径(subagent): 子Agent与Gateway同进程<br/>Gateway崩溃则一起挂<br/>ACP路径: 独立OS进程, Gateway崩溃后可继续运行<br/>但通道断裂需外部守护恢复
    
    par 10 个视频 Agent 并行渲染
        VideoA--)VideoA: 调用 Sora API 渲染 (耗时 5-10 分钟)
        Note over Director, GW: 【维度4: 状态持久化】<br/>SubagentRunRecord（runs.json）<br/>TaskRecord / progress（SQLite）<br/>单次 spawn 以 SubagentRun 为主,<br/>TaskFlow 为多步流程编排另层概念
    end
    
    alt 全部渲染成功
        VideoA->>GW: lifecycle stream: phase="end"<br/>(与 assistant 的 stopReason 如 end_turn 无关)
        GW->>GW: completeSubagentRun +<br/>freezeRunResultAtCompletion (frozenResultText, ~100KB 上限)
        GW->>Director: runSubagentAnnounceFlow:<br/>task_completion 内部事件 + gateway.agent 注入父会话<br/>(若有未决子孙 run 可能 defer)
        Note over Director: 汇总所有子 Agent 结果
        Director->>GW: 返回最终合成结果给用户
        GW->>User: 推送最终制作成果
    else 某分镜渲染失败 (如 API 熔断)
        VideoA--xGW: lifecycle stream: phase="error"
        GW->>GW: SubagentRunRecord/TaskRecord 标记失败<br/>仅该分镜失败, 其他分镜不受影响
        GW->>Director: announce / 父会话跟进 (失败信息)
        Director->>GW: 自主决策: sessions_spawn<br/>重新发起失败分镜的渲染
    else Gateway 进程崩溃（容灾场景 - 架构设计目标）
        Note over GW: ❌ Gateway 进程 OOM/SIGKILL
        VideoA--)VideoA: ACP路径: 子进程技术上独立于Gateway<br/>默认路径: 同进程, 一起终止
        Note over GW: ⚠️ 原生限制: 由于 Socket/RPC 通道断裂<br/>及 pairing 缓存失效，实际难以平滑接管
        Note over Director, GW: 🔄 恢复需依赖已落盘的<br/>SubagentRunRecord / TaskRecord 等元数据<br/>（多步任务流另有 TaskFlowRecord.stateJson）<br/>人工介入或外部守护进程重试
    end
```

#### 时序图导读（每一步在干什么）

**适用范围**：下表按图中**主箭头**解读，对应 **`runtime="subagent"`（默认）**：`loop` 内为 `spawnSubagentDirect` → `callSubagentGateway` → 同 Gateway 进程内调度。图中参与者框与 `Note` 里已用「默认 / ACP」对照进程边界；若使用 **`runtime="acp"`**（独立子进程、可选远端 Gateway、NDJSON over stdio + WebSocket），**不逐条套用本编号**，完整链路见 **§3.4.1**。

下面按**图中从上到下的箭头顺序**说明。主路径：**第 1～11 步**到 `par` 内第一条箭头；**不少预览里 `par` 内的 `Note` 不占 `autonumber`**，因此 **`alt`「全部渲染成功」首条箭头（lifecycle）会显示为第 12 步**（与你截图一致）。成功分支接续 **第 13～17 步**，失败分支 **第 18～21 步**；**网关崩溃**见 §五 分支③。若你的预览给 `Note` 也占号，整体可能顺延 1 号，以**箭头先后**为准即可。

**一、消息进门：编导 → 路由 → 网关**

| 顺序 | 图上画了什么 | 白话说明 |
|------|----------------|----------|
| 1 | 编导发给路由 | 用户在 Slack/企微里发出指令和故事，相当于「工单进系统」。 |
| 2 | 路由把结果交给 Gateway | 路由引擎按绑定规则想好：**这条消息该找哪个 Agent**（这里是导演），并带上 `matchedBy` 方便排查「为什么选中了它」。 |
| 3 | Gateway 自己分配 SessionKey | 给这次对话**起一个会话钥匙**（长串 `agent:…`），后面所有轮次、子任务都挂在这把钥匙下，避免串台。 |

**二、导演接单、装上下文、想方案**

| 顺序 | 图上画了什么 | 白话说明 |
|------|----------------|----------|
| 4 | Gateway → 导演：`agent` 帧 | 把用户原文（故事 + `/make_film` 等）**送进导演这一轮运行**；具体字段见 §4.1.1。 |
| 5 | 导演自己推理 | 导演读上下文，用模型**拆剧本、想分镜、写各段的视频提示词**——这一步是「大脑在想」，还不一定开子任务。 |

**三、拆成多个子任务：`loop` 里的一次 `sessions_spawn`（会重复多轮，例如 10 个分镜）**

| 顺序 | 图上画了什么 | 白话说明 |
|------|----------------|----------|
| 6 | 导演自己：校验 + 生成子会话 key | 每派一个活，先**数清楚层级、别超并发、权限够不够**，再给这个子任务**发一张新「工牌号」**（`childSessionKey`）。「**子会话解释**详见表下补充」 |
| 7 | 导演 → Gateway：`sessions.patch` | 把子会话的**档案信息**写给网关存起来（谁是谁的子任务）。 |
| 8 | 导演 → Gateway：`method:"agent"` | **导演侧发起**（`sessions_spawn` 工具链里 `callSubagentGateway`），**Gateway 控制面接单并调度**子会话的这一轮 run（派活给子视频工位）；不是 Gateway 无请求自启，也不是完全不经 Gateway。 |
| 9 | 导演自己：登记入库 | **记账**：子任务 run 写进 `SubagentRunRecord`、任务状态进库，后面才能查进度、收尾、对账。 |
| 10 | Gateway → 视频 Agent | 把**裁好的那一段分镜提示词**交给执行节点；后面 `Note` 表示工具返回「已接单」给模型（含 `runId` 等），导演知道「这一镜已派出去」。 |

**补充：第 6、7 步里的「子会话」是干什么的？用户能感知吗？**

- **用途（系统侧）**：每发起一次 `sessions_spawn`，就会为这次子任务分配唯一的 **`childSessionKey`**，并在网关侧形成对应的**子会话**记录。它是**内部的隔离与记账单位**：子 Agent 有自己的运行上下文（如 transcript、超时、lane、沙箱层级等），与导演会话分开；收尾、announce、配额与并发限制也按子会话对齐，避免无限套娃或与导演对话糊在一起。可把它想成：导演在大群里接工单，每派一个「分镜渲染」就**后台多开一张子工单**，不是要求用户再注册一个新账号。
- **用户侧是否感知**：**一般感知不到「子会话」这个产品概念。** 编导仍在**原来的 Slack/企微对话**里和导演（机器人）交互，看到的是回复、进度与成片；除非产品**刻意**为每个子任务做单独线程、子频道或独立会话 UI，否则界面通常**不会**展示 `childSessionKey`，用户也不会觉得「我又多了一个聊天室」。

**四、并行渲染：`par` 块**

| 顺序 | 图上画了什么 | 白话说明 |
|------|----------------|----------|
| 11 | 多个视频 Agent 各自干活 | 多路分镜**同时**去调视频 API（图里用 Sora 举例），耗时可很长。 |
| （旁注） | `par` 内 Note：状态落在哪里 | 进度与结果**有持久化**（子 run 记录、任务表等；细节见维度 4）。**多数渲染器不给 `Note` 占 `autonumber`**，因此你不会在图上看到「第 12 步 = 这条 Note」。 |

**五、收尾：`alt` 三种结局（接在 `par` 之后；三选一，不会同一次跑满三条）**

> **编号说明（与常见 Mermaid 预览对齐）**：`par` 里一般只有 **第 11 步**（VideoA 自调用）会占号；**下一条带号箭头**常是 **`alt` 里「全部渲染成功」的 lifecycle**，即 **第 12 步**。接着 **第 13 步是 Gateway 自调用**（`completeSubagentRun` + `freezeRunResultAtCompletion`），**第 14 步**才是 **Gateway → 导演** 的 announce——若把 13 写成「子 Agent 上报 lifecycle」，就与预览**差了一位**。

**分支 ①：全部渲染成功**

| 顺序 | 图上画了什么 | 白话说明 |
|------|----------------|----------|
| 12 | VideoA → Gateway | 子视频 Agent **正常跑完**，上报 **lifecycle** 结束（与 assistant 的 `stopReason` 不是一回事）。 |
| 13 | Gateway 内部（自环） | **收尾子 run**并**冻结结果**：`completeSubagentRun` + `freezeRunResultAtCompletion`，写入 **`frozenResultText`**（约 100KB 上限）。 |
| 14 | Gateway → 导演 | **Announce**：`runSubagentAnnounceFlow`，`task_completion` 内部事件 + **`gateway.agent`** 注入父会话；若有未决子孙 run 可能 **defer**。 |
| 15 | 旁注（导演） | 导演在上下文里**汇总**各分镜结果，准备对外回复。 |
| 16 | 导演 → Gateway | 把**要给用户看的终稿**交给网关（文案、链接、卡片等）。 |
| 17 | Gateway → 用户 | **推到 Slack/企微**，编导收到最终制作成果。 |

**第 14 步大白话（和「第 13 步存盘」差在哪？）**

- **第 13 步**：子任务在系统里**结案**，结果收成 **`frozenResultText`**，相当于档案已经写好。
- **第 14 步**：导演和子视频是**不同会话**；若不做这一步，导演的「聊天记录」里**还没有**「这一镜做完了、结果是什么」这条信息，下一轮模型**没法基于它继续编排或汇总**。所以网关再走 **`runSubagentAnnounceFlow`**：把「子任务完成」包装成 **内部事件**（`task_completion`），并通过再一次 **`gateway.agent` 调用** 灌进 **导演的会话**（像给导演塞一条**系统内部回执**，**不是**直接发到 Slack 给编导）。
- **`defer`**：如果还有别的子 Agent **没跑完**，有时会**等凑齐再 announce**，避免导演先看到半截结果。


**分支 ②：某一镜渲染失败（与分支 ① 二选一）**

| 顺序 | 图上画了什么 | 白话说明 |
|------|----------------|----------|
| 18 | VideoA × Gateway | 子 Agent **报错**，lifecycle `phase="error"`（如上游 API 503）。 |
| 19 | Gateway 内部 | **只记这一镜失败**，其它分镜**不连坐**。 |
| 20 | Gateway → 导演 | 把失败信息 **announce / 跟进** 到父会话，导演知道哪一镜挂了。 |
| 21 | 导演 → Gateway | 导演可 **再次 `sessions_spawn`**，只重试失败的那一段。 |

**分支 ③：Gateway 进程崩溃（与上两分支二选一；多为旁注，箭头少）**

- **含义**：网关进程被 OOM/SIGKILL 等干掉时，子 Agent **在操作系统里可能还活着**，但与网关之间的 **Socket/RPC 断了**，**不能指望自动无缝接管**。
- **恢复**：依赖已落盘的 **SubagentRunRecord / TaskRecord** 等元数据（多步编排另有 **TaskFlowRecord.stateJson**），通常要 **人工或守护进程** 介入重试。
- **编号**：这一支 **`Note` 多、箭头少**，不同渲染器对 `autonumber` 差异大；分享时强调「**灾备提醒，不是主路径**」即可。

---

## 三、通信方式（Communication Mechanism）

### 3.1 核心设计理念

**摒弃全局广播，采用确定性的无 Token 消耗路由与分层远程调用，实现高耗能业务工作流的精准管控。**

OpenClaw 的通信并非简单的 HTTP 请求-响应模型。它实现了一套**8 层优先级 Binding 路由引擎**，所有 Agent 间通信必须经过 Gateway 网关中继，形成中心化的控制面。

### 3.2 路由引擎 — 8 层 Binding 优先级机制

路由引擎位于 `src/routing/resolve-route.ts`，核心函数 `resolveAgentRoute()` 实现了一个**按优先级递降的 8 层匹配算法**。当消息到达网关时，系统依次尝试匹配，**命中即停止**（first-match-wins）：

```mermaid
---
config:
  theme: default
  flowchart:
    nodeSpacing: 30
    rankSpacing: 25
---
flowchart TD
    Req([📥 入站消息到达 Gateway]) --> C1
    
    C1["1️⃣ binding.peer<br/>(精确匹配: kind+id)"] -->|命中| Hit["✅ 匹配成功: <br/>返回对应 Agent"]
    C1 -. 未命中 .-> C2["2️⃣ binding.peer.parent<br/>(线程父对话继承)"]
    
    C2 -->|命中| Hit
    C2 -. 未命中 .-> C3["3️⃣ binding.peer.wildcard<br/>(类型通配: kind:*)"]
    
    C3 -->|命中| Hit
    C3 -. 未命中 .-> C4["4️⃣ binding.guild+roles<br/>(服务器 + 角色联合)"]
    
    C4 -->|命中| Hit
    C4 -. 未命中 .-> C5["5️⃣ binding.guild<br/>(服务器级匹配)"]
    
    C5 -->|命中| Hit
    C5 -. 未命中 .-> C6["6️⃣ binding.team<br/>(Workspace/Team)"]
    
    C6 -->|命中| Hit
    C6 -. 未命中 .-> C7["7️⃣ binding.account<br/>(账户级拦截)"]
    
    C7 -->|命中| Hit
    C7 -. 未命中 .-> C8["8️⃣ binding.channel<br/>(渠道级跨群兜底)"]
    
    C8 -->|命中| Hit
    C8 -. 未命中 .-> FB[["🛡️ Fallback<br/>路由至 Default Agent"]]

    classDef c fill:#f8f9fa,stroke:#adb5bd,color:#212529,stroke-width:2px
    classDef pass fill:#51cf66,color:white,stroke:#2b8a3e
    classDef fallback fill:#fcc419,color:#212529,stroke:#e67700
    
    class C1,C2,C3,C4,C5,C6,C7,C8 c
    class Hit pass
    class FB fallback
```

#### 3.2.1 区分误区：Binding 路由 vs AI 语义路由

需要深刻理解 OpenClaw **消息绑定层（Binding）的底层设计原则**：上图的路由 = **纯静态配置匹配**。它只识别**元数据**，**完全不读消息文本、不做语义分析、不判断意图**，以此保证“零 Token”损耗和极高的稳定性。

- **匹配维度**：`渠道(channel)`、`账号(accountId)`、`对话类型(peer)`、`对话ID(id)` 等。
- **匹配逻辑**：严格按照 8 层优先级从上到下顺序匹配，命中第一条规则就分发。
- **决策方式**：机械、确定、无任何 AI 参与。

> ✅ **直白的例子：**
> 如果你在 WhatsApp 发：“`帮我写编导分镜`” 和发：“`今晚家庭聚餐吃什么`”，**只要发送者 ID / 群 ID 相同，底层路由分发的结果就完全一样**。它并不依仗对文本语义的理解去猜测派发给谁。

**那么，OpenClaw 如果要做「智能语义路由调度」在哪发生？**
答案是**在上层的业务逻辑里**。两者是上下层边界清晰、互不干扰的关系：
1. **网络层 Binding 路由（零Token·配置驱动）**：决定外部消息第一时间进入系统的哪个入口 Agent（100%确定性，保证消息不串岗）。
2. **应用层 意图调度（AI智能驱动）**：消息落地到某个统一入口（例如`门面 Agent`）后，大模型凭借自身理解，决定调用哪些底层插件能力、或 `sessions_spawn` 出特定子 Agent 进行处理分流（属于动态意图理解）。

**Binding 配置的 JSON 数据结构（源自 `resolve-route.ts` 类型定义）:**

```json
{
  "bindings": [
    {
      "match": {
        "channel": "slack",
        "accountId": "production-bot-01",
        "peer": { "kind": "channel", "id": "C0123FILM" },
        "guildId": null,
        "teamId": "T0456STUDIO",
        "roles": ["editor", "director"]
      },
      "agentId": "director"
    },
    {
      "match": {
        "channel": "slack",
        "accountId": "*",
        "peer": { "kind": "direct", "id": "*" }
      },
      "agentId": "film-assistant"
    }
  ]
}
```

**1. 匹配前：路由引擎的入参结构（`ResolveAgentRouteInput` 出自源码）**

这是外部消息刚抵达 Gateway 时提取出的纯原始元数据，此时消息**还没有任何确定的系统归属（不知道发给谁、没有 sessionKey）**：

```json
{
  "channel": "slack",
  "accountId": "production-bot-01",
  "peer": {
    "kind": "channel",
    "id": "C0123FILM"
  },
  "parentPeer": null,
  "guildId": null,
  "teamId": "T0456STUDIO",
  "memberRoleIds": ["editor"]
}
```

**2. 匹配后：最终动态生成的归属信息（`ResolvedAgentRoute` 匹配产物）**

当上述入参数据在路由引擎中与持有的 Binding 规则逐一进行优先级判定时，由于 `C0123FILM` 命中了前述静态配置，路由引擎将据此为该消息注册关联的运行时上下文，并**动态生成**路由凭据。这也解释了 `matchedBy` 字段的存在原因——它是由路由引擎在匹配完成后动态附加的流转追踪信息：

```json
{
  "agentId": "director",
  "channel": "slack",
  "accountId": "production-bot-01",
  "sessionKey": "agent:director:slack:channel:c0123film",
  "mainSessionKey": "agent:director:main",
  "lastRoutePolicy": "session",
  "matchedBy": "binding.peer"
}
```

> **源码细节**: `resolveAgentRoute()` 使用了三级缓存策略 — `agentLookupCacheByCfg`（Agent 查找缓存，上限 2000 条）、`evaluatedBindingsCacheByCfg`（Binding 评估缓存）、`resolvedRouteCacheByCfg`（路由结果缓存，上限 4000 条），通过 `WeakMap<OpenClawConfig, ...>` 绑定到配置对象生命周期，配置热重载时自动失效。

### 3.3 SessionKey — 通信寻址的核心标识

> 💡 **概念澄清：Agent 与 Session 到底谁的粒度更大？**
>
> 简单用面向对象编程（OOP）来类比：**Agent = Class（静态类），Session = Instance（动态对象实例）**。
> 
> - **Agent 粒度更大（属于宏观应用层定义）**：在 OpenClaw 中，`Agent` 是系统里配置的“岗位模板”（比如“导演 Agent”），它在系统中全局唯一，包含固定的 Prompt、可用的 Tools 工具箱和准入白名单。
> - **Session 粒度更小（属于微观运行时内存碎片）**：当有 10 个不同的外部群聊同时在艾特这位“导演 Agent”时，底层的网关会为这 10 个不同来源拉起 10 份绝对隔离的 `Session`。它们互不干扰地执行着相同的出图任务配置。
> 
> **结论：一个 Agent 名下可以挂载着成百上千个相互平行的 Session。** 
> 
> 而接下来的主角 `SessionKey`，就是用来区分同一个 Agent 手底下这一群不同工作流运行态分身的“指纹密码”。

SessionKey 是 OpenClaw 通信体系的"电话号码"，其格式严格规范化（`src/routing/session-key.ts`）：

```
SessionKey 格式规范:
─────────────────────────────────────────────────────────────
  agent:{agentId}:{mainKey}      ← 主会话（DM 私聊归并模式）
  agent:{agentId}:direct:{peerId}  ← per-peer 独立 DM(私聊) 会话
  agent:{agentId}:{channel}:direct:{peerId} ← per-channel-peer 会话
  agent:{agentId}:{channel}:{accountId}:direct:{peerId} ← 全限定 DM 会话
  agent:{agentId}:{channel}:{peerKind}:{peerId}  ← 群组/频道会话
  agent:{agentId}:subagent:{uuid}  ← 子 Agent 会话
  agent:{agentId}:{baseKey}:thread:{threadId}  ← 线程子会话
```

**DM (Direct Message 私聊) 会话作用域配置（`dmScope`）控制 SessionKey 生成策略:**

| dmScope 值 | SessionKey 生成规则 | 适用场景 |
|---|---|---|
| `main` | 所有 DM 归并到 `agent:{id}:main` | 单一角色，无需区分用户 |
| `per-peer` | `agent:{id}:direct:{peerId}` | 需要独立用户上下文 |
| `per-channel-peer` | `agent:{id}:{channel}:direct:{peerId}` | 跨渠道身份隔离 |
| `per-account-channel-peer` | `agent:{id}:{channel}:{accountId}:direct:{peerId}` | 最严格隔离 |

### 3.4 Agent 间通信 — sessions_spawn 子任务下发机制（两种 runtime 路径）

Agent 之间**不能直接网络通信**。所有跨 Agent 的子任务派发必须通过 Gateway 的核心工具 `sessions_spawn` 机制进行中继。`sessions_spawn` 支持两种 `runtime` 路径：
- **`runtime="subagent"`（默认）**：子 Agent 在**同一 Gateway 进程内**以异步会话方式执行，隔离级别为会话级（不同 `sessionKey` + Context Engine 裁剪），Gateway 崩溃则全部一起挂。
- **`runtime="acp"`（需显式配置 `acp.enabled=true` + `acpx` 插件）**：通过 `child_process.spawn` **拉起独立子进程**，父子进程以 NDJSON over stdio 通信，子进程可作为网桥连接远端 Gateway，实现真正的跨机器远程调用。详见 §3.4.1。

**sessions_spawn 完整请求参数（源自 `SpawnSubagentParams` 类型）:**

**路径一：`runtime="subagent"`（默认，省略 runtime 即走此路径——子 Agent 在同一 Gateway 进程内执行）：**

```json
{
  "task": "根据以下 Prompt 生成一段 5 秒的视频：a cyberpunk cat walking in neon rain, pan right",
  "label": "Scene-01 Video Generation",
  "agentId": "video-gen",
  "model": "anthropic/claude-opus-4",
  "thinking": "high",
  "runTimeoutSeconds": 600,
  "thread": false,
  "mode": "run",
  "cleanup": "keep",
  "sandbox": "inherit",
  "lightContext": true,
  "expectsCompletionMessage": true,
  "attachments": [
    {
      "name": "reference_frame.png",
      "content": "iVBORw0KGgoAAAANSUhEUgAA...",
      "encoding": "base64",
      "mimeType": "image/png"
    }
  ],
  "attachMountPath": "inputs/scene-01"
}
```

**路径二：`runtime="acp"`（跨进程/可远程——需要 `acp.enabled=true` + `acpx` 后端插件）：**

```json
{
  "runtime": "acp",
  "task": "根据以下 Prompt 生成一段 5 秒的视频：a cyberpunk cat walking in neon rain, pan right",
  "label": "Scene-01 Video Generation",
  "agentId": "video-gen",
  "mode": "run"
}
```

> **注意**：`runtime="acp"` 路径当前不支持 `attachments` 和 `lightContext`；子进程连接的 Gateway 地址取决于 OpenClaw 配置中的 `gateway.remote.url`（详见 §3.4.1）。

**sessions_spawn 完整响应（`SpawnSubagentResult` 类型）:**

```json
{
  "status": "accepted",
  "childSessionKey": "agent:video-gen:subagent:a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "runId": "run_9f8e7d6c-5b4a-3210-fedc-ba0987654321",
  "mode": "run",
  "modelApplied": true,
  "note": "Auto-announce is push-based. After spawning children, do NOT call sessions_list, sessions_history, exec sleep, or any polling tool. Wait for completion events to arrive as user messages...",
  "attachments": {
    "count": 1,
    "totalBytes": 245760,
    "files": [
      {
        "name": "reference_frame.png",
        "bytes": 245760,
        "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
      }
    ],
    "relDir": "attachments/a1b2c3d4"
  }
}
```

**`SpawnSubagentResult` 参数释义（Gateway 向父 Agent 的调度回执）：**

- **`status: "accepted"`**：标识指令已通过上述 5 重安全校验层，被 Gateway 允许并推入排队执行系统。
- **`childSessionKey`**：Gateway 为该 Subagent 在内存中隔离出的独立沙箱 Namespace。前缀 `video-gen` 继承了配置类标识，后缀的 `uuid` 确保了同名的并发任务（如 10 个视频渲染子进程）具备相互隔离的上下文。
- **`runId`**：本次 Subagent 生命周期的唯一标识流水号，供底层运维追踪（Observability）和监控日志对账使用。
- **`modelApplied`**：指示对应 Agent 预分配的底层大语言模型参数及运行配置已成功加载就绪。
- **`note` (应用防锁死策略)**：这是**框架针对模型特制的防死锁系统指令（Safeguard Prompt）**。其核心含义为：告知系统使用自动 Push 机制返回结果，强制要求父 Agent 放弃继续等待执行序列，明确禁止使用任何查询请求（Poll）或自我休眠指令（Sleep）产生多余的 Token 空耗，直至完结事件以异步形式下发至上下文中。
- **`attachments`**：附件系统挂载校验回执。若系统在此前层级传入参考文件素材（如 245KB 单帧图片），此处返回对象包含跨空间文件读写的高维校验结果（如 `sha256` 完整度验证及 `relDir` 隔离域挂载相对路径），确保目标 Subagent 的工作区正常持有关联资源。

### 3.4.1 `runtime="acp"` 远程调用完整流程

#### 两层通信架构

ACP 路径的「远程」能力并非在 ACP 协议层直接跨机通信，而是通过**两层架构叠加**实现：

| 层次 | 连接双方 | 协议 | 是否跨机 |
|------|---------|------|---------|
| 第一层（ACP 本体） | 本地父进程 ↔ 本地 `openclaw acp` 子进程 | **NDJSON over stdio**（`@agentclientprotocol/sdk`） | 否，仅本地 |
| 第二层（OpenClaw 扩展） | `openclaw acp` 子进程 ↔ OpenClaw Gateway | **WebSocket**（标准 Gateway 控制面协议） | **可以**，取决于 Gateway URL 配置 |

子进程充当**网桥**：从 stdio 收到 ACP 的 `PromptRequest`，翻译成标准 `chat.send` 后通过 WebSocket 发给 Gateway，再把 Gateway 流式返回的事件翻译成 ACP `SessionNotification` 回传 stdio。

```mermaid
flowchart LR
    subgraph local [本地机器]
        Parent["父Agent / Gateway<br/>sessions_spawn(runtime=acp)"]
        ACP["openclaw acp 子进程<br/>AcpGatewayAgent 网桥"]
        Parent -- "NDJSON over stdio<br/>(ACP协议层)" --> ACP
    end
    subgraph remote [远端机器（可选）]
        RemoteGW["OpenClaw Gateway<br/>(不感知ACP来源)"]
    end
    ACP -- "WebSocket<br/>chat.send / events" --> RemoteGW
    RemoteGW -- "流式 agent events" --> ACP
    ACP -- "SessionNotification<br/>via stdio" --> Parent
```

#### 远端 Gateway URL 配置方式（三种，优先级递降）

子进程（`openclaw acp`）启动后通过自身的 `loadConfig()` 读取 Gateway 地址（`src/gateway/connection-details.ts`）。父子进程共享同一份 OpenClaw 配置，因此父进程已配置的 `gateway.mode=remote` 对子进程自动生效。

**方式一：OpenClaw 配置文件（推荐）**
```yaml
gateway:
  mode: remote
  remote:
    url: wss://remote-machine.example.com/ws
```

**方式二：环境变量（子进程继承父进程环境）**
```bash
export OPENCLAW_GATEWAY_URL=wss://remote-machine.example.com/ws
```

**方式三：CLI 参数（仅手动调试场景）**
```bash
openclaw acp --url wss://remote-machine.example.com/ws
```

**默认不传** `gatewayUrl` 时，子进程连接**本地 Gateway**（`ws://127.0.0.1:{port}`），无跨机效果。

#### AcpGatewayAgent 桥接机制

子进程内的 `AcpGatewayAgent`（`src/acp/translator.ts`）是整条链路的翻译层：

1. **ACP → Gateway**：收到 `PromptRequest` 后，调用 `this.gateway.request("chat.send", {...})` 发给 Gateway
2. **Gateway → ACP**：监听 Gateway 的 `agent.event` 流式事件，翻译为 `SessionNotification`（`agent_message_chunk`、`tool_call` 等类型），通过 stdio 回传父进程

远端 Gateway **完全不感知** 请求来自 ACP 还是其他客户端（CLI、Web 等），按照标准 Agent 会话流程处理。因此**远端 Gateway 不需要任何额外的「ACP 支持」**。

**安全约束**：`ws://` 连接非回环地址会被 `connection-details.ts` 的安全校验拒绝，远端必须使用 `wss://`（或配合 SSH 隧道 / Tailscale 等方案）。

### 3.5 子 Agent Spawn 的安全管控机制

![Spawn 安全管控流水线](assets/spawn-security-pipeline.png)
<details>
<summary>📐 Mermaid 源码（点击展开）</summary>

```mermaid
flowchart TD
    A([sessions_spawn 请求]) --> B{"1️⃣ AgentId<br/>校验"}
    B -->|合法| C{"2️⃣ 深度<br/>限制"}
    C -->|通过| D{"3️⃣ 并发<br/>限制"}
    D -->|通过| E{"4️⃣ 权限<br/>检查"}
    E -->|通过| F{"5️⃣ 沙箱<br/>检查"}
    B -->|不合法| Z1["err: Invalid agentId"]
    C -->|超限| Z2["err: depth limit"]
    D -->|超限| Z3["err: max children"]
    E -->|禁止| Z4["err: agent not allowed"]
    F -->|违规| Z5["err: sandbox violation"]
    F -->|全绿通过| G["生成 childSessionKey"]
    G --> H["初始化 SessionStore"]
    H --> I{"需要线程绑定?"}
    I -->|是| J["执行 spawning Hook"]
    I -->|否| K["构建系统 Prompt"]
    J --> K
    K --> L["Gateway WS 下发指令"]
    L --> M(["🎉 SpawnResult 注册成功"])
```

</details>

### 3.6 子 Agent 产物回传机制（frozenResultText Push 闭环）

> ⚠️ **架构前置约定：严格禁止主动轮询（No-Polling Policy）**
>
> 传统的软件开发中，`while(status == 'running')` 轮询消耗的仅是廉价的本地 CPU 时钟。但在大语言模型系统（Agent）中，模型本身具备“无状态（Stateless）”特性，每一次调用查询状态工具，系统都必须将**包含长文大纲的历史上下文完整发送给 API 以便模型进行状态推理**。
>
> 💡 **成本灾难推演**：假设上下文长度为 10k Tokens，单个视频渲染耗时 10 分钟。如果 Agent 每 10 秒去探查一次进度。在这 60 次枯坐等待的过程中，它需要将这 10k Tokens 的前序背景重复阅读整整 60 遍，仅凭空等待就会挥霍掉约 **60万 Input Tokens**。
> 
> 因此，OpenClaw 在架构底层确立了一项强制规范：**严禁父 Agent 试图循环打探或调用查询工具去监测 Subagent 的运行状态。**当父 Agent 派发完长耗时子任务后，必须立即终止当前的执行推理（End Turn），进入零物理资源占用的「挂机休眠（Suspended）」状态，主动将后续控制权全权交还给事件驱动系统。

由于父 Agent 被禁止通过主动轮询（Polling）机制获取子任务状态，系统设计了基于事件驱动的 **产物状态推送（Push）闭环机制** 来完成跨 Agent 的数据交接。

根据源码 `src/agents/subagent-registry-lifecycle.ts` 与 `subagent-announce-output.ts` 的实现逻辑，产物回传与唤醒流程可归纳为以下四个核心步骤：

1. **产物冻结（Freeze）**：
   当 Subagent 任务执行完成（或抛出未捕获异常导致终止）时，Gateway 状态机会截获终止事件并触发生命周期收尾逻辑。系统会提取 Subagent 输出的最终结果文本（如附带视频 URL 链接的总结说明），将其持久化至底层存储的 **`frozenResultText`** 字段。此字段受硬性容量限制（默认配置为 100KB），以防止模型异常输出导致内存溢出。
2. **通告构建（Announce Formatting）**：
   Gateway 在成功提取 `frozenResultText` 后，会将其封装为标准的系统通知协议帧，构建成一条合法的消息对象。其标准模板结构如下：
   > _"Result from your subagent [Subagent UUID]: [...frozenResultText 的原始内容...]"_
3. **上下文注入与唤醒（Inject & Push）**：
   在此阶段，Gateway 会执行跨域数据注入操作，**直接将上述构建的通告消息以 `User` 角色身份写入父 Agent 的会话存储库（SessionTranscript）中**。在完成数据落盘后，系统底层将通过 Dispatcher 向父 Agent 发送异步唤醒信号（Wakeup Signal）。
4. **父 Agent 状态恢复与流转**：
   原本处于挂机休眠（Suspended/Sleep）状态的父 Agent 接收到唤醒事件后，会重新加载其会话上下文。通过读取最新注入的通告消息，父 Agent 的推理引擎能够准确感知子任务已完结，并解析获取对应的产物数据。结合原有的全局系统指令，父 Agent 将动态评估任务完成度，决定是继续挂起等待其他并发任务的回传，还是执行最终的产物聚合逻辑。

```mermaid
---
config:
  theme: default
  flowchart:
    nodeSpacing: 40
    rankSpacing: 40
---
flowchart TD
    Sub([🎥 视频 Subagent]) -.->|① 任务完结或异常退出| GW["Gateway 状态机<br/>(触发生命周期收尾)"]
    
    GW -->|② 提取最终输出文本| FZ["❄️ 持久化结果产物<br/>(frozenResultText)"]
    FZ -->|③ 组装系统通告消息| AF["💬 封装 User 消息<br/>'Result from your subagent...'"]
    
    AF -->|④ 越权写入会话列表| DB[("🗄️ 父 Agent<br/>会话历史数据库 (SessionStore)")]
    
    DB == ⑤ 发送 Wakeup 唤醒信号 ===> Parent(["🎬 导演父 Agent<br/>(解除挂机休眠状态)"])
    
    Parent -->|重新加载上下文进行推理| Next{"状态评估：<br/>聚合产出反馈 还是 继续休眠等待?"}
    
    classDef worker fill:#9b59b6,color:white,stroke:#8e44ad,stroke-width:2px
    classDef sys fill:#34495e,color:white,stroke:#2c3e50,stroke-width:2px
    classDef db fill:#f39c12,color:white,stroke:#d35400,stroke-width:2px
    classDef boss fill:#2ecc71,color:white,stroke:#27ae60,stroke-width:2px
    
    class Sub worker
    class GW,FZ,AF sys
    class DB db
    class Parent,Next boss
```

> 💡 **架构设计收益**：
> 基于事件驱动的被动 Push 机制彻底规避了类似于 `while (waitForChild()) { await sleep(10) }` 的高成本模型主动轮询操作。Subagent 的状态监控与产物回收已完全下沉至底层 Gateway，**实现了任务生命周期的对应用层透明化，不仅消除了空转导致的 Token 费用浪费，同时保证了调度系统的高并发处理能力**。

### 3.7 Gateway WebSocket 协议通信帧

OpenClaw Gateway 内部的实时双向通信抛弃了传统的 HTTP 轮询，转而采用以 **WebSocket JSON-RPC 2.0** 为基准的控制面通信协议。这种设计使得 Gateway 能够将 Agent 的执行状态、Token 消耗以及流式输出，以极低的延迟向外投递。

以下是支撑核心业务运转的三类关键协议帧：

#### 3.7.1 核心上行指令帧：触发 Agent 运行（`method: "agent"`）

当父 Agent（如导演）试图拉起子 Agent，或者前台通道（如 Slack）发送用户输入时，最终汇聚向网关的就是如下结构的 RPC 请求：

```json
{
  "method": "agent",
  "params": {
    "message": "[Subagent Task]: 生成第1个分镜的视频...",
    "sessionKey": "agent:video-gen:subagent:a1b2c3d4-...",
    "channel": "slack",
    "to": "C0123FILM",
    "accountId": "production-bot-01",
    "lane": "subagent",
    "bootstrapContextMode": "lightweight",
    "spawnedBy": "agent:director:main"
  },
  "timeoutMs": 10000
}
```

**关键字段释义：**
- **`lane`**: 标定运行泳道。`"subagent"` 泳道通常会被 Gateway 分配独立的沙箱规则与隔离队列，以防止子任务阻塞主入口 `User` 的响应。
- **`bootstrapContextMode`**: 上下文加载策略。设定为 `"lightweight"` 能够阻断历史记录的全量灌入，实现我们在维度 3 中强调的“物理级断舍离”。
- **`spawnedBy`**: 溯源追踪指针。将子 Agent 的执行生命周期归属权绑定给 `agent:director:main`。

#### 3.7.2 核心下行事件帧：模型流式输出广播（`event: "chat"`）

在执行耗时业务时，Gateway 会将大模型的文本块通过增量网络事件实时 Push 给前端，确保用户侧无需苦等最终生成结果：

```json
{
  "event": "chat",
  "payload": {
    "runId": "run_9f8e7d6c-...",
    "sessionKey": "agent:director:main",
    "seq": 42,
    "state": "delta",
    "message": {
      "role": "assistant",
      "content": [
        { "type": "text", "text": "正在分析故事结构，将拆分为10个分镜..." }
      ],
      "timestamp": 1712678400000
    }
  }
}
```

**关键字段解析：**
- **`state`**: `"delta"` 表示当前是一个流式增量（Chunk）；如果是 `"complete"` 则代表模型的回合生成完毕。
- **`seq`**: 帧序列号，用于在由于网络抖动导致的报文乱序情况下，保障客户端界面的强一致组装。

#### 3.7.3 核心下行事件帧：生命周期与计费探针（`event: "sessions.changed"`）

这是管控平台最关注的内部元数据通告，它不携带对话文本，只携带机器状态转移（如由 `running` 切回 `idle`）和精细入微的计费数据账单：

```json
{
  "event": "sessions.changed",
  "payload": {
    "sessionKey": "agent:video-gen:subagent:a1b2c3d4-...",
    "phase": "end",
    "runId": "run_9f8e7d6c-...",
    "ts": 1712682000000,
    "session": {
      "status": "idle",
      "startedAt": 1712678400000,
      "endedAt": 1712682000000,
      "totalTokens": 15420,
      "estimatedCostUsd": 0.0847,
      "model": "claude-opus-4",
      "modelProvider": "anthropic"
    }
  }
}
```

**关键字段解析：**
- **`phase`**: 生命周期的关键拐点，通常为 `"start"`, `"update"` 或者 `"end"`。
- **`session` 对象内嵌指标**: `totalTokens` 和 `estimatedCostUsd`（计算出的公允汇率美元开销）提供了原生级别的“防烧钱”计费探针支持。上层的监控大屏（Grafana 等）可以直接订阅此 WebSocket 事件流来进行财务预警，而无需二次解析数据库。

### 3.8 关键调用链（源码锚点）

以下链路自 **Gateway WebSocket 收到 JSON-RPC 请求** 起，经 `agent` 与子 Agent 派发，到 **Binding 路由** 与 **`sessions_spawn` → 再次 `agent`**，均可在 `E:/IdeaProjects/openclaw` 中逐跳核对（行号为撰稿时快照，以你本地仓库为准）。

1. **WS 消息 → 统一分发**  
   `src/gateway/server/ws-connection/message-handler.ts` 在处理已认证连接上的入站帧时调用 `handleGatewayRequest`（约 1444 行；同文件顶部 import `../../server-methods.js`）。

2. **RPC 方法表与鉴权**  
   `src/gateway/server-methods.ts` 中 `handleGatewayRequest`（约 102 行起）先做 `authorizeGatewayMethod`，再在 `coreGatewayHandlers` 上按 `req.method` 分发；`agent` 落在 `...agentHandlers`（同文件约 98 行合并自 `server-methods/agent.js`）。

3. **`method: "agent"` 入口**  
   `src/gateway/server-methods/agent.ts` 的 `agentHandlers.agent`（约 274 行起）校验参数、去重、归一化附件后，经内部 `dispatchAgentRunFromGateway`（约 195–228 行）异步启动一次运行。

4. **与任务追踪、编排运行时衔接**  
   `dispatchAgentRunFromGateway` 在具备 `sessionKey` 且非 `inter_session` 来源时 **best-effort** 调用 `createRunningTaskRun`（`src/tasks/task-executor.ts`，导出约 **118** 行起；当前实现传入 `runtime: "cli"` 等字段），随后 `void agentCommandFromIngress(...)`（`src/commands/agent.ts`）进入实际 Agent/模型回合（与本文「Gateway 执行面」叙述一致：**追踪不阻塞主路径**）。

5. **渠道入站与 Binding**  
   通道插件 runtime 将 `resolveAgentRoute` / `buildAgentSessionKey` 注入：`src/plugins/runtime/runtime-channel.ts` 的 `routing` 对象（约 194–197 行）；**8 层匹配实现**在 `src/routing/resolve-route.ts` 的 `resolveAgentRoute`（导出约 632 行起）。

6. **`sessions_spawn` 工具 → 子会话 `agent`**  
   - 工具定义：`src/agents/tools/sessions-spawn-tool.ts` 中 `createSessionsSpawnTool`（`name: "sessions_spawn"` 约 151 行），子 agent 路径在约 310 行调用 `spawnSubagentDirect`。  
   - 注册入口：`src/agents/openclaw-tools.ts` import `createSessionsSpawnTool`（约 31 行）。  
   - 派发核心：`src/agents/subagent-spawn.ts` 的 `spawnSubagentDirect`（导出约 345 行起）；在通过深度/子节点数等校验并 `sessions.patch` 写入谱系后，经内部 `callSubagentGateway` 调用 **`callGateway({ method: "agent", params: { sessionKey: childSessionKey, lane: ..., bootstrapContextMode? } })`**（约 706–731 行），从而 **递归进入步骤 3** 的子会话执行路径。

7. **子 Agent 结束 → 回灌父会话**  
   `src/agents/subagent-registry-lifecycle.ts` 中 `createSubagentRegistryLifecycleController` 返回的清理/通告流程里调用 `runSubagentAnnounceFlow`（从 `subagent-announce.js` 导入；调用点约 504–524 行）；同文件顶部还依赖 `completeTaskRunByRunId` / `failTaskRunByRunId`（`src/tasks/task-executor.js`）与 `emitSessionLifecycleEvent`（`src/sessions/session-lifecycle-events.js`）。

8. **`sessions.changed` 等下行事件**  
   会话快照与广播逻辑集中在 `src/gateway/server-session-events.ts`（例如约 133、158 行附近出现 `"sessions.changed"` 事件名），供控制面/客户端订阅。

---

## 四、消息格式（Message Format）

### 4.1 核心设计理念：Schema 驱动的强类型契约（Schema-Driven）

在多 Agent 协同（A2A）的复杂系统中，传统的自然语言交互虽然具备极强的泛化表达力，但在多层流转中极易引发“信息损耗”与“幻觉发散”。因此，OpenClaw 在底层跨 Agent 通信体系中强制推行 **Schema-Driven（强类型数据驱动）** 理念：摒弃模糊自由的对话形式（Free-style Chat），要求所有的上下文挂载、工具唤醒及状态反馈必须严格遵循预先定义的 JSON Schema 结构。以此锁定全链路 Prompt 数据的精准度，保障工业级自动化的绝对容错性。

#### 4.1.1 Gateway 控制面：`method: "agent"` 请求帧与 `params`（对应 §2.5 时序图第④步）

时序图第④步（Gateway 将故事文本送入导演会话）在**有线协议**上可对应为下面几条，避免与 Mermaid 里的参与者箭头字面混为一谈：

- **帧形态**：经 WebSocket 发送 **`type: "req"`** 请求帧，`method` 为 **`"agent"`**（见下文 JSON 骨架）。
- **正文落点**：用户侧字符串在 **`params.message`**；会话归属由 **`params.sessionKey`**，以及可选的 **`sessionId`**、**`agentId`** 等与路由/会话解析相关的字段共同决定。
- **与 §4.2 的分工**：这里是 **控制面单次唤醒/续写** 的入口；**`AgentMessage`** 多模态块（§4.2）描述的是 **推理 transcript** 里已结构化的消息形状，二者不是同一层协议。

**顶层请求帧**（与源码 `RequestFrameSchema` 一致，`src/gateway/protocol/schema/frames.ts`）：

```json
{
  "type": "req",
  "id": "req-1712678400001",
  "method": "agent",
  "params": { }
}
```

**`params` 对象**（`AgentParamsSchema`，`src/gateway/protocol/schema/agent.ts`）中与「挂载用户故事 / 指令」最相关的字段如下；完整字段以仓库内 TypeBox 定义为准。

| 字段 | 类型 | 含义（与时序图对应） |
|------|------|----------------------|
| `message` | string（必填，非空） | **编导发来的故事全文 + `/make_film` 等指令**，即入站用户文本 |
| `idempotencyKey` | string（必填，非空） | 幂等键，重复同一键可避免重复起 run |
| `sessionKey` | string（可选） | 绑定导演会话，例如 `agent:director:slack:channel:c0123film` |
| `agentId` | string（可选） | 目标 Agent 实例，如 `director` |
| `channel` / `accountId` / `threadId` 等 | 可选 | 渠道上下文（Slack/企微等），供路由与回执 |
| `deliver` | boolean（可选） | 是否向外部渠道投递助手回复；编排内部跟进时可为 `false` |
| `thinking` | string（可选） | 思考档位等推理提示 |
| `attachments` | array（可选） | 附件（如上传的故事 `.txt` 经解析后的块） |
| `extraSystemPrompt` | string（可选） | 额外系统提示，与默认 System Prompt 叠加（按实现策略） |
| `internalEvents` / `inputProvenance` | 可选 | 内部事件或来源标注（子 Agent 回灌、跨会话等进阶路径） |

**示意：编导在 Slack 发送故事大纲 + `/make_film`（字段名为说明性示例，值请替换为真实会话信息）**：

```json
{
  "type": "req",
  "id": "req-make-film-001",
  "method": "agent",
  "params": {
    "message": "/make_film\n\n（以下为 1000 字故事正文……）",
    "idempotencyKey": "slack-C0123-msg-1712678400",
    "sessionKey": "agent:director:slack:channel:c0123film",
    "agentId": "director",
    "channel": "slack",
    "deliver": true,
    "thinking": "medium"
  }
}
```

Gateway 收到后校验 `params`，将会话与 `message` 交给运行时；**「上下文如何被裁剪与拼装成发给模型的 payload」** 不在这一帧里一次性传完，而是由 **Context Engine**（第五章）读取 transcript 与配置后组装。若需对照官方协议说明，可参见仓库内 `docs/gateway/protocol.md`。

### 4.2 AgentMessage 协议族与多模态块结构

OpenClaw 摒弃了早期简单的 “User vs Assistant String” 模型，采用支持多模态嵌套的 `AgentMessage` 协议簇。整个通信网格遵循函数调用（Function Calling）范式，允许 `TextBlock`、`ToolUseBlock` 与 `ToolResultBlock` 等结构组件在一次通讯帧内自由原子组合。

![AgentMessage 协议族类图](assets/agent-message-class.png)

<details>
<summary>📐 Mermaid 源码（点击展开）</summary>

```mermaid
classDiagram
    class AgentMessage {
        +String role "assistant | user"
        +List~ContentBlock~ content
        +Number timestamp
    }
    class ContentBlock {
        <<Interface>>
        +String type
    }
    class TextBlock {
        +String type = "text"
        +String text
    }
    class ToolUseBlock {
        +String type = "tool_use"
        +String id
        +String name
        +Object input
    }
    class ToolResultBlock {
        +String type = "tool_result"
        +String tool_use_id
        +Boolean is_error
        +List~ContentBlock~ content
    }
    AgentMessage *-- ContentBlock
    ContentBlock <|-- TextBlock
    ContentBlock <|-- ToolUseBlock
    ContentBlock <|-- ToolResultBlock
    ToolResultBlock ..> ToolUseBlock: tool_use_id 闭环
```

</details>

#### 4.2.1 完整工具闭环帧示例（ToolUse 发起与 ToolResult 回执）

当 Agent 决定调度底座核心能力（如路由到子 Agent 或是拉起外部渲染 API）时，将抛出复合工具结构：

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "依赖分析结束，准备发往下游工具环境..."
    },
    {
      "type": "tool_use",
      "id": "toolu_video_gen_scene_03",
      "name": "generate_video",
      "input": {
        "prompt": "a cyberpunk cat leaping between neon rooftops, tracking shot",
        "duration": 5,
        "style_preset": "cinematic"
      }
    }
  ],
  "timestamp": 1712678400000
}
```

待底层执行完毕（或者中间件拦截完成安全校验后），Gateway 将以 `User` 身份强力介入，利用 `tool_use_id` 锚点将产物拼装入流：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_video_gen_scene_03",
      "is_error": false,
      "content": [
        {
          "type": "text",
          "text": "{\"status\":\"completed\",\"metadata\":{\"credits\":15}}"
        }
      ]
    }
  ],
  "timestamp": 1712678750000
}
```

**字段级释义**：在 OpenClaw 的大规模并发架构中（如一轮对话内发起 10 个视频渲染任务的工具调用），大模型正是依靠 `tool_use_id` 的绑定映射，在收到乱序的异步回调时，依然能精准辨析哪些回执属于哪一条支线任务。

### 4.3 AIGC 视频流水线的系统级契约示例

在大型复杂的生成场景中（例如编导 Agent 将大纲分发给底层多个视频生成 Agent），为确保所有微服务节点的输入输出保持强一致性，架构要求数据载体必须使用高度结构化的 JSON 格式：

**生成 Agent 下游 Payload 契约示范:**

```json
[
  {
    "scene_id": 1,
    "camera_motion": "pan right",
    "subject": "a cyberpunk cat walking through neon-lit rain",
    "style": "cinematic, 4K, volumetric lighting",
    "duration": 5,
    "aspect_ratio": "16:9",
    "negative_prompt": "blurry, low quality, distorted face",
    "transition": { "type": "dissolve", "duration_ms": 500 },
    "audio_cue": { "sfx": "rain_heavy", "music_mood": "cyberpunk_ambient" }
  },
  {
    "scene_id": 2,
    "camera_motion": "dolly zoom",
    "subject": "close-up of cat's glowing cybernetic eye reflecting city skyline",
    "style": "cinematic, shallow DOF, lens flare",
    "duration": 3,
    "aspect_ratio": "16:9",
    "negative_prompt": "anime, cartoon, 2D",
    "transition": { "type": "cut", "duration_ms": 0 },
    "audio_cue": { "sfx": "mechanical_whir", "music_mood": "tension_rising" }
  }
]
```

**字段级结构推演：**
| 契约字段 | 业务作用与架构语义 | 防御性设计思考 |
|---|---|---|
| `scene_id` | 多并发产物回收时的乱序重组锚点。 | 必须存在。由于视频 Agent 返回的多段 MP4 不保证先后顺序，需严格依赖此 ID 进行最终的流程音轨与视频序列拼装。 |
| `camera_motion` | 从泛化 Prompt 中收敛出可编程控制变量（如 pan right）。 | 收缩底层视频生成 API（如 Sora 等）的解读自由空间，固化基础运镜动作配置，防止模型 AIGC 画面失控。 |
| `negative_prompt` | 黑名单约束清单，阻断可能触发报错过滤的敏感或低质污染词汇。 | 在高耗能的工业级管线中，一次试错渲染的成本极高，`negative` 属性的防御前置设定能力能极大提升资源池一次性执行成功率。 |
| `transition` | 将后期的剪辑衔接要求进行先验原子化结构化描述。 | 这允许自动拼接系统（如 FFmpeg 等）提取 JSON 做无头（Headless）交叉过渡执行，彻底剥离后期制作脚本与前期生成动作的耦合边界。 |

### 4.4 Agent 事件流内部数据结构

除了可见的通信消息载体，Gateway 还会通过不可见的数据层（`AgentEventPayload`）向下游遥测系统隐式地广播放送运行时的事件节点流（Telemetry Log）。

**Agent 内部生命周期事件跟踪帧:**

```json
{
  "stream": "lifecycle",
  "runId": "run_9f8e7d6c-...",
  "sessionKey": "agent:video-gen:subagent:a1b2c3d4-...",
  "seq": 1,
  "ts": 1712678400000,
  "data": {
    "phase": "start"
  }
}
```

```json
{
  "stream": "lifecycle",
  "runId": "run_9f8e7d6c-...",
  "seq": 50,
  "ts": 1712680000000,
  "data": {
    "phase": "error",
    "error": "Sora API returned 503: Service temporarily unavailable",
    "stopReason": "error"
  }
}
```

**生命周期探针（Probe）字段级解析：**
| 侦测器字段 | 业务监控与溯源层级应用 |
|---|---|
| `stream: "lifecycle"` | 在底层将传输网络中的业务模型回复文本"聊天记录"（Chat 帧）与纯粹的底层"机器运行时状态"（Lifecycle 帧）从物理传输通道上剥离开来分类推送。 |
| `phase` | `"start"` 和 `"end"` 界定了一个 Agent 从被唤醒到执行完毕的完整生命弧。`"error"` 则作为异常中断事件触发上游熔断决策。 |
| `runId` | 与 `sessions.changed` 中的 `runId` **同源同 ID**。意味着外部看板可以把同一次任务的运行计费和生命周期事件做精确的跨流关联（Cross-Stream Join）。 |
| `stopReason` | 详细记录 Agent 为什么停下来。正常结束为 `"end_turn"`，超限为 `"max_tokens"`，错误则携带具体的原生 API 报错文本。 |

### 4.5 子 Agent 异步终态回传数据结构

当子 Agent 完成执行后，其运行时元数据和产物包会通过 `SubagentRunRecord` 结构体进行持久化记录：

```json
{
  "runId": "run_9f8e7d6c-5b4a-3210-fedc-ba0987654321",
  "parentSessionKey": "agent:director:main",
  "childSessionKey": "agent:video-gen:subagent:a1b2c3d4-...",
  "status": "completed",
  "outcome": "completed",
  "frozenResultText": "视频生成完毕。Scene-01 视频已上传至 CDN: https://cdn.example.com/videos/scene01_final.mp4 ...",
  "runtimeMs": 312000,
  "tokenUsage": {
    "input": 4200,
    "output": 850,
    "cacheRead": 3200,
    "total": 5050
  },
  "startedAt": 1712678400000,
  "endedAt": 1712678712000,
  "model": "claude-opus-4",
  "error": null
}
```

**SubagentRunRecord 终态回传字段级解析：**
| 字段 | 异步产物回收与审计追踪作用 |
|---|---|
| `frozenResultText` | **这是整个闭环的核心载荷**。子 Agent 完整的最终答复文本在此被"冰冻"保存（上限 100KB），后续 Gateway 正是从该字段中提取内容，构建 Announce 消息注入父 Agent 上下文。 |
| `runtimeMs: 312000` | 子 Agent 本次执行的物理耗时（以毫秒为单位，此处为 312 秒 ≈ 5.2 分钟）。这是进行 `runTimeoutSeconds` 超时判定和后续性能优化的核心依据。 |
| `tokenUsage` 嵌套对象 | 精确到 `cacheRead` 级别的 Token 拆分审计。其中 `cacheRead: 3200` 表明该次调用有效利用了 Prompt Cache，节省了约 60% 的输入 Token 计费。 |
| `outcome vs status` | 两者语义不同：`status` 偏向执行层面（running → completed），`outcome` 偏向业务层面（completed / failed / blocked）。当 `status: "completed"` 但 `outcome: "failed"` 时，代表 Agent 技术上执行完毕了，但业务逻辑判定为失败。 |
| `error: null` | 仅在 `outcome` 非成功时才会被填充。记录原生的 API 或运行时异常文本，供上游重试决策和运维告警使用。 |

### 4.6 关键调用链（源码锚点）

本节对应「**会话内消息长什么样**、**工具闭环怎么走**、**对外事件从哪 emit**」——类型与实现分散在 **pi-agent-core**、OpenClaw **transcript 策略**、**Gateway chat** 与 **infra 事件** 几条线上。

1. **Assistant / Tool 消息类型（npm 依赖侧）**  
   OpenClaw 多处直接引用 `@mariozechner/pi-agent-core` 的 `AgentMessage` 类型，例如 `src/agents/tool-call-id.ts`（文件头 import）中对 `role: "assistant"` / `role: "toolResult"` 的分支与 **tool_use_id** 配对逻辑。

2. **Transcript 层：tool_use / tool_result 一致性**  
   `src/agents/transcript-policy.ts` 定义默认策略（如 `repairToolUseResultPairing`）；在嵌入运行器里于截断后再次修复配对：`src/agents/pi-embedded-runner/run/attempt.ts`（约 1305–1312 行附近调用 `sanitizeToolUseResultPairing`）。

3. **Gateway WebChat / 流式 chat RPC**  
   `src/gateway/server-methods/chat.ts` 实现 `chat.send`、`chat.history`、`chat.abort` 等（文件头约 1–60 行 import 可见与 `SessionManager`、`dispatchInboundMessage` 等协作）；与 **WS 控制面**仍经 `handleGatewayRequest` 统一入口（见 §3.8）。

4. **Gateway 侧会话行与生命周期持久化**  
   `src/gateway/server-chat.ts` 使用 `AgentEventPayload`、`getAgentRunContext`（约 8–9 行 import 自 `../infra/agent-events.js`）；同目录 `server-chat.persist-session-lifecycle.runtime.js`、`session-lifecycle-state.ts` 等与 `sessions.changed` 快照推导衔接（与 §3.8 第 8 点呼应）。

5. **结构化工具：`sessions_spawn` 的 JSON 边界**  
   `src/agents/tools/sessions-spawn-tool.ts` 使用 **TypeBox** `Type.*` 拼装入参 schema（文件头约 1–3 行），工具 handler 返回 `jsonResult(...)`（同文件），保证 **工具入参/出参** 与运行时校验一致——这是本文「Schema-Driven」在 **工具层** 的真实落点之一。

6. **子 Agent 运行记录类型**  
   `SubagentRunRecord` 等结构定义在 `src/agents/subagent-registry.types.ts`（与 §4.5 表格字段可交叉对照）。

---

## 五、上下文传递逻辑（Context Delivery Logic）

### 5.1 核心设计理念

**按需组装, 物理隔离, 零信任——以最小信息量原则驱动每个 Agent 的认知边界。**

OpenClaw 的上下文管理并不是简单地把"所有历史消息"塞给每个 Agent。它实现了一套**可插拔的 Context Engine 引擎体系**，通过精确的 Token 预算控制和物理级沙箱隔离，确保每个 Agent 只看到它该看到的信息。

**与时序图 §2.5 第④步的衔接**：控制面上的 **`agent` 请求**（§4.1.1）只携带 **`params.message`** 与会话键等元数据；该字符串进入会话 **Transcript**（作为新的 user 轮次或等价记录）后，再由 **Context Engine**（本节 §5.2 起）按 `tokenBudget` 与各引擎优先级 **assemble** 成最终发给 LLM 的 `system` + `messages` + `tools` 等结构（见 §5.2 中 `AssembleResult` 示例）。因此「挂载到 Director 上下文」= **协议入站 `message`** + **持久化会话状态** + **引擎组装**，而不是单帧内传输完整上下文包。

### 5.2 Context Engine 插件化架构

Context Engine 是 OpenClaw 上下文管理的核心抽象层。每个 Agent 的上下文不是从单一来源组装，而是由**多个引擎插件按优先级协作产出**。

```mermaid
flowchart LR
    subgraph "Context Engine Registry"
        direction TB
        E1["🔧 SystemPromptEngine<br/>(优先级: 100)"]
        E2["📚 TranscriptEngine<br/>(优先级: 200)"]
        E3["🔍 RetrievalEngine<br/>(优先级: 300)"]
        E4["📎 AttachmentEngine<br/>(优先级: 400)"]
    end
    
    subgraph "Token Budget: 32000"
        direction TB
        B1["System Prompt<br/>~2000 tokens"]
        B2["Recent History<br/>~20000 tokens"]
        B3["Retrieved Docs<br/>~8000 tokens"]
        B4["Attachments<br/>~2000 tokens"]
    end

    E1 --> B1
    E2 --> B2
    E3 --> B3
    E4 --> B4

    style E1 fill:#e74c3c,color:white
    style E2 fill:#3498db,color:white
    style E3 fill:#2ecc71,color:white
    style E4 fill:#f39c12,color:white
```

**Context Engine 的三个核心动作:**
| 操作 | 函数签名 | 职能 |
|---|---|---|
| **组装 (Assemble)** | `assemble(budget, session)` | 将各引擎产出的内容块按优先级和 Token 预算拼装成最终要发送给 LLM 的 payload |
| **压缩 (Compact)** | `compact(session, options)` | 当上下文超限时，将旧对话记录压缩为摘要，释放 Token 空间 |
| **注册 (Register)** | `registerEngine(engine)` | 将自定义引擎插件注册到全局引擎链中 |

**Assemble 组装产出（`AssembleResult`）的核心数据结构:**

```json
{
  "payload": {
    "system": "你是一个专业的视频生成 Agent...",
    "messages": [
      {"role": "user", "content": [{"type": "text", "text": "..."}]},
      {"role": "assistant", "content": [{"type": "text", "text": "..."}]}
    ],
    "tools": [
      {
        "name": "generate_video",
        "description": "调用 Sora API 生成视频",
        "input_schema": { "..." : "..." }
      }
    ]
  },
  "tokenCount": {
    "system": 2100,
    "messages": 18500,
    "tools": 3200,
    "total": 23800,
    "budget": 32000,
    "remaining": 8200
  },
  "engines": [
    {"name": "SystemPromptEngine", "tokens": 2100, "priority": 100},
    {"name": "TranscriptEngine", "tokens": 18500, "priority": 200},
    {"name": "ToolRegistryEngine", "tokens": 3200, "priority": 300}
  ],
  "truncated": false,
  "compactionNeeded": false
}
```

**AssembleResult 关键字段工业级解析：**
| 关键字段 | 架构逻辑 |
|---|---|
| `tokenCount.remaining: 8200` | **空间余裕探针**。组装完成后还有多少 Token 预算剩余，如果紧逼零则下一轮对话前需强制触发 `compact` 压缩。 |
| `engines` 数组 | **引擎影响力审计**。可以精确追踪每一块上下文到底是被哪个引擎塞进去的，以及吃掉了多少 Token 预算。 |
| `truncated` | 当某个引擎的内容超出了可分配给它的 Token 份额时，系统会将其裁切并将此标志设为 `true`。常见于历史对话过长时的 TranscriptEngine。 |
| `compactionNeeded` | **主动预警器**。当系统检测到 `remaining` 低于某个阈值时，提前设置此标志提示上层在下一轮交互前执行 `compact` 操作。 |

### 5.3 上下文引擎（Context Engine）装载与压缩底座

当对话持续积累导致上下文膨胀到 Token 预算上限时，Context Engine 的 `compact` 操作将执行"记忆脱水（Dehydration）"：

```mermaid
flowchart TD
    A["📊 检测到上下文膨胀<br/>tokenCount > budget * 0.85"] --> B["🗜️ 执行 compact()"]
    B --> C["📝 LLM 将旧对话<br/>压缩为精炼摘要"]
    C --> D["✂️ 删除原始旧记录<br/>保留最近 N 轮"]
    D --> E["💾 写入 Checkpoint<br/>记录压缩前后 Token 数"]
    E --> F["✅ 释放空间<br/>remaining 恢复到安全水位"]

    style A fill:#e74c3c,color:white
    style B fill:#f39c12,color:white
    style C fill:#3498db,color:white
    style D fill:#9b59b6,color:white
    style E fill:#1abc9c,color:white
    style F fill:#2ecc71,color:white
```

**Compact 压缩产出（`CompactResult`）的核心数据结构:**

```json
{
  "result": {
    "summary": "已完成分镜1-5的视频渲染，分镜6因API限流失败待重试，分镜7-10排队中。导演Agent已确认前5个分镜的成片质量符合要求。",
    "tokensBefore": 64000,
    "tokensAfter": 8400,
    "compressionRatio": 0.87,
    "removedEntries": 45,
    "firstKeptEntryId": "entry_046"
  },
  "checkpoint": {
    "createdAt": 1712680000000,
    "reason": "budget_exceeded",
    "engineName": "TranscriptEngine"
  }
}
```

**CompactResult 核心字段工业级解析：**
| 关键字段 | 架构逻辑 |
|---|---|
| `compressionRatio: 0.87` | **压缩效率看板**。87% 的压缩率意味着 64000 Tokens 的冗长上下文被大模型精炼为不到 8400 Tokens 的浓缩精华。这个指标可以被上层监控系统用来评估对话的信噪比。 |
| `removedEntries: 45` | 被清洗掉的历史对话条目数量。结合关联的本地缓存数据库结构及版本号。 |
| `result.summary` | 全局的**"长青记忆"**。旧的 45 轮对话产生的十多万 Token 废话被无情抹除后，总结提炼出的这寥寥几句话，将作为绝对高优设定，被焊死在未来一切 `assemble` 调用的最顶部。 |
| `firstKeptEntryId` | 游标截断锚点。清晰地标记了"被历史车轮碾碎的压缩废墟"与"目前被完整保留的近邻活跃会话池"之间的楚河汉界。 |

### 5.4 上下文隔离的核心场景

**场景：导演 Agent → 视频生成 Agent 的上下文传递**

```mermaid
flowchart TD
    subgraph "导演 Agent 上下文 (完整)"
        DA1["1000字故事大纲<br/>(5000 tokens)"]
        DA2["角色设定文档<br/>(3000 tokens)"]
        DA3["10个分镜 JSON<br/>(2000 tokens)"]
        DA4["之前的对话记录<br/>(50000 tokens)"]
    end
    
    subgraph "Gateway Context Engine"
        CE[assemble 方法<br/>tokenBudget: 4096]
    end
    
    subgraph "视频 Agent 上下文 (精简)"
        VA1["仅分镜 #1 的 Prompt<br/>(200 tokens)"]
        VA2["子 Agent 系统提示<br/>(300 tokens)"]
    end
    
    DA3 -->|"只传递 scene_id=1"| CE
    CE -->|"精准裁剪"| VA1
    CE --> VA2
    
    DA1 -.->|"❌ 不传递"| CE
    DA2 -.->|"❌ 不传递"| CE
    DA4 -.->|"❌ 不传递"| CE
    
    style DA1 fill:#ff6b6b,color:white
    style DA2 fill:#ff6b6b,color:white
    style DA4 fill:#ff6b6b,color:white
    style VA1 fill:#51cf66,color:white
    style VA2 fill:#51cf66,color:white
```

> [!TIP] 架构红利验证：成本与幻觉的物理级双杀
> 
> 上图利用红、绿高亮块，可视化了这套极具杀伤力的“硬性物理隔离”屏障。这并非某种上卷的预设配表，而是 **OpenClaw 内置的原生沙箱隔离机制**：当导演 Agent 唤醒底层的组装工 Agent 时（依靠内部原生的 `sessions_spawn` 机制），网关会在数据库层面拉起一个全新的、干干净净的 `sessionId`。父级的所有口水仗（红块）被直接断开，只有通过 `task` 提纯出的一句话指令（绿块），会被装载进新生命体的初始上下文中。
> 
> 在实际的工业级投产中，这项原生设计带来了两项决定性的优势：
> 1. **Token 成本数量级上的显著消减（示意：可达两个数量级以上，取决于父会话长度与裁剪策略）**：在最底端干活的视频生成 Agent，完全没有权限（也摸不到）上界高达 50000+ Token 的大纲与全局扯皮对话记录。它的输入流永远定格、且被强行限制在 **200 Tokens 内**（例如单兵突击的一个分镜动作）。
> 2. **断绝长文诱发性幻觉（Anti-Hallucinations）**：在传统的长窗口无脑传递流水线中，底层视频模型经常会因为长上文几万字前的一句“雨天”气候设定，在渲染最终剧情的高潮“沙漠场景”时仍可能错误地叠加与当前分镜无关的气候细节（例如雨滴）。现在通过子沙箱物理切割记忆体，模型内存中只有 `scene_id=1` 的单一指令，从而极大提升了单帧 AIGC 渲染的确定性。

### 5.5 Context Engine Registry — 引擎插件注册与运行时挂载

随着视频处理流的逐渐复杂，单个写死的上下文引擎绝对无法满足千变万化的业务诉求（比如某些剧本处理 Agent 需要挂载强力 RAG，有些仅需要基础对话）。
为此，OpenClaw 在架构的基座上设计了一个**热插拔的注册中心（Registry）**。通过下放引擎工厂的组装权，使得第三方开发者可以自由开发和挂载特异性的全家桶引擎。

以下是网关层拉起时的 Registry 配置清单照影：

```json
{
  "contextEngineRegistry": {
    "engines": {
      "legacy": {
        "owner": "core",
        "factory": "DefaultLegacyContextEngine"
      },
      "rag-enhanced": {
        "owner": "public-sdk",
        "factory": "RAGContextEngine"
      }
    }
  },
  "pluginSlotConfig": {
    "plugins": {
      "slots": {
        "contextEngine": "legacy"
      }
    }
  }
}
```

**Registry（引擎调度中枢）结构解析：**
| 核心注入字段 | 插件化与防污染架构逻辑 |
|---|---|
| `engines.*` | K-V 形式罗列当前系统中可用的所有上下文引擎工厂。框架只对接标准的 `ContextEngine` 接口契约，内部具体怎么计算、怎么截断、怎么接 RAG 全都是黑盒化自由实现。 |
| `owner` | **防污染锁**。标明核心引擎（如 `core`）与三方件（如 `public-sdk`）。系统底层的强管控逻辑会严格禁止任何外部的劣质第三方插件覆盖同名的 `core` 引擎，以防止大动脉被恶意篡改。 |
| `slots.contextEngine` | **挂载探针**。决定了当前全局或特定工作流正在激活的是哪一款引擎（如上图直接启用 `legacy`）。通过在网关启动时修改此槽位，即可无缝完成架构的热切换。 |

### 5.6 Prompt Cache（前缀缓存）的观测与捍卫

在高频调用的视频自动化流水线中，API 账单可能会极其夸张。为了降低开销，主流模型（如 Claude 和 OpenAI）均支持了 **Prompt Cache（提示词缓存）**，最高可获得 90% 的价格折扣和极速响应。

但 Prompt Cache 的触发底线是：**如果前缀字符串哪怕只改动了一个字节，后续全部的缓存都将雪崩级失效。**
为了在动态的 Agent 流转中死守住这道防线，OpenClaw 通过以下探针与规则严格捍卫着字节级稳定性：

```json
{
  "promptCacheInfo": {
    "retention": "long",
    "lastCallUsage": {
      "input": 847,
      "output": 256,
      "cacheRead": 680,
      "cacheWrite": 167,
      "total": 1103
    },
    "observation": {
      "broke": false,
      "previousCacheRead": 680,
      "cacheRead": 680,
      "changes": []
    },
    "lastCacheTouchAt": 1712678400000,
    "expiresAt": 1712764800000
  }
}
```

**Cache 探针（缓存健康雷达）解析：**
| 脏流监测字段 | 商业计费与防击穿监控意义 |
|---|---|
| `lastCallUsage.cacheRead` | **省钱进度条**。直接记录本次因命中了上层语料而白嫖了多少 Token（图例中免单了 680 个 Token 的计费）。 |
| `observation.broke` | **防穿透报警器**。通过前后比对，一旦发现这个值为 `true`，代表系统检测到一次原本不应该发生的缓存崩塌（Cache Busting）。 |
| `observation.changes` | **雪崩追根溯源**。如果真的发生了缓存雪崩，这个数组里会详实记录导致崩塌的“罪名”日志，比如是 工具签名的动态重新排序（Tools Reordered），还是某段系统提示词被意外插队，从而精准打击代码里的随机波动。 |

> [!TIP] 架构强制力：对抗代码随机性的“确定性排序”
> 
> 为了保证上面面板里的 `broke` 永远是安全的 `false`，OpenClaw 架构强制封杀了应用层的随意发挥。在组装最终要发给 LLM Http API 的 payload 时：
> 1. 系统要求对所有的 Maps、Sets 和 Tools Registry 进行**强制的确定性字典排序（Deterministic Sort）**。
> 2. 在遭遇上下文超载需要执行 `compact`（记忆脱水）时，永远采用**“掐头去尾，保中间最新”** 的逆向优先截断法。通过优先对头部最早的历史废话动刀，保证距离请求末端最近的（System Prompt、Tools、最近 N 次对话）字节能够绝对原路重合，从而把缓存命中率钉死在最高段位。

### 5.7 关键调用链（源码锚点）

Context Engine 并非独立 HTTP 服务，而是挂在 **嵌入式 Agent 运行器（pi-embedded-runner）** 的「每轮 attempt」上：**bootstrap →（可选）assemble → 送模型 →（可选）compact 委托**。

1. **契约与注册**  
   - 接口：`src/context-engine/types.ts` 中 `ContextEngine` 的 `assemble` / `compact` / `info` 等成员（约 224 行起片段）。  
   - 注册表：`src/context-engine/registry.ts`（方法名字符串如 `"assemble"`、`"compact"` 与允许参数列表）。  
   - **Legacy 实现**：`src/context-engine/legacy.ts` 的 `LegacyContextEngine` — `assemble` 为透传；`compact` 委托内建路径（文件头注释约 15–20 行）。

2. **内建 compact 委托（避免各引擎重复实现算法）**  
   `src/context-engine/delegate.ts` 将 `compact()` 请求转发到 `../agents/pi-embedded-runner/compact.runtime.js` 中的 `compactEmbeddedPiSessionDirect`（见该文件 import 约 20–24 行）。

3. **assemble 挂载到每一轮 attempt（核心）**  
   `src/agents/pi-embedded-runner/run/attempt.ts`：  
   - 文件前部 import `assembleAttemptContextEngine`（约 168 行附近）；  
   - 在消息截断与 tool 配对修复之后，若 `params.contextEngine` 存在则调用 `assembleAttemptContextEngine({ contextEngine, sessionKey, messages, tokenBudget, availableTools, ... })`（约 **1318–1346** 行）；将返回的 `messages` / `systemPromptAddition` 写回 `activeSession`。

4. **`assembleAttemptContextEngine` 本体**  
   `src/agents/pi-embedded-runner/run/attempt.context-engine-helpers.ts` 导出 `assembleAttemptContextEngine`（约 **152** 行起函数定义；同文件亦含 `buildContextEnginePromptCacheInfo` 等与 Prompt Cache 观测相关的组装逻辑）。

5. **与 Gateway `agent` 的 bootstrap 参数衔接**  
   子 Agent 派发时 `bootstrapContextMode: "lightweight"` 由 `src/agents/subagent-spawn.ts` 在调用 `callGateway({ method: "agent", params: { ... } })` 时条件展开（约 **648–727** 行附近，与 `params.lightContext` 对应），最终在 **§3.8 步骤 6→3** 的链路上进入同一套 attempt / context-engine 路径。

---

## 六、任务调度与容灾机制（Task Scheduling & Fault Tolerance）

### 6.1 核心设计理念

在 AIGC 视频自动化的流水线中，一个不可回避的残酷现实是：单个视频渲染任务可能耗时 5-10 分钟，而第三方 API（如 Sora、Runway）随时可能返回 503 / 429 限流错误。

如果一个 10 幕短剧的并行渲染流水线在第 8 幕渲染到 63% 时遭遇 API 熔断，传统的单体状态架构只有两条路：要么全部从头开始（浪费已完成的 7 幕产物），要么人工介入拼接残局（成本灾难）。

为此，OpenClaw 设计了 **三层分级状态机 + SQLite 持久化 + 局部断点续传** 的工业级容灾体系。它的核心哲学是：

- 任何一个子任务的失败，绝不允许波及到兄弟任务；
- 任何一次中断，都必须能在断点处精准恢复，而不是回滚到起点。

### 6.2 三层状态机架构总览

OpenClaw 的任务管理采用三层架构，每层职责严格分离：

```mermaid
---
config:
  theme: default
  flowchart:
    nodeSpacing: 40
    rankSpacing: 60
---
flowchart TB
    subgraph L1["Layer 1: TaskFlowRecord"]
        TF["TaskFlowRecord<br/>flowId: flow_xxx<br/>status: running/blocked/succeeded<br/>syncMode: managed<br/>持久化: SQLite"]
    end
    
    subgraph L2["Layer 2: TaskRecord"]
        TR1["Task #1<br/>task_001<br/>✅ succeeded"]
        TR2["Task #2<br/>task_002<br/>🔄 running"]
        TR3["Task #3<br/>task_003<br/>⏳ queued"]
    end
    
    subgraph L3["Layer 3: SubagentRunRecord"]
        SR1["run_xxx<br/>✅ completed<br/>耗时: 312s"]
        SR2["run_yyy<br/>🔄 运行中"]
    end
    
    TF --> TR1
    TF --> TR2
    TF --> TR3
    TR1 --> SR1
    TR2 --> SR2

    style L1 fill:#fff3cd,stroke:#f0ad4e,stroke-width:2px
    style L2 fill:#d1ecf1,stroke:#17a2b8,stroke-width:2px
    style L3 fill:#d4edda,stroke:#28a745,stroke-width:2px
    style TF fill:#ffeeba,stroke:#f0ad4e
    style TR1 fill:#c3e6cb,stroke:#28a745
    style TR2 fill:#bee5eb,stroke:#17a2b8
    style TR3 fill:#e2e3e5,stroke:#6c757d
    style SR1 fill:#c3e6cb,stroke:#28a745
    style SR2 fill:#bee5eb,stroke:#17a2b8
```

| 层级 | 数据结构 | 职责 | 类比 |
|---|---|---|---|
| **Layer 1** — 工作流级 | `TaskFlowRecord` | 宏观编排总调度室，只关心 10 幕短剧整体进展到哪一步了 | 项目经理 |
| **Layer 2** — 任务级 | `TaskRecord` | 每个独立子任务的状态机，拥有自己的生命周期（queued → running → succeeded/failed） | 单个工位 |
| **Layer 3** — 运行实例级 | `SubagentRunRecord` | 最底层的物理执行日志，同一个 TaskRecord 可能因重试而产生多条 RunRecord | 工单流水号 |

### 6.3 三层状态机核心字段详解

以下是三层状态机各自的关键字段对照表，覆盖了状态流转、容灾恢复和审计追踪的全部核心语义：

**Layer 1 — TaskFlowRecord（工作流编排层）**

| 字段 | 作用 |
|---|---|
| `flowId` | 工作流唯一标识 |
| `status` | 宏状态：`running` / `blocked` / `succeeded` / `failed` |
| `syncMode` | 编排策略：`managed`（Gateway 调度） / `fire_and_forget`（发射后不管） |
| `stateJson` | **黑匣子快照**：任意时刻的完整工作流上下文，支撑断点续传的核心字段。内含 `completedScenes`、`failedScenes`、`renderingScenes` 等业务状态 |
| `taskIds` | 隶属于本工作流的所有 TaskRecord ID 有序列表 |

**Layer 2 — TaskRecord（任务级状态机）**

```mermaid
stateDiagram-v2
    [*] --> queued: 任务创建
    queued --> running: Gateway 调度执行
    running --> succeeded: 正常完成
    running --> failed: 执行出错
    running --> blocked: 可恢复性阻塞
    blocked --> running: 局部重试
    failed --> [*]: 终态
    succeeded --> [*]: 终态
```

| 字段 | 作用 |
|---|---|
| `taskId` | 任务唯一标识 |
| `status` | `queued` → `running` → `succeeded` / `failed` / `blocked` |
| `runtime` | 执行环境类型：`subagent`（子 Agent 沙箱） |
| `progressSummary` | 实时进度文本（如 `"63% (frame 189/300)"`） |
| `terminalOutcome` | 终态语义分级：`succeeded`（成功）/ `blocked`（可恢复）/ `failed`（不可恢复）—— 仅 `blocked` 会触发自动重试 |
| `deliveryStatus` | 投递状态（`pending` / `delivered` / `skipped`），与执行状态解耦，确保"渲染成功但消息推送失败"也可被追溯 |
| `error` | 失败原因文本，如 `"Sora API 503: Service temporarily unavailable"` |

**Layer 3 — SubagentRunRecord（运行实例层）**

| 字段 | 作用 |
|---|---|
| `runId` | 运行实例唯一标识流水号 |
| `parentTaskId` | **谱系溯源指针**：指向所属的 Layer 2 TaskRecord |
| `sessionKey` | 子 Agent 执行时使用的隔离沙箱地址 |
| `outcome` | 实例终态：`completed` / `failed` / `null`（运行中） |
| `runtimeMs` | 实际执行耗时（毫秒），用于超时熔断判定 |
| `frozenResultText` | 子 Agent 执行完毕后冻结的结果产物文本（限 100KB） |
| `startedAt` / `endedAt` | 精确时间戳，支撑运维审计 |

### 6.4 局部重试与断点续传

当某个子任务失败时，系统的核心决策链路如下：

1. **失败隔离**：仅将该 TaskRecord 转入 **`blocked`（可恢复性阻塞）** 路径（与文中 Layer 2 状态机一致：`running → blocked`），并由 `terminalOutcome` 等字段标记可触发局部重试；兄弟任务不受任何影响
2. **快照保存**：TaskFlowRecord 的 `stateJson` 自动更新（`failedScenes: [6]`），形成断点快照
3. **局部重试**：Gateway 创建一条新的 SubagentRunRecord（`run_retry_001`），挂载到同一个 TaskRecord 下，仅重新执行失败的那个分镜
4. **状态合并**：重试成功后，TaskRecord.status 更新为 `succeeded`，`stateJson` 中 `failedScenes` 清空

> [!IMPORTANT] 核心约束：重试不等于重置
> 
> 重试创建的是一条**新的 RunRecord**（新流水号），而不是覆盖旧的执行记录。旧的失败 RunRecord 被保留用于审计追踪。这意味着同一个 TaskRecord 下可能有多条 RunRecord，它们构成了完整的执行历史链。

**断点续传场景演练**：10 个分镜并行渲染，第 6 个在 63% 处因 Sora API 503 失败——

```mermaid
sequenceDiagram
    autonumber
    participant GW as Gateway
    participant TF as TaskFlow
    participant T6 as Task #6
    participant T7 as Task #7
    participant DB as SQLite

    Note over GW: 分镜6正在渲染中...
    T6->>DB: progressSummary='63%'

    Note over T6: ❌ Sora API 503
    T6->>DB: status='failed'
    T6->>TF: 报告失败

    Note over TF: 更新 stateJson
    Note over TF: completed:[1-5]<br/>failed:[6]<br/>rendering:[7-10]

    Note over T7: ⚠️ 不受影响,继续渲染
    T7->>DB: progressSummary='45%'

    Note over GW: 30秒后局部重试
    GW->>DB: 新建 RunRecord<br/>task_006 retry#1

    Note over GW: 仅重启分镜6<br/>分镜7-10继续<br/>分镜1-5保持完成
```

### 6.5 并发调度的防护栏

在多 Agent 并发的流水线中，如果不设置护栏，Agent 可能无节制地分裂子 Agent（Fork Bomb）。OpenClaw 通过五道协同防护栏严防失控：

| 护栏参数 | 默认值 | 作用 |
|---|---|---|
| `maxSpawnDepth` | `3` | 嵌套深度天花板（导演→分镜→渲染 = 3 层） |
| `maxChildrenPerAgent` | `5` | 单个 Agent 同时运行的子 Agent 数上限 |
| `runTimeoutSeconds` | `0` | 单体超时熔断器（建议视频渲染设为 600s） |
| `allowAgents` | `[]` | 跨 Agent 访问白名单（空 = 仅允许同类型） |
| `requireAgentId` | `false` | 开启后禁止模糊推断目标 Agent |

> [!WARNING] 并发安全：Fork Bomb 防御
> 
> `maxSpawnDepth` × `maxChildrenPerAgent` 构成正交防线：纵向深度 × 横向广度。若每一层都按上限扇出展开，子 Agent 规模近似随深度指数增长，数量级上界可记为 \(N^{D}\)（其中 \(N\) 为 `maxChildrenPerAgent`，\(D\) 为 `maxSpawnDepth`；示意：当 \(N=5\) 且 \(D=3\) 时约为 \(5^3=125\) 个并发叶会话）。实际受路由、队列与资源配额约束，通常远低于该上界。

### 6.6 Session Store — 会话级持久化

每个 Agent 会话都有一份持久化的 `SessionEntry` 档案，记录谱系关系、资源消耗和记忆压缩历史：

| 关键字段 | 作用 |
|---|---|
| `spawnedBy` / `parentSessionKey` | 谱系追踪链，支撑 Agent 家族树可视化 |
| `spawnDepth` | 嵌套深度，与 `maxSpawnDepth` 护栏联动校验 |
| `subagentControlScope` | 权限范围（`limited` = 受限工具集） |
| `inputTokens` / `outputTokens` / `estimatedCostUsd` | 实时财务探针，精确算出每个子 Agent 独立账单 |
| `compactionCheckpoints` | Context Engine `compact` 操作日志（压缩前后 Token 数 + 摘要） |

> [!TIP] 三层状态机的架构红利
> 
> - **TaskFlowRecord** 负责宏观流转，`stateJson` 黑匣子确保快照可恢复
> - **TaskRecord** 跟踪子任务状态，`terminalOutcome` 语义分级支撑智能重试
> - **SubagentRunRecord** 管理运行实例，`parentTaskId` 谱系链实现全程可追溯
> 
> 即使系统遭遇 API 熔断或网络抖动，各级状态机亦能稳健重构任务上下文，确保业务流转的最终一致性。

### 6.7 关键调用链（源码锚点）

任务域在代码里拆成 **「执行器 API（task-executor）」** 与 **「注册表 + SQLite 存储」** 两层：前者给 Gateway / 子 Agent 生命周期 **喂状态**，后者负责 **落盘与查询**。

1. **Gateway `agent` 入轨（running）**  
   见 §3.8 第 3–4 点：`dispatchAgentRunFromGateway` → `createRunningTaskRun`（`src/tasks/task-executor.ts` **118–147** 行：`createTaskRecord` + `ensureSingleTaskFlow`）。

2. **`TaskRecord` 构造与 Flow 绑定**  
   - `createTaskRecord`：`src/tasks/task-registry.ts`（导出约 **1357** 行起）。  
   - `ensureSingleTaskFlow`：**定义于** `src/tasks/task-executor.ts`（约 **50–83** 行，本地函数）；内部调用 `createTaskFlowForTask` / `linkTaskToFlowById` / `deleteTaskFlowRecordById`（由同文件顶部从 `task-flow-runtime-internal.ts` 等模块 import），类型见 `task-flow-registry.types.ts` 中 `TaskFlowRecord`。

3. **运行中进度与终态**  
   `src/tasks/task-executor.ts` 导出 `recordTaskRunProgressByRunId`（约 **162** 行起，委托 `recordTaskProgressByRunId`）、`completeTaskRunByRunId` / `failTaskRunByRunId`（约 **173–217** 行，委托 `markTaskTerminalByRunId`）。这些符号被 `src/agents/subagent-registry-lifecycle.ts` 等生命周期代码直接 import（见该文件约 **6–10** 行）。

4. **内存 + 持久化实现落点**  
   `task-executor.ts` 从 `src/tasks/runtime-internal.ts` **barrel re-export** 拉入 `createTaskRecord`、`markTaskTerminalByRunId` 等符号（`runtime-internal.ts` 约 1–34 行再导出自 `task-registry.js`）；SQLite 落盘实现可查 `src/tasks/task-registry.store.sqlite.ts`、`src/tasks/task-flow-registry.store.sqlite.ts`（与各自 `*.store.ts` 抽象配套）。

5. **与本文「blocked → 重试」叙述对应的代码锚点**  
   `src/tasks/task-executor.ts` 内含 `resolveRetryableBlockedFlowTask` / `retryBlockedFlowTask`（约 **265** 行起），其中显式判断 `flow.status === "blocked"` 与 `latestTask.terminalOutcome === "blocked"`（约 **287–295** 行）——可与 §6.4 文字相互印证。

---

## 七、架构总结与全景对照

经过四个维度的逐层深潜，我们从源码层面完整拆解了 OpenClaw 作为工业级多 Agent 协作框架，在驱动 AIGC 视频自动化流水线时的核心架构设计。以下是四大维度的全景对照表：

### 7.1 四维架构全景对照表

| 维度 | 核心机制 | 涉及核心源码模块 | 关键数据结构 |
|---|---|---|---|
| **三、通信方式** | 8 层 Binding 零 Token 路由 + sessions_spawn 子任务下发（默认进程内；ACP 路径跨进程远程） | `src/routing/resolve-route.ts`<br/>`src/agents/subagent-spawn.ts`<br/>`src/acp/client.ts` | `ResolvedAgentRoute`<br/>`SpawnSubagentParams`<br/>`SpawnSubagentResult` |
| **四、消息格式** | Schema-Driven 多内容块 AgentMessage + 结构化 JSON 契约 + 事件流 | `src/gateway/server-chat.ts`<br/>`src/agents/subagent-registry.types.ts` | `AgentMessage`<br/>`AgentEventPayload`<br/>`SubagentRunRecord` |
| **五、上下文传递** | Context Engine 可插拔引擎 + Token 预算组装 + 物理级沙箱隔离 | `src/context-engine/types.ts`<br/>`src/context-engine/registry.ts` | `AssembleResult`<br/>`CompactResult`<br/>`ContextEngineInfo` |
| **六、任务调度与容灾** | 三层状态机 (Flow/Task/Run) + SQLite 持久化 + 局部断点续传 | `src/tasks/task-registry.types.ts`<br/>`src/tasks/task-executor.ts`<br/>`src/tasks/task-flow-registry.types.ts` | `TaskFlowRecord`<br/>`TaskRecord`<br/>`TaskStatusSnapshot` |

### 7.2 核心架构洞察

通过对 OpenClaw 源码的深度剖析，我们可以提炼出以下三条贯穿全局的架构设计哲学：

1. **Agent 是决策者，Gateway 是执行者**。整个系统中没有硬编码的"编排引擎"来指挥 Agent 该做什么。导演 Agent 自主推理后决定分几个分镜、派几个子 Agent，Gateway 只负责忠实执行 `sessions_spawn` 调用并提供安全护栏。这种"自治 + 管控"的二元模型，是 OpenClaw 区别于传统 DAG 编排框架（如 Airflow）的核心理念。

2. **物理隔离优于逻辑隔离**。从 Context Engine 的按需组装（维度五）到子 Agent 的独立 SessionId 沙箱（维度三），系统始终选择在数据层面做硬切割，而非依赖逻辑层的访问控制。这种"宁可多创建一个沙箱，也不信任大模型的自律性"的设计，从根源上杜绝了 Token 浪费和跨域幻觉。

3. **局部容灾优于全局回滚**。三层状态机（维度六）的设计使得任何单点故障都被精确地隔离在最小粒度的 TaskRecord 内，不会向上传导到兄弟任务或向下污染已完成的产物。配合 `stateJson` 快照黑匣子，系统可以在任意崩溃点实现精准的断点续传。

### 7.3 进程架构对比：OpenClaw vs Claude Code

在评估多 Agent 系统的架构复杂度与设计初衷时，**进程边界**是一个核心的区分维度。本节从 OS 进程视角深度对比 OpenClaw 与 Claude Code 的架构差异。

| 维度 | Claude Code | OpenClaw `runtime="subagent"`（默认） | OpenClaw `runtime="acp"`（需 acpx 插件） |
|---|---|---|---|
| **物理形态** | **单进程**。Bun 进程内异步 Promise 循环，所有子 Agent 共享同一内存堆 | **同进程**。子 Agent 在 Gateway 进程内以异步会话调度执行，隔离级别为 `sessionKey` + Context Engine | **跨进程**。`child_process.spawn` 拉起独立子进程，可配置连接远端 Gateway 实现跨机调用 |
| **通信机制** | **进程内**。内存级指针/对象引用传递 | **进程内**。Gateway `agent` 方法调用，无网络序列化 | **两层混合**：父 ↔ 子进程 = NDJSON over stdio；子进程 ↔ Gateway = WebSocket |
| **Prompt Cache** | 同一内存堆直接拷贝 `CacheSafeParams`，**无缝复用** | 各会话独立管理上下文，但仍在同一进程内存中 | 子进程独立维护缓存上下文，跨进程需显式序列化 |
| **容灾** | **一损俱损**。强杀进程导致所有子 Agent 终止 | **一损俱损**。Gateway 崩溃则子 Agent 同时终止（同进程） | **子进程可独立存活**，但 stdio/WebSocket 通道断裂，需外部守护或人工恢复 |

**架构哲学差异：**

- **Claude Code = 单体（Monolithic）中的函数级/协程级嵌套**
  - 子 Agent 是同一进程内的**逻辑隔离上下文**，而非独立 OS 进程
  - 优势：通信零开销、缓存无缝共享、启动延迟极低
  - 代价：无法利用多机分布式算力，单进程 OOM 会导致全局崩溃

- **OpenClaw 默认路径 (`runtime="subagent"`) = 同进程内异步会话调度**
  - 与 Claude Code 类似，子 Agent 是同一 Gateway 进程内的**会话级隔离上下文**
  - 优势：无网络序列化、开箱即用、调度延迟低
  - 代价：与 Claude Code 一样，Gateway 崩溃则全部一起挂

- **OpenClaw ACP 路径 (`runtime="acp"`) = 跨进程/可远程的混合架构**
  - 子 Agent 是**独立 OS 进程**，通过 ACP 子进程网桥可连接远端 Gateway
  - 优势：支持跨机调度、子进程级隔离、可对接不同后端实现
  - 代价：需要 `acp.enabled=true` + `acpx` 插件、stdio/WebSocket 通信开销、远端必须配置 `wss://`

**简单总结**：Claude Code 的 `runAgent()` 是**进程内嵌套调用**；OpenClaw 的 `sessions_spawn` **默认也是进程内会话调度**（`runtime="subagent"`），只有显式指定 `runtime="acp"` 并安装 `acpx` 插件后才是**真正的跨进程远程调用**。详见 §3.4 与 §3.4.1。

> ⚠️ **重要澄清：架构设计目标 vs 原生实现现状**
> 
> 上表中 ACP 路径的容灾描述（子进程可独立存活）是 `runtime="acp"` 的实际能力，但自动恢复仍有以下限制：
> - Gateway 崩溃后 WebSocket 通道断裂，子进程虽然还活着但无法自动重连交付结果
> - 重启后常报 `gateway closed (1008): pairing required` 错误，无法自动重新配对
> - 默认路径 `runtime="subagent"` 则与 Claude Code 一样，Gateway 崩溃全部终止
> 
> 要实现完整的容灾自动恢复，仍需额外开发：**外部守护进程**、**TaskFlowRecord 状态持久化增强**、**自定义配对恢复机制**等加固措施。
