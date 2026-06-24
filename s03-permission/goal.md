# S03: Permission

> **Permission 的本质，是在模型提出工具调用之后、工具真正执行之前，由程序把请求路由成 `allow`、`ask` 或 `deny`。**

语言模型可以提出动作，但不应该天然拥有执行一切动作的权力。

例如，用户只说：

```text
清理一下项目
```

模型可能只是删除构建缓存，也可能生成危险命令：

```bash
rm -rf /
```

安全不能只依赖模型“足够谨慎”，也不能只在 system prompt 中写一句“不要执行危险操作”。真正的安全边界必须落在 Harness 代码里：

```text
模型提出 tool_use
-> 程序检查权限
-> 允许、询问或拒绝
-> 只有通过后才调用工具处理函数
```

所以 s03 的核心目标只有一个：

> **在工具调用意图与真实副作用之间，加入一个由代码控制的决策点。**

---

## 名词解释

### 1. `block`

> Claude API 返回的一个内容块。

当 `block.type == "tool_use"` 时，它代表模型提出的一张“工具调用申请单”：

```python
block.type	 # text 返回普通文字； tool_use 申请调用工具
block.name   # 想调用哪个工具
block.input  # 调用工具所需的参数字典
block.id     # 本次工具调用的唯一编号
```

例如：

```python
block.name == "bash"
block.input == {"command": "rm old.log"}
```

### 2. `permission gate`

> 工具执行前的一道权限闸门。

它不负责执行工具，只负责回答：

```text
这个工具调用能不能继续？
```

### 3. `deny`

> 明确拒绝，不允许工具处理函数运行。

适用于无论当前上下文如何都不能接受的操作，例如教学版中的：

```text
rm -rf /
sudo
shutdown
mkfs
```

### 4. `ask`

> 系统发现请求可能有风险，暂停执行并请用户决定。

例如：

```bash
rm old.log
```

删除文件有风险，但它也可能是用户真正需要的正常操作，所以不能一概拒绝。

### 5. `allow`

> 没有命中禁止或询问条件，或者用户明确批准，可以继续执行。

例如：

```python
read_file({"path": "README.md"})
```

### 6. `default deny`

> 用户没有明确同意时，默认按拒绝处理。

代码中的提示：

```text
Allow? [y/N]
```

只有输入 `y` 或 `yes` 才允许；直接回车或其他输入都会拒绝。

---

## 最小心智模型

把 Permission 想成工具执行前的安检台：

```text
Claude 产生 tool_use
        |
        v
Gate 1: 命中硬拒绝列表？
        |
        +-- 是 ------------------------> deny
        |
        +-- 否
             |
             v
Gate 2: 命中风险规则？
             |
             +-- 否 ------------------> allow
             |
             +-- 是
                  |
                  v
Gate 3: 用户是否明确批准？
                  |
                  +-- 否 -------------> deny
                  |
                  +-- 是 -------------> allow
```

三道闸门的职责不同：

| 闸门               | 解决的问题                           | 命中后的结果 |
| ------------------ | ------------------------------------ | ------------ |
| Gate 1：硬拒绝列表 | 是否属于永远禁止的操作               | 直接拒绝     |
| Gate 2：规则匹配   | 是否属于需要结合上下文判断的风险操作 | 交给用户审批 |
| Gate 3：用户审批   | 用户是否愿意承担这次操作的风险       | 允许或拒绝   |

这里最关键的是：

> **Gate 2 命中不等于拒绝，而是把请求从“自动执行”改道到“询问用户”。**

---

## 为什么权限检查必须放在 Harness 层

system prompt 可以告诉模型：

```text
All destructive operations require user approval.
```

但这只是一条给模型看的行为提示，不是强制执行机制。

真正可靠的顺序必须由 Python 代码保证：

```python
if not check_permission(block):
    continue

output = handler(**block.input)
```

如果把检查写到工具执行之后：

```python
output = handler(**block.input)
check_permission(block)
```

就像炸药已经引爆后才开始检查许可证，权限系统已经失去意义。

---

## 关键数据结构

### 1. `DENY_LIST`

```python
DENY_LIST = [
    "rm -rf /", "sudo", "shutdown", "reboot",
    "mkfs", "dd if=", "> /dev/sda",
]
```

它保存教学版中绝对禁止的 Bash 命令特征。

`check_deny_list()` 逐个做子字符串匹配：

```python
def check_deny_list(command: str) -> str | None:
    for pattern in DENY_LIST:
        if pattern in command:
            return f"Blocked: '{pattern}' is on the deny list"
    return None
```

返回值表达的是：

```text
字符串 -> 命中，字符串就是拒绝原因
None   -> 没命中，继续下一道闸门
```

### 2. `PERMISSION_RULES`

每条规则由三部分组成：

```python
{
    "tools": [规则适用的工具],
    "check": 检查参数是否存在风险的函数,
    "message": 命中后的说明,
}
```

例如 Bash 风险规则：

```python
{
    "tools": ["bash"],
    "check": lambda args: any(
        kw in args.get("command", "")
        for kw in ["rm ", "> /etc/", "chmod 777"]
    ),
    "message": "Potentially destructive command",
}
```

这条规则表达的是：

```text
如果工具是 bash，
并且 command 包含任意风险关键词，
就不要自动执行，而要询问用户。
```

### 3. 路径规则

```python
not (WORKDIR / args.get("path", "")) \
    .resolve() \
    .is_relative_to(WORKDIR)
```

它先把输入路径转换为规范的绝对路径，再判断最终位置是否仍在 `WORKDIR` 内。

假设：

```python
WORKDIR = Path("/home/moon/project")
path = "../secret.txt"
```

解析后会得到：

```text
/home/moon/secret.txt
```

它不属于 `/home/moon/project`，因此规则返回 `True`，触发用户审批。

---

## 最小实现

### 第一步：检查硬拒绝列表

只有 Bash 工具需要检查这里定义的命令模式：

```python
if block.name == "bash":
    reason = check_deny_list(block.input.get("command", ""))
    if reason:
        print(f"⛔ {reason}")
        return False
```

一旦命中，立即返回 `False`，不会询问用户，也不会进入工具处理函数。

### 第二步：检查上下文规则

```python
reason = check_rules(block.name, block.input)
```

`check_rules()` 同时检查：

```text
当前工具是否属于 rule["tools"]
rule["check"] 是否判断当前参数有风险
```

两者同时成立才返回风险说明。

### 第三步：询问用户

```python
if reason:
    decision = ask_user(block.name, block.input, reason)
    if decision == "deny":
        return False
```

只有 `y` 和 `yes` 会得到 `allow`：

```python
return "allow" if choice in ("y", "yes") else "deny"
```

### 第四步：最终放行

```python
return True
```

能走到这里有两种情况：

1. 请求没有命中任何风险规则。
2. 请求命中了风险规则，但用户明确批准。

### 第五步：接入 Agent Loop

s02 的主循环几乎完全保留，只在执行 handler 之前插入权限检查：

```python
for block in response.content:
    if block.type != "tool_use":
        continue

    if not check_permission(block):
        results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": "Permission denied.",
        })
        continue

    handler = TOOL_HANDLERS.get(block.name)
    output = handler(**block.input)
```

这说明 Permission 不是新的工具，也没有改变 Agent Loop 的基本回路。它只是给原有的“工具路由 → 执行”之间增加了一道门。

---

## 拒绝后为什么仍要返回 `tool_result`

权限拒绝意味着“不执行工具”，不意味着“丢掉这次工具调用”。

模型已经发出带有 `block.id` 的 `tool_use`，所以 Harness 仍要返回对应结果：

```python
{
    "type": "tool_result",
    "tool_use_id": block.id,
    "content": "Permission denied.",
}
```

这样模型下一轮才能知道：

```text
不是工具没有响应，
而是这次操作被权限系统拒绝了。
```

模型随后可以改用安全方案、向用户解释，或者停止任务。

---

## 三个完整例子

### 例一：安全读取，自动通过

```python
block.name = "read_file"
block.input = {"path": "README.md"}
```

流程：

```text
不是 bash，不查命令拒绝列表
-> 没有命中风险规则
-> check_permission() 返回 True
-> 执行 run_read(path="README.md")
```

### 例二：删除普通文件，询问用户

```python
block.name = "bash"
block.input = {"command": "rm old.log"}
```

流程：

```text
没有命中硬拒绝列表
-> 命中 Gate 2 的 "rm " 风险规则
-> ask_user() 暂停并询问
-> 用户输入 y：执行
-> 用户回车或输入 n：拒绝
```

### 例三：根目录删除，直接拒绝

```python
block.name = "bash"
block.input = {"command": "sudo rm -rf /"}
```

流程：

```text
Gate 1 命中 "rm -rf /" 或 "sudo"
-> 立即返回 False
-> 不进入用户审批
-> 不运行 run_bash()
-> 向模型返回 Permission denied.
```

---

## `safe_path` 与 Permission 的区别

这两个机制容易混淆，但职责不同。

```text
Permission  -> 工具执行前做 allow / ask / deny 决策
safe_path   -> 文件工具内部强制路径不能逃出 WORKDIR
```

当前教学代码中，写工作区外会先触发用户审批；即使用户选择允许，`run_write()` 或 `run_edit()` 内部的 `safe_path()` 仍会拒绝越界路径。

因此本章的“写工作区外”规则主要用于展示上下文风险如何触发 `ask`，它并没有取消文件工具原有的硬边界。

可以把它们理解成：

```text
Permission 是门卫：决定是否让请求走向工具。
safe_path 是工具自身的护栏：即使进了门，也不能越界。
```

---

## Code.py 流程

```plaintext
1. 用户请求进入 history

2. Claude 返回一个或多个 tool_use block

3. Agent Loop 遍历 response.content

4. 对每个 tool_use 调用 check_permission(block)

5. 如果 Bash 命中 DENY_LIST：
   - 直接拒绝
   - 不执行 handler
   - 生成 Permission denied. 的 tool_result

6. 如果命中 PERMISSION_RULES：
   - 暂停循环
   - 显示工具名称、参数和风险原因
   - 等待用户输入

7. 用户拒绝：
   - 不执行 handler
   - 生成 Permission denied. 的 tool_result

8. 没有风险，或用户批准：
   - 根据 block.name 找到 TOOL_HANDLERS
   - 用 **block.input 调用 handler

9. 所有 tool_result 加入 history

10. 下一轮 Claude 根据成功、失败或拒绝结果继续推理
```

---

## 该章节重点

这一章需要真正掌握的是：

1. 模型只能提出工具调用，Harness 决定是否执行。
2. 权限检查必须发生在真实副作用之前。
3. 硬拒绝、风险询问和自动允许是三种不同路径。
4. Gate 2 负责识别“需要问”，Gate 3 才负责作出用户决策。
5. 被拒绝的调用仍然要用 `tool_use_id` 返回 `tool_result`。
6. 工具内部护栏与统一权限管线可以同时存在。

务必牢记：

> **模型负责提议，权限系统负责裁决，工具处理函数负责执行。**

---

## 初学者最容易犯的错

### 1. 只在 system prompt 里要求模型谨慎

提示词是建议，代码检查才是执行边界。

### 2. 在 handler 执行后才检查权限

副作用已经发生，再拒绝没有意义。

### 3. 把 Gate 2 命中直接理解成拒绝

Gate 2 的职责是发现风险并触发 Gate 3，而不是替用户作决定。

### 4. 用户直接回车时默认允许

权限系统应该采用默认拒绝：只有明确的 `y` 或 `yes` 才放行。

### 5. 拒绝后直接 `continue`，却不生成 `tool_result`

这样 Claude 收不到对应结果，消息协议会断裂，也不知道工具为什么没有执行。

### 6. 以为简单字符串名单就是完整安全沙箱

下面的代码只适合教学：

```python
if pattern in command:
```

它可能误伤只是在文本中提到 `sudo` 的命令，也可能被空格变化、Shell 展开、变量或间接脚本绕过。

### 7. 认为用户批准可以绕过所有工具内部限制

当前实现中，`safe_path()` 仍然会阻止文件工具逃出工作区。审批与工具护栏是两层机制。

---

## 深入 CC 源码

教学版把权限系统压缩为一条清晰的三闸门管线；生产级 Claude Code 的决策更丰富。

### 1. 权限结果不只三种

生产版的 `PermissionResult` 包含：

```text
allow        直接允许
deny         直接拒绝
ask          请求用户审批
passthrough  当前工具不作决定，交给通用权限管线
```

`passthrough` 让工具自己的权限判断与系统通用规则能够组合，而不必由每个工具独自作出最终决定。

### 2. 执行前不只检查权限规则

生产版还会依次处理多类检查，例如：

```text
参数结构验证
-> 工具级语义验证
-> PreToolUse hooks
-> 权限规则与工具自身判断
-> 用户交互或自动审批
-> 真正执行工具
```

所以 Permission 是工具执行管线的一部分，而不是孤立的一个 `if`。

### 3. 规则不只来自一张本地列表

生产版权限规则可以来自用户配置、项目配置、本地配置、企业策略、CLI 参数、命令和会话临时授权等多个来源，并按优先级合并。

这解决的是：

```text
个人偏好、项目约束、企业政策和本次会话决定发生冲突时，谁说了算？
```

### 4. `isDestructive()` 不等于权限判断

在生产版中，`isDestructive()` 主要用于 UI 展示危险标签，并不直接决定 allow 或 deny。真正的权限结论仍由权限管线产生。

### 5. 自动审批与权限冒泡

某些自动模式会结合安全白名单、已有模式和分类器判断是否可以自动批准，减少每一步都弹窗的打断。

当子 Agent 需要权限时，审批请求还可以冒泡到父 Agent 所在的终端，让真正的用户作出决定，而不是让子 Agent 静默失败。

教学版暂时省略这些机制，是为了先看清最重要的骨架：

```text
tool_use -> permission decision -> tool execution
```

---

## 从 s03 到 s04

s03 直接在 Agent Loop 中调用：

```python
check_permission(block)
```

这足以建立权限边界。但随着系统继续加入日志、审计、格式化、自动提交等执行前后逻辑，如果全部硬编码进循环，Agent Loop 会迅速膨胀。

s04 将引入 Hooks，把这些扩展逻辑挂到固定生命周期节点上，同时保持主循环清晰。

---
