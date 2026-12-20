# 实践 05：Pi Agent 源码泛读与功能定位

## 基本信息

- 姓名：许俊
- 学号：202430224061
- GitHub 登录名：Juliet977
- 个人作业仓库：https://github.com/Juliet977/my-docs1
- 小组代码仓库：https://github.com/wzryqidong666/pi-hunnu-2026
- 本次实验使用的本地源码版本：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 运行的实际入口：`packages/coding-agent/dist/cli.js`
- 两次对照使用的模型：`deepseek-v4-pro`（Provider：`deepseek`，思考级别：`high`）

说明：本次沿用实践4已经加入 `[P4]` 日志的本地编译版本，因此部分终端截图底部仍会显示 `[P4]` 日志。这些日志来自实践4的源码修改，不是实践5新增的输出，也不影响对 `read` 工具调用和会话恢复的观察。

## A. 单轮交互与工具调用

### A.1 创建交接文件

在工作目录创建 `handoff.txt`，用程序随机生成的实验标识是 `river-456`。文件中有两行内容：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-456
```

### A.2 启动 Pi 并实际调用 read 工具

在工作目录中启动本地编译的 Pi：

```powershell
node .\packages\coding-agent\dist\cli.js
```

在新会话中输入：

```text
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

实际运行结果如图 A。Pi 调用了一次 `read` 工具，界面中显示的工具调用记录是 `read handoff.txt:1`，读取结果和最终回复均为：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-456
```

![A 阶段：read 工具读取 handoff.txt 并返回两行内容](practice-05-images/A-read-handoff.png)

根据本次会话记录，实际顺序是：

1. 用户提交一次问题。
2. 模型返回一个 `read` 工具调用，参数为 `{"path":"handoff.txt","offset":1,"limit":null}`。
3. 本地 `read` 工具读取文件，返回两行文本。
4. 工具结果加入上下文后，Agent 再次请求模型，模型原样回答待办和启动命令。

因此，一次用户输入形成了一轮交互，但这一轮中实际发生了 **2 次模型调用**和 **1 次工具执行**。

### A.3 图1：单轮工具调用的代码级时序图

下面的时序图以实际读取 `handoff.txt` 的这一轮为例。交互与会话层合并了 `interactive-mode.ts` 和 `AgentSession`，模型请求层展示了本地适配器到远端模型服务的请求与流式响应边界。

```mermaid
sequenceDiagram
    actor User as 用户
    participant UI as 交互与会话层<br/>interactive-mode.ts / AgentSession
    participant Agent as Agent 执行层<br/>agent.ts / agent-loop.ts
    participant AI as 模型请求层<br/>coding-agent sdk / pi-ai
    participant Read as read 工具<br/>core/tools/read.ts

    User->>UI: 输入问题并按 Enter
    UI->>UI: defaultEditor.onSubmit(text)<br/>interactive-mode.ts:3325
    UI->>UI: 主循环 getUserInput()<br/>interactive-mode.ts:1294
    UI->>UI: await this.session.prompt(userInput)<br/>interactive-mode.ts:1296
    UI->>UI: AgentSession.prompt() → _preparePrompt() → _startRun()
    UI->>Agent: await this.agent.prompt(messages)<br/>agent-session.ts:1982
    Agent->>Agent: Agent.prompt() → normalizePromptInput() → runPromptMessages()<br/>agent.ts:382、446
    Agent->>Agent: runAgentLoop()<br/>currentContext.messages.push(userMessage)
    Agent->>AI: streamAssistantResponse()<br/>streamFunction(config.model, llmContext, ...)
    AI->>AI: sdk.ts:412 → modelRuntime.streamSimple()
    AI->>AI: Models.streamSimple() → deepseekProvider → openai-completions<br/>client.chat.completions.create(...).withResponse()
    Note over AI: 适配器通过 HTTPS 请求远端模型服务<br/>baseURL：https://api.deepseek.com<br/>远端模型以流式响应返回文本或工具调用
    AI-->>Agent: AssistantMessageEventStream：start / toolcall_* / done
    Agent-->>UI: emit(message_update / message_end)
    UI->>UI: handleEvent 的 message_update / message_end 分支<br/>streamingComponent.updateContent() → ui.requestRender()

    Agent->>Agent: message.content.filter(c => c.type === "toolCall")
    Agent->>Agent: executeToolCalls() → executeToolCallsParallel() / executeToolCallsSequential()
    Agent->>Read: executePreparedToolCall() → prepared.tool.execute(...)
    Read->>Read: resolveReadPathAsync() → ops.access()
    Read->>Read: createReadStream() → readLocalFileChunks()
    Read->>Read: fsOpen() → handle.createReadStream()
    Read->>Read: selectLinesFromStream() → decoder.decode(chunk)
    Read-->>Agent: ToolResultMessage：待办和启动命令两行文本
    Agent->>Agent: currentContext.messages.push(result)<br/>newMessages.push(result)
    Agent->>AI: 再次 streamAssistantResponse()<br/>上下文中已包含工具调用与工具结果
    AI->>AI: 再次请求远端模型，传入带工具结果的新上下文
    AI-->>Agent: 最终文本事件
    Agent-->>UI: message_update / message_end
    UI-->>User: 更新并显示最终回复
```

这里需要特别说明 `read` 工具读取文本文件的实际方式。`packages/coding-agent/src/core/tools/read.ts` 同时定义了 `createReadStream` 和 `readFile`；本次调用满足 `isStreamableRange(offset, limit)`，所以 `read` 工具走的是：

```text
createReadStream()
  → readLocalFileChunks()
  → handle.createReadStream()
  → selectLinesFromStream()
```

也就是按块流式读取并解码，只保留需要显示的行。`selectLinesFromBuffer(await ops.readFile(...))` 是没有 `createReadStream` 或参数范围不适合流式读取时的回退路径，不是本次文本文件读取所走的分支。

显示回复也不是由 `read` 工具直接输出到终端。`agent-loop.ts` 在处理流的 `text_delta`、`toolcall_delta` 等事件时发出 `message_update`，交互层在 `interactive-mode.ts:3649` 的 `case "message_update"` 更新 `streamingComponent`；结束时在 `interactive-mode.ts:3685` 的 `case "message_end"` 更新最终内容并请求界面重绘。

## B. 恢复上次会话，继续写 README

### B.1 使用 `-c` 恢复 A 阶段会话

A 阶段完成后正常退出 Pi，然后在同一个工作目录执行：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

恢复后的界面直接显示了 A 阶段的用户问题、`read handoff.txt:1` 工具记录、两行工具结果以及 A 的最终回答，说明当前上下文已经包含上次会话的历史消息。

![B 阶段：使用 -c 恢复后能看到 A 阶段完整聊天记录](practice-05-images/B-restored-history.png)

接着输入：

```text
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

实际回答为：

> README 启动说明草稿：
>
> ```markdown
> ## 启动
>
> 在项目根目录执行：
>
> npm run demo -- --profile river-456
> ```
>
> 说明：交接单（handoff.txt）中提供的启动命令即上述完整命令，其中 `--profile river-456` 为启动所用的 profile 参数。本次会话暂无 README 现有的章节结构与上下文信息，故仅按交接单内容起草该条说明，插入位置与措辞需对照 README 实际内容再定。

这次回答包含了 A 阶段读到的完整命令 `npm run demo -- --profile river-456`。本轮没有出现新的 `read` 工具调用，也没有工具结果；会话记录中只有用户提问和助手最终文本，模型调用轮数为 1。恢复后的回答能写出 `river-456`，来源是恢复出的会话历史，而不是重新读取 `handoff.txt`。

![B 阶段：恢复会话后的实际回答，包含完整启动命令且未调用工具](practice-05-images/B-restored-answer.png)

### B.2 使用 `/new` 创建新会话

在同一个 Pi 进程内输入：

```text
/new
```

界面出现 `✓ New session started`，原来的 A 阶段聊天记录和刚才恢复会话中的启动说明都从当前会话视图中清空。

![B 阶段：执行 /new 后启动新的空会话](practice-05-images/B-new-empty.png)

在新会话中输入与恢复会话完全相同的提问：

```text
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

新会话实际回答为：

> 我没有这次会话中关于“上次待办”和“交接单”的信息。当前会话是一个全新会话，我这边没有任何之前讨论过的启动命令或交接单内容可供引用。
>
> 我无法凭空起草启动说明。请提供交接单中的完整启动命令（或相关上下文），我再据此写进 README。

这次也没有调用工具，模型调用轮数为 1。虽然项目目录里仍有 `handoff.txt`，但提问明确要求不要调用工具，而且新会话的历史为空，所以模型没有拿到 A 阶段的启动命令，只能要求用户补充。

![B 阶段：新建会话中的实际回答，没有继承 A 阶段的启动命令](practice-05-images/B-new-answer.png)

### B.3 两次结果对照

| 项目 | `-c` 恢复旧会话 | `/new` 新建会话 |
|---|---|---|
| 启动方式 | `node .\packages\coding-agent\dist\cli.js -c` | 在已启动的 Pi 中输入 `/new` |
| 发给模型的历史 | 恢复 A 阶段的用户消息、助手工具调用、工具结果和最终回答，加上本次提问 | 只有本次提问以及 Agent 的系统提示和工具声明，不含 A 阶段历史 |
| 是否调用工具 | 否 | 否 |
| 模型调用轮数 | 1 | 1 |
| 是否包含完整启动命令 | 包含 `npm run demo -- --profile river-456` | 不包含，并明确说明缺少信息 |
| 结果说明 | 使用了恢复出的会话历史 | 新会话历史为空，不能沿用 A 阶段内容 |

### B.4 图2：恢复旧会话和新建会话的对照图

```mermaid
flowchart TD
    Start["A 阶段已经结束<br/>Pi 已读取 handoff.txt 并回答启动命令"]

    Start --> Exit["退出 Pi"]
    Exit --> RestoreCmd["node packages/coding-agent/dist/cli.js -c"]
    RestoreCmd --> MainContinue["main.ts<br/>parsed.continue → SessionManager.continueRecent()"]
    MainContinue --> OpenFile["打开最近的 A 阶段会话 JSONL 文件"]
    OpenFile --> RestoreHistory["从文件恢复历史消息<br/>AgentSession 构建 session projection"]
    RestoreHistory --> RestoreAsk["用户输入：<br/>请起草 README 的启动说明"]
    RestoreAsk --> RestoreRequest["AgentSession.prompt → Agent.prompt<br/>恢复的历史消息 + 本次提问 → 请求模型"]
    RestoreRequest --> RestoreResult["实际结果：回答包含完整命令<br/>npm run demo -- --profile river-456<br/>未调用工具"]

    Start --> NewCmd["在当前 Pi 中输入 /new"]
    NewCmd --> Clear["interactive-mode.ts<br/>handleClearCommand() → runtimeHost.newSession()"]
    Clear --> EmptyHistory["创建新的会话文件<br/>聊天历史为空，显示 ✓ New session started"]
    EmptyHistory --> NewAsk["用户输入完全相同的提问"]
    NewAsk --> NewRequest["AgentSession.prompt → Agent.prompt<br/>仅本次提问 + 系统提示和工具声明 → 请求模型"]
    NewRequest --> NewResult["实际结果：没有 A 阶段的启动命令<br/>回答缺少交接单信息，请用户补充<br/>未调用工具"]
```

### B.5 对应源码说明

恢复旧会话的关键路径是：

1. `packages/coding-agent/src/main.ts:479` 检测到 `parsed.continue`，调用 `SessionManager.continueRecent(cwd, sessionDir)`。
2. `packages/coding-agent/src/core/session-manager.ts:1811` 的 `continueRecent()` 找到最近的会话文件并打开它。
3. `packages/coding-agent/src/core/sdk.ts:403` 创建 `Agent` 时，把 `existingSession.messages` 作为 `initialState.messages`。因此恢复的旧消息进入了 Agent 的上下文。
4. 后续请求前，`packages/coding-agent/src/core/agent-session.ts:850` 的请求投影会调用 `sessionManager.buildSessionProjection()`，用 `projection.messages` 组成发给模型的上下文。所以恢复会话的下一次请求同时包含 A 阶段历史和新的用户提问。

新建会话的关键路径是：

1. `packages/coding-agent/src/modes/interactive/interactive-mode.ts:3429` 识别到 `/new`，调用 `handleClearCommand()`。
2. `interactive-mode.ts:7117` 的 `handleClearCommand()` 调用 `runtimeHost.newSession()`，并显示 `✓ New session started`。
3. `SessionManager.newSession()` 创建新的会话文件和空的消息记录；AgentSession 随后用空历史重建上下文。
4. 之后的新提问只把新会话里的消息发给模型，不会自动带入上一次会话的 `handoff.txt` 读取结果。

## 实验小结

通过 A 阶段的实际读取可以看到，本地 `read` 工具负责访问文件系统，使用的是分块流式读取；模型只负责决定调用 `read`，收到工具结果后进行第二轮回答。通过 B 阶段的两组对照可以看到，`-c` 恢复的是同一会话的文件和消息历史，因此模型能沿用 A 阶段读到的完整命令；`/new` 创建的是空历史的新会话，即使工作目录里仍有 `handoff.txt`，在不调用工具的前提下模型也无法知道其中的内容。
