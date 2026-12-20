# 实践课4：Pi Agent 的模型调用与运行流程

## 基本信息

- 姓名：许俊
- 学号：202430224061
- GitHub 登录名：Juliet977
- 个人作业仓库：https://github.com/Juliet977/my-docs1
- 小组代码仓库：https://github.com/wzryqidong666/pi-hunnu-2026
- 实验源码版本：`c3cc91632d0a1950fb122605b190233f2aa0006e`

## 一、源码修改

修改的文件是 `packages/agent/src/agent-loop.ts`，共插入两行 `console.error` 日志。

第一处位于 `for (const result of toolResults)` 循环内，在 `currentContext.messages.push(result);` 下方。当前版本中该 push 语句是第 284 行，新增日志是第 285 行：

```ts
for (const result of toolResults) {
	currentContext.messages.push(result);
	console.error("[P4] 工具结果已加入上下文");
	newMessages.push(result);
}
```

第二处位于模型调用之前，在 `const response = await streamFunction(...)` 上方。当前版本中新增日志是第 413 行，原来的模型调用语句变为第 414 行：

```ts
console.error("[P4] Agent 即将请求模型");
const response = await streamFunction(config.model, llmContext, {
```

两处修改后的代码差异如下：

```diff
--- a/packages/agent/src/agent-loop.ts
+++ b/packages/agent/src/agent-loop.ts
@@ -282,6 +282,7 @@ async function runLoop(

 				for (const result of toolResults) {
 					currentContext.messages.push(result);
+					console.error("[P4] 工具结果已加入上下文");
 					newMessages.push(result);
 				}
 			}
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
 	const resolvedApiKey =
 		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;

+	console.error("[P4] Agent 即将请求模型");
 	const response = await streamFunction(config.model, llmContext, {
 		...config,
 		apiKey: resolvedApiKey,
```

编辑器中的实际位置如图 S1、S2 所示。

![S1：模型调用前新增的日志和下方的 await streamFunction](practice-04-images/S1-agent-before-model.png)

![S2：工具结果写入上下文后的新增日志](practice-04-images/S2-tool-result-context.png)

## 二、重新编译并启动编译产物

保存源码后，我按文档在项目根目录执行普通 `npm run build`。最初直接运行时，Node.js 的 `fetch` 没有继承 Windows 上已经开启的 FlClash 系统代理，在 `models.dev` 模型目录阶段连接超时。排查后，在当前 PowerShell 会话显式设置：

```powershell
$env:HTTP_PROXY='http://127.0.0.1:7890'
$env:HTTPS_PROXY='http://127.0.0.1:7890'
$env:NODE_USE_ENV_PROXY='1'
```

然后重新执行文档要求的普通构建：

```powershell
npm run build
```

这次 `telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp`、`ai`、`durable`、`env`、`agent`、`coding-agent` 全部构建成功，最终输出：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

紧接着执行 `$LASTEXITCODE`，实际输出 `0`，命令返回到项目根目录的 PowerShell 提示符。

![S3a：配置代理后普通 npm run build 的模型目录获取和编译过程](practice-04-images/S3a-build-progress.png)

![S3b：普通 npm run build 完成并返回 $LASTEXITCODE 为 0](practice-04-images/S3b-build-end.png)

编译完成后，直接运行文档指定的编译入口：

```powershell
node .\packages\coding-agent\dist\cli.js
```

命令行上下文如图 S4a，成功打开的 Pi 界面如图 S4b。界面左上角显示版本 `v1.5.2`，底部显示当前目录 `D:\xu\Pi-Homework\pi-hunnu-2026 (main)`。

![S4a：运行编译产物的命令](practice-04-images/S4a-command.png)

![S4b：编译产物成功打开 Pi 交互界面](practice-04-images/S4-pi-start.png)

## 三、准备两次会话的文件

在仓库根目录创建 `practice4.txt`，文件内容只有一行自定实验代号：

```text
P4-XUJUN-202430224061
```

两次会话都通过 `node .\packages\coding-agent\dist\cli.js` 启动新会话，使用同一个默认模型。会话日志记录显示两次使用的模型均为 `deepseek-v4-pro`，Provider 为 `deepseek`，思考级别为 `high`。

## 四、会话 A：直接问答

### 1. 输入指令

```text
请直接用一句话解释什么是 Git 分支。
```

### 2. 实际运行结果

会话 A 没有调用工具。Pi 最终回复为：

> Git 分支是一个指向某次提交的可移动轻量指针，让你能在不影响主线的情况下并行开发不同的功能或版本。

实际出现的 `[P4]` 日志只有一条：

```text
[P4] Agent 即将请求模型
```

这条日志说明 Agent 准备把当前消息上下文交给模型。模型直接生成最终回答，没有产生工具调用，因此没有出现“工具结果已加入上下文”日志，也没有进行第二次模型请求。会话 A 一共进入 **1 轮模型调用**。

![S5：会话 A 的输入指令、最终回复和 [P4] 日志](practice-04-images/S5-a-direct.png)

## 五、会话 B：读取文件

### 1. 输入指令

```text
请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。
```

### 2. 实际运行结果

会话 B 调用了 `read` 工具一次。会话记录中的工具调用参数为：

```json
{
  "path": "D:/xu/Pi-Homework/pi-hunnu-2026/practice4.txt",
  "offset": 1,
  "limit": 200
}
```

工具返回的文件内容是：

```text
P4-XUJUN-202430224061
```

Pi 最终回复为：

> 文件中的实验代号是：**P4-XUJUN-202430224061**

为了把混在交互界面中的 stderr 日志完整保留下来，会话 B 又重复运行了一次，并通过 `cmd.exe` 把 stderr 原样写入临时文件；退出 Pi 后，在终端中用 `Get-Content -Encoding UTF8` 显示该文件。这次运行同样只调用一次 `read`，读到相同的实验代号，表现与前一次一致。

实际出现的 `[P4]` 日志顺序如下：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

顺序说明：

1. 第一次出现“Agent 即将请求模型”，Agent 把用户问题和可用工具交给模型。
2. 模型返回 `read` 工具调用，本地工具读取 `practice4.txt`。
3. `currentContext.messages.push(result)` 把工具结果写入上下文，紧接着输出“工具结果已加入上下文”。
4. Agent 再次到达模型调用位置，输出第二条“Agent 即将请求模型”，把包含工具结果的新上下文再次交给模型。
5. 模型根据工具结果给出最终回复。

会话 B 一共进入 **2 轮模型调用**，执行 **1 次工具调用**。

![S6：会话 B 的输入、read 工具记录、实验代号和完整有序日志](practice-04-images/S6-b-ordered-logs.png)

## 六、两次会话对比

| 项目 | 会话 A：直接问答 | 会话 B：读取文件 |
|---|---|---|
| 输入指令 | 请直接用一句话解释什么是 Git 分支。 | 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。 |
| 是否调用工具 | 否 | 是，调用 `read` 一次 |
| `[P4]` 日志及顺序 | `[P4] Agent 即将请求模型` | `[P4] Agent 即将请求模型` → `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型` |
| 模型调用轮数 | 1 轮 | 2 轮 |
| 最终回复 | Git 分支是一个指向某次提交的可移动轻量指针，让你能在不影响主线的情况下并行开发不同的功能或版本。 | 文件中的实验代号是：**P4-XUJUN-202430224061** |

从两次运行的对比可以看出，`[P4] Agent 即将请求模型` 记录的是 Agent 到达一次模型请求的位置，不只是用户刚发出问题的那一次。只要工具结果进入上下文后还需要模型继续判断，Agent 就会再次请求模型，所以会话 B 比会话 A 多一条“即将请求模型”日志。

## 七、谁读取了文件，下一轮模型请求多了什么

文件不是远程模型直接读取的。远程模型根据用户问题生成了 `read` 工具调用；真正读取本地 `practice4.txt` 的是本地 `coding-agent` 执行流程中的 `read` 工具。

`read` 工具返回的 `P4-XUJUN-202430224061` 先通过以下语句加入 `currentContext.messages`：

```ts
currentContext.messages.push(result);
```

因此下一次模型请求比第一次请求多了工具返回结果，也就是 `practice4.txt` 中的实验代号，同时上下文里也保留了刚才的助手工具调用和工具结果消息。模型收到这份新上下文后，才能把文件中的代号写进最终回复。

## 八、运行流程简图

```mermaid
flowchart LR
    CA["coding-agent<br/>CLI / 会话与工具"] --> AG["agent<br/>agent-loop.ts"]
    AG --> AI["ai<br/>统一模型调用层"]
    AI --> LLM["远程模型服务<br/>deepseek-v4-pro"]
    LLM -. "返回 read 工具调用" .-> AI
    AI --> AG
    AG -. "执行 read 工具" .-> CA
    CA -. "返回 practice4.txt 内容" .-> AG
    AG -->|"工具结果加入上下文，再次请求"| AI
    AI --> LLM
    LLM -. "最终回复实验代号" .-> AI
    AI --> AG
    AG --> CA
```

## 九、实验小结

本次实验先修改 `agent-loop.ts`，在模型请求前和工具结果写入上下文后各加一行日志，然后重新编译并运行 `dist/cli.js`。最初普通 `npm run build` 因 Node `fetch` 未继承 FlClash 系统代理而直连 `models.dev` 超时；设置 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NODE_USE_ENV_PROXY=1` 后，普通 `npm run build` 完整成功，退出码为 `0`。

会话 A 没有工具调用，只进行一轮模型请求；会话 B 调用一次 `read` 工具，工具结果加入上下文后进行第二轮模型请求。两次运行的实际日志和回复表明：`[P4] Agent 即将请求模型` 对应每一次向模型发起请求，`[P4] 工具结果已加入上下文` 对应工具结果写回上下文的时刻，第二类日志之后的下一轮模型请求会携带刚读取到的文件内容。
