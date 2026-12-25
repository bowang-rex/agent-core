---
id: B_20261222_1646_departed-member-claim-start-gate
title: 已退场成员仍可 claim 新任务或启动名下任务
type: B
author: null
author_email: null
author_pending: true
modules:
- agent-teams
files:
- openjiuwen/agent_teams/tools/task_manager.py
- tests/unit_tests/agent_teams/test_task_manager.py
designs: []
design_note: 本次缺陷修复没有独立 D 文档，依据现有团队工具契约（S_08）与成员状态子集（schema/status.py）的既定语义。
---

# 已退场成员仍可 claim 新任务或启动名下任务的修复记录

归档日期 2026-12-22；本次修订 2026-12-25

## 现象与影响

触发条件：leader 调用 `shutdown_member` 之后、成员进程真正退出前仍有在途的工具调用；或者成员在收到退场通知前已经在处理
一次 `claim_task` 调用。

实际行为（首轮修复前）：`TeamTaskManager.claim()` 读取了成员行，但只检查 `role == HOST_MANAGED` 与 `mode == PLAN_MODE`，
不检查成员 `status`；底层 `claim_task()` 的 CAS 条件只有「无负责人」与「任务处于未开工状态」两项。于是处于 `shut_down` 或
`shutdown_requested` 的成员仍能成功领取一个新的 `PENDING` 任务——任务变成 `in_progress` 并挂在已关闭的成员上，其他成员
无法再领取，只能等 leader 手动 reassign。`start_task()` 同样受影响：它只校验 leader 身份与 `HOST_MANAGED` 角色，已关闭
成员名下尚未开始的任务可以被启动为 `in_progress`。

预期行为：把任务挂到成员名下的入口都拒绝已退场成员并返回明确的失败原因；任务保持原状。

复现证据：上游 issue #4132 的最小示例（SQLite 内存库；成员置为 `shut_down` 之后调用 `claim()`，修复前返回成功，
任务落 `in_progress`、`assignee` 为该成员；对 `shutdown_requested` 结果相同）。

## 关联设计与当前契约

本次修复没有独立的设计文档。依据的是现行契约：`schema/status.py` 的 `MEMBER_DEPARTED_STATUSES`
（`shut_down` / `shutdown_requested`）是"leader 已释放该成员"的唯一口径，leader 侧指派校验
（`tool_task._retired_assignee_error`，B_10）与调度器跳过退役负责人都建立在它之上；团队工具契约见
[团队工具](../../specs/agent_teams/S_08_team-tools-contract.md)。

## 根因与修复决策

根因：成员侧把任务挂到成员名下的入口没有成员状态门禁。`claim()` 有两条这样的路径——公共池认领，以及把预指派的
`PENDING` 任务开工为 `in_progress`；`start_task()` 另有自己的校验；`assign()` / `reassign()` 只看角色。

本次修订的范围与决策：

1. 基线已含 `claim()`（`_validate_claimer` 内）、`start_task()`（方法内联）与 DAO 侧 `claim_task` / `start_task` 的
   `_member_not_departed` CAS 条件。本轮不重复这些门，只校正门的位置并补齐缺口。
2. `claim()` 的门从 `_validate_claimer` 移到幂等 re-claim 分支之后：成员已经持有的任务（`in_progress` / `in_review` /
   `completed`）迟到再 `claim` 仍是 no-op（结果带 `already`），与 `assign()` 复述当前 owner 的语义对齐；两条真正把任务
   挂到成员名下的路径（预指派 `PENDING` 开工、公共池认领）都在门之后，被拒时任务保持原状（公共池任务仍是 `PENDING`
   且无负责人，预指派任务仍是 `PENDING(assignee)`）。
3. `assign()` 的门放在幂等复述之后：再次点名已在执行闸的任务当前 owner 是 no-op，与 `update_task`「重复写当前负责人
   不检查」的工具契约一致；复述之外（新指派，或让同一 owner 名下尚未开工的 `PENDING` 任务开工）才拒绝退场成员——后者
   此前只会拿到 DAO 的泛化失败原因。
4. `reassign()` 的门放在同一 owner 且 `in_progress` 的 no-op 之后：之后的改派真的把任务交给新 owner，因此拒绝退场的
   新 owner，原 owner 与状态不变。DAO 的 `reassign_task` / `redirect_working_task_to_pending` 没有退场条件，这道门是
   唯一拦截点；代价是多读一次成员行（`_validate_task_owner` 只校验角色，不返回成员行）。
5. `add_graph()` **不设门**：创建只落 `PENDING(assignee)`、不启动任何执行，退场 owner 名下的行是一条搁浅任务，由调度器
   升级给 leader；leader 侧工具边界（`_retired_assignee_error`）在写库前已拒绝退场的 assignee。把门放进
   `_validate_task_owner` 会连带覆盖 `add_graph`，让"为已退役负责人造一条搁浅任务、再由调度器升级"的路径无法落库。
6. 口径统一走模块级纯函数 `_departed_member_error()`（`MEMBER_DEPARTED_STATUSES` 的持久化值，兼容历史大写枚举名）；
   `DORMANT` 不在集合内，仍可被指派与认领（交接会唤醒它）。完成在途工作不受影响：`claim_task(status="completed")`
   走 `complete()`，不经 `claim()`。

考虑过并拒绝的方案：

- **把门放进 `_validate_task_owner()`，一处覆盖 `start_task` / `assign` / `reassign` / `add_graph`。** 它同时覆盖
  `add_graph`，而调度器侧依赖"为已按策略退役的负责人落一条 `PENDING` 任务、再验证它不被启动且只升级一次"以及"把它
  改派给活成员后由调度器开工"这两条路径——门放在那里会让它们整体失效。
- **把 `claim()` 的门放在幂等 re-claim 之前（即首轮的位置）。** 迟到的"去认领"通知（自解阻塞通知、过期扫描、看板提醒）
  会在成员已经开始退场时把一次纯复述变成失败，与 `assign()` 复述当前 owner 的 no-op 不对称。
- **把成员状态并进 DAO 的 `reassign_task` / `redirect_working_task_to_pending` 的 CAS 条件。** 这两个 DAO 的 CAS 只以
  任务状态与当前 owner 为条件；把成员表 JOIN 进去会改变所有调用方（含组织层）的语义，失败原因也只能退化成"CAS 失败"。
- **直接复用 `tool_task._retired_assignee_error`。** 它在工具层，而 `task_manager` 是工具层之下的 manager；反向 import
  会形成循环依赖。两处各自从同一个常量派生，口径仍是一份。

## 回归证据与适用范围

新增用例（`tests/unit_tests/agent_teams/test_task_manager.py::TestDepartedMemberTaskGate`，退场状态 `shut_down` /
`shutdown_requested` 各一）：

- `test_late_reclaim_of_a_task_the_member_already_holds_stays_a_no_op`（× 已持有状态 `in_progress` / `in_review` /
  `completed`）：退场成员对自己已持有任务的迟到 re-claim 仍是 no-op，任务状态与负责人不变；
- `test_departed_member_takes_no_new_work`：公共池认领与预指派 `PENDING` 开工都被拒且任务保持原状，活成员仍可认领那条
  公共池任务；
- `test_live_and_dormant_members_still_claim`（`ready` / `dormant` 各一）：门只拦退场状态；
- `test_assign_to_departed_member_is_rejected_and_task_stays_unassigned`：把公共池任务指派给退场成员被拒，任务仍无负责人；
- `test_assign_restating_the_departed_owner_at_its_entry_gate_stays_a_no_op`：复述已在执行闸的当前 owner 仍是 no-op；
- `test_assign_restating_the_departed_owner_of_an_unstarted_task_is_rejected`：复述名下尚未开工的 `PENDING` 任务的退场
  owner 被拒（这条路径会真实开工），任务保持 `PENDING(assignee)`；
- `test_reassign_to_departed_member_is_rejected_and_task_keeps_its_owner`：改派给退场成员被拒，原 owner 与状态不变；
- `test_add_graph_still_seeds_a_task_for_a_departed_owner`：`add_graph` 仍为退场 owner 落 `PENDING` 行，`start_task` /
  `claim` 接着被拒、行保持 `PENDING`。

静态核对（未执行）：`tests/unit_tests/agent_teams/agent/test_team_scheduler.py` 的
`test_pending_task_of_policy_retired_owner_is_not_started_and_escalated_once` 与
`test_reassigning_stranded_task_to_a_live_member_starts_it` 都在负责人退役之后用 `add_graph` 落一条 `PENDING` 任务；
本轮不在 `add_graph` / `_validate_task_owner` 设门，这两条路径因此不受影响（改派目标 `dev-2` 在队，`reassign` 的门放行）。

未验证：新增用例与上述调度器用例的 pytest 执行（原因：编写环境没有项目虚拟环境，依赖未安装，环境同步命令被运行环境
权限策略拒绝）。重验条件：CI 的单测轮次，或本地执行 `tests/unit_tests/agent_teams/test_task_manager.py` 与
`tests/unit_tests/agent_teams/agent/test_team_scheduler.py`。编写时按现有夹具（`db` / `message_bus` / `member2`）与
`MEMBER_TRANSITIONS` 的状态迁移表逐条核对（`BUSY` 可迁入 `shutdown_requested`；`shutdown_requested` 可迁入 `shut_down`
与 `dormant`）。

适用范围：`TeamTaskManager` 的 `claim` / `start_task` / `assign` / `reassign` / `add_graph`。组织层的
`OrgTaskManager.start_task` 是另一套实现，不在本次范围。

## 防错模式与资料同步

可复用的模式：**凡是把任务挂到某个成员名上的入口，都要问一次"这个成员还在队里吗"；只复述既有归属的调用不是"挂上去"，
不要顺手拦掉**。leader 侧在 B_10 已经补上，本轮补的是 manager 层的 `assign` / `reassign` 与 `claim` 的门位置。

已同步的资料：[团队工具](../../specs/agent_teams/S_08_team-tools-contract.md) 新增不变量 32 并更新修订日期；
`openjiuwen/agent_teams/tools/AGENTS.md` 的 `claim_task` 条目补上同一口径；本记录。

## 遗留

- `submit_plan()`（`PLAN_MODE` 成员把任务保留为 `PLANNING`）没有同一道门：它不在本缺陷的报告范围内，本次改动不包含它。
- 校验与退场之间的竞态：门读到的是校验那一刻的状态。`claim` / `start_task` 的窗口由 DAO 的 `_member_not_departed`
  CAS 条件兜住并经 `_departed_failure_result` 回报真实状态；`assign` / `reassign` 没有对应的 DAO 条件，成员在门之后才
  退场的窗口仍可能落库，遗留任务由 leader 的 reassign 处置（与 B_10 的已知遗留一致）。
- `add_graph` 不设门是有意的：退场 owner 的搁浅任务靠调度器升级，而不是在创建时拒绝。
