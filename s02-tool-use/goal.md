## S02: 工具使用

> 主循环本身不用变复杂！工具能力依赖一层清晰的路由面增长。
>
> *"加一个工具，只加一个 handler"* --> 循环不用动，新工具注册进 `dispatch map` 就行。
> `Harness 层` --> 工具分发（扩展模型能触达的边界）。

---

### 问题

只有 `bash` 时，所有操作都走 shell。`cat` 截断不可预测，`sed` 遇到特殊字符就崩，每次 bash 调用都是不受约束的安全面。专用工具 (`read_file`, `write_file`) 可以在工具层面做路径沙箱。

**🔥 关键洞察：** 加工具不需要改循环 ！

---

### 解决方案

```plaintext
```

---

### 工作原理

> 1️⃣ 每个工具有一个处理函数。路径沙箱防止逃逸工作区。

```python-repl
# 把用户传入的路径限制在指定工作目录 WORKDIR 内，防止访问工作区外的文件
def safe_path(p: str) -> Path:
    path = (WORKDIR / p).resolve()
    if not path.is_relative_to(WORKDIR):
        raise ValueError(f"Path escapes workspace: {p}")
    return path
```

```python-repl
def run_read(path: str, limit: int = None) -> str:
    text = safe_path(path).read_text()
    lines = text.splitlines()
    if limit and limit < len(lines):
        lines = lines[:limit]
    return "\n".join(lines)[:50000]
```

> 2️⃣ dispatch map 将工具名映射到处理函数。

> 3️⃣ 循环中按名称查找处理函数。循环体本身与 s01 完全一致。

```
for block in response.content:
    if block.type == "tool_use":
        handler = TOOL_HANDLERS.get(block.name)
        output = handler(**block.input) if handler \
            else f"Unknown tool: {block.name}"
        results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": output,
        })
```

加工具 = 加 handler + 加 schema。 **循环永远不变！**

---

### 相对 S01 的变更

| 组件       | 之前 (s01)       | 之后 (s02)                  |
| ---------- | ---------------- | --------------------------- |
| Tools      | 1 (仅 bash)      | 4 (bash, read, write, edit) |
| Dispatch   | 硬编码 bash 调用 | `TOOL_HANDLERS` 字典      |
| 路径安全   | 无               | `safe_path()` 沙箱        |
| Agent loop | 不变             | 不变                        |

---

### 消息规范化

当系统变复杂后，内部消息列表会出现 API 不接受的格式问题。所以需要在发送前做一次规范化：

为什么需要？

API 协议有三条硬性约束：

1. 每个 `tool_use` 块**必须**有匹配的 `tool_result` (通过 `tool_use_id` 关联)
2. `user` / `assistant` 消息必须**严格交替** (不能连续两条同角色)
3. 只接受协议定义的字段 (内部元数据会导致 400 错误)

#### 实现

```python-repl
def normalize_messages(messages: list) -> list:
    """将内部消息列表规范化为 API 可接受的格式。"""
    normalized = []

    for msg in messages:
        # Step 1: 剥离内部字段
        clean = {"role": msg["role"]}
        if isinstance(msg.get("content"), str):
            clean["content"] = msg["content"]
        elif isinstance(msg.get("content"), list):
            clean["content"] = [
                {k: v for k, v in block.items()
                 if k not in ("_internal", "_source", "_timestamp")}
                for block in msg["content"]
            ]
        normalized.append(clean)

    # Step 2: tool_result 配对补齐
    # 收集所有已有的 tool_result ID
    existing_results = set()
    for msg in normalized:
        if isinstance(msg.get("content"), list):
            for block in msg["content"]:
                if block.get("type") == "tool_result":
                    existing_results.add(block.get("tool_use_id"))

    # 找出缺失配对的 tool_use, 插入占位 result
    for msg in normalized:
        if msg["role"] == "assistant" and isinstance(msg.get("content"), list):
            for block in msg["content"]:
                if (block.get("type") == "tool_use"
                        and block.get("id") not in existing_results):
                    # 在下一条 user 消息中补齐
                    normalized.append({"role": "user", "content": [{
                        "type": "tool_result",
                        "tool_use_id": block["id"],
                        "content": "(cancelled)",
                    }]})

    # Step 3: 合并连续同角色消息
    merged = [normalized[0]] if normalized else []
    for msg in normalized[1:]:
        if msg["role"] == merged[-1]["role"]:
            # 合并内容
            prev = merged[-1]
            prev_content = prev["content"] if isinstance(prev["content"], list) \
                else [{"type": "text", "text": prev["content"]}]
            curr_content = msg["content"] if isinstance(msg["content"], list) \
                else [{"type": "text", "text": msg["content"]}]
            prev["content"] = prev_content + curr_content
        else:
            merged.append(msg)

    return merged
```

在 Agent loop 中，每次 API 调用前运行：

```python-repl
response = client.messages.create(
    model=MODEL, system=system,
    messages=normalize_messages(messages),  # 规范化后再发送
    tools=TOOLS, max_tokens=8000,
)
```

**关键洞察：**

> `messages` 列表是系统的内部表示，API 看到的是规范化后的副本，两者不是同一个东西。

---

### 该章节总结

这一章最重要的，不是把完整工具运行时一次讲全，而是先讲清 3 个稳定点：

* tool schema 是给模型看的说明
* handler map 是代码里的分发入口
* `tool_result` 是结果回流到主循环的统一出口

```
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"], kw.get("limit")),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(kw["path"], kw["old_text"],
                                        kw["new_text"]),
}
```

---

### 深入CC源码

#### 1. 工具定义方式

**教学版：**TOOLS 数组 + TOOL_HANDLERS 字典，定义和实现分开。

**CC:** 每个工具是由 buildTool() 创建的独立对象，包含 schema、验证、权限、执行；然后通过 getAllBaseTools() 汇总所有工具。

#### 2. 并发安全判断：isConcurrencySafe()

教学版：模型返回多个工具调用后，按照原始顺序逐个执行，不做 batch()

CC：每个工具调用单独判断 tool.isConcurrencySafe() 确认并发安全，再把连续的并发安全调用合成同一个 batch

#### 3. 分区算法

CC 利用 partitionToolCalls() 对工具调用按连续块分批：

```
[read A, read B, glob *.py, bash "rm x", read C]
  → batch1(并发): [read A, read B, glob *.py]
  → batch2(串行): [bash "rm x"]
  → batch3(并发): [read C]
```

并发安全的工具编入同一个 batch，batch 内真正并发执行（存在并发上限）。遇到非并发安全的就开新 batch 串行执行。batch 之间严格顺序。

#### 4. 验证管线

CC 的每个工具调用经过严格的 5 步验证（`toolExecution.ts`）：

1. **Zod schema 验证** （`614-680`，教学版用 JSON Schema 替代）：参数类型/结构检查
2. **工具级 validateInput()** （`682-733`）：参数值验证（如路径是否在工作区内）
3. **PreToolUse hooks** （`800-862`，s04 详细介绍）：钩子可以返回消息、修改输入、阻止执行
4. **权限检查** （`921-931`，s03 的核心内容）：canUseTool + checkPermissions → allow/deny/ask
5. **执行 tool.call()** （`1207-1222`）

教学版省略了 Zod（用 JSON Schema）、省略了 validateInput（用安全函数）、保留了权限检查和钩子概念

#### 5. 流式工具执行

CC 的 StreamingToolExecutor 让工具在模型还在生成时就启动——不等模型话跟用户说完就开始执行了。 read_file 可能在模型还在输出"我来分析"的时候就跑完了，以追求回复速度快，高性能。

#### 6. 工具结果持久化

每个工具有一个 maxResultSizeChars 字段，结果超过这个值就直接落盘，模型看到的是预览 + 文件路径。FileRead比较特殊，采用 Infinity，防止读取文件的输出又被当成文件落盘。具体来说，如果 FileRead 的结果超过阈值被落盘，模型下次读那个落盘文件时又会触发落盘 → 无限循环（读文件 → 落盘 → 再读 → 再落盘 → ...）
