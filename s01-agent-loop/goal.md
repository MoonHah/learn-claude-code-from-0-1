# S01: Agent Loop

> **Agent Loop 的本质，是把“模型的动作意图”变成“真实执行结果”，再把结果送回模型继续推理。**

语言模型本身只会"生成下一段内容"。

它不会自己：

- 打开文件
- 运行命令
- 观察报错
- 把工具结果再接着用下一步推理

如果没有 `loop` 这一层代码在中间反复做下面这件事：

```
发请求给模型
-> 发现模型想调用工具
-> 真的去执行工具
-> 把结果再喂回给模型
-> 继续下一轮
```

那模型就只是一个"会说话的程序"，而不是一个"会干活的 Agent"。

所以 `loop` 的核心目标只有一个：

> **把 "模型 + 工具" 连接成一个能持续推进任务的主循环。**

---

## 名词解释

### 1. `loop`

> 只要任务没做完，系统就继续重复同一套步骤。

### 2. `turn`

> 可以理解成一轮
>
> 最小版本里，一轮通常包含：
>
> 1. 把当前消息发给模型
> 2. 读取模型回复
> 3. 如果模型调用了工具，就执行工具
> 4. 把工具结果写回历史消息
>
> 然后才进入下一轮。

### 3. `tool_result`

> 工具执行的结果。
>
> 他不是随便打印在终端上的日志，而是：
>
> 要重新写回对话历史、让模型下一轮真的能看见的结果块。

### 4. 什么是 `state`

> 当前运行状态。
>
> 可以理解成：
>
> 主循环继续往下走时，需要一直带着走的那份数据。
>
> 最小版本里，最重要的状态就是：
>
> - `messages`
> - 当前是第几轮
> - 这一轮结束后为什么还要继续

---

## 最小心智模型

先把整个 Agent 想成下面这条回路：

```text
user message
   |
   v
LLM
   |
   +-- 普通回答 ----------> 结束
   |
   +-- tool_use ----------> 执行工具
                              |
                              v
                         tool_result
                              |
                              v
                         写回 messages
                              |
                              v
                         下一轮继续
```

这里最关键的在于：

> **工具结果必须重新进入消息历史，成为下一轮推理的输入。**

如果少了这一步，模型就无法基于真实观察继续工作。

---

### 关键数据结构

#### 1. Message

最小教学版里，可以先把消息理解成：

```json
{"role": "user", "content": "..."}
{"role": "assistant", "content": [...]}}
```

这里重要的不是字段名字，而是需要记住：

> 消息历史不是聊天记录展示层，而是模型下一轮要读的工作上下文。

#### 2. Tool Result Block

当工具执行完后，你要把它包装回消息流：

```json
{
    "type": "tool_result",
    "tool_use_id": "...",
    "content": "...",
}
```

`tool_use_id` 的作用很简单：

> 告诉模型"这条结果对应的是你刚才哪一次工具调用"。

#### 3. LoopState

该章节不建议只用一堆零散局部变量。

最小也应该显示收拢出一个循环状态：

```python
state = {
	"messages": [...],
	"turn_count": 1,
	"transition_reason": None,
}
```

这里的 `transition_reason` 先只需要理解成：

> 这一轮结束后，为什么要继续下一轮。

最小教学版只用一种原因就够了：

```python
"tool_result"
```

也就是：

> 因为刚执行完工具，所以要继续。

---

### 最小实现

#### 第一步：准备初始消息

用户的请求先进入 `messages` :

```python

messages = [{"role": "user", "content": query}]
```

#### 第二步：调用模型

把消息历史、system prompt 和工具定义一起发给模型：

```python
response = client.messages.create(
    model=MODEL,
    system=SYSTEM,
    messages=messages,
    tools=TOOLS,
    max_tokens=8000,
)
```

#### 第三步：追加 assistant 回复

```python
messages.append("role": "assistant", "content": response.content)
```

这一步非常重要。

如果忽略把 assistant 回复本身写回历史，这样下一轮上下文就会断掉。

#### 第四步：如果模型调用了工具，就执行

```python
results = []
for block in response.content:
    if block.type == "tool_use":
        output = run_bash(block.input["command"])
        results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": output,
        })
```

#### 第五步：把工具结果作为新消息写回去

```python
messages.append({"role": "user", "content": results})
```

然后下一轮重新发给模型。

#### 组成一个完整循环

```python
def agent_loop(state):
    while True:
        response = client.messages.create(
            model=MODEL,
            system=SYSTEM,
            messages=state["messages"],
            tools=TOOLS,
            max_tokens=8000,
        )

        state["messages"].append({
            "role": "assistant",
            "content": response.content,
        })

        if response.stop_reason != "tool_use":
            state["transition_reason"] = None
            return

        results = []
        for block in response.content:
            if block.type == "tool_use":
                output = run_tool(block)
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output,
                })

        state["messages"].append({"role": "user", "content": results})
        state["turn_count"] += 1
        state["transition_reason"] = "tool_result"
```

---

### 它如何接进整个系统

从现在开始，后面的章节本质上都在做同一件事情：

> **往这个循环里增加新的状态、新的分支判断和新的执行能力。**

例如：

```python
s02 往里面接工具路由
s03 往里面接规划状态
s06 往里面接上下文压缩
s07 往里面接权限判断
s11 往里面接错误恢复
```

务必牢记下面的这一句话：

> **Agent 的核心不是"模型很聪明"，而是"系统持续把现实结果喂回模型"。**

---

### **该章节重点**

在这一章节我们需要学会的不是复杂边界，而是：

1. `assistant回复` 要写回历史
2. `tool_result` 要写回历史
3. 主循环要持续推进

但你也要知道，这只是第一层简化。

---

### 初学者最容易犯的错

#### 1. 把工具结果打印出来，但不写回 `messages`

这样模型下一轮根本看不到真实执行结果。

#### 2. 只保存用户消息，不保存 assistant 消息

这样上下文会断层，模型会越来越不像“接着刚才做”。

#### 3. 不给工具结果绑定 `tool_use_id`

模型会分不清哪条结果对应哪次调用。

#### 4. 一上来就把流式、并发、恢复、压缩全塞进第一章

这会让主线变得非常难学。

第一章最重要的是先把最小回路搭起来。

#### 5. 以为 `messages` 只是聊天展示

不是。

在 agent 里，`messages` 更像“下一轮工作输入”。

---

### Code.py 流程

```plaintext
1. history 加入用户问题

2. 调用 Claude

3. Claude 返回 tool_use：
   bash({"command": "ls -la"})

4. Python 执行：
   subprocess.run("ls -la")

5. 得到输出：
   README.md
   main.py
   tests/

6. 把工具结果加入 history

7. 再次调用 Claude

8. Claude 根据 ls 结果继续判断：
   - 可能继续 cat README.md
   - 也可能直接总结

9. 如果 Claude 不再 tool_use，agent_loop 结束

10. 终端打印最终回答
```

### 深入 CC 源码

当前任务中是按照 `stop_reason ！= "tool_use"` 来判断是否需要**退出循环**, 但是 CC 源码中是检查返回内容中是否包含 `tool_use` 块（因为流式响应中 stop_reason 不可靠）；同时 CC 有更多的退出路径和恢复策略做生产级保护。

#### 1. 循环结构差异

因为流式响应中 `stop_reason` 可能还没更新但内容里已经有 `tool_use` 块了。 CC 用 `needsFollowup` 标志：接收到流式消息时，只要监测到 `tool_use` 块就设为 `ture`; `QueryEngine.ts` 会从 `message_delta` 捕获真实 `stop_reason` 用于其他逻辑，但 query loop 本身靠 `needFollowUp` 决定是否继续。

### 2. 多条退出路径和继续路径

教学版只有 1 条退出路径（模型不调工具就结束）。生产版有多条退出和继续路径，覆盖 blocking limit、prompt too long、model error、abort、hook stop、max turns、token budget continuation、reactive compact retry 等场景。每种场景都有对应的恢复或退出策略。

#### 3. 流式工具执行和 QueryEngine

CC 的 `StreamingToolExecutor` 让工具在模型还在生成时就开始并行执行（根据工具是否 concurrency-safe 决定并发或独占）。`QueryEngine.ts` 额外加了费用超限、结构化输出验证失败等保护。教学版不实现这些——目标是概念清晰，不是性能极致。
