# 第 18 章:Goal 与 Peer:把目标从上下文里搬出来

> **定位**：本章分析 v2 的 goal 与 peer 两条线。持有目标的一侧要跨会话保存进度，peer 一侧负责执行。本章的体量统计、流程图和未加链接的行号均对应章末的原始分析版本。前置依赖：第 5 章（§5.10 续跑边界）、第 12 章（supervisor 与租约）、第 16 章（Fleet 内核与 GoalLedger）。适用场景：构建多 agent 长任务系统，或追踪目标如何跨会话存活。本章也是第 20 章的前置，外环靠这些原语观察与驱动内环。

## 18.1 为什么把目标从上下文里搬出来

Claude Code 式的 goal 实现把目标文本每个 turn 注入上下文,依赖模型在微观执行中持续遵守它。实践中模型经常不遵守:跑几轮就停下来,或者被眼前的工具输出带偏。goal 文本挂在系统提示上,进度却记录在会腐烂的对话历史里,一次压缩就可能丢掉中间结论。`octoscode/docs/PEER_GOAL_ARCHITECTURE.md` 给出的失败模式描述是:目标活着,进度在腐烂(objective survives, progress rots)。

octos 的做法是把 goal 从微观上下文中取出来,交给服务端的 keeper 在宏观层持有和推进:keeper 定期用 `GoalContinue` 续跑 tick 派活、收账、决定下一步;派出去的 peer 在自己的微观上下文里只看到一份自包含的任务契约(brief),里面没有 goal 文本。goal 的持续性由结构保证,单个 peer 停了不影响 goal 前进。

目标侧持有并推进目标，peer 侧执行任务。在原始分析版本中，目标线 9 个文件合计 52,445 行，涵盖目标工具 3,028 行、续跑调度与 supervisor，以及 SQLite 账本 6,360 行。peer 线 9 个文件合计 5,969 行，包含暂存、启动、命令行和六个 agent 工具。目标侧记录每次状态转移、发现、升级请求和决策，peer 则通过目录里的文件交换任务与结果。当前实现可分别从 [`GoalGetTool`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/goal_tool.rs)、[`GoalLedger`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-fleet/src/sqlite_ledger.rs) 和 [`stage_peer_with_inputs`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 入手。

服务端编排器的 keeper 角色持有目标和续跑队列。当前 [`AutonomyRuntimeState`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/agent_orchestrator/mod.rs) 的 `continuations` 字段持有调度器。目标续跑、fleet 派发与账本汇总都发生在 master 会话的编排器里。编排器状态配合磁盘上的两本账，为外环提供跨会话的查询面，见第 20 章。

| 线 | 文件数 | 行数 | 核心文件 |
|---|---|---|---|
| goal 线 | 9 | 52,445 | [`GoalLedger`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-fleet/src/sqlite_ledger.rs)、[`GoalGetTool`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/goal_tool.rs)、[`SupervisorStore`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/supervisor_store.rs) |
| peer 线 | 9 | 5,969 | [`stage_peer_with_inputs`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs)、[`PeerHandoffTool`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-agent/src/tools/peer_handoff.rs) |

与第 16 章的分工:fleet 内核(redb)管理计划与 attempt 的执行状态,`GoalLedger`(SQLite)管理目标、发现与升级的审计账本,两本账互不替代(第 16 章 §16.7 已划界)。与第 12 章的分工:supervisor 管会话内的子任务存活,peer 是跨会话的进程级实体。

## 18.2 GoalLedger:目标的第一本账

`crates/octos-fleet/src/sqlite_ledger.rs:13` 定义 `pub struct GoalLedger`,模块首行注释写明它是 goals、tasks、findings、escalations 的持久账本。它是 WAL 模式的 SQLite:master、进程管理器、peers 是独立进程,共享同一个 `<data_dir>/goal-ledgers/<goal_id>.db` 文件。`impl GoalLedger` 从 `:206` 到 `:2241`,共 39 个 pub fn,按用途分五组:

| 组 | 代表方法 | 行号 |
|---|---|---|
| 打开 | `open` / `open_with_busy_retry` | :222 / :245 |
| goal | `create_goal` :714、`upsert_goal` :811、`cas_goal_status` :899、`get_goal` :976、`update_goal_status` :1498、`stamp_goal_cleared` :2009 | — |
| task | `create_task` :1066、`create_task_if_absent` :1124、`get_task` :1166、`update_task_status` :1232、`settle_task_status` :1267、`tasks_for_goal` :1290 | — |
| 追加事件 | `append_finding` :1623、`append_escalation` :1635、`resolve_escalation` :1702、`list_open_escalations` :1745、`append_decision` :1807、`commit_state_with_audit` :1908 | — |
| 统计 | `list_findings_since` :2132、`task_status_counts` :2178、`total_cost_tokens` :2232 | — |

两个方法值得展开。`cas_goal_status`(`:899`)不是裸的 CAS,UPDATE 语句里嵌了一条预算规则:目标是 active 且 `tokens_used >= token_budget` 时,状态直接写成 `budget_limited` 而不是调用者要的新状态。预算检查在唯一的状态转移点执行,不依赖调用方自觉。`open_with_busy_retry`(`:245`,#1865)解决一个实测到的 WAL 初始化竞态:两个连接同时初始化同一个新库时,wal-index 恢复锁的争用不被 busy handler 覆盖,一次性 open 可能输掉毫秒级竞赛并静默丢审计行;该变体最多重试 3 次,每次间隔 50ms,并把 busy_timeout 压到 1 秒,只在错误被归类为 BUSY/LOCKED 时重试。

状态机的操作员出口在 `crates/octos-cli/src/commands/goal.rs`(1,116 行,#25):`octos goal reopen` 承认 `blocked|paused|budget_limited` 回 active,`octos goal archive` 承认任何状态进 `archived`,且 archived 是终态不可逆。观察出口在 `crates/octos-cli/src/commands/ledger.rs`:`octos ledger tail`(`:80`)直读 goal-ledgers 目录,零 serve 依赖。

预算是软限制。`budget_limited` 停掉的只是自我推进的 `GoalContinue` tick,在跑的 peer 继续跑完,外部唤醒仍然触发续跑。架构文档把这条权衡写得很清楚:不半路杀死正在工作的 peer,用户看到部分结果后再决定是否加预算;代价是预算可能超支,操作员要理解 budget limited 不是 stopped。

## 18.3 goal 工具族:keeper 的十个把手

原始分析版本定义了 10 个工具，包括 7 个 `goal_*` 工具和 3 个仅 keeper 可布防的零 token `monitor_*` 工具（#1977）。下表的结构体与 `fn name()` 行号对应章末的原始版本。当前目标工具定义可从 [`GoalGetTool`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/goal_tool.rs) 开始查阅。

| 工具 | 结构体 | 行号 | 职责 |
|---|---|---|---|
| `goal_get` | `GoalGetTool` | :350 / :404 | 读目标快照,折叠发现与升级 |
| `goal_plan` | `GoalPlanTool` | :561 / :575 | 把目标分解到持久 fleet |
| `goal_dispatch` | `GoalDispatchTool` | :766 / :780 | 把就绪任务派发到 worker 池 |
| `goal_grant` | `GoalGrantTool` | :861 / :875 | 批准 Blocked 任务的能力扩张请求 |
| `goal_deny` | `GoalDenyTool` | :1024 / :1050 | 拒绝升级请求,任务转 Failed |
| `goal_update` | `GoalUpdateTool` | :1163 / :1266 | 状态迁移,完成主张要过独立 verifier |
| `goal_create` | `GoalCreateTool` | :1495 / :1509 | 建目标,准入检查跨两次调用串行化 |
| `monitor_create` / `monitor_list` / `monitor_delete` | :1634 / :1824 / :1893 | — | 事件监视器三件套 |

当前目标工具由 [`bootstrap_resolved_sharing`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/runtime/profile.rs) 注册，包括 GoalGetTool、GoalCreateTool、GoalUpdateTool、GoalPlanTool、GoalDispatchTool、GoalGrantTool 和 GoalDenyTool。原始版本只给绑定目标的 peer 接入 `goal_get` 和 `goal_update`，使它能查询目标、把发现记回 master 的账本。计划与派发权限仍由 keeper 持有。

`goal_get` 是三条回流通道的汇聚点(`:357`、`:491`、`:501`):它先扫 `<data_dir>/peers/` 下的活体 peer(`data_dir.join("peers")`),再读 `<data_dir>/goal-ledgers/<goal_id>.db` 的持久 findings,分别以 `peer_findings`、`ledger_findings`、`open_escalations` 三个键注入快照(#1967),顺带附上账本摘要(#1945)。keeper 不需要知道 peer 在哪,`goal_get` 一次调用把账收齐。

完成判定由独立 verifier 返回 [`GoalCompletionVerdict`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/goal_loop_runtime.rs)。按 #1935 的设计，verifier 返回 `Done` 才允许目标进入 `Completed`，返回 `NotDone` 则保持 `Active`。同模块定义 `GoalId`、`GoalRuntimePolicy`（节奏与 max_continuations）、`GoalRuntimeState`（Active、Paused、Completed、Failed）和 `GoalRuntime`。预算耗尽时，`GoalBudgetResolution` 的 `wrap_up_prompt` 原样交给收尾轮。

配置 `goal_verifier_llm` 后，profile 通过 [`with_verifier_provider`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/runtime/profile.rs) 接入独立完成校验。原始版本在缺少该配置时直接处理完成判定。目标工具中的 `goal_plan` 与 `goal_dispatch` 分别持久化计划、把就绪任务交给 worker。升级请求由 `goal_grant` 或 `goal_deny` 处理，若拒绝使 fleet 无法完成，原始实现还会同步目标账本（#1964）。Fleet 状态机详见第 16 章。

## 18.4 续跑:GoalContinue 与 GoalWrapUp

第 5 章 §5.10 从循环侧介绍过续跑调度器。原始版本的六种续跑原因中，两种属于目标。当前可在 [`MasterContinuationReason`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/master_continuation_scheduler.rs) 查找 `GoalContinue` 与 `GoalWrapUp`。前者继续推进，后者在预算耗尽后安排收尾轮（#1131），并原样传入 `wrap_up_prompt`。

`priority()`(`:152`)把两个变体映射到同一车道(`:161`),注释给出理由:wrap-up 是会话暂停前的最后一个 goal turn,不是特权 turn。优先级 rank(`:190-199`)四档:External=0、GoalContinue=10、ChildOrScatterJoinComplete=20、LoopFire=30,数值越小越先出队。`stable_name()`(`:169-176`)给去重与持久化一个稳定字符串:`goal_continue`(`:171`)与 `goal_wrap_up`(`:172`)。

当前可从 [`enqueue_goal_wrap_up`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/agent_orchestrator/goal_engine.rs) 查看收尾轮如何构造携带 goal ID 的 `MasterContinuationRequest`，再到 [`MasterContinuationScheduler`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/master_continuation_scheduler.rs) 查 `enqueue_at`、`drain_ready` 和 `drain_ready_for_session`。原始版本用 `.with_goal_id` 附带目标身份，metadata 中保存 objective 和 status。30 秒的 `RECENT_CLAIM_GUARD_WINDOW` 用来过滤重复的同键 External 投递，LoopFire、GoalContinue 和 ChildCompleted 可以在下一 tick 重新入队。

外部事件也能唤醒 keeper。[`drain_fleet_outbox_once`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/fleet_wake.rs) 消费持久 outbox，当前编排器的入口是 [`drain_fleet_outbox`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/agent_orchestrator/fleet_bridge.rs)。只有续跑已持久化（`WakeCommit::Durable`）才确认原事件，未确认的事件在租约到期后可重投。原始版本通过单元测试中的合成事件验证该路径，当时要求 keeper 的工作区已加载，无头会话恢复留给 PR 4b。

[`SupervisorStore`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/autonomy/supervisor_store.rs) 持久化受监管 agent 组的状态，`load_state` 在重启时读回。原始 `fleet_wake` 模块的提交回调复用了 peer 与 goal 唤醒共用的持久化路径。租约与 supervisor 的分工见第 12 章。

把这一节的状态拼起来,goal 的状态机在两个层面运转。账本层面:`cas_goal_status` 与 `update_goal_status`(`:1498`)管理 active、complete、blocked、budget_limited、paused、cleared 这些字符串状态(`crates/octos-fleet/src/sqlite_ledger.rs:39` 注释状态集,终态保护为 complete 与 cleared 两种,`:914`/`:1512` 的 WHERE 子句可证);`archived` 不在账本状态集里,它是 supervisor 事件流侧的终态标记(`crates/octos-cli/src/commands/goal.rs:12-14` 注释明写 goal state 的权威源在 supervisor 事件流而非 SQLite goals 表),两本账的状态集不应混写,转移规则分操作员可达与模型可达两类——`crates/octos-cli/src/commands/goal.rs` 的注释写明 complete 与 blocked 只有模型可到,archived 只有操作员可到,reopen 只认 blocked、paused、budget_limited 三种入口。运行时层面:`GoalRuntimeState` 的四态(Active、Paused、Completed、Failed)是内存里的推进视图,`GoalRuntimePolicy` 的两个构造函数给出两种节奏:`fixed_interval` 按固定间隔心跳,`self_paced` 由信号驱动,两者都受 `max_continuations` 封顶。两层的状态由 keeper 对齐:每次 `GoalContinue` tick 读账本、比预算、决定入队下一个 tick 还是转 wrap-up。goal 侧入队测试(`:1185`)还验证了去重键携带 goal_id,同一会话两个不同的 goal 不会在队列里互相挤掉。

## 18.5 Peer 生命周期:六个阶段

peer 的心智模型来自操作系统:subagent(`SpawnTool`/`DelegateTool`)像线程,在父 turn 内派生,共享父的上下文与工作区,父 turn 结束就终止;peer 像 fork 出去的进程,有自己的 session、工作目录、turn 循环与预算,parent 挂了它照跑。两者之间不共享内存,通信走黑板文件,等价于 IPC。

```mermaid
sequenceDiagram
    participant H as 操作者
    participant M as Master agent
    participant S as octos server
    participant C as octoscode client
    participant P as Peer session
    H->>M: 宏观指令(/goal 或 prompt)
    M->>S: peer_handoff(brief, name, worktree?, goal_id?)
    S->>S: 落盘 peers/<slug>/{wt?, originator, goal?, brief.md}
    S-->>C: peer/staged 通知
    C->>S: 后台打开 peer-<slug> 会话
    S->>P: boot:读回 brief/goal/originator
    loop peer 自治执行
        P->>P: turn 循环(自己的工具与预算)
    end
    P-->>S: result.md(+ goal-ledgers 若 goal-scoped)
    S-->>C: peer/closed 通知
    M->>S: peer_gather / goal_get
```

六个阶段各有落点:

1. **Stage**。[`PeerHandoffTool`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-agent/src/tools/peer_handoff.rs) 检查任务简报和名称。当前的 [`stage_peer_with_inputs`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 在 `peers/<slug>/` 下保存工作目录、派发方和可选的目标绑定，然后写入 `brief.md`。写入顺序见 18.6。
2. **Staged 通知**。server 只负责 stage,session 由 client 打开(session 与 client 连接耦合)。`peer/staged` 通知的意思是已落盘、请 client 打开,client 收到后在后台打开 `peer-<slug>` 会话。这层职责切分是刻意的:server 不知道 client 的窗口管理,client 不知道 staging 的文件协议。
3. Client 打开。peer 会话在自己的 topic 下建立,session key 以 `peer-<slug>` 前缀标识,这个前缀后来被 depth-1 治理复用。
4. **Boot 读回**。原始流程在启动时读回简报、派发方与可选的两行目标绑定。当前自主启动路径由 [`spawn_autonomous_peer_session`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/api/oup/rpc_peers.rs) 在服务端打开会话，并用暂存时传入的简报发起首轮。
5. **运行**。peer 有自己的 turn 循环与工具集。[`write_peer_result_if_peer_session`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/api/oup/rpc_peers.rs) 将终局结果写回黑板，正文读取自 turn 输出并受 256 KiB 的写入截断阈值约束。`slug`、`outcome`、`updated_unix` 和 `turn` 是原始分析版本的四个 frontmatter 字段。预算用尽且工作目录有未提交的变化时，[`checkpoint_budget_exhaustion`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-agent/src/agent/budget.rs) 可保存进度检查点。若 peer 持有写权（`.result-owner: peer`），运行时保留它自己写的终局内容。
6. Closed 与 gather。[`peer_is_closed`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 检查终局标记 `closed`。`peer/closed` 通知 client；master 可用 `peer_gather` 拉取结果，或用 `goal_get` 汇总目标账本。命令行的 [`list_peers`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-cli/src/commands/peer.rs) 提供 roster 读取入口。

## 18.6 黑板:文件布局就是协议

peer 与 master 之间没有共享内存,`peers/<slug>/` 下的文件就是协议本体:

```text
<data_dir>/
├── peers/<slug>/
│   ├── brief.md          # 任务契约,≤64KB,peer 看到的全部输入
│   ├── name              # 显示名,主寻址键
│   ├── originator        # master session key,boot 读一次
│   ├── goal              # 两行:goal_id 与 task_id,goal-scoped 才有
│   ├── result.md         # 活体成果,会被覆盖
│   ├── result-<n>.md     # 版本化副本(#435),count_peer_result_versions :2592
│   ├── result.checkpoint.md  # 预算检查点副本(#27e)
│   ├── turns.txt         # 行式 turn 索引,parse_peer_turns_index :2649
│   ├── closed            # 墓碑,peer_is_closed :1317
│   ├── model             # 车道键,read_peer_model_lane :2189
│   └── wt/               # worktree 模式下的隔离 clone
└── goal-ledgers/<goal_id>.db  # 持久账本:findings 与状态转移
```

[`stage_peer_with_inputs`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 先写派发方和可选的目标绑定，再写 `brief.md`。[`staged_peer_dir`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 用 `brief.md` 判断目录是否已暂存，因此读取方看见简报时已经能找到派发方。显示名和指令历史有各自的写入步骤。暂存写入失败时，`cleanup_staged_peer` 清理暂存目录。

[`count_peer_result_versions`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 统计 `result-<n>.md` 版本副本（#435），让同一个 peer 的多轮运行仍有逐轮记录。`result.checkpoint.md` 是预算检查点的副本（#27e），peer 持有写权时由它自己写。`parse_peer_turns_index` 逐行解析 `turns.txt`。`peer_is_closed` 读取终局标记，`read_peer_model_lane` 从 `model` 读取车道键。

[`read_peer_blackboard_with_profile`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 枚举已暂存的 peer，通过 `PeerBlackboardRow` 汇总简报、结果、运行状态和工作目录。读写由 `peer_io` 锚定在目录描述符上，小文件以 64 KiB 为一般读取上限，简报和结果以 1 MiB 为读取上限。`resolve_peer_name_to_slug` 将显示名不区分大小写地解析到 slug，`compose_peer_list_text` 将记录渲染为列表。

## 18.7 Worktree 的真相:clone,不是 worktree

`--worktree` 模式调用 [`create_isolated_git_checkout`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 执行 `git clone --no-hardlinks`。普通 Git worktree 的 `.git` 是一个指向源仓库管理目录的文件，该目录可能在 peer 的沙箱之外。独立 clone 在 `peers/<slug>/wt` 内保留完整的 `.git`，peer 可在自己的目录中提交。创建 checkout 时还会显式复制提交身份 `user.name` 和 `user.email`。

`--no-hardlinks` 的理由同样写在注释里:默认的本地 clone 优化会让子库与源仓共享对象文件的 inode,peer 写自己的 `.git` 时可能腐蚀源仓对象;隔离是这个特性的全部意义,所以宁可付出每个 peer 一次真实对象拷贝的成本。代价明示:如果 staging 延迟成为问题,凭证据再重新评估。克隆之后,peer 的栅栏分支在自己的克隆里 checkout(`peer/<slug>` 分支),克隆也不继承源仓的 LOCAL config。

## 18.8 绑定与三条回流通道

goal 与 peer 的连接点在 handoff 参数与 goal 文件。`PeerHandoffRequest`(`crates/octos-agent/src/tools/peer_handoff.rs:35`)携带可选的 `goal_id` 与 `task_id`;master 在活跃 goal 下 handoff 时传入,server 把它们原子写入 `peers/<slug>/goal` 两行文件。没有 goal 文件的 peer 行为与普通 peer 完全一致。peer 侧不拥有 goal:boot 读回绑定后,它的 `goal_get` 按记下的 goal_id 与 originator session 直接按 id 解析到 master 的 goal,把发现记进 master 的账本。

```mermaid
flowchart LR
    subgraph MASTER["Master session(keeper)"]
        GG["goal_get :350"]
    end
    subgraph PEERDIR["peers/&lt;slug&gt;/"]
        RM["result.md<br/>(live,会被覆盖)"]
        GF["goal(两行绑定)"]
    end
    subgraph LEDGER["goal-ledgers/&lt;goal_id&gt;.db"]
        LF["append_finding :1623"]
        ES["append_escalation :1635"]
    end
    PEER["goal-scoped peer"]
    PEER -- "通道1 peer_findings" --> RM --> GG
    PEER -- "通道2 ledger_findings" --> LF --> GG
    PEER -- "通道3 open_escalations<br/>(park 时写)" --> ES --> GG
    GF -. "boot 读回" .-> PEER
```

三条回流通道在 `goal_get` 汇聚:live 通道读 `peers/<slug>/result.md`,快但是会被覆盖;durable 通道走 `GoalLedger::append_finding`(`:1623`),每个 goal-scoped peer 完成 turn 时落盘,重启后仍在,是权威历史;escalation 通道在 peer park 在审批或提问时写 `append_escalation`(`:1635`),master 错过实时通知也能在 `goal_get` 的 `open_escalations` 里看到谁在等,批准走 `peer_respond` 或 `goal_grant`。设计意图是把「错过通知」从异常路径变成普通读路径。

原始流程中，模型可能漏传 `goal_id`，使 peer 的结果无法进入目标账本。当前 [`build_peer_handoff_callback`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 会优先使用显式提供的目标 ID，省略时采用派发方会话的活跃目标。

[`PeerHandoffRequest`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-agent/src/tools/peer_handoff.rs) 中的 `model` 对应 profile 的 `sub_provider` 键，见第 9 章。宿主会校验该键，并通过 `PeerHandoffStaged.model_note` 报告未知车道回退。匹配的键由 [`record_peer_model_lane`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 写入 `model`，供 peer 解析 provider。

## 18.9 治理:三条硬约束

peer 机制给了模型 fork 的能力,治理约束全部在 serve 接线处强制,不靠提示词:

- **Depth-1**。[`peer_handoff_allowed_for_session`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 用 topic 的 `peer-` 前缀识别 peer 会话，serve 接线由此限制 `peer_handoff` 的可见性，阻止 peer 再派生 peer。
- **单轮派发**。原始版本每轮最多派发 4 个 peer。当前 [`build_peer_handoff_callback`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 对每项 handoff 独立暂存或拒绝。
- **任务简报上限**。模型侧的 [`PEER_HANDOFF_BRIEF_MAX_BYTES`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-agent/src/tools/peer_handoff.rs) 和服务端的 [`PEER_BRIEF_MAX_BYTES`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 均为 64 KiB。

master 侧的工具族共六个,覆盖 peer 的完整操作面:`peer_handoff`(staging,`:133`)、`peer_list`(roster,`:56`)、`peer_gather`(收成果,`:64`)、`peer_respond`(回答 park 住的 peer,`:148`,控制通道)、`peer_close`(`:62`)、`peer_send_input`(`:90`)。

> **工程决策:peer 是进程,subagent 是线程**
> subagent 在父 turn 内派生,共享上下文与工作区,结果作为工具结果直接回到父上下文,父 turn 被打断则随之终止:这是线程语义,轻量,命运与父进程绑定。peer 有独立 session、可隔离的工作目录、自己的 turn 循环与 token 预算,parent 挂了它照跑:这是进程语义,隔离换开销。选择标准是失败域:任务崩了要不要拖垮父会话,交付物要不要在重启后仍在磁盘上。黑板文件是两者的 IPC:不共享内存,契约(brief)与成果(result)都是普通文件,任何一侧崩溃后另一侧照常读取。[`PeerTaskBinding`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs) 将 peer 关联到 supervisor 的任务租约，沿用第 12 章的存活语义。

## 18.10 边界与回顾

与第 5 章:`MasterContinuationScheduler` 的数据结构第 5 章 §5.10 已从 loop 视角讲过,本章补的是 goal 侧的全部变体与外部唤醒;第 5 章末尾「第 18 章:MasterContinuationScheduler 的消费侧与 goal 续跑全貌」的前向引用至此落地。与第 12 章:supervisor 的事件账本与 `SupervisorStore`(`:697`/`:780`)管会话内子任务,`PeerTaskBinding` 是 peer 借用该机制的生命线;lease 的完整状态机留在第 16 章。与第 16 章:fleet 内核的六张 redb 表管计划执行,`GoalLedger` 管目标审计,`goal_plan`/`goal_dispatch` 在 keeper 之上把两者接起来;escalation 的 grant 决断(`goal_grant`/`goal_deny`)消费第 16 章 Blocked 状态机的出口。外环协议本身(第 20 章)与 TUI 显示(第 19 章)不在本章范围。

本章回顾:

1. goal 持久化在服务端:`GoalLedger` 39 个 pub fn 分五组管目标、任务、事件与统计,`cas_goal_status` 把预算规则嵌进唯一的状态转移点,budget_limited 是软限制。
2. keeper 的十个把手:7 个 goal_* 工具加 3 个 monitor_*,peer 侧只接线 `goal_get` 与 `goal_update`,计划权不下放。
3. 续跑有优先级:GoalContinue 与 GoalWrapUp 同车道,wrap-up 是最后一个 turn 而非特权 turn;fleet_wake 的唤醒先持久化再 ack,不丢事件。
4. peer 通过文件通信。派发方和目标绑定先于 `brief.md` 写入，读取方以简报作为暂存标记。结果有最新副本和逐轮版本。原始版本的终局副本有四个 frontmatter 字段，检查点有五个。
5. worktree 实为 `git clone --no-hardlinks`:`.git` 必须完整落在沙箱内,共享 inode 会腐蚀源仓,隔离优先于 staging 延迟。
6. 绑定显式、回流三通道:`goal` 两行文件 + goal_id 必须显式传,成果经 peer_findings、ledger_findings、open_escalations 汇聚到 `goal_get`。
7. serve 接线限制 peer 再派生，任务简报上限为 64 KiB。每轮最多派发 4 个 peer 是原始版本的约束。

---

数据库文件 `goal_ledger.sqlite` 由 keeper 进程独占持有,worker 与 transition 只经 WAL 侧读写,这一持有关系是恢复语义的地基。

## 延伸阅读

- `octoscode/docs/PEER_GOAL_ARCHITECTURE.md` — 设计渊源、绑定与回流、budget 软限制的原始架构文档,本章多张图取材于此并按源码校验
- `crates/octos-fleet/src/sqlite_ledger.rs` — GoalLedger 全部 39 个公开方法与 #1865 竞态注释
- 隔离 checkout 的实现见 [`create_isolated_git_checkout`](https://github.com/octos-org/octos/blob/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b/crates/octos-server/src/peers/mod.rs)。
- 第 16 章 `docs/FLEET-RUNTIME-ADR.md` — goal 与 fleet 分层的架构决策记录

## 思考题

1. `cas_goal_status` 把预算判定嵌进 UPDATE 的 CASE 表达式。若把同样的判定移到工具层(先读 tokens_used 再写状态),什么并发窗口会让超预算的目标继续转?WAL 模式下两个进程同时执行这条 UPDATE 会发生什么?
2. brief.md 是可见性门,必须最后写。若 name 文件写在 brief.md 之后,staged 通知发出前进程崩溃,会出现什么状态的 peer?`resolve_peer_name_to_slug` 会怎样处理它?
3. `--no-hardlinks` 付出每个 peer 一次完整对象拷贝。若源仓有 2 GB 对象、要派 20 个 peer,staging 成本如何估算?有什么方案能把成本降下来而不重新引入共享 inode 的腐蚀风险?
4. 模型不自动传 `goal_id` 是实测陷阱。若要在 `peer_handoff` 里加一个「master 有活跃 goal 时默认绑定」的策略,需要改哪些校验?这个默认值反过来会伤害哪类「与 goal 无关的委派」场景?
5. GoalWrapUp 与 GoalContinue 同优先级车道。若给 wrap-up 单开一个更高优先级,预算耗尽瞬间的收尾 turn 会以什么顺序与其他会话的 GoalContinue 竞争?为什么设计者认为它不该是特权 turn?

---

> **版本演化说明**
> 本章为 v2 新增章,分析基线 octos main @ [`9c157101`](https://github.com/octos-org/octos/tree/9c1571016e5ea86955b4b3486c04f0359dfff339)(2026-09-03 采集复核)。goal 与 peer 两条线均为新代码:goal 工具族源自 #1696(取代提示词方案),peer 机制源自 #1801 v3,续跑调度源自 M15,预算收尾源自 #1131,monitor 族源自 #1977,peer-goal 绑定与回流源自 #1967 与 #1945。未链接的行号与行数对应原始版本，见事实表 `assets/ch18-facts.md`（与 8a008e5 同批）。文内源码链接指向 [`c21f723cd`](https://github.com/octos-org/octos/tree/c21f723cdab2f9d79b56627a1cb42ed4ee8ae24b) 核对过的符号。result.md frontmatter 的实测口径(runtime 副本四字段、检查点副本五字段)以源码为准,不沿用早期 spec 的六字段表述。
