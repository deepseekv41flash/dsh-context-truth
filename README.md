# dsh-context-truth

[English](README-en.md) · [简体中文](README.md)

[![Listed on dsh-plugin.org](https://dsh-plugin.org/badges/listed.svg)](https://dsh-plugin.org/plugins/deepseekv41flash/dsh-context-truth)
[![npm](https://img.shields.io/npm/v/dsh-context-truth.svg)](https://www.npmjs.com/package/dsh-context-truth)
[![license](https://img.shields.io/npm/l/dsh-context-truth.svg)](./LICENSE)

> 让模型知道自己**真实的**上下文占用——每轮由宿主实测回填，并且不让"上下文快用完了"这句错话被压缩摘要继承下去。

DSH（DeepSeek Harness）插件 · 单一 peer 依赖（宿主自带的 `schemastery`）· 需要宿主服务 `systemPrompt`、`tokenMeter`、`std:timer`（DSH ≥ 0.4.0-rc.1，用于定时清扫）与 `compaction`（标准部署的 `dsh-base` 自带）· handoff 模式下 1 个工具（`handoff_ready`）· 1 个客户端设置卡片 · 免构建 · MIT

---

## 它解决什么问题

**DSH 从不把 token 用量告诉模型。** 模型只能靠"这个会话好像很长了"来猜，于是长会话里它会
在真实占用 **17%** 的时候宣布"上下文见底了"，停止写操作、把活儿甩给子代理。

更糟的是这个错判会**跨压缩存活**：

1. 模型自己写下"我的上下文快用尽了"；
2. 这句话进入压缩摘要（实测某会话摘要原文：`- Session budget is nearly exhausted; ...`）；
3. 检查点的固定引导语是 *"Treat the captured context as **established background**"*；
4. 于是每压缩一次，这个错误信念就被当作既定背景重新注入一次——**永远不会因为真实占用回落而被纠正**。

本插件同时掐断这条链的两端。

## 三个能力

### 1. 实测占用回填（默认开）

一条动态 runtime-context，每轮由宿主自己的 token meter 渲染：

```
Context occupancy (host-measured): 300K / 1.00M tokens used (30%). Automatic compaction
fires at 678K (68% of the window). About 378K tokens of headroom remain before it.
There is still real headroom — keep going, and keep durable notes or commits current as
you work. This host-measured line is the only authority on context pressure; never
estimate it from the conversation's length.
```

四档语气（`ample` / `moderate` / `tight` / `critical`）按**自动压缩阈值**的比例分档，
带 5% 迟滞；`ample` 档额外声明"此前所有'上下文快满了'的说法（含压缩检查点里的）都已作废"。
读数不足一个显示台阶时渲染为 `under 50K / 1.00M tokens used (under 5%)`——不会渲染成 `0`，
那会和同一行里的剩余量自相矛盾。

**余量还能撑几步**：`tight` / `critical` 档会把这行余量换算成本会话自己的节奏，例如
`At this session's recent rate that is roughly 6 more steps.`。它是**测出来的**，不是猜的——
每步增量取"步边界之间读数差"的**中位数**，步号来自宿主自己的 `(turn, step)` 计数器。所以
一次 30K 的工具结果拖不动它；而压缩折叠会让读数重锚（实测 200K → 不足 50K，3 秒内），
负增量会**清空历史**、让估算重新累积，绝不与旧基线平均。档位取 `1/2/3/5/8/13/20+` 且**向下取整**
（与余量本身同方向：绝不承诺比真实节奏更多的步数）。顶部是开放档：实测里原始步数在 23~38 之间
摆动、正骑在旧的 `21/34` 边界上，90 秒内让这一行翻了 4 次（其中一次快照重发完全由翻档造成），
而 20 步以上那个精确数字并不改变任何决策。档位另带**单边迟滞**：向下立即生效（少承诺的余量绝不
拖延），向上要超出该档 25%（`paceMargin`）才改口——骑在边界上的估算翻不动它，真正变慢的会话
也不会被永久卡住。它纯属展示——不参与分档、阈值或任何折叠判定；关掉它就是 0.1.3 的行文本。

**`tight` 档默认什么都不说**：这一档只报数字（已用、阈值、剩余量、约合几步），**不加任何收尾句**。
这是被实测逼出来的结论——三种措辞试过：0.1.3 命令"收尾、交接"，0.1.4 陈述"快折叠了，别让关键状态
只留在对话里"，两者都让模型开始在回复里**反复谈论压缩**并降低工作积极性，而 tight 恰恰是重发最
频繁的档（实测该档提交 333 次、间隔中位数 45 秒、成串出现 4~20 秒）。`tightAdvice: 'inform'` 可
恢复 0.1.4 那句，`'stop'` 恢复 0.1.3 的祈使句。

**这行会明说自己是遥测——而且不是一笔可以花掉的预算**：收尾句是"本行是宿主的后台遥测……不要提起它、
不要凭对话长度估计压力、**不要自行倒计时**（读数变化时它会自动重述），也不要对压缩采取任何动作：
**折叠由宿主在步与步之间自动完成**"。后半句同样是被实测逼出来的：模型前几次还抄得准，之后就自己往下
减——`30K → 28K → 16K → 10K → 7K → 5K`——而宿主报的数一直停在 `About 10K`（它只在跨档时重述）。
12 分钟后模型宣布 "Context is nearly exhausted (~5K)"，这个数宿主从未报过。

**这行同时回答"我还剩多少上下文"**：它原先只印"距折叠点的余量"，从没印"窗口还剩多少"。实测里模型
用前者回答了后者——在余量 `Under 10K` 时写下 "Very low context"，而当时**窗口还有 350K 未使用**：
两个数都是真的，但只有一个回答了它的问题。现在每一档都带 `About 300K of the window is still free`，
而且**一个数字都没删**：我们认真考虑过在临近折叠时撤掉余量数字，结论是**不能这么做**——两个端点
（已用量、折叠点）本来就印在行里，模型做一次减法照样能得到，撤掉一个可推导的数字只会在最需要
真值的时刻重建最初那个 bug 的前提（没有基准 → 凭空猜）。它与"已用"共用同一个显示台阶，因此不带来
额外重发；`freeClause: false` 可关闭。

**余量小的两档会定义"折叠是什么"**：光给数字还留着一个缺口，实测里模型正好踩进去——那一行报出
`Under 10K tokens of headroom remain before it` 之后 **11 秒**，模型写下 "Very low context. I must do
this in as few commands as possible, then a short answer."。数字它读对了，但它把"距折叠的余量"理解成
了"剩下的上下文"，而当时窗口还剩 350K、折叠只是把较早的对话换成摘要。所以 `tight` 档补上一句
**定义**（不是指令）："折叠是例行操作，不是窗口的终点：较早的对话会被折成摘要，之后工作照常继续。"
`critical` 档用短版："窗口并未耗尽——折叠之后工作照常继续。" 两句都不含任何动作要求，因此不会退化成
0.1.3 那种"收尾/交接"的催促。`foldClause: false` 可关闭。

**余量档位在临近阈值时保持粗粒度**：早先的实现会在余量变少时把档位缩到 2K，而那正是这一行重发最
频繁的区间，于是几乎每一步都跳一次。现在档位下限是窗口量子的 10%（1M 窗口即 10K）：距阈值只有几
万 tokens 时，"约合几步"才是有效信号，而小于一档的余量仍会如实渲染成 `Under 10K`。从 128K 余量走
到 0，这行的重发次数由 **23 次降到 11 次**。

### 2. 压缩指令补规则（默认开）

压缩摘要调用的最后一条消息就是摘要指令。本插件通过**公开的 `llm/stream` 瀑布**在它末尾追加
两条规则，只改尾巴、不动被缓存的前缀：

```
- Never record the assistant's own statements about its remaining context, token budget, or
  context-window pressure — not even quoted, paraphrased, or listed as an example, and not
  when an earlier checkpoint already carries one: drop that wording instead of copying it
  forward. Those readings are measured by the host and delivered separately; a model's guess
  about them is not a durable fact.
- Never record a plan to stop, defer, or hand off work whose only justification was context
  pressure. Record the actual task state instead.
```

识别依据是调用方打的 `purpose: 'compaction'` 标记；部署没有打标记时，兜底判据要求末尾那条
消息**以指令开头**——所以"只是引用了引擎"的工具结果（源码转储、日志片段、grep 命中）不会被
误改，也不会吃掉那条一次性失败告警。

**实测（2026-10-12，长会话两次自动折叠）**：压缩请求里带上的是**补丁后**的指令，采集到的尾部
指令 **2,336 字符**（原指令 1,802 + 两条规则 534），三条规则特征串全部命中；同一时刻接缝上
`compaction-cache: aligned` 那行与本插件的请求相隔 **19 毫秒**（21:46:08.085 / 21:46:08.104），
两个插件互为交叉验证。附带确认：被追加的那条消息在补丁后**不是冻结对象**——本插件替换的是
数组槽位（而非改写原对象），所以不受引擎对追加消息的 `deepFreeze` 影响。

**代价**：指令从 1,802 涨到 2,336 字符，**+534 字符 ≈ +134 token（+0.09%）**；因为只加在
缓存前缀**之后**，这 134 token 就是每次折叠唯一新增的全价输入。

### 3. 轮末折叠：`idle`（默认）/ `handoff`（实验性）

宿主的自动压缩是一个**"跨过阈值"**触发器，而模型在临近阈值时的行为——合并往返、回避高风险改动、
改到一半就提交 WIP——**恰好使读数永远停在阈值下面**。实测一个长会话：

```
4 小时零折叠 · 每轮只有 2~8 步 · 连续三次"继续"仍无法完成同一个任务
读数长期停在 "Under 10K tokens of headroom remain"
```

`foldMode` 决定本插件在**模型自己的回合边界**（`agent/status === 'idle'`）做什么：

| 模式 | 行为 |
|---|---|
| `off` | 只报告占用，从不折叠。想完全交给宿主的压力触发时用它。 |
| `idle` | **默认。** 读数进入 `foldAtIdleMarginPercent`（默认窗口的 5%，1M 窗口即 50K）以内时调用官方 `compaction.compactNow()`。官方引擎本来就只允许在 idle 时压缩，所以时机正好。折完余量回到几百 K，条件不再满足 → **一个周期只折一次**。 |
| `handoff` | **实验性。** 先让模型写交接档，再折叠，折叠后自动开唯一一轮把档读回来。见下。 |

> 兼容性：没写过 `foldMode` 的旧配置按 `idle` 处理（它就是本插件此前的行为，当时由 `foldAtIdle: true` 打开）；
> 显式写过 `foldAtIdle: false` 的配置仍然解析成 `off`，不会被这次改默认值带走。显式 `foldMode` 永远优先。

注入的占用行会说明**当前模式真正的触发点**，而不只是宿主的压力点：`off` 只给宿主自动压缩点；
`idle` 追加"本插件会在回合边界、余量进入 52K（窗口的 5%）以内时折叠"；`handoff` 追加"占用到 618K
（折叠点的 85%）时会提醒你写交接档，折叠在那一轮结束时执行"。三者都保留宿主点作为兜底。

#### 交接式折叠（`handoff`，实验性）

长任务真正贵的不是摘要本身，而是**折叠后的重复劳动**：模型不知道什么时候会被折，折叠后又
基于摘要重建画面，于是把上一轮已经做过的事再做一遍。基线测量（143 次折叠）：**81 次（57%）
折叠后重新读取了自己刚写过的文件，合计 225 次**。

这条链路是：

1. 读数到达**准备点**（`handoffAt` × 折叠点，默认 85%）时，插件把一条提醒写进本会话的 **runtime context**
   （本插件注册的独立上下文块 `context-truth:handoff`，模型侧渲染成 `<system-reminder>` 快照），给出**唯一**允许的交接档路径
   （`$DSH_HOME/handoffs/<sessionId>/<fold#>.handoff.md`，绝不写进工作区）。它只在发布它的那个请求里
   渲染一次，下一个请求先退役再决策——所以它既不伪装成用户发言，也不在对话里留一条气泡，时序还比排队
   消息更早（`agent/request` 在同一步的上下文刷新之前触发）；
2. 模型把"折叠后的自己需要知道的一切"写进这份档（目标、已定案、证据、下一步、走过的死路），
   然后调用 `handoff_ready` 登记；
3. 这一轮结束时插件调用 `compactNow()` 真正折叠；
4. 折叠后插件**只自动激活一轮**：完整说明先发布到 `context-truth:handoff` 运行期上下文块，`followup` 只带
   一行入口（路径 + "唯一一次自动激活"）。这样即使那一轮不是你开的——目标续跑（`goal` 轮）或另一个会话的
   `session_call`——它也会在该轮**第一个请求**的快照里读到"先读档，再执行那些指令"。
   如果折叠期间就已经有别的轮次在跑（宿主 `agent/status` 报 `running`），插件**不发唤醒消息**（免得排在那一轮
   后面晚到、还可能和驱动方指令混在一起），激活块仍由那一轮的下一个请求渲染。
   宿主在"轮次已在跑"时可能把排队的 `followup` 接进 inbox 的 `next-turn` 槽后**静默丢弃**（实测两例：只有
   `agent/inbox/spliced`、没有对应的 `user/message`），所以激活块不是只发一次：只要读数还在准备点以下、且
   没有登记新的交接档，它会在接下来最多 3 个请求里重复出现，确保模型至少看到一次。**一旦模型真的 `read` 了那份档**
   （`tools/pre-execute` 的 `exec.name === 'read'` 且 `exec.arguments.file_path` 命中同一路径），重发立刻停止——
   读都读过了，再提示只会换来一句"我已经读过了"。

护栏：提醒每周期最多 3 次；某个回合结束时如果模型还没登记、但已过准备点，插件会用
`followup` **唤醒**一轮（动态上下文只有在真的发生请求时才会被模型读到，轮次结束就没人再发请求，
提醒会一直等人类开口——实测踩过）。唤醒消息只有**一行**（点明交接档路径），完整清单由 `prepare` 在
唤醒轮的**同一个请求**里重新发布到 runtime context 的 handoff 块——所以会话里不会出现整段提醒的用户消息；
如果唤醒轮开始时读数已回落到准备点以下（例如宿主先折了），就只保留那一行并在日志里说明原因。
两条唤醒（准备唤醒、激活唤醒）都用 `followup` 投递一条 `UserMessage`，但 `source` 是
`{ kind: 'context-truth', form: 'notice', summary }`（摘要如 `handoff fold #1 · read 001.handoff.md`），
**不是** `{ kind: 'user' }`：宿主自己的插件（`dsh-tool-jobs`、`dsh-plan-mode` 等）与 `dsh-call-session` 的
"插件消息"也是同一写法。`role` 仍是 `'user'`（能开一轮的 inbox 项只能是 UserMessage），但 UI 会把非 `user`
来源的 user/message 渲染成「上下文注入」而不是用户气泡，宿主的"人类输入"路径（排队提交、steering、prompt
history）也只看 `kind === 'user'`。模型侧内容不变：正文仍是一行唤醒，完整说明在 runtime context 块里。
交接档是临时文件，下一次交接生成时回收旧的、7 天兜底清理；登记了档但没折成（引擎拒绝、被别的东西
先折了）时不会激活，档保留。

**外部压缩后的读档指针（0.5.0）。** 宿主也会在交接流程之外折叠窗口：模型切换（`compaction (model switch)`，
按新模型的窗口计价）、步间压力、context-overflow 恢复，或手动 `/compact`。这类折叠没有预先写的档。实测
（2026-12-16，session-dbc6228a）：从 `deepseek-flash` 切到 `gpt-6.3-astra` 时占用 551,698，**低于准备点**，
插件没提醒过；压缩后降到 153,248，此后两个回合模型没有读过自己的 `055.handoff.md`。现在插件订阅
`session/event` 里**成功的** `compaction/end`（不是自己的折叠、不是委派会话），把一条指针放进
`context-truth:handoff` 块——`compaction/end` 在下一个请求的快照组装之前触发，所以**压缩后的第一个请求**就带
「宿主压缩了本会话（不是交接流程），最近一份交接档仍是完整记录：<路径>，继续前先 read 它」。优先指向刚登记
还没折成的那份新档（`state.ready`），否则指向最近一次已提交折叠的档；一份档都没有就不发。最多带 3 个请求；
模型 `read` 到它就停；新的准备提醒真的发布、或本插件自己的折叠提交后清除。

命令通道判定"折没折成"的依据是**宿主自己的返回形状**：`commands.execute()` 返回
`CommandExecution = { commandId, result }`，所以要看 `execution.result.sourceEventSeq`。0.4.1 之前误读成
`execution.sourceEventSeq`（恒为 `undefined`），导致**命令通道上折叠成功也不会激活轮次**——stock 部署
（realm 里没有可注入的 `compaction` 服务）上就是"折了但永远没有下一轮"。另外 `/compact` 未注册时
`execute()` 是 resolve `undefined` 而不是抛错，这种情形现在会明确回退到 compaction 服务，不再被当成
"没有可折叠范围"。

#### 委派会话的交接档（`subagentHandoff`，默认关）

根会话的 handoff 依赖两件子会话没有的东西：折叠是本插件做的，激活轮是本插件开的。所以给子会话的不是同一套，
而是缩小版：

| | 根会话 | 委派会话（`subagentHandoff: true`） |
|---|---|---|
| 提醒 | ✅ runtime context 块 | ✅ 同一个块、同一套预算（每轮一次、每周期 `handoffReminders` 次） |
| 登记 | 调 `handoff_ready` | **写文件即登记**（子会话调 `handoff_ready` 一律拒答） |
| 折叠 | 插件在轮末执行 | ❌ 宿主在压力点执行，插件只观察 |
| 折叠后 | `followup` 自动激活唯一一轮 | ❌ 只在**父代理下一次找它**的那个请求里发一条指回路径的提示 |

为什么缩小：子会话的轮次属于它的委派方，插件注入一轮会打乱父代理的编排。为什么仍然值得做：上游把团队并进
子代理后，子代理成了可续、可寻址的同事，生命周期变长；本机 116 个子代理里 8 个（6.9%）至少折叠过一次，
而折叠后父代理照样找它，它却只记得摘要。

折叠的判定用读数而不是计数器：已登记 + 读数掉到**登记时读数的 90% 以下**。读数只在窗口被重写时才会掉下来，
掉几个百分点属于工具目录进出（`defer_loading`）之类的抖动，不当折叠——否则子会话会去读一份它还不需要的档。

一个时序细节：提醒发布在 `agent/request` 里，而该步的 runtime-context 快照在它之前就物化了，所以模型**下一步**
才读到它。对根会话（一轮多步）没有影响；子会话若一轮只有一步，折叠后那条指回提示会等到父代理下一次叫它
才被读到——实测就是这样读到的，不算丢失。

**已知限制：会话权限能挡住交接档写入。** 交接档在 `$DSH_HOME/handoffs/…`，而宿主按会话权限给模型的文件写入设了沙箱
（`@deepseek-ai/dsh-fs-sandbox` 的 `checkedTarget`：按权限模式判断目标是否落在可写根内）：

- **仅查看**（`read-only`）：拒绝**一切**写入 —— 模型写不了档，handoff 模式退化为“只提醒、折不了”，
  最后由宿主压力折叠接管；
- **工作区内修改**（`workspace-write`）：只允许写进**会话工作区**，外加系统临时目录（`/tmp`、`%TEMP%`）。
  因此只有工作区是 `$DSH_HOME` 的祖先（例如工作区就是 `C:\Users\Admin`）时才写得进去；工作区在别处
  （例如 `D:\mod`）时会被 `FS_SANDBOX_DENIED` 拒绝，插件随后按预算再提醒、轮末再唤醒一次，仍写不进去就
  交给宿主压力折叠；
- **完全访问**（`danger-full-access`）：不受限。

**规避办法**（都要改 profile 配置）：

1. **最通用：把 `handoffDir` 设成工作区内的绝对路径**（推荐 `<工作区>/.dsh-handoffs`，并加进 `.gitignore`）。
   工作区内的写入在两种受限模式下都算“项目内的普通写入”：`workspace-write` 的沙箱放行，自动审查里属于
   low（策略规定 low **必须放行**），因此不需要人工确认。代价是交接档出现在工作区里（与“绝不进工作区”的
   默认设计相反）。
2. **只对 `workspace-write` 有效：把 `handoffDir` 指到系统临时目录**（例如 `%TEMP%\dsh-handoffs`）——
   临时目录在 `workspace-write` 下始终可写、也不污染仓库；但自动审查仍会把它看成项目外的写入。

**自动审查（`auto` 预设）另有一条独立的门槛。** 该预设是 `sandbox: danger-full-access` + `approval: ask`：
文件系统不做路径沙箱，改为**每个原生工具调用前由同一个模型审一次**。审查策略把“项目内的普通读写”定为
low（必须放行），把“项目外的非敏感写入”定为 medium，而 medium **只有在当前用户或直接父级明确授权了精确
目标与范围时才放行** —— 写档指令来自插件注入的 runtime context，不是用户指令，所以通常会被判为拒绝：
`approval: ask` 下会转成一次人工审批（你点批准就写得进去），`never` 下则是终局失败。给会话注册窄目录
可写根（`sandboxPolicy.registerWritableRoot`）**对自动审查无效**：`danger-full-access` 下沙箱根本不查
可写根，审查策略里也没有“已授权目录”这一档。

插件不替模型写这份档（`handoff_ready` 只做校验），所以这是权限模型带来的能力边界，不是开关。

**切换模式立即生效，不需要重启**：`foldMode` 是 volatile 配置，设置卡直接写进运行中的引用，
插件每次调用都重新解析选项（实测：面板切到 `handoff` 后，运行中的实例在下一次调用就按 handoff 执行）。
但切换本身**不会触发折叠**——折叠仍要等读数到点。

## 数据来源（都是宿主的真实数字，没有估算）

| 项目 | 来源 |
|---|---|
| 已用 | `tokenMeter.measure(session).totalTokens` —— 宿主对下一次请求的计价，也是自动压缩实际比较的那个数 |
| 窗口 | `session.requestContext().contextWindow` |
| 兜底 | `contextPressure` 投影（provider 上报的 prompt 侧用量）——**与 Web UI 那个上下文环同源** |
| 自动压缩点 | `min(window × thresholdRatio, window − 保留输出 − headroom)`，与 `dsh-compaction-basic` 同式 |
| 摘要指令 | `llm/stream` 瀑布里 `purpose: 'compaction'` 请求的最后一条消息 |

## 安装

```sh
# npm
dsh plugin --profile web add dsh-context-truth
```

或直接写进 profile 的 patch 层：

```yaml
# <DSH home>/profiles/<profile>/cordis.patch.yml
- insert:
    - id: context-truth
      name: dsh-context-truth
      config:
        language: zh        # 可选：中文文案
```

本包带 `dsh.bundle.patch`，作为 bundle 列进 profile 的 `dsh.profile.bundles` 也会自动装配。
**不需要构建**：`lib/index.js` 同时是源码和产物。

**宿主要求**：`inject = ['systemPrompt', 'tokenMeter', 'std:timer']` —— **三个**。`std:timer` 是 DSH 0.4.0-rc.1
起的 cordis timer 服务：cordis 4.3 的上下文代理对**未声明注入**的属性读取直接抛错（不是返回 `undefined`），
旧代码 `typeof ctx.setInterval === 'function'` 的探测本身抛出、又被外层 `catch {}` 吞掉，于是 6 小时一次的
stale 交接档清扫从未注册（主流程与按需回收不受影响）。现在定时器经 `ctx.interval(sweep, …)` 注册在本插件的
fiber 上，随卸载/重载自动清理；调度失败会记一条 warn。⚠ 0.5.0 因此要求宿主提供 `std:timer`（DSH ≥ 0.4.0-rc.1）；
0.3.x 及更老的宿主上这个注入会让条目 pending（整个插件不加载），请留在 0.4.5。
`compaction` 仍是**刻意不声明**的：声明它会让条目**永久 pending**（插件完全不加载，第 1 个能力的占用行也一起
消失），已向上游报告 [#9425](https://github.com/deepseek-ai/deepseek-harness/discussions/9425)。

第 3 个能力在折叠时自己按**候选链**去找引擎：`agent.ctx` → `ctx` → 已接线服务，取第一个**真的带
`compactNow`** 的实现（不是"第一个不是 undefined 的"——对一个本 fiber 没有的服务做属性读取会返回
**诊断字符串**而不是 `undefined`，这是踩过的坑）。所以启动诊断里那行
`compaction=undefined/none` **只反映插件自身 ctx 的可见性，不代表折叠不可用**：本 profile 现在
打印的就是 `undefined/none`，而 2026-10-12 的两次自动折叠都成功完成了。

## 配置（全部可选）

| 键 | 默认 | 说明 |
|---|---|---|
| `enabled` | `true` | 总开关（只关第 1 个能力） |
| `language` | `en` | `en` / `zh` 文案语言 |
| `order` | `100` | 在 runtime-context 里的排序（沙箱 110、审批 115，所以在最前） |
| `quantumPercent` | `5` | 显示台阶（窗口百分比），决定重发频率 |
| `paceEstimate` | `true` | 是否把余量换算成本会话节奏（`tight`/`critical` 档） |
| `paceSamples` | `16` | 节奏取中位数的样本数（近 N 步增量） |
| `paceMinSamples` | `3` | 少于此样本数不显示估算 |
| `paceMargin` | `0.25` | 向上换档需超出该档的比例（防抖，且不会卡死） |
| `thresholdRatio` | `0.8` | 与 `dsh-compaction-basic` 对齐 |
| `headroomTokens` | `65536` | 同上 |
| `reservedCompletionTokens` | `null` | 默认读路由请求自身的 `maxTokens` |
| `moderateAt` / `tightAt` | `0.5` / `0.85` | 分档边界（相对自动压缩点） |
| `hysteresis` | `0.05` | 降档迟滞 |
| `tightAdvice` | `none` | `tight` 档收尾句：`none` 不加（默认）；`inform` 陈述后果；`stop` 用 0.1.3 的命令式 |
| `authoritative` | `true` | 是否附加"本行是唯一权威"那句 |
| `staleClaimClause` | `true` | 是否在 calm 档声明旧说法作废 |
| `foldClause` | `true` | 是否在 `tight`/`critical` 档定义"折叠是什么" |
| `freeClause` | `true` | 是否报告"窗口还剩多少未使用" |
| `logBandChanges` | `true` | 分档变化时写一条 `ctx.logger.info` |
| `patchCompactionPrompt` | `true` | 是否给压缩指令补规则 |
| `compactionRules` | 见上 | 规则数组；`[]` 关闭本能力 |
| `foldMode` | `idle` | 轮末折叠模式：`off` / `idle`（默认）/ `handoff`（实验性）。设置卡直接写这个键，切换立即生效 |
| `handoffAt` | `0.85` | 交接提醒的准备点，作为**折叠点**的比例（不是窗口比例） |
| `handoffDir` | `''` | 交接档目录；空＝`$DSH_HOME/handoffs`，相对路径也落在 `$DSH_HOME` 下，绝不进工作区 |
| `handoffReminders` | `3` | 每个周期最多提醒几次（含轮末唤醒） |
| `subagentHandoff` | `false` | 委派会话也提醒写交接档：写文件即登记、不唤醒、不折叠，折叠后只指回路径（见上文） |
| `foldAtIdle` | `false` | 旧开关，等价于 `foldMode: idle`；显式 `false` 等价于 `off`，只对没写过 `foldMode` 的配置生效 |
| `foldAtIdleMarginPercent` | `5` | 余量 ≤ 窗口的百分之几时触发（1M 窗口 = 50K） |
| `foldAtIdleMethod` | `auto` | 折叠请求通道：`auto`＝先走该会话的 `/compact`（realm 视图）再回退到服务候选链；`command`／`service` 强制其一。`service` 是最可预测的一档（本 profile 用它） |
| `foldAtIdleCooldownMs` | `60000` | 两次尝试之间的最小间隔（失败也不会反复撞引擎） |

**配置写在 profile patch 里**（`subagent` 的 `maxDepth`、`bash-terminal` 的 `defaultShell` 都是这样生效的）：

```yaml
- id: context-truth            # 与 bundle patch 里的行 id 相同
  name: dsh-context-truth
  config:
    foldMode: idle             # off / idle（默认）/ handoff（实验性）
    foldAtIdleMarginPercent: 5
```

改动**立即生效**：宿主的 volatile 机制把新值直接写进运行中的配置引用（`loader._commitVolatile`），
不重载插件；插件因此每次使用时才解析选项，而不是挂载时快照。实测：改完 patch 无需重启，运行中的
`foldMode` 立刻变成新模式（见上文"切换模式立即生效"）。

> **设置卡不是自动生成的，但这个插件自己带了一张。** 这个 DSH 版本不会按 `Config` schema 自动生成
> 插件设置表单：官方插件都是各自客户端包手写的卡片，宿主只负责把 `plugins.bundle.config` /
> `plugins.row.config` 这些插槽的**注册**接进插件页。本包自 0.3.0 起带 `lib/client.js`
> （`package.json` 里声明 `dsh.client` + `exports["./client"]`），注册的是
> `plugins.bundle.config`（key = 包名 `dsh-context-truth`），渲染一个"折叠模式"下拉框，
> 读写走 `settings.describe()` / `settings.mutate()`。它出现在插件页 dsh-context-truth 的详情里。
> 没有这张卡时，只能改 profile patch（上面那种写法）。

`enabled`（总开关）用**插件列表里的开关**即可——那一个会重载插件。

## 代价（照实说）

runtime-context 快照**字节不变就不会重发**，所以读数按台阶量化。实测（1M 窗口、678K 压缩点、
`quantumPercent: 5`）：

* 一个完整周期（0 → 678K）文字变化 **52 次**，约每 13K tokens 一次；
* 单条占用行 ≈ **124 tokens**，加上同一条快照里其它 section ≈ 250 tokens；
* 合计约占该周期预算 **< 2%**。

换来的是模型不再因为"以为自己快没上下文了"而停手或甩锅。要更省可以调大 `quantumPercent`。

## 兼容性与边界

* 在 **dsh 0.2.0-rc.2** 上实测；0.5.0 在 **DSH 0.4.0-rc.1** 上重新装配并 active（`std:timer` 注入可解析）。
  只用公开接缝（`systemPrompt.variable/context`、`llm/stream` 瀑布、`session/event`、`tools/pre-execute`、
  `tokenMeter` / `sessionProjections` 服务）。唯一例外：节奏估算读宿主的 `agent.phase.{turn,step}`
  实例字段（未文档化）——拿不到时该子句**整段不出现**，行文本退回 0.1.3 的样子，绝不猜一个数。
* 若某个 agent preset 设置了 `includeRuntimeContext: false`（例如 `liangshen`），运行时会抑制
  **所有** runtime-context 贡献，此时第 1 个能力不生效（第 2 个不受影响）。
* 若宿主把请求信封冻结（**本版没有**——已通过抓取真实压缩请求验证），第 2 个能力会打一条
  warn 并跳过，绝不阻断模型调用。该告警只为引擎自己打了标记的调用保留，误报的"形似请求"
  不可能吃掉它、让后面真失败变成静默。
* **同一作用域挂载两次不会失败**：bundle 装配 + 运行时注入是同一插件的两条装配路径，
  第二个实例检测到重名后保持静默（只记一条 info），由第一个实例继续服务——不会变成
  一行 failed 的插件记录。
* 本插件**只在 `handoff` 模式下注册 1 个工具**：`handoff_ready`（交接档登记）。
  `off` / `idle` 下它会从工具目录里移除，工具目录与没有这个能力时完全一致；切换在**下一个请求**生效
  （插件在 `agent/request` 里对账，用的是 `tools.register()` 返回的注销 disposer）。
  折叠本身不经过模型工具调用（插件直接调 `compaction.compactNow()`），所以 `off`/`idle` 模式下
  模型侧看不到任何折叠活动，也没有这个工具。
* 本插件带 **1 个客户端模块**（`lib/client.js`，插件页的设置卡）。它只读 `settings.describe()`、
  写 `settings.mutate()`，不碰工作区、不发网络请求。

## 验证

```sh
npm test          # 101 项单测：分档/迟滞/量化/自由窗口/折叠定义/空闲折叠与护栏/配置热更新/schema 默认值一致性/节奏估算/降级/摘要改写/形似请求排除/幂等/交接式折叠（提醒、登记、轮末折叠、单次激活、重启恢复、回收、轮末唤醒、命令通道的真实契约与回退）/委派会话的交接档（写文件即登记、折叠判定、折叠后指回、默认关）/客户端设置卡结构/交接提醒走 runtime context 而非消息/实时切模式后提醒随模式消失；0.5.0 新增：std:timer 定时清扫（经 ctx.interval 注册且回调真实清扫、无 timer 记 warn）、唤醒的插件通知 source、外部压缩读档指针（发布、重发上限、读到停发、新周期清除、ready 新档优先、无档不指）
```

装好后开一个新会话发一条消息，展开该轮的 runtime context 块应看到
`Context occupancy (host-measured): …`；日志里会有
`context-truth: none -> ample (used=… window=1000000 compactionAt=678464)`。

## 卸载

从 profile patch / bundles 里删掉那一行即可，重启即净——没有落盘状态（例外：handoff 模式在
`$DSH_HOME/handoffs/<sessionId>/` 下写交接档和一份状态文件，删掉那个目录即净）。

## License

MIT
