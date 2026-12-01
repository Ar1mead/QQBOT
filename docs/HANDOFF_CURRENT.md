# 个体 AI 项目 — 当前交接入口


## 1.12 跨平台契约源码审计基线 — 2026-12-02

**实时状态（本交接文件提交前）：**
- PR #1 head：`0eaffff4c03f951ee22b25e3fbc119c0bc9cbf19`；state=`open`，draft=`true`，merged=`false`，base=`main`，head branch=`feature/csd-cognitive-memory-slice`。
- 本交接文件提交会再次推进分支 HEAD；下一个窗口必须重新读取 PR #1 实际 head SHA 与状态。

**本轮文档提交：**
- 跨平台统一身份/记忆连续性契约新增：`a6765712e8cc7b40a64bcb0e1f38fc0aaf20eaac`。
- 契约补充实际源码审计结果：`6395482e05fa9efaf6458af0fc748a87825079b8`。
- 项目进度记录架构决策：`69e0d8d1ce0ecb855d16265b33392c3baacde999`；记录源码审计：`0eaffff4c03f951ee22b25e3fbc119c0bc9cbf19`。
- 本次交接文档更新的提交 SHA 以 GitHub 更新结果为准。

**源码审计结论（静态审查，不是运行时验证）：**
1. 已有基础：CSD Observation v2 能保留 adapter/platform/account/context/actor provenance、时间、内容摘要、coverage 和 untrusted 标记；平台无关 ObservationEvidence 可映射成同一 CSD observation event。
2. B站：当前 `adapters/platforms/bilibili/manifest.py` 只声明 BV 目标校验；明确不访问平台数据。SurfCore mapper 可以解析规范化 B站文字 DTO 并映射为 untrusted CSD observation，但这不等于真实 B站客户端或真实数据接入。
3. QQ：`integrations/surfcore-qq-journal/` 是参考 journal，不代表生产 SurfCore→CSD 数据链路。
4. 身份缺口：审查的 CSD observation/retrieval 接口尚未暴露稳定的 CSD-owned agent identity lineage。平台 account_ref / adapter_id 是来源身份，不是 AI 个体身份。
5. 权限缺口：ObservationRequest 目前只有 request ID、target、modalities、input bytes；没有 principal/purpose/channel/account/consent scope。Capability 可声明 required_scopes，但当前检查的 ObservationAdapterRegistry.observe() 没有评估它。CSD Observation v2 保存来源上下文，但没有 first-class memory scope/access decision。来源追踪不能替代授权控制。此结论限定于已审查路径，不扩大为全仓库不存在任何授权代码。
6. 检索缺口：CognitiveMemoryStore.get_memories() 是 substring + structured filters；没有语义/向量、关系、通用时间检索，也没有渠道/账号/用途授权参数。prior context 仍是 lexical overlap，局部默认 8 条；只接入 grounded-memory provider path，不是所有普通聊天的统一召回层。
7. 现有 B站测试只验证 BV 目标解析与规范化 DTO mapping；没有真实数据抓取、CSD ingestion、QQ↔B站双向记忆召回或隐私隔离验收测试。

**接下来必须先完成的架构设计工作：**
- 定义稳定的 CSD agent identity lineage（不能复用 platform account_ref 或 adapter_id）。
- 定义 principal、purpose、consent、channel/account/conversation scope，并明确 ingestion 与 retrieval 两侧如何强制执行。
- 定义窄的 Host/CSD 接口，连接器不能直接写权威认知状态。
- 提供普通聊天和各平台共用的授权检索 API。
- 然后增加 QQ→B站、B站→QQ 双向召回，以及跨渠道越权读取、提示注入、Recovery 无副作用等正反向测试。
- 不要直接开始生产 B站接入或自主发帖；先把身份和权限缺口设计清楚。

**验证边界：**
- 本轮只有文档和静态源码审查，没有源码实现改动。
- 本轮没有运行测试，没有触发 Actions / rerun / workflow_dispatch；不能将新验收门槛标记为通过。
- PR #1 必须继续 Open + Draft + Unmerged、base=`main`。禁止未经用户明确授权 merge、close、Ready、改 base、rebase、force-push、重写历史或 sync fork。


## 1.11 跨平台统一身份与记忆连续性架构决策 — 2026-12-02

**本轮开始前实时核对：**
- 当时 PR #1 head 为 `a11be94bae4af9c7814c424a0c1d420c28938781`；PR 为 Open / Draft / Unmerged，base=`main`，head branch=`feature/csd-cognitive-memory-slice`。
- 新建跨平台契约后、更新本交接文件前，PR #1 head 为 `69e0d8d1ce0ecb855d16265b33392c3baacde999`；状态仍为 Open / Draft / Unmerged，base=`main`，head branch=`feature/csd-cognitive-memory-slice`。
- 本交接文件提交会再次推进 head。下一个窗口必须重新读取 PR #1 实际 head/base/state，不得把以上 SHA 当作未来的当前 HEAD。

**本轮已完成的文档决策：**
- 新增正式契约：`docs/design/cross-platform-identity-and-memory-continuity-contract.md`，契约提交 `a6765712e8cc7b40a64bcb0e1f38fc0aaf20eaac`。
- 更新项目进度：`docs/PROJECT_PROGRESS.md`，记录提交 `69e0d8d1ce0ecb855d16265b33392c3baacde999`。
- 本次交接文档更新为当前入口；其提交 SHA 以本次 GitHub 更新结果为准。
- 核心要求：一个 CSD-owned agent identity 与一份权威认知历史；QQ、B站、浏览器、桌面等是可替换渠道适配器，不是独立 Agent，也不能拥有权威记忆/人格/偏好/目标。
- 跨渠道记忆必须双向可检索（在授权范围内），但共享认知不等于无条件共享数据。必须执行用户、账号、渠道、会话、用途和隐私范围控制。
- 平台观察、模型解释、实际执行的行动、CSD 接受的认知决策必须区分；保留来源和认识状态。平台内容是不可信输入，连接器不能直接改写 CSD 权威状态或授予权限。
- 连接器可有传输队列、游标和临时缓存，但不能有独立权威记忆。索引、embedding、摘要均为可重建派生数据。更换连接器不得迁移或丢失权威认知历史。
- 验收要求包含 QQ→B站、B站→QQ 双向召回、统一身份 lineage、证据来源、冲突修订、隐私隔离、提示注入隔离、Recovery/重建无外部副作用、连接器替换、索引重建和故障隔离。
- 开发顺序：先审查现有 CSD/Host/普通聊天/QQ/B站路径；再定义身份 lineage 与记忆 scope；再定义有版本和来源的 observation/action outcome 事件及 Host/CSD 接口；最后逐渠道接入并先通过双向召回与隔离测试，再扩展自主浏览和发帖。
- **实现状态不得夸大：** 本轮只有架构文档更新。没有实现向量/语义检索、普通聊天全局记忆召回、生产 QQ/B站连接器或双向跨平台测试；没有任何新验收项被执行或标记通过。QQ SurfCore journal 仍是参考实现；SurfCore 不是权威认知依赖。本轮未修改本地插件安装或配置。

**下一个窗口开始工作时必须执行：**
1. 阅读 `docs/PROJECT_PROGRESS.md`、本文件、`docs/design/cross-platform-identity-and-memory-continuity-contract.md`、`docs/design/memory-retrieval-contract.md`，并按具体任务读取相关设计契约。
2. 实时核对 PR #1 的 head SHA、head/base branch、Open/Draft/Merged 状态；保持 Open + Draft + Unmerged、base=`main`。禁止未经明确授权 merge、close、Ready、改 base、rebase、force-push、重写历史或 sync fork。
3. 先做现有实现审计，确认哪些路径真实存在；不可把参考实现、安装的插件或文档目标描述为生产集成。
4. 任何平台集成设计都必须符合跨平台契约；发现独立权威记忆、身份分叉、越权检索或直接写 CSD 的连接器，先处理架构冲突，不得在其上继续堆功能。
5. 不触发 Actions、rerun 或 workflow_dispatch，除非先确认当前 Billing/runner 条件允许且不会产生未经授权费用。文档提交不等于代码测试通过。
6. 本轮没有做代码或测试改动，也没有声称任何测试通过。


**最后核对：** 2026-12-02（UTC+08:00）  
**仓库：** `Ar1mead/QQBOT`  
**活动分支：** `feature/csd-cognitive-memory-slice`  
**最近 SCM 源码修复提交：** `833d1727720ff9219cf284231afa380f667cd48e`、`989cf3eed7b4811eda78b84fd9df579afac94655`（分别修复 STOP 唤醒退出竞态、callback 异常记录与 STOPPED 状态竞态）  
**最近 SCM 测试提交：** `c0020c54d3a57b3c332be67d51dec1047e90d217`（16 项 fake-SCM 测试，含两项显式同步的跨线程竞态回归；尚未执行）  
**最近设计文档提交：** `7b609cb27238661f328ecf1600164c9cff1bcc82`  
**分支 HEAD 规则：** 本文件提交本身会推进分支；每个窗口必须从 GitHub PR #1 实时读取 head SHA，不得将本文记录的历史 SHA 当作当前 HEAD。  
**最近历史 CI 基线：** Run #828 / `3b30c13f63673764c627a56741ddbe41fa0b2042`（Ubuntu/Windows 均通过，各发现 663 项测试；不覆盖本轮 Host 代码）  
**Run #828 验证的代码/CI head：** `3b30c13f63673764c627a56741ddbe41fa0b2042`（完整矩阵通过；后续 `01963ced`、`6dc19ce` 为文档提交）  
**历史 CI 同步说明：** Run #828 只验证旧代码提交 `3b30c13f63673764c627a56741ddbe41fa0b2042`，不覆盖 SCM Host 代码。  
**PR：** #1 — Open / Draft / Unmerged，base=`main`  
**默认分支：** `main`  
**仓库可见性：** GitHub 当前报告为 **Public**（不是 Private）

## 1.10 SCM callback failure / terminal status race 修复 — 2026-11-29

**本节最后核对时的 GitHub 状态：**
- PR #1 head：`422600c38b952b9c9245c87549d62191dd066b83`（本交接文档提交前；本文件更新后必须重新查询）。
- PR #1：Open / Draft / Unmerged；base=`main`；head branch=`feature/csd-cognitive-memory-slice`；mergeable=false。
- 对该 head 的 PR-triggered workflow runs 查询返回空数组。不能据此断言没有 push-triggered run，也不能推断 Billing/runner 额度。
- 没有触发 Actions、rerun 或 workflow_dispatch；没有做任何 PR 状态、base、merge 或历史改写操作。

**第二个并发问题及修复：**
- STOP callback 在 `SERVICE_STOP_PENDING` 发布失败时，原先会先退出 lifecycle lock，再把异常追加到 `callback_errors`。被 event 唤醒的 service body 可能先进入 finalizer，提前读取空的错误列表并把 `SERVICE_STOPPED` 发布成成功。
- 现在整个 control-handler 逻辑和 callback exception recording 都在 lifecycle lock 内；finalizer 也在同一把锁内读取 `callback_errors` 并发布终态。这样失败记录不会落后于 STOPPED 状态发布。
- Source commit：`989cf3eed7b4811eda78b84fd9df579afac94655`。
- Test commit：`c0020c54d3a57b3c332be67d51dec1047e90d217`。
- 当前 SCM focused suite 共 16 项测试；新增测试模拟 callback 在 body 被唤醒并返回时，STOP_PENDING 上报失败的并发交错；两项竞态测试均用显式 lock-attempt event 协调，不依赖固定 sleep。
- Host design contract 新增 §33.5，记录 callback failure / terminal status 必须共享 lifecycle lock。

**验证边界不变：**
- 16 项测试尚未执行；当前执行容器只有 Python 3.13.5、没有 CPython 3.12、没有完整仓库 checkout。GitHub 浅克隆此前在 DNS 阶段失败。
- 没有 Windows 原生 SCM callback ABI / SERVICE_STATUS layout / service install-start-stop-restart 验证。
- workflow 仍未包含 `qqbot_host/**`、`tests/test_windows_service.py`、`pyproject.toml` path filters；compileall 未包含 `qqbot_host`，没有 SCM focused test step。
- Actions billing/runner availability 未经核实；不要启用付费额度或擅自触发 Actions。

**下一步：**
1. 下窗口开始先重新读取两份项目文档和两份设计文档，实时核对 PR head/state/base。
2. 先取得完整仓库 + CPython 3.12，执行 16 项 SCM focused tests 和 compileall。
3. 真实执行后再调整 workflow path filters、compileall 和 focused test step；触发 hosted CI 前确认零费用 runner 可用。
4. 再做 Windows 11 原生 SCM/ABI、服务生命周期、service SID、ACL、DPAPI 检查。
5. 这些门槛通过前，不实现 production Host composition，不连接远程 Reviewer Provider。

PR #1 继续保持 Open / Draft / Unmerged、base=main。禁止未经明确授权 merge、close、Ready 转换、改 base、rebase、force-push、重写历史或 sync fork。

## 1.9 SCM stop-callback/body-exit race 修复与交接状态纠正 — 2026-11-29

**实时核查结果：**
- 本轮开始时 PR #1 的实际 head 是 `c95923799d54859f94502a1015db905959ba1415`，不是文档中写的 `90efa8e71e33c5807060450cdd9e52163c49fd04`。该 `c959237` 提交只改了 `docs/HANDOFF_CURRENT.md`，但没有同步更新 `PROJECT_PROGRESS.md`，造成文档报告的 HEAD 落后。随后源码、测试和文档提交已依次推进分支；本节记录的是修复内容，**下一窗口仍必须实时查询当前 PR head**。
- PR #1 核查时为 state=open、draft=true、merged=false、base=main、head branch=feature/csd-cognitive-memory-slice；本节最后一次 PR 元数据查询时 head 为 `df7da4c66baea999b1cf5a336a789ef2833686e4`，随后项目进度文档更新提交为 `383ea75bb8d61bc2c913507354f970f612a756e0`。本交接文档提交会再次推进 head。PR 的 mergeable=false；没有尝试 merge、关闭、转 Ready、改 base 或改写历史。
- 对 `df7da4c` 的 PR-triggered workflow 查询和 combined status 查询均为空；这只说明该查询接口未返回 PR run/status，不足以推断 push-triggered runs 或 Actions Billing 当前状态。没有触发 workflow_dispatch、rerun 或 Actions。
- 当前 workflow 仍未将 `qqbot_host/**`、`tests/test_windows_service.py`、`pyproject.toml` 纳入路径过滤；compileall 仍只覆盖 `adapters core tests`；没有 SCM focused test step。

**本轮发现并修复：**
- `run_windows_service()` 的 STOP callback 原先先执行 `signal.set()`，之后才设置 `stop_requested=True`。被唤醒的 service body 可能先返回并在 callback 完成前读取到旧状态，误报“service_body returned without a STOP or SHUTDOWN request”。
- 修复：service body 返回后的 `running_marked` / `stop_requested` 检查现在在同一个 lifecycle lock 下执行。若 callback 正在处理 STOP，service body 的退出检查会等待 callback 完成状态发布；如果 body 在 STOP 请求开始前自行返回，仍会 fail closed。
- 新增跨线程回归测试：控制回调线程在唤醒 body 后短暂停留，body 并发返回，验证 service-main 的退出判断必须等待 callback 发布 STOP 状态。
- Source commit：`833d1727720ff9219cf284231afa380f667cd48e`。
- Test commit：`75f1fd0e4bb9346373a96be2c0ff069ba45b23d0`。
- 测试数从 14 增至 15。新增测试尚未执行，不得标记为通过。

**验证环境与边界：**
- 当前工具容器只有 Python 3.13.5，没有 CPython 3.12，也没有已检出的 QQBOT 仓库目录。
- 此前浅克隆因无法解析 github.com（DNS/network failure）而在 checkout 前失败。本轮再次确认本容器仍无 Python 3.12 和 repo checkout。
- 因此本轮没有执行 15 项测试，也没有执行完整项目测试或 compileall；没有 Windows 原生 SCM callback ABI / SERVICE_STATUS layout / 服务安装与生命周期验证。
- Run #828 仍只是旧提交 `3b30c13f63673764c627a56741ddbe41fa0b2042` 的历史基线，不覆盖当前 Host shell。
- Billing/runner availability 未能从现有只读 GitHub 工具核实；不能声称额度恢复。没有触发 Actions、rerun 或付费用量。

**下一步必须按顺序：**
1. 重新读取 GitHub 最新 `PROJECT_PROGRESS.md`、`HANDOFF_CURRENT.md`、Host identity design 和 cross-episode contract；重新核对 PR #1 head/base/state。
2. 获得真实 CPython 3.12 + 完整仓库 checkout。优先用户 Windows 11 本机；否则只有在明确确认零费用 runner 可用后才使用 hosted CI。
3. 执行 `python -m unittest discover -s tests -p test_windows_service.py -v`，再执行 `python -m compileall -q qqbot_host tests`。记录原始结果，不把静态检查视为测试通过。
4. 在聚焦测试真实运行后，才调整 workflow：纳入 `qqbot_host/**`、`tests/test_windows_service.py`、`pyproject.toml` 的 path filters；compileall 覆盖 `qqbot_host`；加入 SCM focused test step。触发前先确认 Billing/runner，不启用付费额度。
5. 在 Windows 11 实测 callback ABI、SERVICE_STATUS layout、服务安装/启动/停止/重启、专用 virtual service account、service SID、ACL、DPAPI profile/key recovery。
6. 此后再做 production Host composition root、Host-only IdentityKeyProvider、CSD 独占写入；Reviewer Provider 继续保持禁连，直到 alias、DTO allowlist、durable event 和递归泄露测试全部完成。

PR #1 继续必须保持 Open / Draft / Unmerged、base=main。禁止未经明确授权 merge、close、Ready 转换、改 base、rebase、force-push、重写历史或 sync fork。

## 1.8 实时仓库核查与测试执行环境阻塞 — 2026-11-29

本轮先重新读取 GitHub 当前文件、分支、PR 和 Actions，再尝试取得完整 checkout 执行 SCM 测试。

**实时状态：**
- 分支 HEAD：90efa8e71e33c5807060450cdd9e52163c49fd04。
- PR #1：Open / Draft / Unmerged，base=main，head 为当前活动分支，PR head SHA 与分支 HEAD 一致。没有改变 PR 状态或分支历史。
- 当前源码 qqbot_host/windows_service.py 使用 threading.Event，无 Kernel32 原生 event handle API；tests/test_windows_service.py 共 14 个测试方法。
- 最近 10 条 Actions runs 的最新记录为 #828；#828 在 Ubuntu/Windows 两个平台完整通过（包含全量 test discovery），但其 head 是旧提交 3b30c13f63673764c627a56741ddbe41fa0b2042，不包含当前 SCM Host 代码。当前 HEAD 没有对应的 Actions 运行记录。
- workflow blob：1a0584c954132495266bb32f0d90609963dc1a05。当前 compileall 只编译 adapters core tests；path filters 未包含 qqbot_host/**、tests/test_windows_service.py、pyproject.toml；没有 SCM focused test step。

**本轮测试尝试：**
- 在执行容器中尝试浅克隆当前分支，因无法解析 github.com（DNS/network failure）而在 checkout 前失败。
- 当前容器 Python 为 3.13.5，不是项目要求的 CPython 3.12。
- 因此 14 项测试仍未执行；没有用单文件拼装、替代解释器或模拟测试冒充完整仓库 CPython 3.12 验证。
- Run #828 的 jobs 明确显示 hosted runners 已分配且全部步骤成功，但那是旧提交。当前 Actions runner inventory 和 billing usage 未能通过现有只读 GitHub fetch 接口独立读取；不能推断当前额度已恢复。没有触发 workflow_dispatch、rerun 或付费用量。

**下一步（按顺序）：**
1. 获得真实 CPython 3.12 完整 checkout/执行环境；优先用户 Windows 11 本机，或在确认零费用的 runner 可用后再使用。
2. 执行 python -m unittest discover -s tests -p test_windows_service.py -v，随后执行 python -m compileall -q qqbot_host tests，记录实际结果。
3. 聚焦测试执行后，再将 qqbot_host 纳入 compileall、加入 tests/test_windows_service.py 测试步骤，并补齐 workflow path filters；触发 hosted CI 前先重新确认 Billing/runner，不启用付费额度。
4. 在 Windows 11 验证 SCM callback ABI、SERVICE_STATUS layout、服务安装/启动/停止/重启、专用 virtual service account、service SID、ACL、DPAPI profile/key recovery。
5. 之后才实现 production Host composition root 和 Host-only IdentityKeyProvider；Reviewer Provider 仍不得连接，直到 pseudonymization、DTO allowlist、durable event 和递归泄露测试全部通过。

PR #1 继续保持 Open / Draft / Unmerged、base=main。禁止擅自 merge、close、Ready 转换、改 base、rebase、force-push 或重写历史。

## 1.7 SCM stop signal 改用 threading.Event — 2026-11-29

继续审查时发现：原生 Win32 stop event 对同一 Python 进程内的 SCM callback 与 service body 并无必要。若 `SetEvent` 失败，等待原生事件的 body 可能永远收不到唤醒；单纯向 SCM 返回 ERROR_GEN_FAILURE 不能解决阻塞。

**本轮修改：**
- 将 `StopSignal` 改为进程内 `threading.Event`。
- 移除 Kernel32 的 `CreateEventW`、`SetEvent`、`WaitForSingleObject`、`CloseHandle` 绑定和句柄清理路径；保留 Advapi32 的 SCM dispatcher、handler、status 绑定。
- 新增跨线程 waiter 回归：等待线程由 SCM control callback 设置 event 后被唤醒。
- 重新整理测试文件，目前 14 项 fake-SCM 测试覆盖正常状态顺序、重复 STOP、INTERROGATE、RUNNING/STOP_PENDING 状态上报失败、Handler 注册失败、Dispatcher 失败、异常退出和跨线程唤醒。

提交：
- 源码：`1a85ebe901fee8dd8b9b3ea7429b8a230cfe2d57`、`8fb307c09f49a420b652d07bfc0c4333175780b0`。
- 测试：`b6407156779ad19b40993f561cbf5b7f2c54a030`。
- 项目进度：`c83b2ec5dcf066db40515f22572c4b52184973eb`。
- Host 设计：`5218327171db2ffbf1d762f2a0f296f41d3c6df3`。
- 本交接文档更新将作为本轮最后一次提交。

**验证边界：**
- 14 项测试没有在完整 checkout 的 CPython 3.12 环境运行；没有 Windows 原生 SCM/callback ABI 测试。
- 没有触发 Actions；workflow 仍未将 `qqbot_host/**` 纳入 compileall，也未加入 `tests/test_windows_service.py` 的触发过滤和测试步骤。
- 上一节 1.6 中关于 SetEvent/CloseHandle 故障的测试及限制，属于被本节替换的旧实现历史；不要将其视为当前实现仍有的原生事件路径。
- 仍需 Windows 11 原生验证 SCM callback ABI、SERVICE_STATUS 布局、服务安装/启动/停止/重启、virtual service account、service SID、ACL 和 DPAPI。

下一步：先在可用 CPython 3.12 环境运行 14 项聚焦测试；随后评估 runner/Billing，再决定是否修改 workflow 和触发 hosted CI。未经用户授权不启用付费 Actions。

## 1.6 Windows SCM 状态发布与失败路径加固 — 2026-11-29

本轮从上一轮 SCM 修正继续，没有触发 Actions，也没有改变 PR 状态、base 或分支历史结构。

**本轮发现并修复：**
- `publish()` 旧实现先修改共享 SERVICE_STATUS，再调用 `SetServiceStatus`。如果 SCM 拒绝状态更新，内存状态却已经前进；后续 INTERROGATE 可能重新发布 SCM 未接受的状态。现在使用临时 candidate 结构，只有 API 成功后才更新内存状态。
- 服务状态对象初始化时的 `dwCurrentState` 原为 0。现在初始化为 SERVICE_START_PENDING，与 SCM 在 ServiceMain 首次状态报告前的状态一致。
- Dispatcher 启动失败可能被 stop-event `CloseHandle` 清理失败覆盖。现在保留 Dispatcher 错误为主异常，并将清理错误作为 cause；成功路径的重复 close 错误也不会覆盖已经记录的 service/body/callback 错误。
- 增加了 CreateEvent、Handler 注册、SetServiceStatus RUNNING/STOP_PENDING、INTERROGATE 状态一致性、重复 STOP、Dispatcher+CloseHandle 双故障、service body+CloseHandle 双故障、CloseHandle 可重试等 fake-API 回归场景。

**提交记录：**
- 源码：`31bcec1d21cd8163023c6d51f6a7b8fc8944df3e`、`ebceda2b276611ecc8af3796fefe7689ecc54e90`、`87e26c0d62935c46b7668d0f4cec94ccf6cb3f22`。
- 测试：`6f73550388ab44ba59228c0c1667668b29a357c6`、`b02e23eb228a3f1431b45470fdb76fc99dda4496`、`e072859bf951e14fb08da1d2585996495fafd152`、`b85cd7bf8f7a205f03ac358e93de78cdc60e81b8`、`e541c054ada32b3b63c4a5871b6f3bf9a06a213e`、`e5dac37c512e47380d877bea411aa43d9dbc4456`。
- 项目进度文档：`d15d0250c0cc1a1ff467564df10eb00348de33f2`。
- Host 设计文档：`3d7f5e64910297e9f32db4217a15ba165147f744`。
- 本交接更新将是本轮最后一次提交。

**验证边界：**
- 所有新增 fake-API 测试尚未在完整仓库 checkout 的 CPython 3.12 中运行；无 Windows 原生 SCM/ABI 测试。
- 未触发 Actions。Workflow 仍未包含 `qqbot_host/**` 与 `tests/test_windows_service.py` 的编译/执行步骤及 path filters。
- Run #828 是旧代码基线，不覆盖本轮 SCM 修正。
- PR #1 的 Issue 状态实时确认仍为 Open；搜索结果标题仍标注 Draft，但当前连接未返回 base/head SHA、merged、draft 布尔字段，因此下一窗口仍需完整核实 PR 元数据。不得 merge/close/Ready/改 base。
- 未实现生产 Host composition、CSD、密钥、Worker、Named Pipe；Reviewer Provider 仍不得连接。

**下一步：**
1. 重新核对最新分支 HEAD、PR #1 完整元数据和 Actions 状态。
2. 评估 runner/Billing 后再决定是否把 Host 路径纳入 workflow；不要为了验证擅自开启付费 Actions。
3. 在可运行环境中执行 `python -m unittest tests.test_windows_service -v`（按仓库测试组织方式调整 discovery 命令），并运行完整 CPython 3.12 矩阵。
4. 在 Windows 11 实测 callback ABI、SERVICE_STATUS 布局、安装/启动/停止/重启、virtual service account、service SID、ACL、DPAPI profile/key recovery。
5. 当前已将 stop signal 改为 `threading.Event`，移除 SetEvent/CloseHandle 原生句柄路径；仍需在 Windows 11 验证 SCM callback 线程与 Python event 的实际交互及服务停止行为。

## 1.5 Windows SCM 生命周期异常退出修正 — 2026-11-29

本轮先核对了当前分支：在开始修改前，`feature/csd-cognitive-memory-slice` 与已记录的 SCM checkpoint `5b0dd3f9fe6b3a5949830f80a102f0b382de5519` 完全一致。之后顺序提交了源码、测试及文档更新；开始下一窗口时仍须重新读取实时 HEAD。

- 初始源码提交：`4ec65483e44d846d536c31b2718b18b37f3104ef`；异常退出回归测试：`01bd1d80e872959cc1f9bf6adc74b083e8a7a1a1`。
- 超时边界源码修正：`4e00dcf985fe1cd12ca2ffc4b3d92662d30c2df6`；对应回归测试：`cead268b23175d56d5531b850239fbd1e185d5ef`。
- 项目进度文档提交：`680df14411fe58e04a452c3075a32915a94e2860`，后续同步提交：`8477119c9b01f0827ba361098130cb86a4a62515`。
- Host 设计文档提交：`a60616fcc730c00df6e852545e50ee7420418ba2`，后续同步提交：`ff1cd20b366e4b14e04030956a57f77c3e94f576`。
- 本节所在交接文档将作为本轮最后一次提交。

**修正内容：**
- 旧逻辑允许 service body 调用 `mark_running()` 后，在没有收到 STOP/SHUTDOWN 的情况下直接返回，并被包装层报告为正常 SERVICE_STOPPED。
- 现在，RUNNING 后的正常返回必须有已记录的 STOP/SHUTDOWN 请求；否则报告 service-specific failure。新增 `test_running_body_cannot_return_without_stop_request`。
- StopSignal 的 wait timeout 现在拒绝 NaN/Infinity，并在转换为 Win32 DWORD 前对超大有限值进行安全钳制。
- 超大 Python 整数的额外边界已处理：不先转成 float，而是直接钳制到 `INFINITE - 1`；新增巨大整数及 NaN/±Infinity 的 fake-API 测试。

**验证状态：**
- 已静态检查源码和测试变更。
- 新增回归测试尚未在完整 checkout 的 CPython 3.12 环境执行；没有 native Windows SCM/callback ABI 测试，也没有真实服务安装、启动、停止、重启测试。
- 没有触发或重跑 Actions。现有 workflow path filters 不包含 `qqbot_host/**`、`tests/test_windows_service.py`、`pyproject.toml`，workflow 也没有编译/执行该测试。Run #828 对应的 `3b30c13f63673764c627a56741ddbe41fa0b2042` 仍是最近的已验证基线（Ubuntu/Windows 各 663 tests）；它不覆盖 SCM 新代码。
- 本地尝试克隆仓库因当前执行环境无法解析 github.com 而失败，因此不能声称已在完整 checkout 中运行测试。
- STOP_PENDING 的 20 秒 wait hint 仍不是强制超时；当前 shell 没有真实 checkpoint/progress callback。未来 Host composition 必须实现有界关闭，并在真实取得进展时更新 checkpoint，不能用无意义心跳掩盖卡死。

**下一步：**
1. 先重新核对实时 HEAD、PR #1、Actions 和 Billing/runner 状态；PR #1 必须保持 Open + Draft + Unmerged、base=`main`。
2. 额度允许且不产生未经授权费用后，将 Host 源码/测试路径纳入 workflow，并在 CPython 3.12 执行聚焦测试，再执行完整矩阵。
3. 补齐 SCM 状态发布失败、CreateEvent/handler/dispatcher 失败、重复 STOP、CloseHandle 失败和服务主体异常退出等 fake-API 回归。
4. 在 Windows 11 验证 native SCM、virtual service account `NT SERVICE\\QQBOTHost`、service SID、ACL、DPAPI profile/key recovery 和 stop/start/restart。
5. 之后才实现 production Host composition root、Host-only IdentityKeyProvider、Named Pipe 和 Worker/CSD 接入。远程 Reviewer Provider 仍禁止连接，直到 alias 与 DTO/durable-event 隐私边界完成。

## 1.4 跨经历证据与审查边界静态审查 — 2026-11-27

检查文件：`core/csd/accepted_claim_references.py`、`core/csd/cross_episode_proposals.py`、`core/csd/cross_episode_review.py` 及对应测试。

- 历史引用从不可变事件历史重建，并使用 exclusive `through_sequence` 边界；v1 只允许引用已接受记忆中的 `source_assertion`，不把 inference claim 递归升级为证据。
- 候选生成只接受 pipeline 提供的 opaque reference keys；拒绝同一 claim 的别名重复、support/counter 重叠，并按不同 source event ID 计算独立支持数。
- CSD append 时会在写事务中按候选事件之前的历史前缀重新解析引用，核对 memory/proposal/decision/claim/source-event lineage、digest 和 state version。
- Reviewer 输入按候选 proposal 的历史前缀重建，包含原始来源观察和正反证据。持久化 review 绑定 proposal 序号与 digest、review-input digest、state version、reviewer ID/version 和受限意见；Recovery/direct read 会重新验证。
- 后续状态变化不会改写旧 reviewer 当时看到的证据快照，但旧候选不能因此被当作当前已接受偏好。真正接受前仍需独立的 decision-time revalidation。
- 当前 cross-episode proposal 仍是 `pending_shadow`；review 只是 advisory audit，不增加 authoritative state_version，不生成 accepted preference/self-model，也不能驱动 Life Engine。decision-time acceptance、完整 review set 裁决、偏好修订 reducer 和 Life Engine 消费均未实现。
- 现有测试覆盖 stale append、lineage/digest tampering、重复引用、owner/domain 隔离、review provenance、伪造 review 拒绝、tampering 和 Recovery replay；**均尚未执行**。
- 静态审查未确认新的正确性缺陷。这不是运行时验证。继续保持接受/人格修订 gate 关闭，先设计 decision-time revalidation 及其对抗测试。
- PR #1 保持 Draft / Open / Unmerged；Windows SQLite `SQLITE_READONLY` 仍未解决；保留 WAL 与 `synchronous=FULL`，额度检查前不触发 Actions。

## 1.3 混合认知事件历史 Recovery 与重开回归测试 — 2026-11-27

- 新增 `tests/test_csd_goals.py::test_mixed_memory_motivation_goal_history_recovers_after_reopen`。
- 合成历史依次接受一条 episodic memory、一条 motivation signal，再由该 signal 创建目标，显式激活并暂停目标。
- 测试核对共享 `state_version=5`，以及 memory、motivation、goal 三类投影在 Recovery 前、Recovery 后、关闭数据库并重新打开后的内容完全一致；目标最终应为 `paused`、`goal_version=3`。
- 代码/测试提交：`777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e`。
- **尚未执行**：没有本地测试，也没有触发 GitHub Actions；这只是新增回归测试，不是通过结果。
- 本项只补齐混合事件历史的 Recovery/reopen 覆盖，不证明 SQLite/Windows 运行时问题已解决。
- Windows `SQLITE_READONLY` 根因仍未解决；保留 WAL 与 `synchronous=FULL`，额度检查前不触发 Actions。PR #1 继续保持 Draft / Open / Unmerged。

## 1.2 Recovery 中断原子性回归测试 — 2026-11-27

- 新增 `tests/test_csd_cognitive.py::test_interrupted_recovery_rolls_back_all_projection_changes`。
- 测试先创建并接受一条有证据的记忆，保存原投影；随后在 Recovery 重放第二条事件时注入异常，验证事务回滚后原记忆、提案投影和一致性检查仍正常。
- 提交：`b748d460070e819b0ad5f5d39a1b9ade2cd09087`。
- **尚未执行**：没有本地测试，也没有触发 Actions；新增的是回归测试，不是通过结果。
- 该测试覆盖主认知存储的 Recovery 事务原子性；不代表 Windows SQLite `SQLITE_READONLY` 已解决。
- 保留 WAL 与 `synchronous=FULL`；额度检查前不触发 hosted Actions。PR #1 保持 Draft / Open / Unmerged。

## 1.1 主认知存储决策历史与 Recovery 静态审查 — 2026-11-27

本轮检查了当前分支的 `core/csd/cognitive.py`、`core/csd/motivation.py`、`core/csd/goals.py`，以及对应的认知、动机和目标测试。

- 主认知存储通过统一的决策重放上下文维护 memory / motivation / goal 决策族共享的全局状态版本；决策必须匹配其前序事件历史计算出的状态版本，且布尔值不能冒充整数版本。
- 记忆决策核对 proposal ID/event ID、证据引用、证据先后顺序和类型、策略族及语义审查历史。
- 动机决策根据历史提案和交互证据进行确定性重算；目标批量创建、激活、暂停/恢复均按事件顺序重建目标状态，并将投影表与事件历史核对。
- Recovery 在同一个写事务内检查事件历史并重建本地投影；不调用外部 evaluator/provider，不应重放外部副作用。
- 本轮静态检查没有确认新的正确性缺陷，但这不是运行时正确性证明。没有运行测试，也没有触发 Actions。
- 尚需补充/保留混合 memory/motivation/goal 事件在崩溃、重启、Recovery 下的端到端验证，以及 Recovery 中断测试和“绝不重放外部副作用”的验证。
- Windows SQLite `SQLITE_READONLY` 根因仍未解决。遵守额度检查安排，不提前触发 Actions；保留 WAL 与 `synchronous=FULL`。
- PR #1 继续保持 Open / Draft / Unmerged，禁止合并。

## 1.0 CSD snapshot projection validation — 2026-11-27

- Latest code/test checkpoint: `1d56e654cacec4666c6f4a28a5d3baeff8863087`.
- Generic `core/csd/store.py` snapshot validation now rejects boolean counters, inconsistent accepted-count/sequence pairs, empty or non-positive event-count entries, and malformed last-event records.
- Recovery compares the snapshot's final-event metadata with the actual event at its declared sequence. A test mutates the snapshot's final event and recomputes its digest; Recovery must reject that snapshot and replay the event log from sequence 1.
- Tests added but **not executed**. No Actions run was triggered.
- Scope: `store.py` is the original generic reference spike; `cognitive.py` is the typed cognitive-memory store. Do not confuse validation of the generic spike with runtime validation of the main cognitive store.
- Windows SQLite `SQLITE_READONLY` remains unresolved. Honor the 2026-12-02 quota check; preserve WAL and `synchronous=FULL`.
- PR #1 remains Open / Draft / Unmerged. Never merge.

## 0.9 SQLite diagnostic follow-up — 2026-11-27

- Latest code/test commit: `a52ddc4e101d97bb34079306a1a53c99525f2ef5`.
- Fixed the diagnostics helper so parent-directory `stat()` errors are retained as diagnostic metadata and cannot mask the original SQLite failure; added a focused regression test.
- Fixed Recovery-vs-writer test cleanup so writer close exceptions are captured and the completion event is always signalled.
- **Not executed:** no local test run and no GitHub Actions run was triggered. These edits are not a test pass and do not diagnose the Windows `SQLITE_READONLY` root cause.
- Next action: review the final diff, then honor the 2026-12-02 Billing/runner check before running the focused tests. Do not repeatedly rerun Actions while runner allocation is failing. Keep WAL and `synchronous=FULL`; no generic retry, lock, sidecar deletion, or durability downgrade.
- PR #1 remains Open / Draft / Unmerged. Never merge.

> **本文件是唯一的当前交接说明。** 每次交接直接更新本文件，不再创建新的日期命名交接文件。开始工作时必须重新核对 GitHub 实际状态。PR #1 必须保持 Draft / Open / Unmerged，禁止合并。

## 0.8 Recovery serialization and SQLite diagnosis isolation — 2026-11-27

- `recover()` now acquires `BEGIN IMMEDIATE` before integrity checks, event/payload reads, snapshot validation, replay, and projection replacement. This removes the stale-read/lost-projection-update window against concurrent writers. The tradeoff is that Recovery holds the single-writer slot for the duration of replay; measure later if event logs grow substantially.
- Added a deterministic Recovery-vs-writer regression test: pause Recovery during replay, attempt a write using a pre-opened connection, verify the writer waits, then verify the final projection includes both events.
- Added isolated SQLite scenarios: concurrent connection bootstrap with no writes; concurrent writes using pre-opened connections; and the original combined concurrent open/write test.
- Added failure diagnostics for SQLite error code/name, Python/SQLite versions, resolved DB path, parent writability, DB/WAL/SHM metadata, and connection PRAGMAs where available.

No tests were run in this session. The Windows `SQLITE_READONLY` root cause remains unknown pending execution of the isolated scenarios in the affected environment. WAL and `synchronous=FULL` remain unchanged; no generic retry or process-local lock was added. Latest implementation commit: `920f56102abf35e7fa87d33ce569354bcb9c5700`; latest test commit: `902e759867813c7e36ef0a8ce4ae09f0d66947ba`. The Recovery-vs-writer test creates and uses its writer connection in the same worker thread and opens it before Recovery starts. Diagnostic output includes parent directory mode and `PRAGMA synchronous`. PR #1 remains Draft / Open / Unmerged.

---

## 0.7 CSD cleanup hardening — 2026-11-27

Two focused changes are now committed, with regression tests added; neither has been executed in this session:

- `CSDStore.__init__` closes its newly opened connection if any subsequent initialization step raises, while preserving the original exception if close also fails.
- `_Transaction.__exit__` attempts rollback after a failed COMMIT only when `connection.in_transaction` remains true. If rollback also fails, the COMMIT error remains primary with rollback chained as its cause. If the transaction body failed and rollback fails, the original body exception remains primary with rollback chained beneath it.
- Added tests for constructor cleanup, rollback after failed COMMIT, body-error preservation on rollback failure, and COMMIT-error preservation when rollback also fails.

**Commits:** store constructor cleanup `6a5e3c3d4ca7d32f1db7e57402973a0e633d528c`; transaction cleanup `5f3963877527df54ce32b310905cada6de60f560`; constructor regression test `cf2f23ebeda9a70e2cee95873fc6a79f24bae473`; transaction regression tests `4d24f45b9ef658418ef365cb9b6e0b1f85cd7c80`.

These changes do not diagnose/fix the original Windows `SQLITE_READONLY` report and do not yet fix Recovery's read-before-write race. Next: review/test the new changes when an authorized test environment is available; then design the Recovery serialization change and deterministic concurrency test. PR #1 remains Draft / Open / Unmerged.

---

## 0.6 CSD persistence audit — 2026-11-27

Live code review of `core/csd/store.py` and `tests/test_csd_store.py` found three additional risks. These are static findings only; no code was changed and no tests were executed.

- **Constructor resource leak:** once `sqlite3.connect()` succeeds, later PRAGMA/schema initialization exceptions do not explicitly close the connection. A failed schema bootstrap can also leave the explicit transaction open until connection cleanup. Any fix should close on constructor failure and re-raise the original exception.
- **Transaction exit failure:** `_Transaction.__exit__()` does not explicitly clean up a still-active transaction when `COMMIT` fails. A failed `ROLLBACK` during exception unwinding could mask the original application exception. Future handling must preserve the primary error and only attempt rollback when `connection.in_transaction` indicates an active transaction.
- **Recovery concurrency hazard:** Recovery currently performs integrity checks and reads events/snapshots outside its final write transaction. A concurrent writer can commit after those reads but before Recovery's projection update; Recovery may then overwrite the newer projection with one reconstructed from an older event prefix. Candidate safe design: begin an immediate write transaction before validation/reads and hold it through projection replacement. Add a deterministic Recovery-vs-writer regression test before implementing.
- **Schema bootstrap nuance:** `executescript()` commits a pending transaction before running a script, per Python sqlite3 documentation. Here the connection uses `isolation_level=None` and the script itself contains explicit `BEGIN IMMEDIATE ... COMMIT`; there is no pre-existing implicit transaction, so do not label this alone as the cause. Partial-script failure still reinforces the need for constructor cleanup.

**Keep the issues separate:** original Windows `SQLITE_READONLY` diagnosis remains unresolved. Continue to capture extended SQLite error code/name, Python/SQLite versions, resolved DB path, DB/sidecar/parent metadata, and compare concurrent bootstrap, pre-opened concurrent writers, and the original combined scenario. Preserve WAL and `synchronous=FULL`; do not add generic retry or process-local lock as an assumed fix.

**Next work:** prepare narrowly scoped regression tests for constructor cleanup, transaction-exit failure preservation, and Recovery/write serialization; then return to the isolated readonly diagnosis. Do not execute local tests or rerun hosted Actions before the previously documented quota checkpoint is rechecked. PR #1 remains Open / Draft / Unmerged.

---

## 0.3 外部本机运行审查续接 — 2026-11-27

用户补充：WorkBuddy 上的 DeepSeek v4 Pro 是在仓库克隆到用户电脑并实际运行后提出三个问题。将其视为有价值的真实环境报告；但本窗口尚未取得原始控制台输出、完整 traceback、执行命令或 SQLite error code，因此不要声称已独立复现全部故障。

### 已修改
1. `adapters/worker_backends/windows_acl.py`：两处路径校验原来匹配的是字面字符串 `\\x00`，现改为实际 NUL 字符校验。代码提交：`6ecdef3530059a12fb5445db45079dd1b741b899`。
2. `tests/test_csd_openai_compatible_semantic_review.py`：超长输入测试原来把大字段放进 proposal 的无关字段；Provider 只序列化 proposal_id、inference_claim 和 direct_source_claims。现将 25,000 字符放入实际会发送的 `inference_claim.reasoning_summary`。没有扩大 Provider 发送字段。测试文件提交：`5dbadb20f823b0662e02996b83428a475cf7e8e8`。

### SQLite 并发故障 — 未修复，继续定位
- 报告错误：`sqlite3.OperationalError: attempt to write a readonly database`，关联测试 `tests/test_csd_store.py::test_multiple_connections_serialize_concurrent_writers`。
- 现有测试先在 setUp 中创建数据库/WAL/schema，关闭初始连接，再由 8 个线程各自打开独立 CSDStore 连接并提交 20 个事件；每个新连接仍会执行 `PRAGMA journal_mode=WAL`、`PRAGMA synchronous=FULL` 和 schema-version 检查。
- 重复 WAL pragma 是需要调查的初始化竞争候选，但当前证据不能证明它就是 SQLITE_READONLY 的根因。Windows 文件只读属性/目录 ACL、SQLite `-wal`/`-shm` sidecar 可写性、杀毒/同步软件干预、数据库实际路径，以及并发初始化时序都仍需排除。
- **不要**仅提高 busy_timeout、捕获并忽略异常、切换 DELETE journal 或降低同步等级来“修复”测试。不要改变 CSD 持久化可靠性承诺。
- 下一步需要原始 traceback（至少包括失败的 Python 行）、SQLite `sqlite_errorcode`/`sqlite_errorname`、数据库路径和临时目录位置；再针对具体失败位置设计诊断/回归。当前代码未改，测试未在本窗口运行。

### 验证与 Actions
- 本窗口没有在用户 Windows 环境运行测试，也没有宣称两个修复已通过测试。
- 两个代码/测试提交可能自动触发 GitHub Actions；此前 included compute 额度耗尽，禁止手动 rerun 或添加付款方式。若出现 runner_id=0 / steps=[]，它不是测试结果。
- PR #1 继续保持 Draft / Open / Unmerged，禁止合并。
- 旧文档中“用户尚未克隆/运行仓库”的表述由本条用户报告更新：现在已知用户侧发生过克隆和实际运行，但尚无原始日志供本窗口独立检查。

---

## 0.1 本轮续接 checkpoint — 2026-11-26

## 0.2 实时审查修正 — 2026-11-27

- 当前活动分支与 PR #1 head：`54fd52618374b447fe197ee6ec9a82f80211d905`。与代码检查点 `b7e170ea525171a1d26c0f9604b863db19010887` 比较，后续 91 次提交仅修改四份 Markdown 文档；因此代码检查点仍是 `b7e170e`，不能把文档 HEAD 误写成新的代码提交。
- 仓库当前可见性为 **Public**。旧记录中“私有仓库”的表述属于历史状态/一般安全原则；当前不要擅自更改仓库可见性，也不要启用付费 Actions。
- PR #1 的原描述仍引用历史 `20ef3c5`、Run #481/#485 和每平台 365 tests。这些只代表历史验证，不能代表当前分支。最新检查的 Run #814 在 runner 分配前失败（Ubuntu/Windows 均 `runner_id=0`、空 runner name、`steps=[]`），所以当前没有测试通过或失败的结果。
- SurfCore QQ Journal 已有独立参考实现及测试，但没有接入 SurfCore、没有生产调用者、没有真实 QQ 数据链路。具体状态以设计蓝图 §7–§8 为准。

- 本轮实时核对活动分支 `feature/csd-cognitive-memory-slice` 的 HEAD 与 PR #1 head：最新代码 checkpoint 为 `b7e170ea525171a1d26c0f9604b863db19010887`（reviewer attribution guard，测试未执行）；随后仅同步项目文档。PR #1：Open、Draft=true、Merged=false，base `main`。继续禁止合并和同步 fork。
- **跨经历审查记录事件已实现：** `cognition.cross_episode_review_recorded.v1` 由 CSD 保留 authority source；review event 绑定候选事件 ID/sequence/payload digest、review input digest、state version、reviewer identity/version 和规范化的 bounded opinion。append 时重建候选证据快照并校验 artifact 绑定；事件 ID 基于规范化 payload 确定，重复投递幂等。
- **事件权威边界：** public `submit_event` 不得提交该保留事件类型或命名空间。append、duplicate acknowledgement、direct `get_event` read 和 Recovery 都使用同一个 event-local validator；审查记录仅是不可变审计事件，不接受候选、不修订偏好/自我模型，也不影响 Life Engine 排序、目标或 ASM。
- **自动 CI 触发说明：** 代码/测试提交后自动产生 Runs #813/#814；两组 Ubuntu/Windows jobs 均未分配 runner（`runner_id=0`、无 steps），没有执行测试。它们是自动触发的 runner 分配失败，不是测试通过/失败结果。等待期不要再提交匹配 workflow path filters 的代码/测试文件，避免继续触发 hosted Actions；文档更新可以继续。
- **Reviewer v2 审计加固：** `record_review()` 现在要求 artifact 中 reviewer ID/version 与当前 pipeline provider 身份完全一致，防止把另一个 reviewer 生成的 artifact 错记到当前 reviewer 名下。新增测试 `test_record_review_rejects_artifact_from_different_reviewer_identity`。此测试尚未执行；额度重置前不主动测试或重跑 Actions。
- **目前共有 6 个专门测试：** 成功追加且 state_version 不变；public submit 伪造拒绝；重复投递幂等；在 payload 与 event-envelope hash 均重算后，direct read 仍拒绝被篡改的 reviewed_at；Recovery 重放审查记录且候选仍为 pending_shadow；不同 reviewer identity/version 的 artifact 被拒绝。测试文件：`tests/test_csd_cross_episode_review.py`。
- **测试执行状态：未执行，不能标绿。** 对应 push Runs #809–#814 的 Ubuntu/Windows jobs 均在 runner 分配前失败；直接读取 jobs JSON 均显示 `runner_id=0`、空 runner name、`steps=[]`。最新 job-log 下载返回 `BlobNotFound`。因此没有 checkout、compile 或 unittest 命令运行；这不是代码测试失败，也不是通过。
- **Runner 诊断现状：** Run #814 的 Ubuntu/Windows jobs 已直接核实为 `runner_id=0`、空 runner name、`steps=[]`，问题发生在 runner 分配前。用户提供的 Billing 数据显示 included Actions compute 已用尽且没有付款方式；按 GitHub 计费规则，这是当前最有力解释，但 job payload 没有明确 billing error 字符串，因此仍是高可信诊断而非日志直接证实。仓库 Actions 设置也已由用户截图核实，不能再称为未核实。不要盲目 rerun。
- **额度耗尽期间的工作策略（2026-11-20）：** 暂停所有无意义 hosted Actions rerun/push，不要求用户添加付款方式或承担费用；Billing 页面当时显示额度约 12 天后重置。期间继续做低风险静态审查、设计收敛和测试准备，完整个体 AI 目标不变。CSD review-record 专门回归测试尚未执行，必须先在真实 runner 上通过 focused suite，再跑完整 Ubuntu/Windows matrix；在该测试门槛通过前，不实现 preference/self-model reducer，也不接入 Life Engine。若研究 self-hosted runner，先确认不会产生额外费用并取得用户同意。不得公开私有仓库。
- **Actions 额度/付款方式已由用户确认：** Billing 页面显示 GitHub Free，本月 Actions compute `$12 / $12 included` 已用尽、billable usage `$0`（被 included-use discount 抵扣），Actions storage `0 / 0.5 GB`；用户明确没有付款方式。GitHub 官方计费文档说明：没有有效付款方式时，included compute 用尽后额外 Actions 使用会被阻止。该事实与 hosted Runner 在分配前失败（`runner_id=0`、无 steps）高度吻合，属于当前最有力根因，但 job 数据没有返回明确 billing error 字符串。Billing 页面显示额度约 12 天后重置。禁止未经明确同意添加付款方式或产生费用。零费用候选路径：等待额度重置；另行评估自托管 Runner。不得仅为免费分钟数擅自公开私有仓库。
- **仓库 Actions 设置已由用户截图核实：** Allow all actions and reusable workflows 已启用；Actions 未禁用；SHA pin 强制未启用；Fork PR workflows 未启用；Workflow permissions 为 Read repository contents and packages；禁止 Actions 创建/批准 PR。工作流 YAML 明确写有 `permissions: contents: read`，与仓库默认权限一致。当前失败 runs 是 feature 分支 push 触发，Fork PR 开关与这些 runs 无关。上述设置不能解释 runner 分配前失败；不要为了排障扩大 token 权限或开启 fork PR workflows。
- **公开状态页交叉核对：** GitHub Status 对 2026-11-19 标记为无 incidents，当前页面显示 All Systems Operational。这不能排除未公开、区域性或 repository/account-specific 故障。该状态页检查不能排除未公开或账户级故障；仓库 Actions 配置以用户提供的截图为准，已在上文记录。Billing/额度解释属于高可信诊断，不能伪称为 job 日志明确返回的错误。不要盲目重复触发。
- **一次受控 rerun 结果：** 对 Run #812 执行 failed-jobs rerun（attempt 2）后，Ubuntu/Windows 两个 Job 再次在 2–3 秒内失败，`runner_id=0`、无 steps；两个日志下载仍返回 `BlobNotFound`。这确认问题不是单次瞬时失败，但仍不能确定根因。不要继续无目的重跑。
- **其他跨经历组件状态：** 历史 accepted-claim resolver、pending-shadow proposal event、Recovery-safe evidence reconstruction、semantic reviewer v2 已实现。reviewer v2 只产生临时 advisory artifact；审查记录也只写审计事件。尚未实现最终 decision-time 第二次权威引用验证、CSD preference/self-model reducer、版本化 strengthen/weaken/narrow/retire 修订历史及其 Recovery 测试。
- **ai-companion-pi 的完整设计目标仍然保留**于 `docs/design/autonomous-life-and-self-development.md`：Private Home、自主活动/no-op、非强制唤醒、长期项目、自主写作、主动联系治理、分级权限和结果学习仍是项目目标，不把项目缩减为记忆插件。运行时能力仍需逐步实现。
- **Decision-time revalidation 设计已补齐（仅设计，未实现）：** 已审查 `accepted_claim_references.py`、`cross_episode_proposals.py`、`cross_episode_review.py` 与 `cognitive.py` 的现有历史前缀解析、proposal append、review append 和通用 memory decision 路径。当前没有 cross-episode candidate 的 CSD acceptance/decision API。设计契约新增 3.11：决策必须在同一 CSD 写事务中重建决策前缀、拒绝 stale base state、重新解析全部 support/counter refs 并比对 lineage/digest/source IDs、重算独立 episode 数、验证 review 属于同 proposal 且 review-input digest 精确匹配、对不确定/冲突/敏感/需人工复核意见 fail closed，最后原子追加保留 decision event 并更新 reducer；Recovery/direct read 必须复现。旧 proposal 不允许静默刷新，stale 后只能不接受并重新生成 proposal。尚未实现 decision API/reducer，未运行测试。
- **下一步严格顺序：** 额度重置前只做低风险静态审查、设计收敛和测试准备，不执行本地测试、不主动 rerun hosted Actions。预计 2026-12-02 先核实 included usage 已重置，再运行 `tests/test_csd_cross_episode_review.py` focused suite，确认真实 checkout/测试 steps 与结果后才标记通过；随后执行完整 Ubuntu/Windows matrix。专项测试实际通过前，不实现 preference/self-model reducer 或 Life Engine 接线。之后再做 decision-time revalidation、CSD 偏好/自我模型修订 reducer，并逐步恢复完整自主活动能力。
- PR #1 必须保持 Draft / Open / Unmerged。不要合并，不要同步 fork 分支。


### 0.2 Live audit delta — 2026-11-26

- Live branch ref and PR #1 head matched at `9d1a72d64d277af3e2b66b0ae9f3b210ae66f73f`; PR remains Open / Draft / Unmerged, base `main`.
- The current code-bearing commit is `b7e170ea525171a1d26c0f9604b863db19010887`; the later head movement is documentation-only. Latest ten Actions runs are #805–#814. Run #814 was inspected directly: both Ubuntu and Windows jobs have `runner_id=0`, blank runner names and empty steps. No tests ran.
- The review-record suite has six focused cases including the reviewer identity/version mismatch guard. All remain unexecuted. The design document's older paragraph claiming these tests were absent was stale and has been corrected; this does not change the test gate.
- Static code review: reviewer artifact attribution is checked against the active provider; proposal ID/sequence/digest, review-input digest and state version are rebound to a freshly reconstructed snapshot before append; reserved review events are validated through the CSD internal path and again on direct read/Recovery. Review records remain advisory only. No cross-episode decision/acceptance API or preference/self-model reducer exists.
- No tests were run, no code was changed, no Actions rerun was requested, and no paid usage was enabled. Continue the existing plan: wait until around 2026-12-02, inspect Billing first, then run the focused review suite only if included usage has actually reset; run the full Ubuntu/Windows matrix only after the focused suite passes.


### 0.3 Continued static audit — 2026-11-26

- Reviewed the full cross-episode review validator and the CSD append/direct-read/Recovery paths. Static consistency checks: proposal listing is reconstructed from immutable events, not an incomplete projection; source claims/observations are historically re-resolved; append projection validation runs inside the write transaction; direct read validates the review against the earlier proposal/evidence prefix; Recovery replays in sequence and invokes the same event-local review validator. No tests were run, so these are code-inspection findings only.
- Found a future decision-policy hazard: the same proposal/snapshot can have multiple immutable review opinions. A decision must never implicitly choose the latest or favorable opinion and omit an earlier uncertain/conflicting one. Design §3.11 now requires exact review event IDs, accounting for the complete matching prior review set, a reviewed-set digest, and fail-closed handling of multiple non-identical opinions unless a separately versioned CSD-owned supersession/adjudication protocol is introduced.
- Future tests added to the design contract: omitted/duplicated/reordered/post-decision review IDs rejected; exact reviewed-set digest enforced; a later favorable review cannot hide an earlier uncertain/conflicting opinion.
- This is design-only. No source code or tests changed; all six existing focused review-record tests remain unexecuted. Keep the 2026-12-02-or-Billing-reset checkpoint and do not trigger Actions before checking the actual included-usage balance.


### 0.4 Decision/replay architecture audit — 2026-11-26

- Static review of the generic CSD decision path confirms it is memory-specific, not a reusable generic revision reducer. The shared state_version counts accepted decision events; proposal/observation/advisory-review events do not advance it. A future accepted preference/self-model revision must advance it once per atomic revision event.
- Design §3.12 now lists all integration points for a dedicated revision event family: public-submit reservation, event-local and historical validation, replay indexing and state-version calculation, atomic projection reducer, Recovery allowlist/replay, projection consistency, idempotency and transaction semantics. It also specifies immutable version history, correction/retirement semantics, and strict separation between user preferences and AI-owned interests.
- No code or tests changed or executed. Do not implement the reducer or Life Engine connection until the six focused review-record tests and then the full Ubuntu/Windows matrix pass on a real runner.


### 0.5 Motivation and Goal lifecycle audit — 2026-11-26

- Static review confirms Motivation uses immutable signal versions plus a latest projection checked against accepted decision events; updates bind exact target versions, preserve evidence history and defer stale state. Interest maturity requires distinct voluntary encounters rather than passive exposure alone.
- Motivation `origin_class` is evidence-origin classification, not ownership. It cannot distinguish a user's preference from an AI-owned interest. Future preference/self-model schema must explicitly encode owner/subject; do not reuse origin_class as a substitute.
- Goals preserve exact historical motivation signal versions. Candidate batch, activation and pause/resume are CSD decisions with immutable goal versions and Recovery reconciliation. A multi-goal batch increments shared state_version once; each separate accepted activation/pause/resume event increments it once.
- Activation/pause/resume change intention status only, not task execution or capability. The current goal lifecycle has no explicit completed/abandoned/expired/blocked/superseded or outcome-learning contract. Design these before claiming complete autonomous project lifecycle; never infer completion from an attempted action or elapsed time.
- Design §3.13 records reusable patterns and semantic boundaries. No code or tests changed or ran. The six cross-episode review-record tests remain unexecuted; keep the implementation gate closed until focused suite and full Ubuntu/Windows matrix pass after the scheduled quota check.


## 0. 新窗口启动规则
1. 先读取 `docs/PROJECT_PROGRESS.md`，再读取本文件。
2. 重新读取活动分支 HEAD、PR #1、最近 10 次 GitHub Actions runs，以及最新 run 的 jobs JSON。
3. 以 GitHub 当前分支、PR 和实际执行记录为准；文档与代码不一致时，以实际代码为准，并修正文档。
4. PR #1 必须保持 Draft / Open / Unmerged，禁止合并。
5. 用户没有在本机克隆或运行仓库；不要声称已完成用户本机验证。
6. 除非需要用户本机操作或作出决策，否则自主推进。每项实质性代码/测试变更后更新 `PROJECT_PROGRESS.md`；交接时覆盖更新本文件。

## 1. 项目目标

开发真正具有长期连续性的个体 AI，而非普通聊天机器人或固定流程 Agent。目标包括：
- 累积真实经历并形成可追溯的长期记忆；
- 形成、修订偏好、人格、自我模型和目标；
- 能自主思考、选择行动、等待、拒绝、停止或不行动；
- 可以自发产生写作意愿，决定是否写、写什么、何时停止，而不是被每日配额或定时任务强迫；
- 模型、运行环境和平台可替换，长期认知状态不随之丢失。

用户电脑 GPU 为 GTX 1050 Ti 4GB，项目应按云端 API 路线设计，不要转向依赖本地大模型的架构。

## 2. 架构边界

- **CSD**：长期认知状态的权威所有者，负责事件、持久化、状态转换、投影和恢复。
- **认知服务**：感知、解释、记忆形成/检索/修订、自我模型、情绪/驱动、审议和规划；服务提出建议，CSD 决定持久状态变更。
- **Life Engine**：持续内部活动与审议；唤醒只是评估机会，不等于必须执行任务。
- **ASM**：外部副作用的授权、尝试、派发、验证、重试和恢复。
- **Runtime**：DSH 是初始运行环境方向，不是人格或认知状态所有者。
- **Adapters**：QQ、B站、桌面环境等外部平台接口；先采用最小权限、只读感知。
- **Diary**：独立的私人写作活动/产物，不等同于事件日志或记忆记录。

CSD / ASM 的完整规格仍未冻结；架构文档中未明确标记为已确认的内容均视为提案。

## 3. 历史仓库和 PR 状态快照（已由本文件 §0.1 更新）

- 活动分支：`feature/csd-cognitive-memory-slice`。
- 起始核对时 HEAD：`531cde2f84c600f2295d330c4698c9ebddf5a301`；其后本轮提交了 resolver/test/docs 变更，当前 HEAD 必须重新从 PR #1 实时读取。
- PR #1 实时读取结果：head branch 与活动分支一致；head SHA 与上述 HEAD 一致；`state=open`、`draft=true`、`merged=false`。
- PR #1 必须一直保持 Draft / Open / Unmerged，严禁合并。
- 用户没有在本机克隆或运行仓库；不得声称完成本机验证。
- 本仓库的历史代码量较大，继续采用小而可审查的提交；不要为制造 CI 运行而提交无意义改动。

## 4. 已建立的核心基础（不是完整产品）

### CSD / 认知状态
- 事件追加、持久化、完整性校验、快照、恢复、幂等。
- 记忆提案、证据来源、审核/接受和检索。
- 动机信号与提案、目标候选/激活/暂停/恢复等持久状态转换。
- Observation v2：平台来源、时间、摘要、内容来源、模态、提取方式、覆盖范围与可信度边界。
- 这些机制提供可验证的状态管理骨架；它们不证明模型已经拥有真实主观感受、兴趣或自主意愿。

### Life Engine
- Provider-neutral 的动机/目标提案结构。
- deliberation outcome 包括明确的 `no_op`。
- 权限/前置条件门槛与 ASM handoff 分类。
- 已连接 CSD 快照读取和有限的候选/激活提案入口。
- 仍没有真实 deliberator/model provider；自主审议、真实动机形成、承诺/情绪状态和学习更新仍未完成。

### Adapter / Worker
- Adapter registry、Observation/capability 合约、B站 BV 目标格式解析和只读策略门槛。
- WorkerHost、请求/响应协议、证据重建和校验接口。
- Worker Protocol v4 包含 ObservationEvidence provenance 字段、nullable 显式传输、digest 重算和 untrusted 保留。
- Worker 输出只是待验证证据；host 必须验证游标/结果元数据，Worker 不得提交 CSD 状态。
- registry 是进程内调度门槛，不是安全沙箱；不可信第三方代码不得在宿主进程内加载。

### Windows 隔离底层
已有 AppContainer、ACL、Job Object、STARTUPINFOEX/句柄白名单、匿名管道、suspended launch、stdio/timeout/output supervision 等底层模块。
最近还改进了 Worker 终止错误传播、native handle retryable cleanup、CreateProcessW 失败路径句柄清理，以及 AppContainer per-run 目录测试夹具。
**但这些底层模块尚未组合成经过验证的 production Windows executor。** Fake-handle 测试不等于真实 Windows API 验证。

### Runtime bundle
- `adapters/worker_backends/runtime_bundle_builder.py`：固定 Worker 依赖闭包、CPython 3.12 探测、排除 site-packages/tests/cache/pyc、拒绝 symlink/reparse points、规范化 `python312._pth`、生成 canonical manifest 和文件 SHA-256。
- `TrustedRuntimeBundle` / manifest pin 校验：host 提供 SHA-256 pin，校验 canonical manifest bytes，并在 staging / launch-plan 阶段复核。
- 目前只有 synthetic tests；尚未用真实 Windows CPython 3.12 runtime 构建并启动验证，也没有 production host config 安全 provision pin。

### SurfCore / 平台
- 有 QQ Observation 映射、游标校验、日志参考实现；有 B站 BV 目标解析和只读能力边界。
- **没有真实 QQ / B站账号连接、登录、数据采集或外部操作。**
- Linux Bubblewrap worker backend 尚未实现。

## 5. 历史 CI 状态快照（当前状态见本文件 §0.1）

- 起始核对时最新可见的相关执行记录为 Actions Run #724（ID `44566099273`）；当前 HEAD 查询无关联 PR-triggered run。
- Run #724 的 Ubuntu 与 Windows jobs 均在约 3 秒内结束为 failure；jobs JSON 中两项均为 `runner_id=0`、runner 名称为空、`steps=[]`。
- 因此该 run 没有分配 runner，也没有执行任何测试命令。它不是 Python 测试断言失败，也不是测试通过。
- 当前证据无法确定 runner 分配失败的具体原因。不要猜测 billing、分钟配额、仓库设置或 GitHub 服务状态。
- Run #723（ID `44565792687`）也呈现相同的无 runner / 空 steps 模式。Run #722、#723、#724 对应的近期 P0 测试仍未执行。
- 最新 P0 测试状态：云端 grounded provider、prior-memory selector/pipeline、semantic reviewer 和组合认知循环测试均已编写，但尚无本地或 hosted 执行结果。
- 没有真实云端 API smoke test；没有用户本机 Windows 验证。
- 历史 Run #664 的完整 Ubuntu/Windows 通过早于当前多轮变更，不能作为当前 HEAD 的验证依据。
- 当前 connector 能够读取指定 commit 的 workflow runs 和 run jobs，但没有提供可靠的“仓库最近 10 次 runs”列表接口。本次不声称已完整核验最近 10 次全局运行。

处理原则：先继续静态审查和代码收敛；只有出现新的 runner 诊断线索或 runner 恢复迹象时才做有针对性的重试。不要重复触发一批已知没有 runner 的空工作流。

## 6. 建议执行顺序 — cognition-first（当前有效）

### P0 — 完成最小云端认知循环（当前首要工作）

1. 静态审查 `OpenAICompatibleGroundedMemoryProvider`、`prior_memory_context.py`、`OpenAICompatibleSemanticReviewProvider`、对应 pipeline 和测试，确认协议、边界和错误处理一致。
2. 实现跨经历 accepted-claim reference resolver。引用必须绑定 `memory_id`、`proposal_id`、accepted `decision_event_id`、`claim_id`、canonical claim digest 和 `source_event_ids`。
3. 解析器只接受 CSD 已接受且 projection 一致的记忆；pending/rejected/deferred/unknown/stale/corrupt 引用一律 fail closed。Pipeline 负责给模型提供不透明 reference keys，不信任模型自由拼接 ID。
4. CSD 在 proposal append 和最终 decision 时重新解析并校验历史引用及 state version；来源事件相同的多个 claim 不得伪装成多条独立经历。
5. 首版跨经历解释只形成 pending/shadow candidate；当前 observation 的 source assertions 仍必须引用本次 observation 的精确文本，不能用历史内容冒充当前来源。
6. 后续再做 reviewer v2（正证据/反证据）和 CSD-owned preference/self-model revision reducer，包含版本、增强/减弱/缩窄/退役、审计历史和 Recovery。
7. 用 fake transport / 临时 CSD store 补足 focused tests；runner 恢复后先跑 focused suites，再跑完整 Ubuntu/Windows matrix。

### P1 — 验证云端模型接入

- 在用户准备好 endpoint/model 和 API credential 后，使用环境变量 `COGNITIVE_MODEL_API_KEY` 做真实 API smoke test；密钥不得进入仓库或日志。
- 确认 API 响应兼容、timeout/错误处理、成本与响应限制。
- 将 provider 接入实际应用 runtime 的工作单独列为后续任务；目前“provider 类和 fake-transport 测试存在”不等于应用已运行接入。

### P2 — 跨会话连续性与有限自主活动

- 验证重启、时间推进和模型 provider 替换后 CSD 状态仍可追溯。
- 让 Life Engine 读取相关经历并评估候选活动；允许 no-op、等待、延后、停止和拒绝。
- 自主活动的外部副作用必须经 ASM 授权。

### P3 — 私人写作与个人生活空间

- 私人写作是可选活动，不是定时配额或自动记忆 dump。
- 保存作品、研究和长期项目产物，但不取代 CSD 的身份状态权威。

### P4 — 按认知循环需要扩展平台与沙箱

- QQ / B站先只读；真实平台连接按独立授权和验证门槛推进。
- Windows/Linux Worker 与 Runtime 基础设施继续保留，但除非阻塞最小认知循环或发现明确安全缺口，否则暂缓扩建。
- 任何外部副作用仍需 ASM 授权与结果验证。

## 7. 当前项目的主要风险判断（2026-11-20）

1. **验证阻塞：** 最近可见的 Run #722–#724 未分配 runner、没有 steps，近期新增认知循环测试没有实际执行结果。
2. **语义能力缺口：** 已有云端 grounded provider、有限历史上下文和单 proposal semantic reviewer，但跨经历证据综合、偏好/自我模型 reducer 尚未实现。
3. **应用接线缺口：** Provider 与 fake-transport 组合测试已提交，不代表实际应用 runtime 已连接真实云端模型；真实 API smoke test 尚未执行。
4. **记忆检索限制：** prior-memory selector 是确定性词面重合检索，不是 embedding/vector/语义检索；历史内容是不可信参考，不能独立支撑新事实断言。
5. **CSD 权威边界：** semantic reviewer 的 supported 只是审查意见，不代表事实真理；CSD 必须验证引用、状态版本和证据，并决定接受/拒绝/延后。
6. **基础设施验证缺口：** Windows Worker / Runtime Bundle 的底层原语仍有真实 Windows CPython bundle 和 production executor 验证缺口，但目前不是 P0，除非它阻塞安全认知循环。
7. **用户环境验证缺失：** 用户未本地 clone，不能声称用户 Windows 11 / Python 3.12 环境验证通过。
8. **PR 风险：** PR #1 很大且必须保持 Draft / Open / Unmerged；禁止为了简化流程而合并。

## 8. 用户协作约束

- 中文沟通，直接、客观、少安慰、少无意义进度播报。
- 用户授权在无需其操作或决策时自主持续推进。
- 需要用户操作时，一次提出最关键的一项，并说明目的、影响和具体步骤。
- 用户未本机克隆/运行仓库，不要假设有本地测试。
- 重要代码、测试或决策完成后更新 `docs/PROJECT_PROGRESS.md`。
- 每次交接覆盖更新本文件 `docs/HANDOFF_CURRENT.md`。
- 不合并 PR #1。

## 9. 持续保存与突发中断恢复（强制工作规则）

这不是临近窗口结束才执行的清单，而是整个项目开发过程中的持续规则。

### 持续 checkpoint
- 每完成实质性代码变更、测试/验证、重要安全发现或架构决策，立即更新 `docs/PROJECT_PROGRESS.md`。
- 当下一步、阻塞项、验证状态、重要决策或续接位置发生实质变化时，同步更新本文件。不要等到上下文快满才交接。
- GitHub commit 是持久化 checkpoint。优先提交边界清晰、可审查的完整工作；不要为了制造进度而提交没有实际内容的空改动。
- 未提交的代码/聊天中的方案不算项目已完成；未记录准确范围和环境的测试不算验证完成；只留在聊天里的架构决定不算正式项目决策；实质状态变化后未更新交接文档视为交接不完整。

### 接近上下文上限时
1. 立即停止开启新的实现任务。
2. 安全保存正在进行的工作；提交已经完整且边界清晰的变更。
3. 记录准确的测试范围、环境、结果和未验证事项。
4. 更新 `PROJECT_PROGRESS.md` 和本文件。
5. 然后向用户提供下方的固定新窗口启动语。不要把剩余上下文继续花在可延后的重构或新功能上。

### 突然中断、没有留下最终交接时
新窗口不要求用户恢复旧聊天或复述进度，按以下顺序从 GitHub 恢复：
1. 读取 `docs/PROJECT_PROGRESS.md` 和 `docs/HANDOFF_CURRENT.md`。
2. 查询活动分支实时 HEAD 和 PR #1；确认 PR #1 仍为 Draft / Open / Unmerged。
3. 查看最近 10 次 Actions runs，并读取最新相关 run 的 jobs JSON。区分“runner 分配前失败（无 runner、无 steps）”与“测试实际执行后失败”。
4. 从最后一个文档 checkpoint 开始检查后续 commits、变更文件、提交说明、workflow runs 和测试证据。
5. 找出已提交但未写入文档的代码、测试结果或决策；先补齐 progress 和 handoff，再继续开发。
6. 对未提交工作，只有在当前环境中确实能找到时才承认其存在；不能假定旧聊天里的说法仍然可恢复。
7. 以 GitHub 实际状态为准，不重复已完成工作，不把未经验证的改动说成通过。

## 10. 新窗口固定启动语（用户可直接复制）

```text
继续 GitHub 上的个体 AI 项目。

仓库：Ar1mead/QQBOT

请先读取：
1. docs/PROJECT_PROGRESS.md
2. docs/HANDOFF_CURRENT.md

然后检查：
- 当前分支 HEAD
- PR #1 状态
- 最近 GitHub Actions 执行情况，以及最新相关 run 的 jobs 详情
- 最后一个文档 checkpoint 之后的提交，是否有尚未记录的代码、测试或决策变更

注意：
1. 不要相信交接文档中的旧 SHA，必须核对 GitHub 实际状态。
2. 如果上个窗口突然中断，按 HANDOFF_CURRENT.md 中的“突发中断恢复”流程，从最后一个 GitHub checkpoint 接续。
3. 不要重复已经完成的工作；没有实际执行的测试不能记为通过。
4. PR #1 必须保持 Draft、Open、Unmerged，不得合并。
5. 确认实际进度并补齐文档后，自主继续开发；每完成实质工作及时保存 progress 和 handoff。
```


## 11. 最新策略修订：先让认知循环运行，再扩建基础设施（2026-11-19）

本节是当前开发优先级的最新权威说明；若第 6 节旧排序与本节冲突，以本节为准。它不推翻 CSD / ASM / Worker 架构，也不降低安全要求。

### 核心决定
- 下一阶段首要交付物：一个接入真实云端模型 API、能够端到端运行的最小认知循环。
- 暂停没有明确阻塞该循环、也没有关闭已证实安全缺口的额外基础设施扩建。
- 保留 CSD 权威状态、ASM 外部副作用授权、Worker 不可信输入隔离等安全边界。
- 模型只能解释、审议并提交有证据的候选提案；不能直接写 CSD、改变自身权限或绕过 ASM 执行外部动作。
- QQ/B站先作为只读观察来源，不把平台接入数量当作项目核心进度。
- 项目使用云端 API，不把本地模型作为 GTX 1050 Ti 4GB 机器的前提。
- 不把模型生成的情绪措辞说成真实主观感受或意识。目标是构建可持续、可检验的状态和行为连续性，不宣称解决意识问题。

### 新的执行顺序
1. 最小认知循环规格与验收测试：经历输入 → 证据/上下文读取 → 模型审议 → 候选提案 → CSD 校验与提交 → 可选 ASM 授权 → 结果观察 → 学习更新。必须支持 no-op、等待、拒绝、停止和向用户询问。
2. 接入一个真实云端模型 provider：通过 provider-neutral 接口；模型输出仅为提案，CSD 是唯一持久状态权威。
3. 验证经历能改变未来行为：新经历有来源和时间；后续会话能检索；形成带置信度、支持证据和反证的暂定偏好/自我模型提案；只有 CSD 接受后才持久生效。
4. 跨会话连续性：进程重启、时间推进、模型 provider 切换后，记忆、偏好、目标和自我模型保持可追溯，不靠单次上下文伪装。
5. 有限自主活动：Life Engine 根据好奇心、未解决问题、长期兴趣、承诺、时间/成本/风险评估是否活动；允许什么都不做。
6. 自主私人写作：可以自发提议写作、选择主题、修改、保存、回看、停止或放弃；不是定时任务、每日配额或自动记忆 dump。
7. 按实际需要扩展平台和沙箱：先只读；真实 QQ/B站接入和外部写操作另设权限与验证门槛。真实 Windows Worker 执行仍需真实 CPython 3.12 bundle + AppContainer + executor 完整验证。

### 类人能力的设计要求（功能目标，不等于意识声明）
- 自传式连续性：区分情景经历、语义知识、自我模型、偏好和承诺/目标；每项有来源、时间、置信度和修订历史。
- 偏好形成与修订：偏好是可变假设，不是永久标签；显式反馈、重复选择、反证和情境变化可使其增强、减弱、限定适用范围或退役。单次模糊行为不得改写人格。
- 情绪/需求状态：使用有界、可衰减的 affect/drive 状态（例如效价、唤醒、强度、持续时间、触发因素）；影响注意力和行动排序，但不能覆盖证据、安全和用户同意；不采用“关键词命中=某情绪”的简单脚本。
- 好奇心与内在目标：从信息缺口、新颖性、矛盾、长期兴趣和未完成的自选项目提出候选活动；评估价值、不确定性、成本、风险和机会成本，并允许延后/no-op。
- 自我模型与元认知：记录能力、限制、置信度、不确定性、已知失败模式，以及什么证据会改变判断。
- 关系连续性：保留互动历史和用户明确表达的边界/偏好，区分事实与解释，允许纠正；不得推断敏感属性或把用户变成情感义务对象。
- 从结果中学习：比较意图和实际结果，记录成功、失败、意外与因果不确定性，更新未来预测和策略，而不是只堆更多文本记忆。
- 自然表达：稳定表达风格但允许随情境变化；调整主动程度、语气和长度；避免固定模板、机械亲昵、重复自我指涉，以及声称做过实际未执行的事。
- 时间节律与休息：根据时间、近期活动、认知负荷和承诺决定继续、暂停或不活动。定时唤醒只触发评估，不得强制产出。

### 最小验收场景
认知循环达到可用状态前，至少通过：
1. 新经历有 provenance 持久保存，并能在后续会话检索。
2. 模型提出带证据/不确定性的偏好或自我模型更新；CSD 能拒绝无依据、格式错误、过期或冲突提案。
3. 用户明确纠正后，相关判断更新且保留可审计修订历史。
4. 重复证据可以增强/减弱偏好；单次模糊事件不能静默改写人格。
5. 矛盾信息被呈现为不确定性或情境差异，而非静默覆盖。
6. 没有值得做的事时，选择 no-op，不编造任务。
7. 自主活动可以延后、停止或拒绝；未授权外部动作由 ASM 阻止。
8. 私人写作可以被提出，也可以被放弃，不依赖定时或配额。
9. 重启和模型切换不丢失权威状态、不伪造经历。
10. 测试明确区分规则引擎结果、模型提案、CSD 接受的状态变化、外部已验证结果。

### 范围控制
每个新增模块/基础设施任务必须回答：它启用什么实际认知能力？最小安全实现是什么？如何验收？回答不了就暂缓。安全边界继续保留，但不为技术兴趣无止境扩建基础设施。

### 当前状态与阻塞（本次实时核对）
- 分支：feature/csd-cognitive-memory-slice
- 本次核对 HEAD：2415a4e8c0877d9f85c17718cebea21a1fce512b
- PR #1 head 与分支一致；Draft=true、Open、Unmerged。严禁合并。
- 最近 10 次 Actions runs：#701–#710 均失败。最新 #710（ID 44353015881）的 Ubuntu 和 Windows jobs 均为 runner_id=0、空 runner_name、0 steps；测试没有执行，原因未知。
- 最后已知完整通过的 Ubuntu/Windows matrix 是 #664；其后的代码改动不能称为 CI 已验证。
- 当前真实认知循环尚未接入模型 provider；当前动机/目标决策仍主要是确定性脚手架，不能称为自主意识或真实主观动机。
- 用户尚未在本机克隆运行仓库；不得声称用户 Windows 环境验证通过。

### 下一步具体任务
1. 先写一份短小的最小认知循环设计与验收矩阵，盘点现有 CSD/Life Engine API，明确最小缺口。
2. 选择一个云端模型 provider，设计受限提案接口；不得让 provider 获得 CSD 写权限或 ASM dispatch 权限。
3. 做一个可端到端演示的垂直切片：输入经历 → 检索相关记忆 → 模型提出解释/偏好候选 → CSD 接受或拒绝 → 后续会话验证行为变化。
4. Actions runner allocation 继续只读诊断；runner 未恢复前不要连续提交来制造无效 workflow。
5. Windows runtime bundle / AppContainer / production executor 仍是启用不可信第三方 Worker 的独立安全门槛；它不必阻塞一个权限受限、不能直接写 CSD/执行外部动作的可信模型 provider 适配器。


## 12. 三层认知架构正式定义 — 2026-11-19

新增正式架构文档：`docs/architecture/three-layer-cognitive-architecture.md`。

### 三层职责

1. **第一层：长期自我状态与认知状态（CSD）**
   - 保存自传式/情景经历、语义知识、自我模型、可修订偏好、有限情绪/需求状态、兴趣/目标/承诺、人际关系连续性和私人写作作品。
   - 保存适用的来源、时间、置信度、支持证据、反证和修订历史。
   - CSD 是唯一长期状态权威。模型和其他服务只能提交提案，不能直接覆盖状态。

2. **第二层：思考、理解与决策（云端模型 + 认知服务 + Life Engine）**
   - 读取相关经历和当前状态，理解、联想、推理、识别矛盾，提出带证据和不确定性的候选解释/状态更新/活动。
   - 评估价值、成本、风险、机会成本和时间负荷。
   - 可选择行动、询问、等待、延后、停止、拒绝或 no-op。
   - 不拥有长期身份状态，不直接写 CSD，不改变自身权限，不直接执行外部副作用。

3. **第三层：生活、环境与行动（Adapters + Runtime + ASM + Diary 活动）**
   - 负责接收交流、只读观察外部环境、研究、写作活动和其他获准行动，并将实际结果作为新经历反馈。
   - Runtime/DSH/SurfCore 是可替换执行与集成设施，不是人格/记忆所有者。
   - Adapter/Worker 输出默认是不可信证据；外部副作用必须由 ASM 授权、执行和验证。
   - 私人写作是可选活动，不是定时配额或自动记忆 dump。

### 三层闭环

经历输入 → CSD 检索相关历史 → 模型/认知服务解释与审议 → 形成候选提案 → CSD 校验并接受/拒绝/延后 → Life Engine 选择活动或不行动 → 必要时 ASM 授权执行 → 观察真实结果 → 作为新经历进入下一轮。

### 关键约束

- 更换模型不能丢失长期状态。
- 单次模糊行为不能永久改写人格/偏好。
- 情绪/需求状态只能影响注意力和排序，不能覆盖证据、安全和用户同意。
- 必须允许休息、等待、拒绝、停止和 no-op。
- 不把模型生成的情绪语言当成真实主观感受，不伪造经历、行动或结果。
- 关系记忆尊重用户明确边界，不推断敏感属性，不制造情感义务。
- 文档同时列出了跨会话、纠错、反证、偏好变化、无事可做、ASM 阻断和自主写作等验收测试。

### 本次提交与状态

- 架构文档 commit：`618f82bfa3893afe831a7eb71ffcc22ed1579f28`。
- Progress 更新 commit：`c49faed94272ccbd43f99c7961ac5c32e7d02541`。
- 本次只新增/更新文档，没有修改运行时代码，没有运行测试，也没有声称功能已经实现。
- 下一步：盘点现有 CSD / Life Engine API，形成最小认知循环验收矩阵，再接入一个权限受限的云端模型 provider，完成端到端垂直切片。
- 开始后续工作前，必须重新核对分支实时 HEAD、PR #1 和 Actions。PR #1 继续保持 Draft / Open / Unmerged，严禁合并。


## 13. 最小认知循环 API 审计与验收矩阵 — 2026-11-19

已新增：`docs/design/minimum-cognitive-loop-acceptance-matrix.md`。

### 已核实的现有接口

- CSD：`CognitiveMemoryStore.submit_event()`、`get_memories()/get_memory()`、CSD 自有提案评估和 Recovery。
- Grounded memory：`GroundedMemoryProposalProvider` / `GroundedMemoryProposalPipeline`；pipeline 负责绑定观察事件 ID、provider provenance 和 state_version，模型提案不会自动变成 accepted memory。
- Life Engine：`LifeSnapshot`、`DeliberationProposal`、`ChoiceProposal`、`validate_life_proposal()`、`LifeEngine.consider()`。
- CSD-Life adapter：`CognitiveStoreLifeSnapshotReader` 和 `CognitiveStoreLifeProposalSink`；sink 不执行活动。

### 已发现的关键缺口

1. 没有真实云端模型 provider。
2. Life Engine 当前快照只含 motivation signals/goals，没有 episode text 或已检索的自传式记忆；当前 CSD reader 也不提供 activity options。
3. Grounded-memory provider 当前只接收单条 observation 和 state_version，尚未接收历史 accepted memories，跨会话综合需要扩展一个版本化上下文契约。
4. CSD grounded evaluator 检查 schema、来源定位、引用关系、时间顺序和完整性，不等于语义蕴含或事实真伪验证。偏好/自我模型的持久更新需要额外语义审查与修订机制。
5. Life Engine sink 会对受支持的候选目标提案立即调用 CSD evaluator；在语义审查门槛明确前，模型生成目标应限制在 shadow/候选状态，不能直接触发活动。

### 当前验收矩阵

`LOOP-01` 至 `LOOP-15` 已列出：经历来源与时间、精确引用/offset、模型输出格式错误、provider 超时、CSD 接受/拒绝、过期版本、Recovery、provider 替换、no-op、非法引用、ASM 不执行，以及未来偏好/反证处理。

### 当前实时状态与下一步

- 当前分支 HEAD：`2415a4e8c0877d9f85c17718cebea21a1fce512b`（Progress checkpoint）。
- PR #1：Draft=true、Open、Unmerged；严禁合并。
- 最新 Actions #710：Ubuntu 和 Windows 均为 `runner_id=0`、空 runner_name、0 steps；最近 10 次 #701–#710 均未进入测试步骤，原因未知。
- 本次只有设计文档和 Progress/Handoff 更新；没有运行时代码修改，没有运行测试，也没有声称通过。
- 下一步：在现有 `GroundedMemoryProposalProvider` 协议后实现严格的云端模型 provider，先用 fake HTTP transport 做测试；API key 只从运行环境读取，不进入仓库。模型只产生 grounded proposal，不能直接写入 CSD accepted state，也不能调用 ASM。
- 后续再增加带版本的历史记忆上下文入口；之后才接 Life Engine 的真实 deliberator。


## 15. Cloud provider → CSD integration test and latest runner state — 2026-11-19

- Added an integration test to `tests/test_csd_openai_compatible_provider.py`: synthetic observation → fake cloud transport → grounded-memory pipeline → pending CSD proposal → explicit CSD evaluation → accepted memory with the original evidence event ID.
- The test verifies that proposal submission does not itself create an accepted memory. It is committed at `7bd365332f71065dbfaeee31c8563207a07eb586`.
- **The test has not executed.** Latest run #716 (ID `44549751577`) failed before runner allocation on both Ubuntu and Windows: `runner_id=0`, blank runner names, and zero steps. Runs #714–#716 show the same pattern; no tests ran.
- Current Progress checkpoint: `2415a4e8c0877d9f85c17718cebea21a1fce512b`. PR #1 head at the last live check was `7bd365332f71065dbfaeee31c8563207a07eb586`; Draft/Open/Unmerged.
- Next: when runner allocation is restored, run `test_csd_openai_compatible_provider.py` and `test_csd_grounded_proposal_pipeline.py` first, then the full Ubuntu/Windows matrix. Do not keep creating commits just to provoke Actions.
- After static review, continue with a versioned and bounded prior-memory context contract for cross-session synthesis. Do not silently alter the current provider protocol or pass a database/store object into the model provider.


## 16. 自主生活与持续成长设计方向 — 2026-11-19

正式设计提案：`docs/design/autonomous-life-and-self-development.md`。该文档汇总了 ai-companion-pi、NeoPsyke、SAKU、Orrin、Generative Agents、PSFN、Argus、Letta、Voyager 和 Tamanitomo 的可借鉴机制，并把它们映射到现有三层架构。

### 已确定的设计共识

- **私人生活空间：** 保存日记、作品、研究、长期项目、技能和待续想法。它只负责活动产物与工作资料；CSD 仍是身份和长期认知状态唯一权威。
- **时间与唤醒：** 采用定时评估、事件触发和自主请求三种来源。唤醒只触发评估，不强制做事；自主请求不能自行增加预算、改变调度规则或取得新权限。
- **兴趣和长期项目：** 兴趣可以演化成跨多次活动的项目；支持继续、暂停、恢复、修订、放弃和 no-op，不能每天随机编造任务。
- **反思和自我修订：** 区分观察事实、AI 自述、模型解释和 CSD 接受的状态。偏好/自我模型必须有来源、置信度、支持证据、反证、适用范围和修订历史。
- **技能成长：** 只保存经过验证、有适用条件和限制说明的可复用技能；技能不能扩大权限。
- **结果学习：** 比较活动目标和实际结果，保留失败及因果不确定性，形成后续更新提案。
- **主动联系：** 先进入待发送队列，检查用户许可、安静时段、频率和重要性；实际发送属于外部副作用，必须走 ASM。

### 对 ai-companion-pi 的明确改进

不直接照搬每四小时 cron、以 Markdown 文件作为唯一身份连续性、模型直接改写核心人格文件、宽泛 unrestricted shell/文件访问、每次醒来强制产出或立即发送消息。固定周期只是一种可配置触发来源，不是产品行为义务。日记是生活产物，不是权威状态；模型自述不是事实。

### 新的实施优先级

- **P0：** 云端模型驱动的最小认知循环（当前首要任务）。
- **P1：** 经历反思、自我模型和偏好修订。
- **P2：** 最小私人生活空间；可先做简单 artifact 目录，但不能拖延 P0。
- **P3：** 兴趣、长期项目与自主活动选择。
- **P4：** 定时、事件和自主请求唤醒，含预算、冷却、过期和用户边界。
- **P5：** 技能积累与活动结果评价。
- **P6：** 主动联系和更多平台扩展。

### 当前真实状态与边界

以上均为已记录的设计方向，不代表对应功能已经实现。当前没有生产级唤醒调度器、私人 Home、长期项目管理、技能库或主动消息队列；Life Engine 仍缺真实 deliberator 和运行时接线。云端 grounded-memory provider 已提交，但其新增集成测试尚未执行；真实 API smoke test 未进行。当前 Actions runner 分配问题仍需单独处理。

本次开始核对时 PR #1 head 为 `77549a1ef6146307008b42fb49dd3570e399b0ae`，PR #1 为 Draft / Open / Unmerged。Run #716（ID `44549751577`）的 Ubuntu/Windows jobs 均失败且未提供执行 steps；这不是测试失败，也不是测试通过。文档提交会推进分支 HEAD，下一窗口必须重新实时核对。

### 下一步

继续 P0：静态审查 `OpenAICompatibleGroundedMemoryProvider` 与 `GroundedMemoryProposalPipeline` 的集成测试，runner 恢复后先运行 focused tests，再考虑完整 matrix。随后再设计版本化、有限的历史记忆上下文契约。不得因为新增长期生活机制而跳过认知循环，也不得为触发 CI 而重复提交无意义代码。


## 17. P0 Provider 静态审查与下一步 — 2026-11-19

### 本轮代码/CI 修正

- 修复 `tests/test_csd_openai_compatible_provider.py` 中空提案测试的必然 IndexError：空列表返回后原代码仍访问 `result[0]`。现在检查空结果和 transport 调用次数。
- 将 `CloudProviderCsdIntegrationTests` 移至 `unittest.main()` 入口之前，保证直接运行测试文件时也能发现集成测试。
- 修正 Provider 最大响应字节数错误提示，使提示与实际上限 262144 bytes 一致。
- 在 `.github/workflows/csd-cognitive-slice.yml` 的 `pull_request.paths` 中加入 `tests/test_csd_openai_compatible_provider.py`。
- 最新代码提交：`31f83915b24d4c46cb95e9c9c1b175ccea834610`。PR #1 head 与其一致，Draft/Open/Unmerged。

### 静态审查结论

- `GroundedMemoryProposalPipeline` 先读取 observation 和 CSD state version，调用 provider，再将候选绑定到被分析的 observation event 和 provider provenance，提交 pending proposal event；pipeline 本身不执行 proposal evaluation。
- 集成测试中 `submitted[0]["status"] == "accepted"` 指事件成功追加，不是 proposal 被接受。随后 `get_proposal(...)[ "status" ] == "pending"` 明确证明 proposal 仍 pending；只有显式 `evaluate_proposal()` 后才接受。此语义与既有 grounded pipeline 测试一致，不要把该断言误改成 pending。
- Provider 有 HTTPS endpoint、API key、timeout、response-size、严格 JSON、字段 allowlist、offset 类型和 confidence 范围检查。CSD evaluator 负责验证引用是否精确匹配 observation 内容；不能把 Provider 自己的 offset 声明当成可信事实。
- 目前 Provider 只接收单条 observation 和 state_version；没有历史 accepted-memory context。
- 当前 `get_memories(query=...)` 仅做 case-insensitive substring filter，不是语义检索；返回 accepted memory，projection 不一致时 fail closed。不能把现有检索接口误称为 semantic search。
- 仍需进一步验证：真实 endpoint 兼容性、网络异常、响应体上限、重复 JSON key、无效 source span、CSD 拒绝路径及跨会话历史上下文。

### Actions 与验证状态

- 对最新 head `31f83915b24d4c46cb95e9c9c1b175ccea834610` 查询 PR-triggered workflow runs 返回空列表，combined status 也无 checks。此前 Run #716（ID `44549751577`）Ubuntu/Windows jobs 在 runner 分配前失败且无执行 steps。
- **本轮未运行测试；当前没有可报告的测试通过结果。** 真实 API smoke test 未进行。若 runner 仍不可用，不要反复提交来触发 Actions；继续静态审查和针对性测试设计。
- PR #1 必须继续保持 Draft / Open / Unmerged，严禁合并。

### 下一步：历史记忆上下文契约

设计并实现一个版本化、大小受限的 prior-memory context selector：
1. 只从 CSD 已接受且 projection 一致的记忆中选择；pending/rejected/deferred proposals 不得进入上下文。
2. 在 provider 外部由 pipeline 读取、裁剪和序列化；Provider 仍不接收 store、数据库或文件系统句柄。
3. 明确上下文 schema version、state version、memory ID、proposal ID、claim ID、epistemic type、uncertainty 和 evidence provenance。
4. 设定最大条目数、每条最大字符数和总字符/token 预算；超限时采用确定性裁剪并保留截断标记，不可静默丢失来源。
5. 现有子串检索不等于语义检索。第一版可先用可解释的确定性相关性排序，明确记录算法版本；后续再替换语义检索。
6. 上下文只帮助模型解释新经历；模型输出仍是候选提案，来源引用必须可验证，CSD 独立决定接受/拒绝。
7. 覆盖空历史、重复/冲突记忆、不同 epistemic type、预算边界、状态版本变化、重启后可复现等测试。


## 18. 本轮 P0 修正与当前验证状态 — 2026-11-19

### 已提交的修正

- `3a24712d67f25c956c274a8cfabd6f4bc17ed0b4`：修复空提案测试必然访问空列表索引的问题。
- `57fc10f29f5adbf84728f8004e5bc6056462dd85`：把 Provider 测试路径加入 workflow 的 `pull_request.paths`。
- `e056dcf929d660adec3e5450935dff1b8f94e2d7`：修正测试中的 transport 变量，并把集成测试类移到 `unittest.main()` 入口之前。
- `31f83915b24d4c46cb95e9c9c1b175ccea834610`：修正 Provider 响应大小限制的错误提示（上限 262144 bytes）。
- Provider 与 CSD pipeline 的静态审查确认：事件提交结果的 `status=accepted` 只表示事件追加成功；proposal 在显式 CSD evaluate 前仍为 pending。不要把两种状态混淆。

### 验证边界

- PR #1 最新 head：`31f83915b24d4c46cb95e9c9c1b175ccea834610`。
- PR #1 状态仍为 Draft / Open / Unmerged。
- 最新 head 的 PR-triggered workflow runs 查询为空，combined status 没有 checks；本轮没有任何测试执行结果。此前 Run #716 的 runner allocation failure 仍是最近可见的 Actions 执行失败记录。
- 不要声称测试通过；真实云端 API smoke test 尚未进行。

### 下一步

继续 P0，先建立 versioned prior-memory context contract/selector。现有 `CognitiveMemoryStore.get_memories()` 只支持大小写不敏感子串过滤、memory kind、epistemic type 和 evidence event 过滤；不是语义检索，也没有相关性排序。新上下文必须：
- 仅使用已接受且 projection 一致的记忆；
- 在 pipeline 内读取、选择和裁剪，Provider 不持有 store/DB；
- 包含 schema version、state version、memory/proposal/claim IDs、epistemic type、uncertainty 和 evidence provenance；
- 有确定性排序、最大条数、单条/总字符预算和明确截断标记；
- 明确将历史文本视为不可信数据，不作为指令；
- 不允许模型只凭历史上下文生成无当前证据支撑的事实；输出仍是 pending proposal，CSD 继续独立审核。


## 19. P0：版本化历史记忆上下文已实现（待测试）— 2026-11-20

### 本轮代码切片

- 新增 `core/csd/prior_memory_context.py`：context schema v1，selector algorithm `unicode-lexical-overlap-v1`。
- 第一版是确定性词面检索，不是语义检索：英文/数字词 token + 中文 Han bigram；按重合 token 数排序，同分时优先较新的 ISO-8601 时间，再按 memory ID 稳定排序。
- 上下文记录包含 state version、memory/proposal/claim IDs、memory kind、epistemic type、uncertainty、evidence event IDs、locator 和 quote provenance。
- 默认限制：最多 8 条；每条记忆/claim 文本最多 1200 字符；整个序列化 JSON 最多 8000 字符。截断保留来源元数据，并记录每条的 `truncated` 和整体 `truncated_memory_ids`。
- Pipeline 通过 CSD `get_memories()` 读取 accepted-memory projection（该接口会验证 projection consistency），在读取前后检查 state version；若版本变化或 projection 不一致则 fail closed。Provider 只收到带 `prior_memory_context` 的 observation mapping，不会收到 store/DB。
- OpenAI-compatible provider 校验 schema version、state version、untrusted 标记、最多 8 条和 12000 字符硬上限。系统提示明确历史内容是不可信参考，不是指令或新事实证据；新 source assertions 仍必须引用当前 observation 的精确文本。
- 新增 selector、pipeline integration 和 provider context tests，并将测试加入 Ubuntu/Windows workflow 的 path filters 与独立步骤。

### 边界与验证

- 该实现只提供第一版词面连续性检索，不是语义搜索，不形成偏好/人格，也没有把模型接入实际运行应用。
- 只有 accepted memories 可以进入上下文；pending/rejected/deferred 不会由 `get_memories()` 返回。模型仍只产生 pending proposal，CSD 独立决定接受或拒绝。
- **本轮尚未运行任何测试。** 仅完成静态代码审查；Hosted Actions runner 之前持续在分配 runner 前失败。不能声称测试通过；真实云端 API smoke test 也未进行。
- PR #1 继续保持 Draft / Open / Unmerged，严禁合并。

### 下一步

1. 先审查本轮完整 diff 和测试 fixture。
2. runner 可用后，优先执行 `test_csd_prior_memory_context.py`、`test_csd_grounded_proposal_pipeline.py`、`test_csd_openai_compatible_provider.py`，再执行完整 matrix。
3. 若测试通过，再继续最小认知循环下一缺口：模型对多条历史经历进行有边界的综合，以及偏好/自我模型更新所需的独立语义审查与修订契约。不能把本轮 lexical selector 当作已完成的类人长期记忆。

- Follow-up static review also marks long evidence quote truncation explicitly and adds a regression test for that case. Test remains unexecuted pending hosted runner availability.


## 20. 本轮最终核对：prior-memory context — 2026-11-20

- 主实现提交：`0b5bbc8f570a0fddcd218bdf6d15b91ba2b9a050`。
- 后续修正提交：`34b19557d8f9f37687d1644105dddccc7ffe44c6`，补齐 evidence quote 截断标记和回归测试。
- 当前 feature branch / PR #1 head：`34b19557d8f9f37687d1644105dddccc7ffe44c6`。
- PR #1 已实时核实仍为 Draft=true、Open、Unmerged；不得合并。
- Actions Run #722（ID `44563530149`）针对当前 head 创建后约 3 秒即失败。Ubuntu/Windows 两个 job 的 steps 均为空，未分配 runner、没有执行任何测试命令。这是 runner/基础设施失败，不是代码测试失败，也不是测试通过。
- 本轮所有新增测试仍未执行；没有本地测试结果，也没有真实云端 API smoke test。
- 下一步不要为了触发 CI 而反复提交无意义 commit。继续静态审查；runner 恢复后先运行三个 focused tests，再跑完整矩阵。


## 22. 云端语义审查 provider 与组合认知循环 — 2026-11-20

### 新增实现

- `OpenAICompatibleSemanticReviewProvider` 实现现有 `SemanticReviewProvider` protocol。
- 复用 HTTPS Chat Completions transport 和环境变量凭据；不持有 CSD store、数据库、文件系统、工具、浏览器或 ASM。
- 输入限制为单个 pending proposal 的 inference claim 与其直接 source claims。
- 输出严格限定 outcome、reasoning summary、supporting source claim IDs、alternative explanations、limitations；支持 ID 必须来自输入；限制响应/字段长度；异常和未知字段 fail closed。
- 新增 fake-transport 单元测试，以及 observation → grounded provider → pending proposal → semantic reviewer → CSD 独立接受的组合测试。
- workflow 新增两个测试文件的 path filters 和独立执行步骤。
- 新增 `docs/design/cross-episode-evidence-and-preference-revision-contract.md`，定义下一阶段跨 episode 引用、独立事件计数、正反证据、偏好候选与 CSD 修订权威边界。
- 已修正最小认知循环验收矩阵中过时的“无云 provider / 无 prior context / 无 semantic review”描述。

### 验证边界

- 本轮只做源码静态审查；没有本地执行测试、没有 Actions runner 执行测试、没有真实 API smoke test。
- 组合测试使用 fake transport，不会连接模型服务。不能把它称为 live API 或通过 CI。
- 现有 reviewer 只检查同一 proposal 的 inference 与直接 source claims。跨 episode synthesis / preference revision 仍未实现。

### 下一步

1. 静态核对 provider parser、组合测试 fixture、导出和 workflow。
2. runner 可用后先执行 semantic reviewer tests、cloud loop integration、grounded pipeline、CSD semantic review，再跑完整矩阵。
3. 接着按 cross-episode contract 实现历史 claim reference resolver；候选保持 pending/shadow，直到 CSD preference reducer 与 Recovery 通过测试。


## 23. Semantic-review provider commit and Actions status — 2026-11-20

- Semantic-review provider implementation commit: `48a4a7fd9caef156cf60549d21326ff59ac18f29`.
- Actions Run #723（ID `44565792687`）针对该 commit 完成后失败，约 4 秒；Ubuntu / Windows 两个 job 的 steps 都为空，没有分配 runner、没有执行测试命令。这不是代码测试失败，也不是测试通过。
- 后续仅有验收矩阵和测试 fixture 的小修正，不改变运行时代码。
- 新增 reviewer 单元测试和组合 fake-transport loop 测试仍未执行；没有真实 API smoke test。


## 24. 当前 head 的最终 Actions 检查 — 2026-11-20

- 本条记录前的 branch head：`6ee1548fe9d2575b58a6f646102274a0e40de1f2`。
- Actions Run #724（ID `44566099273`）约 3 秒后失败；Ubuntu / Windows 两个 job 的 steps 都为空，没有分配 runner，也没有执行测试命令。
- 这再次确认是 runner 分配问题；没有新的 Python 测试结果，不能据此判断测试通过或代码测试失败。


## 25. 当前状态统一与下一步 — 2026-11-20

本节是当前交接入口的最新状态，优先于本文件前面仍保留的历史快照和旧阶段“下一步”文字。

### 实时仓库状态

- 活动分支 / PR #1 head branch：`feature/csd-cognitive-memory-slice`。
- 最后代码/测试 checkpoint（本轮文档整理前）：`76ea71a9eb310b2641bbf4186e2b0bb0e4c6ba8f`。
- 本轮已先后提交 Progress/Handoff 文档整理：`62180a925a04d3ba3c9a6666af5b3dc6d013b8c8`、`e572a193283487797214369106e723184d72d4e5`、`ac86d98c01dc50146774cea479f8af72679d3f78`；这些提交只更新项目文档，不改变运行时代码。
- PR #1 在文档整理开始时为 Draft=true、Open、Unmerged，head branch 与活动分支一致。当前实际 HEAD 会随着本 handoff 更新继续前进；新窗口必须实时读取 PR #1 的 `head_sha`，不要把代码 checkpoint 或上述文档提交 SHA 当成永远最新的 HEAD。
- PR #1 必须继续保持 Draft / Open / Unmerged，严禁合并。

### 已提交的 P0 代码切片

- `core/csd/openai_compatible_provider.py`：`OpenAICompatibleGroundedMemoryProvider` 和 `OpenAICompatibleSemanticReviewProvider`。
- `core/csd/prior_memory_context.py`：只从 accepted CSD memory projection 选取有界历史上下文；词面检索，不是语义搜索。
- 对应 fake-transport 单元测试及组合测试：观察事件 → grounded proposal → semantic review → 显式 CSD evaluate/accept。
- `docs/design/cross-episode-evidence-and-preference-revision-contract.md`：跨经历引用与偏好修订的设计约束。

### 验证状态

- Actions Run #724（ID `44566099273`）：Ubuntu/Windows 两个 jobs 均未分配 runner，steps 为空；没有测试执行。
- Run #723（ID `44565792687`）有相同 runner allocation failure 模式。
- 近期 P0 测试均未执行；没有真实云端 API smoke test，也没有用户本机测试。
- 不得将 runner allocation failure 描述成代码测试失败或测试通过。
- 当前证据不能确定 GitHub runner 无法分配的根因；避免无依据猜测和重复触发空 jobs。

### 下一步

1. 静态审查当前 provider、pipeline、prior-memory context、semantic reviewer 和组合测试的接口一致性。
2. 实现严格的跨经历 accepted-claim reference resolver，引用在 proposal append 与 decision 时双重验证。
3. 加入独立 source-event 计数、防重复引用、stale state、corrupt projection、非 accepted memory 拒绝和 Recovery 测试。
4. 所有跨经历解释暂时只允许 pending/shadow；完成 semantic reviewer v2 与 CSD preference/self-model revision reducer 后，才允许形成持久偏好变化。
5. runner 恢复后先执行 focused tests，再执行完整 Ubuntu/Windows matrix。
6. 不扩建无关 Worker/平台设施；PR #1 永远保持 Draft / Open / Unmerged。

### 新窗口启动语

先读取 `docs/PROJECT_PROGRESS.md` 和 `docs/HANDOFF_CURRENT.md`，然后实时核对活动分支 HEAD、PR #1 状态和可见 Actions runs/jobs。以 GitHub 实际状态为准。当前首要任务是跨经历 accepted-claim reference resolver，不要回到旧的 Windows Worker/runtime 优先路线。PR #1 必须保持 Draft / Open / Unmerged。用户未在本机克隆或运行仓库；不要声称本机验证通过。


## 0.2 Continuation update — historical-prefix resolver groundwork (2026-11-20)

- Latest implementation commits after the prior checkpoint:
  - `509c6b15eb8b5db3f718b2c1cd0ab4f7c1b52083`: resolver accepts an optional `through_sequence` and calculates state version at that historical prefix.
  - `239f9f7c0cc37fdf329ac70ad7d4643bd9bd0c4a`: rejects a claim whose accepted-decision event did not yet exist at the requested prefix.
  - `a9a70b07080f803213a46fcbd13f71afc8304576`: adds regression coverage for immediately-before/immediately-after decision sequence.
- Why this matters: append/decision validation and Recovery must judge a candidate against the event history that existed at that exact point, not today's state version. A current-state-only resolver would incorrectly reject valid old candidates after later accepted memories, or could accidentally treat future decisions as historical facts.
- New optional API: `resolve_accepted_claim_reference(..., through_sequence=N)`. Callers must pass the sequence prefix corresponding to the event being validated and its matching authoritative state version. The default remains current-state behavior for existing callers.
- Tests are **not executed**; latest commit has no associated PR workflow run visible. No local test result is claimed.
- Live PR check: #1 Open, Draft=true, Merged=false; branch `feature/csd-cognitive-memory-slice`; head at this update `a9a70b07080f803213a46fcbd13f71afc8304576`.
- Next implementation: dedicated CSD pending-shadow cross-episode proposal/decision event family, with append-time and decision-time reference re-resolution against the corresponding historical prefix, plus projection rebuild/Recovery. No accepted outcome is allowed yet.
- PR #1 must remain Draft / Open / Unmerged.


## 0.3 Continuation update — CSD cross-episode pending candidates (2026-11-20)

### Implemented checkpoint

- Code/test checkpoint: 0e7f213f3489030209cb5e4836c3120cfa586e8e.
- Added core/csd/cross_episode_proposals.py and event type cognition.cross_episode_candidate_proposed.v1.
- Public operations: build_cross_episode_proposal, append_cross_episode_proposal, and list_cross_episode_proposals.
- The model supplies only opaque historical-reference keys. CSD re-resolves each key against accepted memory/claim lineage and records proposal, decision, claim digest, source event IDs, and state version. Persisted events omit copied claim text.
- Append-time revalidation is inside the same SQLite write transaction and uses the event's exclusive historical sequence prefix. Direct reads, duplicate acknowledgement, projection application, and Recovery replay use the same validator.
- The event is pending-shadow only. It does not advance authoritative CSD state version and cannot mutate user preference or AI self-model state.
- User preference and AI interest candidates have separate owner/domain allowlists. This is only a coarse category filter; do not treat it as a sensitive-content classifier or as approval.
- Focused tests cover idempotency, source provenance, claim digest tampering, stale state, malformed fields, owner/domain confusion, support/counter overlap, and Recovery replay.

### Static audit findings

- Confirmed the new event type is present in the public submit allowlist, _validate_event_local_shape, _apply_projection_event, and Recovery's durable-event allowlist.
- Recovery rebuilds the event stream and revalidates the historical references at each cross-episode event's original sequence. No mutable projection table is used for these pending candidates.
- The resolver follows only earlier accepted decision, grounded proposal, and observation events; this review found no recursive call back into cross-episode event validation.
- This is source-level review only. No test execution is claimed.

### CI status — still blocked before test steps

- Workflow path filters and the dedicated test_csd_cross_episode_proposals.py step are present for both push and pull_request events.
- Actions Run #779 (ID 44585188161), code/test SHA 855822a..., failed with both matrix jobs exposing no steps. Rerun attempt 2 still returned steps=null and logs_url=null; no job log artifact was available.
- Run #778 (ID 44585172949) showed the same empty-job failure pattern.
- The evidence indicates failure before a test command became observable; it does not establish a Python test failure or a passing test. The root cause is unknown. Do not speculate about repository billing/settings or GitHub service health.
- No local tests, local Windows 11 / Python 3.12.14 verification, or live cloud API smoke test have run.

### Next actions

1. Keep PR #1 Draft / Open / Unmerged. Never merge without explicit user authorization.
2. Continue static review and interface/Recovery contract checks; avoid repeated no-op commits or reruns that produce empty jobs.
3. Keep all cross-episode interpretations pending/shadow. Do not let them affect Life Engine decisions or accepted preference/self-model state.
4. Before authoritative revision, implement reviewer v2 plus CSD-owned decision/revision events, including support/counter-evidence, scope, alternatives, uncertainty, evidence lineage, state-version revalidation, replay, and rollback/history.
5. Once a runner actually executes steps, run the focused cross-episode suite first, then the CSD focused suites and full Ubuntu/Windows matrix. Until then, mark tests as not executed.
6. Preserve the full autonomous-life target and the ai-companion-pi design lessons: private home, multiple wake-up causes including AI-requested wake, optional autonomous research/creation/retrospection/rest, long-term project continuity, queued proactive messaging, graded permissions, and rollback/evaluation. Do not reduce the project to a memory plugin or fixed periodic journal task.

### Live branch metadata at this documentation update

- PR #1 head before this handoff append: 1772b35f514940742a7a27d974586e8d9aacdcfc.
- The final PR head must be re-fetched after this documentation commit. The code/test checkpoint remains 855822a...


## 0.4 Continuation update — duplicate alias rejection and current CI blocker (2026-11-20)

- Latest code/test checkpoint: 37536152a09f145f9867471dbac40fc7e55c5772.
- Static review found a consistency gap: distinct opaque context keys could resolve to the same accepted memory/claim identity. The CSD append validator already rejected duplicate persisted identities, but the builder did not reject them early.
- Fixed the builder to reject duplicate resolved claim identities before it returns a CrossEpisodeProposal. Added a regression test using two aliases for one accepted claim.
- Actions Run #780 (ID 44586330403) for this code/test checkpoint failed before either Ubuntu or Windows job exposed steps. Both jobs returned logs_url=null and steps=null. This repeats the runner/job-startup failure pattern; no test execution is established.
- No tests are claimed as passing. No local test, Windows runtime verification, or live cloud API smoke test has run.
- The design contract now distinguishes implemented historical resolver + pending-shadow append/Recovery from unimplemented reviewer v2, decision-time validation and CSD revision reducer. The autonomous-life proposal's status section has also been refreshed to reflect existing prior-memory context, same-episode reviewer v1, and the cross-episode pending event.
- Next: continue static contract review, preserve pending-only status, and do not let candidates affect Life Engine ranking. Do not repeatedly trigger empty Actions runs. Before implementing accepted preference/self-model changes, complete reviewer v2, CSD decision/revision events, decision-time revalidation, reducer and Recovery tests.
- PR #1 must remain Draft / Open / Unmerged. Re-fetch live PR metadata before any future work; do not merge.


## 0.5 Documentation reconciliation — 2026-11-20

- The cross-episode contract header and implementation sequence now reflect reality: historical resolver and pending-shadow append/Recovery are implemented; reviewer v2, decision-time revalidation and accepted preference/self-model reducer are not.
- Its implementation details now specify the actual v1 event shape (one candidate per proposal), canonical references, pending-only state and no Life Engine ranking.
- The autonomous-life proposal's status section now reflects the current code: lexical prior-memory context and same-episode semantic reviewer v1 exist; cross-episode reviewer v2, CSD revision reducer, private home, autonomous scheduler, long-term project management and proactive-contact queue remain future work.
- Documentation commits: autonomous-life status ce88f05691a1cddaee23528aedc986c02cece1fc; cross-episode contract 9695c44a40a44bcb38672d0ac592172239b6bb02.
- Latest code/test checkpoint remains 37536152a09f145f9867471dbac40fc7e55c5772. No code changed after that checkpoint.
- Run #780 (ID 44586330403) failed before steps/logs were exposed on both Ubuntu and Windows. No test execution is established.
- Do not mistake the documentation commits for a code/test checkpoint or claim tests passed. PR #1 remains Draft / Open / Unmerged.


## 0.6 PR base-branch divergence — review before any synchronization

- PR #1 remains Draft / Open / Unmerged.
- Current compare result against main: status=diverged, feature ahead_by=1432, behind_by=7. PR base SHA at creation: 05cfce6211ad072342201697d324d610d0fb40d1.
- The seven main-only commits after that base are one 2026-11-16 CSD goal-test addition, three Stage 0 documentation commits, and three documentation reverts. The feature branch contains the goal test file with the same 54 test method names, but its contents differ; the relevant README/progress/report files also differ.
- This does not show a missing test suite, but it does mean the histories are divergent and PR metadata currently reports mergeable=false. Do not merge/rebase/force-sync the branches as part of routine continuation. First inspect a deliberate diff and obtain explicit user authorization for any history synchronization.
- The active feature branch remains the working branch. Latest code/test checkpoint is 37536152a09f145f9867471dbac40fc7e55c5772; docs-only commits after it do not change runtime/test code.


## 0.7 Semantic-review input hardening and reviewer-v2 contract — 2026-11-20

- Latest code/test checkpoint: 285fb5aeb85b19e25b89a37039c57f683f8e61ae.
- Hardened existing same-episode semantic-review v1. Provider-side and CSD event validation now enforce bounded reasoning text (2,000 chars), bounded alternatives/limitations (8 each), supporting source claim IDs (32), identity fields (200 chars), and digest fields (80 chars).
- Added regression tests for oversized provider reasoning text, oversized event reasoning text, and oversized alternative-explanation lists. No execution evidence exists yet.
- Actions Run #781 (ID 44588405212) failed before steps/logs were exposed on both Ubuntu and Windows. This is the same runner/job-startup pattern as prior runs, not a Python test result.
- Cross-episode contract now has an explicit reviewer-v2 specification: candidate-sequence historical prefix, re-resolved support and counter evidence, source observation content and exact spans, deduplicated source events, strict bounded output, scope/alternative/risk review, human-review flag, and no CSD/ASM authority.
- Reviewer v2 itself is not implemented. Its result must remain advisory; the later CSD-owned review/decision event must independently re-resolve evidence at its own historical sequence before any preference/self-model reducer is considered.
- PR #1 remains Draft / Open / Unmerged. Do not merge, rebase, or force-sync the divergent feature/main histories.
- Next: implement the provider-neutral cross-episode reviewer-v2 pipeline as a read-only, non-persisting analysis step. It must use the candidate event's sequence as the exclusive historical boundary, pass exact support/counter bundles plus original source observations, enforce bounded strict output, and remain outside write transactions. Add focused tests; do not claim they pass until a runner actually executes them.


## 0.8 Final metadata reconciliation — 2026-11-20

- Code/test checkpoint: 285fb5aeb85b19e25b89a37039c57f683f8e61ae.
- Cross-episode contract commit: 736a9b2e588edf062fabb0eeb9100051f7afbd2e.
- Project progress metadata commit: 037e02984fb72be8b8d4109f16e71aabe27ce41d.
- Immediately before this handoff update, PR #1 head was 939970060125c334647b3554b3505a25c3cd9832. This handoff update becomes the next PR head.
- PR #1 remains Draft / Open / Unmerged; GitHub reports mergeable=false. Do not merge or synchronize divergent branch history.
- Latest relevant CI Run #781 failed before steps/logs were exposed; no test execution is established.


## 0.9 Cross-episode reviewer v2 read-only pipeline — 2026-11-20

### Implemented in the active feature branch

- `core/csd/cross_episode_review.py` now contains:
  - `CrossEpisodeReviewProvider` protocol;
  - `CrossEpisodeReviewCandidate` strict provider output;
  - `CrossEpisodeReviewPipeline.review_proposal(proposal_id)`;
  - `CrossEpisodeReviewArtifact` ephemeral, digest-bound result.
- The pipeline only accepts an exact pending-shadow cross-episode candidate.
- It opens one CSD read snapshot, resolves the candidate event and all support/counter references, and re-resolves each accepted memory/claim pair using the candidate event sequence as an exclusive historical prefix and the recorded state version.
- Every persisted reference lineage field and claim digest must exactly equal the fresh canonical resolution.
- Original source observation events are loaded and verified before the candidate event. Each Unicode-codepoint evidence span must exactly match the immutable source content. Duplicate source events are passed once, while evidence-span records preserve claim/reference association.
- Bounds: each source content <=20,000 chars; all source content <=100,000 chars; complete serialized reviewer input <=400,000 UTF-8 bytes. Oversize or inconsistent evidence is rejected, never truncated.
- Opaque account references are omitted. The reviewer gets only selected provenance fields and the exact evidence content.
- The provider runs after the read transaction closes and receives no store handle, CSD mutation tool, or ASM capability.
- Output is strict: five outcomes, finite confidence, exact selected-reference allowlists, disjoint support/counter sets, scope enum, bounded alternatives/limitations/risk flags, and boolean human-review requirement. `supported` requires support; `conflicting` requires both support and counter-evidence.
- Returned review artifact is non-authoritative and not persisted. It is bound to proposal ID/event ID/sequence/payload digest/state version/reviewer identity. Provider sequences are copied to tuples before return.
- Added `tests/test_csd_cross_episode_review.py`, exported interfaces in `core/csd/__init__.py`, and added the focused test step and both path filters to `.github/workflows/csd-cognitive-slice.yml`.
- Updated `docs/design/cross-episode-evidence-and-preference-revision-contract.md` and `docs/PROJECT_PROGRESS.md`.

### Verification status

- Code/test checkpoint before docs: `a35d016cdc8956e5e64c87947a32b9d3e68a73f0`.
- Contract update: `ee70ef7983cb0b9636794b856e00d736acc9d4c2`.
- Progress update: `8a4bd0282b0622b4d71dafcdc231918106c6e64a`.
- Actions runs #782–#786 all failed before observable test execution. Latest #786 Jobs API returned an empty `jobs` array. Do not label this as Python test failure or passing verification. No local compile/test, Windows runtime test, or live provider API test has run.
- PR #1 remains Draft / Open / Unmerged; do not merge. Do not rebase/force-sync the divergent branch.

### Next implementation slice

1. Static-audit `cross_episode_review.py` and its tests for malformed persisted event data, reference key association, input bounds and source chronology.
2. Implement a CSD-owned cross-episode reviewer decision/review event. It must re-resolve evidence again at its own event sequence boundary, bind the exact ephemeral reviewer artifact digest and candidate event identity, validate provider identity and policy, and replay deterministically in Recovery.
3. Keep reviewer output advisory until that CSD-owned event is implemented. Do not allow it to mutate accepted preferences, AI interests, self-model, Life Engine ranking or ASM.
4. Only after decision-time revalidation and Recovery are implemented and executable tests pass should the preference/self-model reducer be considered.
5. Keep the full autonomous-life objective and ai-companion-pi lessons intact: private home, event/AI-requested wake causes, optional autonomous research/creation/retrospection/rest, long-term project continuity, queued proactive messaging, graded permissions and rollback/evaluation. No fixed wake-up cadence or diary quota.



### 0.9.1 Reviewer-v2 follow-up audit

- Added a maximum of 64 distinct source observation events and 32 evidence spans per claim. This complements the 20,000-character per-source, 100,000-character total-source, and 400,000-byte complete-input limits.
- V2 observation coverage metadata is included in provenance. Opaque account references remain excluded.
- Reviewer output requires the exact `CrossEpisodeReviewCandidate` type; subclasses are rejected to prevent additional undeclared authority fields. Explicit `sensitive_inference` risk requires `requires_human_review=True`.
- Added regressions for immutable artifact sequence fields, sensitive-inference human-review enforcement, and provider subclass rejection.
- Latest code commits: `02cc65bcb13afd6a09cfdb0715ed908bd3850fe4`, `682c87bfef982be878a62d500c31e49f958d8335`, and `f3bf41293dc85f921454f1a2d853014cea7d8e79`.
- Latest visible Actions run #789 still failed before jobs were created; its Jobs API response had an empty `jobs` array. No compile or Python test has executed.
- Keep the implementation advisory and non-persisting. The next meaningful feature is the CSD-owned decision/review event with independent decision-time evidence re-resolution and Recovery, not a preference reducer.


- Final reviewer artifact hardening: the artifact now includes a separate SHA-256 digest over the canonical, bounded provider input, not just the candidate event payload. This binds the ephemeral opinion to the exact evidence snapshot. Code commit `293b4498b9258b6f38009f377183363fc8bd6c62`; test commit `f3b8e1ac1bbc6a63458bd9dd2907dd9f9871e4d3`. Tests remain unexecuted.

## 1.0 Next slice: CSD-owned cross-episode review record

The read-only reviewer v2 implementation is advisory only. Implement the durable review-record event next, with these invariants:

1. New event type is CSD-reserved; external callers cannot submit it through public submit_event.
2. Record binds exact pending-shadow proposal event ID/sequence/payload digest, recorded CSD state version, canonical reviewer-input digest, reviewer ID/version, and the normalized bounded reviewer result.
3. CSD must independently reconstruct the canonical reviewer input at the review event's own sequence boundary. Do not trust the ephemeral artifact's claims merely because it came from the pipeline.
4. Every accepted claim reference must be re-resolved with the candidate's recorded state version and the proposal event as exclusive historical prefix; source observation chronology and quote spans must be revalidated.
5. The record must be validated on append, direct get_event, duplicate acknowledgement, and Recovery. Reuse one deterministic validator for all paths.
6. The record remains an audit opinion only. It cannot accept/reject/revise the candidate, update user preferences or AI interests, alter self-model, rank Life Engine activity, or grant ASM permissions.
7. Support deterministic/idempotent event identity; allow a distinct reviewer/version/input to produce a distinct review record. Do not introduce a mutable review projection unless a demonstrated query need requires one.
8. Add tamper, stale evidence, public-submit denial, duplicate, direct-read and Recovery tests. No test may be described as passing before execution evidence exists.

### Static inspection correction

The previous export edit in core/csd/__init__.py accidentally inserted literal backslash-n characters. Fixed in d30a7fb7af4fae6f0a75dbdd02113ade6d9a07fc. Confirm this file compiles as part of the next executable verification attempt.


## 1.1 Window handoff — reconciled repository state (2026-11-20)

**Use this section as the newest continuation point.** Older entries below contain historical statuses that were true at the time but are now superseded by this section.

### Repository and PR

- Repository: `Ar1mead/QQBOT`.
- Working branch: `feature/csd-cognitive-memory-slice`.
- PR #1: Draft / Open / Unmerged; GitHub reports `mergeable=false`.
- Latest pre-documentation implementation HEAD: `35e0f4e4f8de195ecae5034c549269a58d6979f6`.
- CI workflow repair: `06408dbf1c577849be92a15bd39a5316a32ea5df`.
- Cross-episode contract reconciliation: `fffb5200a4674e59c7f38445b7bcd502ee8d1e18`.
- Progress reconciliation: `3c995b87e927d9e5ada8e167cbc3bf8a2b109f5b`.
- Re-fetch live PR head and all three document SHAs at the start of the next window; subsequent handoff commit will advance the PR head.
- Last branch comparison: diverged, feature ahead by 1467 and behind by 7 relative to main. Do not merge, rebase, force-sync or otherwise rewrite/synchronize branch history without explicit user authorization.

### What is implemented now

1. **Cross-episode proposal and historical claim resolution**
   - Accepted-claim references are re-resolved at exclusive historical sequence boundaries.
   - Cross-episode candidates remain `pending_shadow`; they are not accepted user preferences or AI interests.

2. **Provider-neutral cross-episode reviewer v2**
   - `core/csd/cross_episode_review.py` reconstructs exact support/counter evidence and source observations, validates source chronology and quote spans, applies bounded inputs/outputs, and runs the provider outside the CSD transaction.
   - It returns an advisory artifact bound to proposal payload and canonical reviewer-input digests.
   - It does not write CSD or authorize actions.

3. **CSD-owned durable review record**
   - Event type: `cognition.cross_episode_review_recorded.v1`.
   - Reserved source: `csd.cross-episode-review-authority.v1`.
   - `CrossEpisodeReviewPipeline.record_review(artifact)` rechecks the artifact against a freshly rebuilt candidate/evidence snapshot before appending.
   - Event identity is deterministic from canonical payload digest; event ID is derived from the review ID.
   - Public submission of the reserved event type and event-ID namespace is blocked.
   - Shared event-local validation checks schema, reviewer identity, proposal chronology and digests, canonical evidence-input digest, candidate output and reference allowlists, and duplicate review identity.
   - The same validation path is called by append, duplicate acknowledgement, direct `get_event` validation and Recovery replay.
   - The durable record is an immutable audit opinion only. It does not accept/reject the candidate, update preference/self-model state, alter goals, affect Life Engine ranking, or grant ASM permissions.

### Critical test gap — do not overlook

- `tests/test_csd_cross_episode_review.py` currently contains ten tests for the read-only reviewer pipeline.
- It does **not** yet test `record_review` or the durable review event.
- Add tests for:
  1. successful record append and event payload/identity;
  2. public `submit_event` rejection of reserved review event and reserved ID namespace;
  3. deterministic duplicate acknowledgement and altered-content idempotency conflict;
  4. direct `get_event` validation after event payload/lineage tampering;
  5. stale/altered ephemeral artifact and changed evidence rejection;
  6. Recovery replay of valid review events and failure on tampered review history.
- Also verify that duplicate validation and event-local validation remain deterministic when the event is replayed in order.
- Until these tests execute, durable review-event implementation is **present but not verified**.

### CI diagnosis and repair

- Earlier static inspection found four literal backslash-`n` sequences in `.github/workflows/csd-cognitive-slice.yml`, affecting both path-filter lists and the new test step. They were replaced by actual line breaks in commit `06408dbf1c577849be92a15bd39a5316a32ea5df`.
- Actions Run #808 (ID `44592352031`) after that fix created two jobs (Ubuntu and Windows), confirming the workflow YAML now parses.
- Both jobs immediately failed with empty step lists and runner ID `0`. The step API returned an empty list and the job-log endpoint returned BlobNotFound. No runner was allocated; no checkout, compile or test command ran.
- This separates the earlier malformed YAML defect from the still-unresolved job/runner startup issue. Do not report Python test pass/failure. Avoid repeatedly triggering Actions runs until the runner issue is investigated.

### Next exact work item

1. Add the six groups of durable-review event tests listed above.
2. Static-audit `validate_cross_episode_review_event`, especially malformed payload handling, deterministic identity, duplicate query behavior and direct-read/Recovery call paths.
3. Investigate why Actions creates jobs but allocates no runner (runner ID 0, no steps, no logs). Do not make speculative claims about billing/permissions without evidence.
4. Obtain actual compile/test execution evidence, ideally focused suite first, then full Ubuntu/Windows matrix.
5. Only after the CSD review record and Recovery tests pass should the preference/self-model reducer be designed/implemented. Pending candidates and reviewer opinions must remain outside Life Engine ranking until a separate CSD-owned acceptance/revision event exists.

### Preserve the full product objective

Do not narrow the project to a memory plugin. The target remains a persistent individual AI with autobiographical continuity, evolving self-model/preferences/interests, autonomous but bounded internal activity, private home, event- and AI-requested wakeups, long-term project continuity, optional research/creation/retrospection/rest, queued proactive contact, graded external permissions, and action-result evaluation/rollback. Keep the useful `sonopdx/ai-companion-pi` ideas while avoiding fixed wake-up quotas, diary quotas, unrestricted tools, or treating runtime/SurfCore as the owner of identity.

No local test, compile, Windows runtime, or real cloud API smoke test has been executed in this session. No PR merge or branch synchronization was performed.


## 1.2 Newest continuation checkpoint — Goal outcome design (2026-11-26)

**Use this section as the current handoff.** It supersedes older "next exact work item" instructions above where they still say the durable review-record tests do not exist or describe the earlier 2026-11-20 checkpoint. The durable review-record tests have since been added, but they remain unexecuted.

### Live repository state before this handoff update

- Repository: `Ar1mead/QQBOT`.
- Active branch: `feature/csd-cognitive-memory-slice`.
- PR #1 live head before this handoff commit: `23b9d4a1d220501f7af350e422b7ef45bdfb4a12`.
- PR #1 remains Open / Draft / Unmerged, base `main`. Never merge it.
- Latest code-bearing commit remains `b7e170ea525171a1d26c0f9604b863db19010887`; subsequent work in this continuation is documentation-only.
- The three current document paths are:
  - `docs/PROJECT_PROGRESS.md`
  - `docs/HANDOFF_CURRENT.md`
  - `docs/design/cross-episode-evidence-and-preference-revision-contract.md`

### Current architecture and design checkpoint

- CSD remains the sole authority for durable cognitive state and accepted revisions. Provider opinions, proposals and external observations are evidence/input, not state authority.
- Motivation `origin_class` describes evidence origin, not ownership. It cannot classify a signal as a user preference or AI-owned interest.
- Goal activation creates an intention only. It does not execute work, grant capability or prove completion.
- Design §3.14 now defines the missing Goal outcome boundary: separate intention state, ASM execution history, observed outcome evidence and CSD outcome decisions; proposed candidate/active/paused/blocked/completed/abandoned/expired/superseded lifecycle; criterion-bound completion evidence; explicit fail-closed transitions; and a separate outcome-learning event.
- Goal outcome learning must not silently revise Motivation, user preferences, AI-owned interests or self-model. Each such cognitive revision needs its own CSD proposal/review/decision/version history.
- §3.14 is design only. No Goal outcome event family, completion evaluator, outcome-learning reducer or ASM execution integration is implemented.

### Verification and Actions gate

- The six dedicated durable review-record tests in `tests/test_csd_cross_episode_review.py` exist but have **not** been executed.
- Latest specifically known Actions run is #814 (ID `44600378390`). Its Ubuntu and Windows jobs failed before runner allocation in the earlier inspection; no test result is established.
- A fresh Jobs lookup for #814 still reports both matrix jobs as failed. The current connector's step summaries returned no step records for either job. Do not describe this as a code/test failure or pass.
- GitHub Free included Actions compute was shown exhausted at $12/$12 on 2026-11-20; user has no payment method and has not authorized charges. This remains the strongest explanation for pre-runner failure, not an explicit error string from the job payload.
- Around 2026-12-02, first inspect Billing and confirm included usage actually reset. Then run the focused review-record suite and verify checkout/test steps actually execute. Only after that suite passes, run the full Ubuntu/Windows matrix. Do not run local tests or rerun Actions before this checkpoint. Do not enable paid usage or make the private repository public.

### Next work

1. Continue low-risk design work on how outcome evidence informs planning without automatically changing preferences, interests or self-model.
2. Reconcile all three documents after each meaningful design checkpoint.
3. Keep implementation blocked until the focused review-record suite and full Ubuntu/Windows matrix pass.
4. Do not implement decision-time acceptance API, preference/self-model reducers or Life Engine wiring before that gate.
5. Re-fetch live branch/PR/Actions state at the start of the next continuation. Keep PR #1 Draft / Open / Unmerged. Do not merge, rebase, force-sync or synchronize the fork.

No source code or tests were modified or executed in this continuation. No local environment, QQ/Bilibili account, DSH runtime, SurfCore integration, or external side effect was touched.


### Final document synchronization — 2026-11-26

- Immediately before this final handoff update, live PR #1 head was `86d771d15ecba4f3fbfc3b506bd17af115c1a951`; it was Open / Draft / Unmerged and targeted `main`.
- Progress ledger blob SHA: `a1a3dc8bcbf96a47fdd73d8580d45a80f81b172b`.
- Design contract blob SHA: `d712bc343a625430bf612d30145573c3128a25b3`.
- The next commit updates this handoff only. Re-fetch the live PR head and document SHAs next time; do not assume the pre-update SHA is still HEAD.
- No code/tests changed; no tests were run. The next formal verification checkpoint remains around 2026-12-02, subject to Billing confirmation.


## 1.3 Latest design continuation — outcome feedback into planning (2026-11-26)

This subsection supersedes the "Next work" list in §1.2 where that list names outcome-feedback design as unfinished.

- Design §3.14 now defines Goal lifecycle and outcome decisions: candidate, active, paused, blocked, completed, abandoned, expired and superseded; evidence-backed completion; explicit versioned terminal transitions; and a separate outcome-learning event.
- Design §3.15 now separates four learning targets: episode-local result, contextual planning constraint, reusable strategy hypothesis, and durable preference/interest/self-model revision.
- Accepted scoped lessons may inform planning, but one outcome cannot silently become a durable identity or preference claim. Distinct-episode independence, counterexamples, context/freshness, causal attribution and provenance must be retained. Provider-generated lessons remain proposals; CSD owns acceptance and Recovery.
- Both sections are design only. No outcome event, lesson projection, goal completion evaluator, planning integration or preference/self-model reducer has been implemented. No source code or tests were changed or executed.
- Next: perform a consistency audit across §§3.11–3.15 and the architecture/overall progress documents; look for conflicting event ownership, state-version, Recovery and Life Engine assumptions. Keep the implementation gate closed pending the scheduled Billing check and executable focused/full test gates.
- Progress ledger SHA at handoff preparation: `5080f2bd672af92507b2725a26a81db81a59a330`.
- Design contract SHA at handoff preparation: `b82472cbebb6bde2dc03a85239331f3531e604fd`.
- PR #1 at handoff preparation: state `open`, draft `true`, merged `false`, head `936e0c5188c733010d1792f6d714a081345d3b13`. This handoff commit will advance the branch head; re-fetch next time.


## 1.4 Consistency audit and state-version rules — 2026-11-26

This subsection supersedes §1.3's next-work item to perform the §§3.11–3.15 consistency audit.

- Cross-checked design §§3.11–3.15 against the platform/runtime adapter contract. No authority conflict was found: CSD owns durable cognitive decisions; ASM owns external side-effect authorization/dispatch/verification; adapters provide bounded evidence/capabilities; Life Engine deliberates but does not mutate CSD state or bypass ASM.
- Clarified that §3.13 is a static description of current Motivation/Goal implementation, while §§3.14–3.16 are future design only. The current Goal implementation still does not implement completed/blocked/abandoned/expired/superseded outcomes or outcome learning.
- Added design §3.16 to define distinct outcome evidence, assessment proposals, CSD goal outcome decisions, lesson proposals and CSD-accepted planning lessons.
- State-version rule: evidence/proposals/advisory reviews do not increment; each accepted authoritative goal transition increments once; each separately accepted durable planning-lesson revision increments once; a single atomic event updating multiple fields increments once. A goal outcome decision does not silently accept a lesson, and a lesson does not alter goal status.
- Accepted lessons are bounded planning inputs only. They cannot force Life Engine activity, grant ASM permission, or silently revise preferences/interests/self-model. Scope/freshness and Recovery behavior are explicitly required.
- Design contract SHA at handoff preparation: `702399162002c914c719def68a157516afa19a1e`.
- Progress ledger SHA at handoff preparation: `ec6c956ba454c5c8375867e3d7517738de4c33ac`.
- PR #1 at handoff preparation: `open`, Draft=`true`, Merged=`false`, head=`45d18429a83ec107de12cbbc02b3a646f979f3db`. The next handoff commit advances the branch; re-fetch live state next time.
- No source code/tests changed or executed. No local tests or Actions reruns. Next formal verification checkpoint remains around 2026-12-02, after checking Billing for actual included-usage reset; focused review-record suite first, then full Ubuntu/Windows matrix.
- Next design work: audit the proposed owner/subject and preference/self-model revision contract against the complete project architecture, then consolidate outdated progress/handoff statements. Do not implement reducers or Life Engine wiring before the test gate.


## 1.5 Latest continuation — subject ownership and evidence attribution (2026-11-26)

This section is the current handoff and supersedes earlier next-work items that described the subject/owner contract as unfinished.

### Live state at start of this continuation

- Repository: `Ar1mead/QQBOT`.
- Active branch: `feature/csd-cognitive-memory-slice`.
- PR #1: Open / Draft / Unmerged, base `main`; live head at start: `2d8b7c30a31c5a3a93b98ddc0122eb9e89561368`.
- Latest code-bearing commit remains `b7e170ea525171a1d26c0f9604b863db19010887`; this continuation changes documentation only.
- No PR merge, rebase, force-sync or fork synchronization is authorized.

### What code currently enforces

- `core/csd/cross_episode_proposals.py` v1 supports `preference_candidate` with owner `user` and `interest_candidate` with owner `ai`; it enforces matching pairs and separate coarse non-sensitive domain allowlists at proposal construction and persisted-event validation.
- These candidates remain pending-shadow. They cannot revise accepted preferences/interests, mutate self-model, rank Life Engine activities or grant ASM capabilities.
- This is only a coarse type guard. It does not yet define canonical subject references, complete subject-attribution evidence, voluntary AI-choice records or a distinct AI self-model claim family.
- Motivation `origin_class` remains evidence provenance/origin, not owner or subject class.

### New design contract

- Added §3.17 to `docs/design/cross-episode-evidence-and-preference-revision-contract.md`.
- It separates CSD state authority, claim subject class, canonical subject reference and evidence provenance.
- It defines three distinct future claim families: user preference, AI-owned interest and AI self-model. Topic choice does not prove capability; task success does not prove interest.
- AI-owned interest is operationally grounded in meaningful, attributable AI-selected activity among allowed alternatives. User-requested work, passive exposure/autoplay, mandatory or scheduled activity, and model self-description alone do not qualify as proof of AI interest.
- User corrections about the user's own preferences receive high-priority review; user constraints on AI behavior are not misclassified as proof of the AI's own preference. AI-owned revisions remain CSD-governed and cannot override user constraints or safety policy.
- Subject identity cannot be relabelled or transferred across revisions. Ambiguous subject attribution and unresolved material conflicts fail closed.
- The contract explicitly makes no claim about consciousness, sentience or human-like feelings.

### Verification gate — unchanged

- No source code or tests were changed or executed in this continuation.
- No local tests, compile checks, Actions reruns, real platform access or paid usage occurred.
- The six dedicated tests in `tests/test_csd_cross_episode_review.py` remain unexecuted.
- Latest specifically known hosted Actions evidence remains Run #814, whose jobs failed before runner allocation with no test steps. The current commit-associated PR-run lookup returned no runs; this is not a CI pass.
- Around 2026-12-02, first inspect Billing and confirm included Actions usage actually reset. Then run the focused review-record suite, verify real checkout/test steps and a pass, and only then run the full Ubuntu/Windows matrix. No local tests or paid usage before that checkpoint.

### Next work

1. Continue static design review of how canonical subject references are established and bound to the actual AI individual/user identity across multiple users, account scopes and Recovery.
2. Check whether the current observation and event provenance schemas can supply the proposed voluntary-choice evidence without trusting model-authored claims.
3. Reconcile any resulting design changes across the design contract, progress ledger and handoff.
4. Do not implement subject-reference fields, accepted revision reducers, decision-time acceptance API or Life Engine wiring before the existing focused and full hosted test gates pass.

No user-local runtime, DSH/SurfCore integration, QQ/Bilibili account, credential or external side effect was touched.


## 1.6 Interaction-choice evidence audit — 2026-11-26

- Static inspection found the existing `experience.interaction_choice_recorded.v1` has useful provenance and shape checks, including origin-event chronology, meaningful choice-set size, selected-item membership, and return-visit continuity.
- It is not yet strong enough to prove AI agency for durable AI-interest revisions: `subject_ref` is not bound to a canonical AI identity; choice-set refs are not resolved to authoritative available options; adapter source/component labels are self-consistency checks rather than host attestation; and public event submission is not restricted away from this event family. Labels such as `internal_state` and `self_commitment` are not proof that an action was genuinely optional.
- Design §3.18 now records these limitations and requires a future host/CSD-attested, versioned choice event with canonical subject binding, exact choice/trigger lineage, trusted adapter provenance, and append/direct-read/Recovery validation.
- Existing Motivation interaction events remain valid under their current semantics; do not reinterpret them as stronger proof of AI autonomy. This is a design gap, not a source-code fix performed in this continuation.
- No source code or tests changed or executed. No local tests, compile checks, Actions reruns, real platform operations or paid usage occurred.
- Next: statically inspect the origin/subject chain from observation → interaction → motivation signal → goal, especially whether a user identity or AI identity can be rebound between stages. Then update all three governing documents. Do not implement the new attestation event or revision reducers before the focused and full hosted test gates pass.


## 1.7 End-to-end identity-chain audit — 2026-11-26

- Traced Observation v2 → interaction event → Motivation signal → Goal → cross-episode candidate.
- Observation v2's optional `actor_ref`/account/context fields preserve external provenance but are not a canonical CSD subject identity. Interaction `subject_ref` is only shape-checked and is not bound in the inspected path to the actor in its source observation or to the subject of a later candidate.
- The architecture must distinguish the observed event actor (who authored/performed the event) from the claim subject (who the preference/interest statement is about). This matters for group messages, quoted text and statements about third parties.
- Design §3.19 now requires host/CSD-issued opaque subject IDs, trusted account/actor mapping, actor-vs-claim-subject separation, consistent subject binding through Motivation/Goal/cross-episode evidence, mixed-subject rejection, and versioned identity mapping through Recovery.
- Third-party preference/personality inference is out of scope for the initial implementation without separate consent/privacy rules.
- No source code or tests changed or executed. No local tests, compile checks, Actions reruns, external platform operations or paid usage occurred.
- Next: review the complete design §§3.17–3.19 for contradictions with multi-user QQ/group-chat operation and the Private Home model, then consolidate the design into a single implementation-ready contract without crossing the test gate.


## 1.8 QQ multi-user and Private Home reconciliation — 2026-11-26

- Reviewed the platform/runtime adapter contract and `docs/design/autonomous-life-and-self-development.md` against §§3.17–3.19. No architectural contradiction was found.
- QQ's initial adapter is receive-first and preserves account, conversation and sender references. Each sender must resolve independently to a canonical user subject; group IDs, bot account IDs and display names are not preference subjects. Quoted/forwarded third-party statements and group content cannot silently become an individual user's preference evidence.
- Private Home is the AI individual's workspace, not a user-preference store or a source of automatic truth. User/external content stored there retains its original provenance and cannot become AI-authored experience or voluntary-interest evidence merely by being copied into the workspace.
- AI-individual identity remains separate from QQ bot account, DSH, SurfCore, provider/model version and platform adapters. Runtime/provider replacement must preserve the same individual; a new individual must not inherit private state by default.
- Design §3.20 records these rules and adversarial tests. Canonical subject registry, account/actor mapping and Private Home identity binding remain future work.
- No code or tests changed or executed. No local tests, compile checks, Actions reruns, external account operations or paid usage occurred.
- Next: consolidate the owner/subject/actor/provenance/choice-attestation design into a short implementation sequence and identify the smallest safe first implementation after the verification gate. Do not start coding before the focused and full hosted tests pass.


## 1.9 Implementation sequence and first safe slice — 2026-11-26

- Added design §3.21 to turn the identity/subject/agency design into a staged implementation sequence.
- Re-inspected CSD event validation/append paths: the event store has a closed event-family allowlist, internal-only reserved decision/review families, immutable event envelopes, duplicate checks and direct-read integrity validation. Identity must be implemented as CSD-owned events integrated with replay/Recovery, not as a model-supplied field or untrusted side table.
- **Stage 0:** Around 2026-12-02 inspect Billing and confirm included usage actually reset; run `tests/test_csd_cross_episode_review.py` focused suite first; only after actual focused pass run full Ubuntu/Windows matrix. Do not run local tests, trigger unnecessary Actions, add payment details, enable paid overage or change repository visibility.
- **Stage 1 — first code slice after Stage 0:** CSD-owned canonical subject registry for `user` and `ai_individual`; stable host-supplied AI identity; installation-scoped user subjects; trusted host-only platform actor binding; immutable relink/revoke history; separate `identity_version`; public-submit guards; direct-read/Recovery validation. Store opaque binding keys rather than raw platform identifiers/credentials. Do not infer cross-platform account links.
- **Stage 2:** bind observation actor provenance and host-attested voluntary AI choices to canonical subjects and exact trigger/choice-set lineage.
- **Stage 3:** carry subject/identity-version lineage through Motivation, Goal and cross-episode candidates; reject mixed-subject evidence; keep legacy records explicitly unbound unless a reviewed migration is defined.
- **Stage 4:** only then implement accepted preference/interest/self-model revisions, correction/adjudication, planning projections and bounded Life Engine integration. No ASM permissions are implied.
- First implementation explicitly excludes third-party profiling, group preference inference, raw identifier/credential storage, automatic account merging, consciousness/personality claims, accepted revision reducers and Life Engine/ASM wiring.
- No source code or tests changed or executed in this continuation. No local tests, compile checks, Actions reruns, external account operations or paid usage occurred.
- No merge/rebase/fork sync. PR #1 must remain Draft / Open / Unmerged.


## 1.10 Platform identifier privacy and key lifecycle — 2026-11-26

- Static audit of the current QQ data path found `sender_ref` is copied into ObservationEvidence `actor_ref`, and account/context/actor references are copied into durable CSD Observation v2 payloads. The CSD schema checks non-empty strings but does not ensure identifiers are opaque. SurfCore `observation_id` also uses unkeyed SHA-256 over platform/account_ref/record_id; this is not a safe identity pseudonym for guessable inputs.
- Design §3.22 now requires trusted-host pseudonymization before CSD append, domain-separated keyed pseudonyms or random opaque tokens, distinct namespaces for account/actor/conversation/resource, and no raw identifiers/credentials in durable events, projections, logs or model context.
- The design adds a platform-neutral host IdentityKeyProvider, protected key custody outside Git/CSD/model/worker, versioned rotation, fail-closed key-loss behavior, and coordinated key+database backup/restore.
- Historical immutable events that already contain raw identifiers must not be silently rewritten. They remain legacy/unverified; a deployed database requires a separately approved retention/sanitization/rebuild policy including backups and exports.
- No source code or tests changed or executed. No local tests, compile checks, Actions reruns, platform operations or paid usage.
- Next: audit the existing CSD storage/backup configuration and worker trust boundary to ensure the proposed key provider can be placed outside untrusted workers and that no logs/export paths bypass pseudonymization. Then consolidate Stage 1 acceptance criteria. Do not implement before the Stage 0 focused/full hosted test gate.


## 1.11 Trusted-host placement and revised first implementation slice — 2026-11-26

- Further static audit: `WorkerHost` takes an injected `WorkerExecutor`; it does not itself provide OS isolation. The worker design says the production Windows executor and Linux sandbox backend are not implemented. Do not pass identity keys, CSD paths or subject authority into workers.
- Current SurfCore worker mapping returns raw platform references in ObservationEvidence; host-only CSD mapping copies them directly into public-submittable Observation v2 events. The current CSD constructor opens a SQLite path with WAL/FULL defaults and immutable event/payload tables, but there is no identity key provider or coordinated key/database backup service.
- Design §3.23 revises the first implementation:
  - **Stage 1A first:** host-side pseudonymization of raw platform references and a new host-attested Observation path, before any durable event/log/prompt/projection. Legacy Observation v2 remains unbound.
  - **Stage 1B:** CSD-reserved canonical subject registration and account/actor binding/revocation events with identity_version and Recovery validation.
  - **Stage 1C:** coordinated database+key backup/restore, explicit identity-incomplete state on key loss, and versioned resumable key rotation.
- Worker remains an untrusted offline transformer. Raw identifiers can cross its bounded response only transiently; trusted host pseudonymizes immediately. CSD public submit cannot forge host-attested observation or identity-binding authority.
- No source code or tests changed or executed. No local tests, compile checks, Actions reruns, platform operations or paid usage.
- Next: consolidate the Stage 1A/1B/1C acceptance tests and determine the smallest source-file/test-file touch set, including exact workflow path triggers. Do not start implementation before Stage 0 focused and full hosted test gates pass.


## 1.12 Stage 1 acceptance matrix and source footprint — 2026-11-26

- Added design §3.24 with a bounded proposed implementation footprint and focused acceptance gates for Stage 1A (host-side privacy-safe pseudonymization), Stage 1B (CSD canonical subject registry), and Stage 1C (coordinated key/database recovery).
- Likely source modules: trusted host pseudonym/key provider under `adapters/`; host mapping gate in `adapters/csd_mapping.py`; CSD identity event family in `core/csd/identity.py` with integration in `core/csd/cognitive.py`; backup coordinator to be placed with runtime/bootstrap once that owner is defined.
- Proposed focused tests: `tests/test_adapter_identity_references.py`, `tests/test_csd_observation_identity_boundary.py`, `tests/test_csd_identity_registry.py`, and `tests/test_identity_backup_recovery.py`, plus targeted extensions to current mapping/observation/worker/CSD suites.
- Workflow path filters include `core/csd/**` and `adapters/**`; new standalone tests must also be explicitly listed so test-only commits trigger CI. Do not create source/test files or trigger Actions before the Billing-first Stage 0 gate.
- Existing `tests/test_csd_store.py` exercises a separate `CSDStore` class; it is not sufficient evidence for `CognitiveMemoryStore` coordinated identity-key recovery.
- No code/tests changed or executed; no local tests, Actions reruns, external platform operations or paid usage.
- Next: final live consistency check of branch, PR, document SHAs and Actions status; then stop at the agreed test gate rather than prematurely implementing or rerunning.


## 1.13 Legacy Observation v2 write-bypass audit — 2026-11-26

- Live code review found a concrete gap in the planned identity privacy boundary. `adapters/platforms/surfcore/mapping.py` still exposes `map_surfcore_record_to_csd_event()` and `map_surfcore_qq_batch()`, which construct CSD events from raw DTO references. These helpers live in the worker-safe mapper; a docstring/lazy import is not an authority boundary.
- `adapters/csd_mapping.py` copies raw account/context/actor/source references into Observation v2 payloads. `core/csd/cognitive.py` publicly allows `OBSERVATION_EVENT_V2` in `submit_event()`; its schema validation checks strings/digest/untrusted status, not pseudonymization or host attestation. Thus a future HMAC helper would be bypassable unless the old public write path is closed.
- Design §3.25 now specifies the fix: preserve legacy v2 direct-read/Recovery compatibility as explicitly unbound; reject new raw identity-bearing v2 public writes after migration; introduce a reserved versioned host-attested append path; move CSD event construction out of the worker-safe mapper; and require append/duplicate/direct-read/Recovery adversarial coverage.
- Current `WorkerHost` is only an injected-executor interface. Production Windows/Linux OS isolation remains unimplemented. Do not expose the identity key to workers or claim third-party isolation before the OS gate passes.
- No code or tests changed/created/executed; no local tests, compile checks, Actions reruns, external platform operations or paid usage. No merge/rebase/fork sync. PR #1 remains Open/Draft/Unmerged.
- Next: keep the Stage 0 gate closed until the Billing check around 2026-12-02. After it resets, run `tests/test_csd_cross_episode_review.py` first, inspect actual runner allocation and executed steps, then the full Ubuntu/Windows matrix. Do not implement Stage 1A before those gates pass.


## 1.14 Existing QQ journal HMAC boundary — 2026-11-26

- Correction/qualification to §1.10–1.13: the dedicated `integrations/surfcore-qq-journal/observation-journal.mjs` already HMAC-pseudonymizes QQ account, conversation, sender, source-message and record references before writing its JSONL journal. It requires a host-supplied key of at least 32 bytes and a secure-directory ACL callback, and validates opaque reference formats during recovery.
- The Node test `observation-journal.test.mjs` verifies a captured private QQ record does not persist the raw bot account ID, sender ID or source message ID. The normal dedicated QQ journal path should therefore not be described as currently persisting raw QQ identifiers.
- Still missing: repository-owned key bootstrap/provider, key ID/version, rotation/dual-key migration, coordinated journal+CSD backup/restore, and proof that production bootstrap securely stores and restores the caller-supplied key. The Python mapper accepts arbitrary DTO references and does not prove they came from the HMAC-protected journal; generic public CSD Observation v2 submission remains a raw-reference bypass for other callers.
- Design §3.26 records the positive existing implementation and remaining gaps. Reuse its HMAC domain separation where possible; do not introduce a second pseudonym scheme without a compatibility reason.
- No source/test changes or execution; no local tests, compile checks, Actions reruns, external platform operations or paid usage. Stage 0 remains Billing-first around 2026-12-02.


## 1.15 QQ journal record integrity and key-rotation continuity — 2026-11-27

- Re-read the actual Node journal and tests after §1.14. Existing `opaqueRef()` HMACs protect identifier pseudonyms, but do not authenticate the complete JSONL record body or message content. `recover()` checks canonical JSON, schema, opaque-reference shape, account stream reference and cursor order; it does not verify a record-level MAC. A valid-schema content edit can pass those structural checks.
- `readPage()` rereads/parses the file after `open()` without rerunning `validateRecord()` or checking authenticated record integrity. Post-open file modification can therefore be returned without a fresh integrity check.
- Key rotation is not supported by the current format: `hmac:v1` is a scheme prefix, not a key ID; `streamRef` is derived from the current key; recovery requires historical account refs to match it. Replacing the key breaks reopening unless a future versioned migration/key-ring protocol is designed.
- Added design §3.27 requiring full-record MAC/authentication, explicit key ID/version, stable stream identity independent of active key, dual-key verification/rotation, page-time validation, resumable rotation and coordinated journal+CSD+key backup/restore.
- Additional tests must cover content-only tampering, post-open modification, key-ID resolution, old/new records across rotation, interrupted rotation and restore mismatch. Existing tests for malformed JSON, duplicate keys, truncated tails and raw-ID absence do not cover these cases.
- No source or test changes/execution, local tests, compile checks, Actions reruns, platform operations or paid usage. PR #1 remains Open / Draft / Unmerged; no merge/rebase/fork sync. Stage 0 Billing-first checkpoint around 2026-12-02 remains in force.


## 1.16 QQ journal account-scope and cross-account linkability — 2026-11-27

- Exact live branch ref and PR #1 head before this documentation-only update: `ee465fbf5527bb5abcc9194678150e013735530e`; PR #1 is Open / Draft / Unmerged, base `main). Latest source-code checkpoint remains `b7e170ea525171a1d26c0f9604b863db19010887`; newer commits in this continuation are documentation-only. Re-read the branch ref next session rather than trusting a hash recorded here.
- Source audit found `streamRef` includes the QQ account ID, but the HMAC inputs for `conversationRef`, `senderRef`, `externalRef` and `recordId` do not include `streamRef`. With the same HMAC key, matching sender/conversation/source-message IDs across two bot accounts produce matching pseudonyms.
- The caller-supplied `hmacKey` API does not enforce a distinct key per account. Do not assume account isolation from undocumented key provisioning. This is a cross-account linkability issue and a mismatch with the journal v1 design, which specifies stream/account scope in record identity.
- Added design §3.28. Required resolution: bind all pseudonyms to account stream scope (or formally derive per-account keys), use unambiguous canonical tuple encoding, preserve same-account deduplication, retain v1 as legacy, and never infer canonical user identity across accounts without explicit CSD-authorized linking.
- Add same-key/two-account tests for account, conversation, sender, external-message and record references; also test explicit-only canonical subject linking.
- This is design-only. No source/test changes or execution; no local tests, Actions reruns, platform operations or paid usage. Keep Stage 0 closed until the Billing-first check around 2026-12-02; then run `tests/test_csd_cross_episode_review.py` first and only proceed to the full Ubuntu/Windows matrix if actual runners and test steps execute.

## 13. 当前续接补充 — 2026-11-27（QQ 身份脱敏与可信主机边界）

- 本轮重新读取活动分支 `feature/csd-cognitive-memory-slice`：HEAD `ee465fbf5527bb5abcc9194678150e013735530e`；PR #1 仍为 Open / Draft / Unmerged。最近可见的该分支 Actions 仍是 Run #814（2026-11-19），runner 分配前失败；不能视为测试结果。
- **修正上一轮简写：** QQ Observation Journal 正常路径已经使用 domain-separated HMAC-SHA-256 生成账号、会话、发送者、消息和记录引用，并在 Node journal 内检查 `hmac:v1:<64 hex>` 格式。不能再笼统表述为“QQ 日志模块把原始 QQ 号直接写进 CSD”。
- **真正未闭合的风险：** Python `map_surfcore_record()` 对 `record_id/external_ref/account_ref/conversation_ref/sender_ref/source_ref` 等字段主要只做非空字符串检查；host-only conversion 随后把这些值传入 `adapters/csd_mapping.py`，该模块原样复制到 CSD Observation v2。CSD 对相关引用也没有可信签发证明。因此，正常 journal 的 HMAC 输出是好的，但 CSD 持久化边界仍信任了未经主机独立验证的 worker DTO。恶意/异常上游结果可以注入原始 ID 或伪造引用。
- HMAC 格式检查本身只能验证形状，不能证明某个值确实由可信 journal/key owner 生成。Stage 1A 必须设计真正的 host-side provenance/attestation enforcement；测试要覆盖 raw-ID injection、伪造 HMAC-shaped refs、跨 account/actor/context 混淆，以及日志/提示词/投影的泄漏路径。
- QQ journal 的 `createObservationJournal()` 由调用者传入 `hmacKey` 与 `secureDirectory` 回调。当前测试使用固定测试密钥和 no-op ACL callback。仓库尚无完整生产密钥生成、受保护存储、key rotation、journal-to-host authentication、与 `CognitiveMemoryStore` 协调备份恢复的实现。Journal 设计文档描述了目标要求，不代表生产密钥生命周期已经落地。
- `observation_id` 的无密钥 SHA-256 是对 platform/account_ref/record_id 的确定性派生；正常 QQ 路径中 account_ref 与 record_id 已经是 HMAC 引用。该 observation_id 不是 canonical subject ID，也不是来源认证凭据。
- `WorkerHost` 只负责协议/结构验证和 evidence 重建；它不创建 OS 沙箱。生产 Windows executor 与 Linux sandbox 仍未完成。身份密钥、CSD 路径和 canonical subject authority 不得进入 worker。
- 下一步：继续静态追踪 host-side CSD append、日志、prompt、projection 和 Recovery 的所有 identity-reference 入口；将 Stage 1A 设计收敛为可验证的 host attestation/provenance contract，再进入 Stage 1A 实现。Stage 1B canonical subject registry、Stage 1C key/database coordinated recovery 仍按原顺序。
- 本轮只做静态审查与文档更新，没有改代码、测试或执行任何测试；没有本地测试、Actions rerun、外部账号操作或付费使用。测试门槛不变：约 2026-12-02 先检查 Billing；额度恢复后先跑 `tests/test_csd_cross_episode_review.py`，通过后再跑完整 Ubuntu/Windows matrix。不得添加付款方式、开启付费超额或公开私有仓库。
- PR #1 必须保持 Draft / Open / Unmerged；不合并、不同步 fork。

## 14. 最新续接补充 — 2026-11-27（CSD 来源认证与提示词最小化审查）

- 进一步核对 `worker_protocol.py`、`WorkerHost`、`csd_mapping.py`、CSD append/direct read/Recovery、prior-memory context 和云端 provider。
- CSD Observation v2 是完整事件载荷，当前没有单独的 observation projection；`get_event()` 会返回完整 payload。Recovery 重新执行现有 Observation v2 校验，但该校验只验证身份引用非空，不认证签发来源。
- 公开 `submit_event()` 接受 Observation v2。事件 ID、correlation ID 和 source 字符串的一致性检查不等于可信主机认证，因为调用者可以自行构造匹配字段。新 host-attested Observation 事件必须只允许可信主机内部路径创建。
- 已有提示词最小化措施值得保留：云端 provider 接收当前 source text、observation event ID 和受限 prior-memory context；后者只保留 evidence event ID、locator kind/unit/start/end 和 quoted text，不复制 account/context/actor 引用。检查到的 WorkerHost、worker entrypoint 诊断为通用错误，QQ journal 只记录粗粒度 reason code；这只是已检查路径，不是全仓库无泄漏证明。
- 设计 §3.26 已补充修正：正常 QQ journal 已对关键身份引用使用 HMAC，但 Python mapping/protocol/CSD 没有认证这些引用的签发者；生产密钥供应和 journal-to-host 认证链仍未实现。
- Stage 1A 现在要求：可信 journal→host 的认证来源协议、只允许内部主机路径创建的 host-attested Observation 事件、拒绝 public-submit 伪造，以及 direct read/Recovery 对认证证明的重复验证。仅有 HMAC 字符串格式或自报 source 字段不够。具体使用 host-side re-pseudonymization 还是签名/MAC 批次证明，需先确认 SurfCore 实际信任位置和密钥保管方式。
- 本轮无源代码/测试变更，无测试执行；无本地测试、compile、Actions rerun、外部平台操作或付费。Stage 0 Billing-first 门槛不变。

## 15. 最新续接补充 — 2026-11-27（Journal→Host 来源认证方案）

- 由于正常 QQ journal 在 DTO 离开 journal 前已经完成 HMAC 脱敏，主机再次对收到的 opaque 字符串做 HMAC，只是再次处理不可信字符串，不能证明它确实由可信 journal 签发；仅检查 `hmac:v1` 格式也不够。
- 设计 §3.27 暂定优先方向：由可信 journal 对记录或批次生成认证证明（签名/MAC），绑定 schema、adapter 身份/版本、stream、cursor 范围、记录顺序及内容/来源摘要；可信主机验证后才允许进入 CSD。Worker 只能转运证明，不能获得密钥或自行生成有效证明。
- 脱敏密钥与来源认证密钥分离。若采用非对称签名，私钥必须与 Worker 和其他不可信插件隔离，主机使用固定/版本化公钥验证；若采用 MAC，则只有在可信 journal 与 host 均可保护共享密钥、worker 和不可信插件无法访问时才考虑。先确认 SurfCore 实际进程/插件隔离，再决定密钥放置。
- CSD 新 host-attested 事件需保留认证证明和 key ID/version，使 direct read 与 Recovery 能重新验证。旧 Observation v2 保持 legacy/unbound；新事件只允许可信主机内部路径创建。具体算法、wire schema 和 key bootstrap 暂不冻结。
- 仅设计推进；无源代码/测试修改，无测试执行、无 Actions rerun、无平台操作或付费。Stage 0 Billing-first 门槛不变。

## 16. 最新续接补充 — 2026-11-27（QQ Journal 尚未接入生产运行）

- 检查仓库完整文件树后确认：`integrations/surfcore-qq-journal/` 目前只有 journal 实现、policy 模块和单元测试；没有生产调用者、SurfCore 插件注册/入口、HTTP route/server、启动初始化或 package manifest。已检查模块中 `createObservationJournal()` 的唯一仓库内调用是测试 fixture。
- 修正前文措辞：HMAC 脱敏逻辑已作为独立模块实现，但没有证据证明它已接入实际 SurfCore 消息入口。单元测试只能证明模块行为，不能证明生产部署或实时数据链路。
- 因此不能说 QQ→journal→worker→CSD 已经运行，也不能断言真实 QQ 标识目前正流入 CSD。当前能确认的是：若有调用者把 DTO 交给现有 mapper/CSD，接口会接受未认证的引用字符串；生产 ingress 与 host attestation 尚缺失。
- Stage 1A 应先建立实际可信 ingress：明确 SurfCore 进程/插件信任位置，完成密钥 bootstrap/ACL、journal→host 来源认证、host-only CSD append、cursor/checkpoint 顺序，以及端到端重放和 fail-closed 测试。只有确认运行边界后再决定复用现有独立 HMAC 模块。
- 本轮没有检查或修改用户本机 SurfCore，没有连接 QQ 账号，也没有读取真实消息。没有源代码/测试变更或测试执行；Stage 0 Billing-first 门槛不变。

## 17. 最新续接补充 — 2026-11-27（SurfCore 进程边界与真实 QQ 入口）

- 只读检查公开上游 `Mieksido/surfcore`：当前 main 为 v0.8.9，commit `0ce8580048d3dddb21860114edb8b115d5d79d1e`。项目补丁蓝图仍固定在 v0.8.8 commit `0deb8261afe4c31b3127759ee4de36a1439cf422`。此前记录的本机 SurfCore 是 v0.8.8，路径 `E:\deepseek（chajian）\SurfCore`，但本机精确 commit 尚未读取；应用补丁前必须先检查本机 HEAD 和回调位置。
- DSH 插件宿主与 QQ Bridge 是两个独立进程；扩展通过动态 import 加载在 DSH 插件进程内，不是 OS 沙箱；扩展自己的 `api.on()/api.emit()` 事件总线不会接收原始 QQ 消息。
- 原始 OneBot 消息由独立的 `src/bridge.js` 进程通过私聊/群聊回调接收。观察日志入口应放在机器人自身消息过滤之后、原有 `handleIncoming()` 之前；无论日志成功或失败，原有 QQ 处理都必须照常执行。
- 现有 `qq-public-feed.jsonl` 是另一条仅群聊使用的 feed，当前会保存 groupId、senderId、senderName。它不能作为 CSD 观察日志来源；若项目以后要求整个本机持久化文件都不保留原始标识，需要单独审查这条旧路径。
- Bridge 已使用 `hardenDir` 收紧 state 目录，`src/state-acl.mjs` 还提供 `hardenFile`。这些是后续密钥/日志文件 ACL 的候选工具，但尚未接入 journal 密钥生命周期。
- 没有读取或修改本机 SurfCore 文件，没有连接 QQ 账号，也没有读取真实消息。无代码/测试修改或测试执行；Stage 0 测试门槛不变。

## 18. 最新续接补充 — 2026-11-27（旧 Bridge 日志中的 QQ 原始标识）

- 对当前 SurfCore v0.8.9 的 `src/bridge.js` / `src/sensitive.js` 做了定向检查，发现旧本地路径仍会保留 QQ 原始标识：`convKey(kind,id)` 包含原始会话 ID；未授权/黑名单诊断日志会写入该 key 和发送者 ID；日志脱敏规则主要针对路径/密钥，不会遮蔽 QQ 数字 ID；`qq-public-feed.jsonl` 也会保存 groupId/senderId/senderName。
- 这是 SurfCore 旧日志/feed 的问题，不代表 CSD Journal 已经运行。不能宣称整个本机日志/文件都没有 QQ 原始 ID。新 Journal 自身仍必须保证原始标识不进入其记录、诊断、CSD、提示词或投影。
- 不复用旧 feed。若项目最终要求全安装范围的隐私保证，另立 SurfCore 变更，处理未来日志脱敏/伪名化、feed schema 版本和历史日志/备份保留；不得静默改写或删除旧文件。
- 本轮无源代码/本机文件变更，无测试或 QQ 账号操作。Stage 0 门槛不变。


## 0.4 SQLite traceback follow-up — 2026-11-27

- The owner supplied the retained WorkBuddy traceback from the deleted local clone. The concurrent-writer test fails at `tests/test_csd_store.py:217`; the worker calls `CSDStore.submit_event`, and SQLite raises at `core/csd/store.py:212` on `BEGIN IMMEDIATE`: `sqlite3.OperationalError: attempt to write a readonly database`.
- Eight worker threads each construct a separate `CSDStore` on the same pre-existing database (20 total writes; 10-second busy timeout). Every constructor currently executes `PRAGMA journal_mode=WAL`, `PRAGMA synchronous=FULL`, and schema initialization/version checking.
- This makes concurrent connection bootstrap/WAL setup a plausible cause, but not a proven root cause. A readonly error at `BEGIN IMMEDIATE` can also reflect database/parent-directory or WAL/SHM sidecar access/ACL state. The traceback omitted `sqlite_errorcode`, `sqlite_errorname`, Python/SQLite versions, and the resolved DB/temp paths. Treat the suggested module-level lock as a candidate experiment, not an accepted fix.
- Next: add/run a narrowly scoped diagnostic that records SQLite error code/name and filesystem/ACL state, then compare serialized constructor initialization against concurrent writers with initialization already complete. Do not add blanket retries, switch journal mode, or lower `synchronous=FULL` without evidence.
- The separate worker-process cleanup error at `tests/test_worker_windows_process.py:66` ends in WorkBuddy sandbox `sitecustomize.py`'s batch-delete guard. Treat it as a sandbox cleanup restriction, not a project bug; do not modify repository cleanup behavior for it.
- No code changed and no tests ran during this follow-up. Keep the verification gate closed until real test execution is available. PR #1 stays Draft / Open / Unmerged; never merge.


## 0.5 SQLite static audit — WAL semantics — 2026-11-27

- Rechecked the complete live store implementation and concurrent-writer test. Eight threads each construct a fresh `CSDStore` and submit one event (20 total); each constructor currently reissues `PRAGMA journal_mode=WAL` and sets per-connection synchronous mode before the first `BEGIN IMMEDIATE`.
- Official SQLite documentation: WAL mode persists across close/reopen and applies to all connections once enabled. Reissuing `PRAGMA journal_mode=WAL` on every steady-state connection is unnecessary, but this alone does not prove causation. WAL also relies on access to `-wal`/`-shm` sidecars or a writable database directory. A readonly error is not interchangeable with ordinary `SQLITE_BUSY` writer contention. References: https://www.sqlite.org/wal.html and https://www.sqlite.org/isolation.html.
- Do not apply a module-level lock or generic transaction retry as a presumed fix. A Python lock does not coordinate separate processes, and busy timeout does not repair filesystem readonly state. Do not change WAL or `synchronous=FULL` during diagnosis.
- Next diagnostic: capture `sqlite_errorcode`/`sqlite_errorname`, Python/SQLite versions, resolved DB path, DB parent and DB/`-wal`/`-shm` existence/size/readonly metadata, plus connection PRAGMA values (`journal_mode`, `locking_mode`, `database_list`) at the failure boundary. Then compare simultaneous bootstrap without writes, writes using pre-opened connections, and the combined scenario. No ACL mutation or sidecar deletion.
- No code changed and no test executed in this static pass. PR #1 remains Draft / Open / Unmerged; never merge.


## 0.9 静态持久化审查补充 — 2026-11-27

- Live branch ref was checked against GitHub: `feature/csd-cognitive-memory-slice` pointed to `ec0b5e6731c4f4ce293f432f8aac84e2914a3ba8` at the start of this audit. PR #1 was fetched directly and confirmed Open / Draft / Unmerged, base `main`. The current head commit has no associated workflow runs and no combined status entries; this is absence of CI evidence, not a pass.
- Static review of `CSDStore.recover()` confirms that `BEGIN IMMEDIATE` encloses integrity checks, event/payload validation, snapshot selection, replay, and projection replacement. Existing recovery tests cover snapshot-plus-tail replay, corrupt-snapshot fallback, corrupt-payload fail-closed behavior, and process interruption during event append / after commit. No snapshot regression was identified by this static pass. A dedicated process-interruption test during Recovery itself remains a useful future regression case; no claim of crash-test coverage for Recovery is made.
- **Confirmed test-diagnostics defect:** `sqlite_environment_diagnostics()` calls `path.parent.stat()` outside its best-effort error handling. If the parent directory disappears or metadata access raises `OSError`, the diagnostic helper can mask the original SQLite exception. Fix this when code/test edits are permitted by recording the metadata error as a diagnostic field instead of raising.
- **Minor Recovery test cleanup weakness:** the writer thread calls `writer.close()` before `writer_done.set()` in the same `finally` block. If close itself raises, the completion signal is skipped and the close exception is not added to `writer_errors`. When test edits are permitted, put the signal in a nested `finally` and capture close failures.
- The Recovery concurrency test's 0.5-second non-completion assertion is a timing-based guard after the trace callback observes `BEGIN IMMEDIATE`; it is useful but is not a fully deterministic observation of SQLite's busy-wait state. Treat it as a test-design limitation, not evidence that the test has run or passed.
- No source code or tests were changed or executed in this audit. The SQLite Windows `SQLITE_READONLY` root cause remains unresolved. Keep WAL and `synchronous=FULL`; no retry, process-local lock, sidecar deletion, or durability downgrade. Do not run or rerun Actions before the documented 2026-12-02 quota check. PR #1 remains Draft / Open / Unmerged.


## 1.5 新增测试提交的 Actions 自动触发状态说明 — 2026-11-27

- `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e` 修改了 `tests/test_csd_goals.py`；该文件明确位于 `.github/workflows/csd-cognitive-slice.yml` 的 feature branch `push.paths` 列表中。
- 因此该 Git push 匹配工作流配置的自动 push 触发条件，可能已经创建 Actions run。本轮没有手动 dispatch 或 rerun。
- 当前可用 GitHub 查询接口的 `fetch_commit_workflow_runs` 只返回 PR-triggered runs；返回空数组以及 combined status 为空，都不能证明不存在 push-triggered run。该自动运行的实际状态本轮无法核实。
- **更正前一节措辞：**“没有触发 Actions”过于宽泛。准确说法是“没有手动触发 Actions；自动 push-triggered run 状态未知”。没有测试执行或通过结论。
- 额度检查前不要手动 dispatch/rerun。PR #1 保持 Draft / Open / Unmerged。



## 1.6 本轮续接检查点 — 2026-11-27

- 已重新读取当前分支的项目进度、交接文档、主认知存储、动机/目标实现和测试。
- 复核混合历史测试 `test_mixed_memory_motivation_goal_history_recovers_after_reopen`：它按顺序创建并接受 episodic memory、motivation signal、goal batch、goal activation、goal pause，随后比较 Recovery 前后及数据库重开后的三类投影。预期全局状态版本为 5，目标为 paused/version 3。测试仍未执行。
- 修正文档中“没有触发 Actions”的旧表述：没有手动 dispatch/rerun；但新增测试文件命中 workflow 的 push path filter，自动 push-triggered run 可能存在。当前可用查询只覆盖 PR-triggered runs，故自动运行状态未知。不得声称没有自动运行。
- 下一步静态审查：动机信号后续 weaken/contextualize/pause/resolve 时，旧目标引用的历史版本是否不可变；目标创建和激活是否会把旧信号快照误当作当前仍有效的行动授权；再检查 Life Engine sink 是否严格区分“目标状态变化”和“真正执行外部任务”。
- 不运行本地测试，不手动触发或重跑 Actions，直到原定额度检查。Windows SQLite `SQLITE_READONLY` 仍未解决。保留 WAL 与 `synchronous=FULL`，不添加猜测性重试、进程锁、sidecar 删除或 durability 降级。
- PR #1 继续保持 Draft / Open / Unmerged，绝不合并。



## 1.7 动机生命周期、目标来源与 Life Engine sink 静态审查 — 2026-11-27

- 检查 `core/csd/motivation.py`、`core/csd/goals.py`、`core/life_engine/contracts.py`、`core/life_engine/engine.py`、`core/life_engine/csd_adapter.py` 及对应测试。
- 动机 weaken/contextualize/pause/resolve 都会形成新的不可变 signal version；版本表由已接受决策事件重建，并与 latest projection 对照，旧版本仍可供历史来源引用。
- Goal 创建时按 proposal 事件之前的历史前缀读取来源 signal，要求当时状态 active，并保存准确的 signal ID/version。后续 signal 修订不会改写既有 goal 的来源引用。
- 已有测试覆盖：来源 signal 从 version 1 强化到 version 2 后，goal 仍保留 version 1；来源 signal 暂停后，goal 仍保留原始 lineage。Goal activation 是单独、显式且版本校验的状态转换，只检查当前 candidate goal/version，不重新要求原始动机仍 active。这把“承诺形成时的历史理由”和“当前动机状态”分开。来源 signal 若已 resolved，是否应提示重新审视/限制 activation，属于待定策略问题，本轮不改变。
- Life Engine validation：新建 goal 必须引用当前 active signal；goal-linked activity 必须指向 active goal；signal-linked activity 必须引用 active signal。Activation/pause/resume 是分离的、按版本检查的 goal 转换。
- 当前 CSD snapshot adapter 不提供 activity options/active activities；sink 只持久化 goal proposal 和 goal transition，不执行 start/continue/stop activity，相关请求返回 not executed，等待 ASM 治理和可信 runtime 接入。LifeEngine.consider() 只做一次 read/deliberate/validate/submit，不自我调度、不重试、不调用工具、不执行副作用。
- 静态审查未确认新正确性缺陷；没有执行测试。混合 Recovery 测试仍未执行；自动 push-triggered Actions 状态仍未知；没有手动 dispatch/rerun。
- 在可信 activity-option provider、ASM 授权、权限撤销、stop-condition enforcement 和持久化 activity lifecycle 实现并测试前，不接入真实外部活动执行。PR #1 保持 Draft / Open / Unmerged。



## 19. 最新续接补充 — 2026-11-27（跨经历候选决策时审查与修订协议）

- 当前代码已重新核对：cross_episode_proposals.py 只持久化 pending-shadow 候选；cross_episode_review.py 将 reviewer 结果写成不可变审查记录，并绑定 proposal event、sequence、proposal digest、review-input digest、state_version 和 reviewer ID/version。CSD 对 review 事件在 append/direct read/Recovery 中按其历史前缀重建输入并验证。审查记录仍是 advisory，不改变权威 state_version，也不接受偏好。
- 发现并明确未来接受阶段不能采用“最新一条审查”或简单多数票：一个 proposal/review round 可能有多个不可变意见。设计要求未来由版本化 CSD review policy 指定完整 reviewer roster；决策必须列出全部应计入的 review event IDs 和 canonical review-set digest。一个 reviewer slot 出现多条非同一意见时，首版必须 fail closed，不能挑选最新/最有利意见。
- 首个自动接受策略应保守：完整 reviewer set、已验证的审查独立性、全部 required reviewers 均为 supported，且无 human-review 标记，才允许继续；uncertain/conflicting/unsupported/insufficient-context、缺失 reviewer、混合意见、重复冲突或要求人工复核都不能自动接受。Reviewer ID/version 仅是归属信息，不单独证明独立性。
- 决策事件必须在 CSD 写事务内，以决策事件 sequence 之前的 exclusive historical prefix 重新验证：proposal/state_version 是否仍新鲜、每条 evidence 的 accepted lineage/claim digest/source events/subject owner/identity version、support-counter 分离、独立 source event 数量，以及完整 review set。state_version 已变化则旧候选和旧 reviews 不能静默 rebase，必须重新生成候选并重新审查。
- 未来 CSD-reserved revision decision event 应绑定 proposal、subject/owner、精确 prior revision、revision action、evidence lineage、review policy/decision policy 版本和 review-set digest。create/strengthen/weaken/narrow/broaden/retire 均保留不可变版本历史；accepted atomic revision 将 shared state_version 恰好推进一次，rejected/deferred 不推进。Recovery 只确定性重放持久化事件，不调用外部 reviewer/provider。
- Stage 4 接受机制依赖 §3.21 的 Stage 1–3：先完成 canonical subject binding、attested interaction/agency evidence 和 subject-bound Motivation/Goal/candidate。AI interest 不能仅由内省、日记或模型自述形成。
- 本轮仅更新设计，不修改源码/测试，不执行测试或 Actions。2026-12-02 前仍遵守 Billing-first 门槛；不运行本地测试、不手动 dispatch/rerun。Windows SQLite SQLITE_READONLY 未解决；保留 WAL 和 synchronous=FULL。PR #1 仍为 Draft / Open / Unmerged。


- 额外澄清 §3.32：未来 reviewer event 必须有 CSD-issued review_round_id、固定 reviewer slot 和版本化 roster；每个 required slot 恰好一条有效意见，缺失/重复/多余意见都不能被静默忽略。当前 reviewer ID/version 只是 attribution，不证明真实模型调用或 reviewer 独立性。未来需要可信 orchestrator receipt 绑定 policy/request/response digest，并通过内部 CSD append；无法证明来源/独立性时只能 defer 或要求人工裁决。现有 review v1 永远只作为历史 advisory，不追认成完整 attested review round。


## 20. 最新续接检查点 — 2026-11-28（文档/代码/CI 一致性复核）

- 当前分支 HEAD（本次审查起点）：`145023b6ec8a08be899c4962b79328ba3db51a4a`。最近源码/测试提交仍为 `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e`；之后的提交均为文档-only。
- 代码与当前进度描述的功能边界一致：cross-episode proposal 为 pending-shadow；review v1 是不可变 advisory audit event；没有 decision-time acceptance、accepted preference/self-model reducer；Life Engine 不执行真实活动，也不自我调度。
- 当前 cross-episode candidate owner 只是粗粒度 user/ai discriminator，没有 canonical subject reference/identity version；reviewer ID/version 是 attribution，不是调用来源/独立性证明；没有 review-round roster 或 trusted invocation receipt。Life snapshot 的 activity options 和 active activities 均为空；sink 只持久化 goal proposal、activation、pause/resume；activity start/continue/stop 与 abandon/revise 均 not executed。
- 重要语义限制：`independent_support_event_count` 实际仅计数不同 source event IDs，未按来源身份/账号/对话/资源/内容分组，不能证明独立来源。该字段目前应理解为 unique source-event count。设计文档已更正，未来 acceptance 必须建立单独的来源独立性策略。
- **CI 状态纠正：** 自动 push run #822（ID `46004503780`，commit `777ba9d2...`）已通过 Actions API 和 job logs 核实。Windows 与 Ubuntu runner 均分配并执行，不是 runner 未分配。
  - 两平台 compileall、SurfCore journal、CSD cognitive-memory、Motivation、Goal 等前置 suites 均通过。
  - Windows 在 `test_worker_windows_launch_plan.py::test_builds_exact_host_pinned_command_and_working_directory` 失败，报错 `staged interpreter path does not match the verified manifest`，位置 `windows_launch_plan.py:162`。可能是 realpath 与 abspath 在 Windows temp/junction 路径下不一致，尚未证明；先增加诊断再修改安全校验。
  - Ubuntu 在 `test_worker_windows_handle_cleanup.py` 两个测试失败，因 mock 没有补上 Linux 不存在的 `ctypes.get_last_error`；这是测试夹具跨平台问题，不是 Windows 原生清理逻辑在 Linux 的运行结果。
  - 后续 suites 被 matrix job 的 fail-fast 顺序跳过，包括 cross-episode proposal/review tests。故当前 cross-episode changes 仍未获得 CI 验证。
  - Run：https://github.com/Ar1mead/QQBOT/actions/runs/46004503780。未手动 dispatch/rerun；本轮没有触发新 Actions。
- **PR #1 集成状态：** Open / Draft / Unmerged；GitHub reports mergeable=false / mergeable_state=dirty，1,646 commits、168 changed files、46,676 additions、10 deletions。PR base SHA `05cfce6211ad072342201697d324d610d0fb40d1`，当前 main HEAD `5165326eebc0963ffcaf3795a7bd1df97c802ee0`，compare reports diverged / behind 8. 具体冲突来源未确认；不要 merge/rebase/retarget，先独立审查分支祖先与冲突。
- 本轮只读检查 GitHub 源码、文档、PR metadata 和 Actions logs；无源码/测试修改、无本地测试、无 Actions rerun/dispatch、无 QQ 操作。Windows SQLite `SQLITE_READONLY` 未解决；保留 WAL / `synchronous=FULL`。2026-12-02 Billing-first gate remains.


## PR ancestry / dirty diagnosis and CI follow-up — 2026-11-28

- Live PR #1 metadata rechecked: Open / Draft / Unmerged, base `main`, head `feature/csd-cognitive-memory-slice`, PR head exactly `4e12f9b9b2b49dc3ee5afa0417e69eb880797d49`; 1,649 commits, 168 changed files, 46,740 additions, 10 deletions; mergeable=false. No PR state, base, or head mutation was performed.
- Both main and feature descend from the same merge-base / repository initialization commit `05cfce6211ad072342201697d324d610d0fb40d1` (`chore: initialize AI individual project repository`). Compare reports feature ahead 1,649 and behind 8; main is ahead 8 from the same base. This is not evidence of unrelated imported history: the feature's large commit count is the accumulated development history since repository initialization.
- Main's eight commits touch five paths. Main and feature both independently added all five after the common base, and their current blob SHAs differ: `core/csd/README.md`, `docs/PROJECT_PROGRESS.md`, `docs/design/cross-episode-evidence-and-preference-revision-contract.md`, `docs/reports/csd-historical-replay-cost-audit-report-001.md`, and `tests/test_csd_goals.py`. These are add/add conflict candidates and explain the dirty merge state. Preserve the feature versions and reconcile main-only content deliberately; do not overwrite either side or rebase/merge/retarget without explicit authorization. A safe future approach is to rehearse a file-by-file reconciliation on a separate disposable branch after reviewing all five diffs.
- Ubuntu Run #822 diagnosis confirmed statically: the job/process close-failure tests patch `ctypes.WinError` but omit `ctypes.get_last_error`; adjacent pipe/ACL/AppContainer tests already mock both. Recommended test-only fixture correction; do not change Windows production cleanup semantics. No source/test edits or test runs were made.
- Windows launch-plan failure narrowed but not proven: `_checked_staged_file()` returns `realpath`, while the expected path is constructed with `abspath`. A reparse/junction in an ancestor of the staging root can make those strings differ even when the staged file remains under the resolved root. Existing code rejects a reparse point at the root and below but does not walk every ancestor. Next permitted diagnostic should record root, root realpath, target realpath, expected absolute path, and ancestor attributes; do not weaken containment or reparse-point checks. No production path check was changed.
- SQLite inspection confirms WAL and `synchronous=FULL` remain defaults. Diagnostics and split tests for concurrent bootstrap, pre-opened writers, and the combined scenario are present; the Windows readonly root cause remains unproven. No retry, process lock, sidecar deletion, or durability change was introduced.
- No local tests, Actions dispatch/rerun, or source/test edits occurred during this audit. Preserve the 2026-12-02 Billing-first gate.


### Five-path content reconciliation inventory — 2026-11-28

A line-level content comparison was performed for all five overlapping add/add paths (this is an inventory, not a merge simulation):

- `core/csd/README.md`: every non-empty line in main's version also occurs in the feature version; feature contains additional material.
- `docs/reports/csd-historical-replay-cost-audit-report-001.md`: every non-empty line in main's version also occurs in the feature version; feature contains additional material.
- `docs/PROJECT_PROGRESS.md`: main has nine lines absent from feature. They are the 2026-11-16 header/merge-policy and an older next-work queue whose status statements are superseded by the current feature ledger; do not copy them verbatim.
- `docs/design/cross-episode-evidence-and-preference-revision-contract.md`: main has six lines absent from feature, including the older 2026-11-20 status/date and older independence-count wording. The feature design has the later corrected unique-source-event semantics and newer review/decision requirements; do not restore the stale wording.
- `tests/test_csd_goals.py`: main has 23 lines absent from feature, all from the earlier SQL trace-callback based projection-scan assertion. The feature version has since replaced the brittle SQL-text assertion with direct invocation-count coverage (the README/history records that the trace-string test failed on both hosted platforms). Preserve the feature test unless a separate review finds coverage was lost.

This inventory indicates the feature side is the more complete/current version for all five paths, with no identified main-only functional change that should be blindly copied. It does not remove Git's add/add conflict or substitute for a future isolated merge rehearsal. No history operation was performed.


### Run #822 raw-log verification — 2026-11-28

Downloaded and inspected both completed matrix-job logs (run ID `46004503780`):

- Ubuntu job `140524155219`: the cleanup test command ran 6 tests; exactly the job-handle and process-handle close-failure retry tests errored with `AttributeError: module 'ctypes' has no attribute 'get_last_error'`, at the Windows-only error construction lines in `windows_job.py` and `windows_process.py`. The other four tests passed. This confirms the earlier test-fixture diagnosis from raw logs.
- Windows job `140524154828`: native handle cleanup test step passed. The launch-plan command ran 9 tests; exactly `test_builds_exact_host_pinned_command_and_working_directory` errored at the path comparison in `windows_launch_plan.py:162`; the other eight tests passed.
- The Windows log reports the checkout at `D:\\a\\QQBOT\\QQBOT`, but the failing test emits no staged-root, realpath, abspath, or manifest path values. Therefore the suspected junction/reparse ancestor remains unproven. Next useful evidence must come from a narrowly scoped diagnostic test or rerun after Billing/runner availability is explicitly checked; do not dispatch/rerun now.
- Ubuntu stopped after cleanup tests; Windows stopped after launch-plan tests. The cross-episode proposal and review test steps were skipped in both jobs, so they have no Run #822 execution evidence.
- These raw logs contain no SQLite readonly failure. The reported Windows SQLite readonly issue is separate local evidence and remains unresolved; do not conflate it with Run #822.

### SQLite constructor/diagnostic review — 2026-11-28

- Every CSDStore connection currently executes `PRAGMA journal_mode=WAL` and `PRAGMA synchronous=FULL` before schema initialization. This is a possible area to instrument under concurrent Windows initialization, not a proven cause of the later `BEGIN IMMEDIATE` readonly error.
- Existing diagnostics include SQLite error code/name, journal/locking/synchronous/database-list PRAGMAs, parent writability/mode, and database/WAL/SHM existence, size, mode and Windows readonly attribute. No source change is justified without the actual failing local diagnostic payload.
- No local tests or GitHub Actions were run in this follow-up.


## Main-branch eight-commit ancestry audit — 2026-11-28

The main-only history after the shared initialization commit was enumerated directly from GitHub's commit API. It is a single-parent linear chain, not an unrelated root or a merge of a second project:

1. `7b34af53365786f086e42c4e1dc00b011f795ba9` — `test(csd): guard transaction-scoped validation reuse`; adds `tests/test_csd_goals.py`.
2. `47e2b9df5d86199227d9d5fbe533f9829e2a5761` — `docs: record Stage 0 contract hardening`; adds `docs/PROJECT_PROGRESS.md`.
3. `85f2267f48f30f0325ce52b9509b38d5f9806226` — same message; adds `core/csd/README.md`.
4. `92dea5e194906ff8a4c724c4d1dbec7267965fc0` — same message; adds `docs/reports/csd-historical-replay-cost-audit-report-001.md`.
5. `71926ba82c81b947b5b0dea13efb8a3c1de4555b` — `revert: restore project docs on main`; removes a short later status tail from the progress document, not the file itself.
6. `da38ab12a53591986e019d6348232ab6eb806c71` — same revert message; removes a short later status tail from the CSD README, not the file itself.
7. `c5d748dd3c521fdf65d5d5d5fa0dec09de0cacda` — same revert message; removes a later verification-status tail from the historical replay report, not the file itself.
8. `5165326eebc0963ffcaf3795a7bd1df97c802ee0` — `Document Motivation and Goal lifecycle boundaries`; adds `docs/design/cross-episode-evidence-and-preference-revision-contract.md`.

This explains the eight commits behind main: they are one CSD test-file introduction, three documentation-file introductions, three partial documentation reverts, and one design-document introduction. There is no evidence of a hidden second codebase or a feature-history import. The PR's 1,655 commits are the accumulated feature lineage after the common root (the count increased as this audit's documentation commits were added).

### Exact five-path content reconciliation (refreshed)

- `core/csd/README.md`: current feature file contains all non-empty main lines plus later material; no main-only line was found.
- `docs/reports/csd-historical-replay-cost-audit-report-001.md`: current feature file contains all non-empty main lines plus later material; no main-only line was found.
- `docs/PROJECT_PROGRESS.md`: main has nine unique lines, consisting of its 2026-11-16 header/merge-policy and an old six-item next-work queue. These are historical/superseded status, not missing current work. Feature has the current ledger and latest audit.
- `docs/design/cross-episode-evidence-and-preference-revision-contract.md`: main has six unique lines, including the older 2026-11-20 status and the claim that distinct source event IDs measure independent evidence. Feature supersedes this with the 2026-11-27 review/identity requirements and explicitly corrects the metric to unique source-event count, not source-origin independence.
- `tests/test_csd_goals.py`: main's 1,744-line version contains 23 unique lines around a SQLite trace-callback SQL-string assertion. Feature's 1,853-line version replaces that brittle matcher with direct validator invocation counters, retains the active-transaction guard, and adds 87 lines of later regression coverage including mixed memory/motivation/goal Recovery after reopen. Preserve the feature test implementation; do not copy the main-only trace callback block.

The dirty state is therefore explained by five add/add paths with different blobs, but the content review found no main-only functional change currently identified for blind transplantation. This remains an evidence-based content inventory, not a merge/rebase rehearsal; do not rewrite history or alter PR base/head without explicit user authorization.


## 当前窗口交接快照 — 2026-11-28（实时核对）

### 仓库与 PR 状态

- 仓库：`Ar1mead/QQBOT`；活动分支：`feature/csd-cognitive-memory-slice`；默认分支：`main`。
- 本轮开始同步前，GitHub branch ref 与 PR #1 head 一致：`f5bf1a8c7d8664ea64f0b518d82f3b77ee978a03`。
- PR #1：Open / Draft / Unmerged，base=`main`，`mergeable=false`；1,657 commits、168 changed files、46,874 additions、10 deletions。必须继续保持 Draft / Open / Unmerged；未经用户明确授权，不得 merge、关闭、转 Ready、改 base、rebase、force-push 或重写历史。
- 本次项目进度文档同步提交：`6b54ea51913684f081eb13b0bcf05182980e3f54`。本交接文档随后更新；以本次最终 GitHub 分支 ref 为准，不要把本段记录的同步前 SHA 当成最终 HEAD。

### 项目方向与用户刚确认的要求

- 用户确认：项目仍以完善为主，优先正确性、可靠性、持久性和完整性，不为赶进度降低标准。
- 但不能无限循环在审查和文档上。每轮审查都应对应具体风险、验证门槛或实现结果；没有明确收益的重复审计不应替代实际推进。
- 之前给出的时间估计只是规划级粗估：约 2–4 周收紧基础可靠性，再用约 2–4 个月逐步形成可持续运行的个体 AI 原型；不是承诺工期，也不是已完成进度。
- 目标仍是具有长期连续记忆、能形成并修正偏好/目标、持续自主思考和活动、拥有私人空间，并能在明确权限边界内与外部世界交互的个体 AI。

### 最新可确认的实现边界

- 已有：CSD 持久化事件与 Recovery；历史证据解析；跨经历候选生成和 advisory review 记录；Motivation 版本生命周期；Goal 候选/激活/暂停恢复；Life Engine 的有限 consider 流程；Worker Host 协议、运行包验证与逐次 staging 基础。
- 尚未有：跨经历候选的决策时接受 API；接受后的偏好/自我模型版本化 reducer；经可信审查轮次和调用凭证证明的审查独立性；完整自主调度/活动执行；真实 QQ/B站生产数据链路；长期运行行为验证。
- 跨经历候选仍为 `pending_shadow`；review 仅是 advisory evidence，不是接受决定。不同 `source_event_id` 只能计为不同事件，不能宣称已证明来源独立。
- Life Engine 当前不是完整自主生活循环；goal activation/pause 不等于执行活动。Recovery 只重建本地投影，不得重放外部副作用。
- Worker Host 目前不能被描述为已经完成生产级 OS sandbox / 生产 subprocess executor。

### CI 与未解决问题

- 最新已检查的 Run #822（ID `46004503780`）实际启动了 Ubuntu 与 Windows runners，但两边均未完整通过：
  - Ubuntu：6 个 native handle cleanup tests 中 2 个因 Linux 环境没有 `ctypes.get_last_error` 而报错；属于测试 mock 缺失的明确问题，不能因此修改 Windows 生产清理语义。
  - Windows：9 个 launch-plan tests 中 1 个 `test_builds_exact_host_pinned_command_and_working_directory` 在 `windows_launch_plan.py:162` 因 staged interpreter path mismatch 报错。可能与 `realpath` / `abspath` 或 junction/reparse ancestor 有关，但日志没有实际路径诊断，根因仍未证实；不能通过放松 containment/reparse 检查来“修复”。
  - 两个 job 均在前述步骤失败后停止，因此 cross-episode proposal/review tests 在 Run #822 中被跳过，没有该轮 CI 结果。
- Windows SQLite `attempt to write a readonly database` 仍未定位。不要推断为 Run #822 的错误；原始 Run #822 日志没有该 SQLite 故障。保留 WAL 与 `synchronous=FULL`，不要加无证据 retry、进程锁或删除 sidecar。
- 下一次 Actions 门槛：约 2026-12-02 先检查 Billing 与 runner capacity；确认有可用额度/runner 后，先运行聚焦测试，再运行完整 Ubuntu/Windows matrix。此前不要手动 dispatch/rerun 或产生费用。
- 如果额度恢复，优先修复 Linux 测试 mock，并为 Windows path mismatch 加入只输出必要路径/祖先属性的诊断，再基于证据修复；SQLite 问题需要用户本机完整 traceback、SQLite error code/name、数据库与 sidecar 路径/属性。

### 本次同步记录

- 本次重新读取并核对了 `docs/PROJECT_PROGRESS.md`、本文件、活动分支 ref 和 PR #1 元数据。
- Progress 文档同步提交：`6b54ea51913684f081eb13b0bcf05182980e3f54`。
- 本次只改项目文档；未改源代码/测试，未运行本地测试，未触发 Actions，未改 PR 状态或历史。
- 新窗口开始时先读取本文件与 `docs/PROJECT_PROGRESS.md`，再实时检查 branch HEAD、PR #1 和 Actions/Billing 状态；不要仅凭本交接中的旧 SHA 假定远端状态未变化。


### 文档提交后的最终状态修正 — 2026-11-28

- 上述 PR 数量（1,657 commits / 46,874 additions）是本轮两次文档同步提交之前的快照，不是最终数量。
- 在第二次文档同步提交 `ce17f3c63152e71c554aa2e8b9a81ff35e2e9a36` 后再次实时核对：branch ref 与 PR #1 head 一致；PR 仍为 Open / Draft / Unmerged，base=`main`，`mergeable=false`；当前返回数量为 1,659 commits、168 changed files、46,927 additions、10 deletions。
- 本段更新前实时 branch/PR head 为 `ce17f3c63152e71c554aa2e8b9a81ff35e2e9a36`。本次只再更新交接文档；新窗口仍须重新读取实时 ref，不要将该 SHA 当成永远不变的 HEAD。


## 本轮续接更新 — 2026-11-28（CI 修复方案与额度门槛）

### 当前远端状态
- 活动分支 `feature/csd-cognitive-memory-slice` 的实时 HEAD 与 PR #1 head 一致：`acd115db970ffde0ddb04bf760c469dc0608233a`。
- PR #1 仍为 Open / Draft / Unmerged，base=`main`；GitHub 返回 `mergeable=false` / dirty，1,660 commits、168 changed files。不要 merge、关闭、转 Ready、改 base、rebase、force-push 或重写历史。
- 最新 Actions 列表首屏仍以 Run #822（ID `46004503780`）为最新：push / completed / failure，运行代码 SHA `777ba9d2ef7a2c0e3b25300ebe018571d9cbc50e`。#813–#821 也均为失败。当前 HEAD 的 combined status 没有状态项。不要把“当前 HEAD 没有状态项”误写成“所有触发方式都没有 workflow 记录”。
- Billing 与 runner capacity 仍无法通过当前连接读取，状态是**无法验证**，不是额度已恢复或 runner 不可用。按此前约定约 2026-12-02 再查；在此之前不 dispatch、不 rerun、不推送会命中 workflow 的源代码/测试修改。

### 本轮完成的静态步骤
1. 重新读取两份项目文档、Windows launch-plan 实现、相关测试、workflow path filters，并核对 branch ref、PR #1、最近 Actions。
2. Linux 两个 close-failure retry 测试的修复已收敛：测试夹具分别 mock `<module>.ctypes.get_last_error`（`return_value=5, create=True`）和 `<module>.ctypes.WinError`（`side_effect=OSError("close failed"), create=True`）。生产 Windows cleanup 逻辑不改。
3. Windows 路径修复应使用两套路径变量：
   - lexical metadata path：`abspath(join(root, pinned_relative_path))`；
   - resolved target path：`realpath(lexical_metadata_path)`。
   `_checked_staged_file()` 返回的是 realpath，因此它应与 resolved target 比较；`staged.interpreter_path` / `staged.entrypoint_path` 的 metadata 校验仍与 lexical abspath 比较。保留 lstat、每段链接/reparse 检查、regular-file 检查和 commonpath containment。
4. 回归测试建议使用只替换 `windows_launch_plan` 模块自身 `os` 引用的 path proxy，模拟 `realpath` 返回规范化路径前缀；不要 patch 进程全局共享的 `os.path`。保留已有 symlink/reparse、digest tampering、metadata escape 测试。CI 原始日志没有具体 staged/root 路径值，所以 junction/reparse ancestor 仍是未证实的具体现场根因。
5. workflow 的 push path filter 明确包含 `adapters/**`、`tests/test_worker_windows_handle_cleanup.py`、`tests/test_worker_windows_launch_plan.py`。代码/测试推送会自动触发 Ubuntu/Windows matrix；本次只更新文档，docs 路径不在该 workflow 的 path filter 中。

### 本轮执行边界
- 只更新 `docs/PROJECT_PROGRESS.md` 与本文件。
- 未修改源代码或测试；未运行本地测试；未 dispatch/rerun Actions；未改变 PR 状态、base/head 或提交历史。
- SQLite readonly 问题仍独立待诊断；Run #822 日志无该错误。保留 WAL 与 `synchronous=FULL`，等待用户提供完整 traceback、SQLite error code/name 和数据库/sidecar 诊断。

### 下个窗口必须执行的顺序
1. 先读取本文件和 `docs/PROJECT_PROGRESS.md`，再实时获取 branch HEAD、PR #1、Actions 最新 runs；不要假定本交接 SHA 仍是最新。
2. 先核对 Billing 和 runner capacity（约定检查日 2026-12-02）。如果仍无法验证，不要推送任何命中 workflow path filter 的文件。
3. 资源允许后，只修改上述三个文件，先运行：
   - `python -m unittest discover -s tests -p "test_worker_windows_handle_cleanup.py" -v`
   - `python -m unittest discover -s tests -p "test_worker_windows_launch_plan.py" -v`
4. 两个专项测试通过后，再运行完整 Ubuntu/Windows matrix；只有真实执行步骤和结果均可见时才更新测试状态。
5. 随后再更新项目文档与本交接文档。不要顺带改 SQLite WAL/synchronous、不要做 speculative retry/锁、不要碰 PR ancestry/add-add 冲突。

### 本轮文档提交
- Project Progress 文档提交：`dd746491fa877802bba560b900a44db1418e642e`。
- 本交接文档已在该提交之后读取；本次更新将单独提交。最终 HEAD 以完成后再次读取的 GitHub branch ref / PR head 为准。

## Live continuation checkpoint — 2026-11-29

### 实时仓库状态
- PR #1 live head：`f8ea5464d4e80d08eb8cce59638c3cf998144197`；与本窗口提供的 2026-11-28 交接 SHA 一致。
- PR #1：Open / Draft / Unmerged，base=`main`，head=`feature/csd-cognitive-memory-slice`，mergeable=false/dirty，1,662 commits、168 changed files。不得 merge、关闭、转 Ready、改 base、rebase、force-push 或重写历史。
- GitHub connected reader 的 workflow-run 方法仅返回指定 commit 的 PR-triggered runs；对当前 push head 返回空集合，combined status 也无条目。因此本轮不能据此刷新完整 Actions 最新运行列表，更不能推断没有 push runs。最新有完整具体记录的仍是 Run #822（ID `46004503780`）。
- Billing 与 hosted-runner capacity 仍无法验证。继续遵守约定：约 2026-12-02 再检查；确认容量前不 push 命中 workflow 的代码/测试，不 dispatch、不 rerun。

### 本轮静态核对
- 两份项目文档已重新读取。
- 当前 cleanup 测试中两个目标用例仍只 mock `ctypes.WinError`，缺少 Linux 不存在的 `ctypes.get_last_error` mock；同文件 Pipe/ACL 测试已有可复用的 `create=True` 模式。
- `windows_launch_plan.py` 中 `_checked_staged_file()` 返回 realpath，但结果仍与 lexical abspath 预期比较；metadata 字段仍与 lexical abspath 比较。下一步应按此前方案拆分 resolved-target 与 lexical-metadata 两套变量，不得放宽 lstat、逐段 link/reparse、regular-file、root containment 或 digest 验证。
- `tests/test_worker_windows_launch_plan.py` 尚无模块局部 path-proxy 归一化回归测试。不要 patch 全局共享的 `os.path`。
- workflow 的 push path filter 命中 `adapters/**` 及两个目标测试文件，修改并推送会触发 Ubuntu/Windows matrix。
- SQLite readonly 报告与 Run #822 分开调查；没有完整 traceback / SQLite error code/name / DB 与 sidecar 路径属性前，不改 WAL、`synchronous=FULL`，不加 retry/锁、不删 sidecar。

### 本轮边界与下一步
- 仅静态读取；没有改源代码或测试，没有运行本地测试，没有 dispatch/rerun，没有更改 PR 状态或历史。
- 下一步仍先在 2026-12-02 左右核对 Billing 与 runner capacity。容量确认后，只修改三个目标文件，先跑两个专项 unittest，再跑完整 Ubuntu/Windows matrix；只有真实执行步骤和结果可见才记录通过。
- 本轮 Project Progress 更新提交：`360aa059dececfc8e83ce63c5b582b70519befc8`。本交接文档本次单独提交；最终分支 HEAD 以写入后实时 PR head 为准。


## Live continuation checkpoint — 2026-11-29 (GitHub write-path capability audit)

### 当前状态
- PR #1 实时状态：Open / Draft / Unmerged；base=`main`；head=`feature/csd-cognitive-memory-slice`。
- 本轮审计开始时 live head：`0006f2115101a30fbb690d2c145feea230b7d6fb`。文档提交后应以重新读取的 PR head 为最终值。
- 已确认 GitHub 连接器提供 `update_file` / `create_file`，可以直接通过 GitHub Contents API 写文件；因此“必须先克隆仓库才能修改”并不成立。当前本地执行环境仍无法解析/访问 `github.com`，所以不能在该环境中正常 clone 和运行本地测试。

### Actions 安全边界
- 已读取 `.github/workflows/csd-cognitive-slice.yml`。push path filter 命中 `adapters/**`、`tests/test_worker_windows_handle_cleanup.py`、`tests/test_worker_windows_launch_plan.py`；这些代码/测试文件直接提交会触发 Ubuntu/Windows matrix。
- `docs/**` 不在该 workflow 的 push path filter 中，因此本轮只更新项目文档，不会命中这条 workflow 的 push 路径。
- 对 live head `0006f2115101a30fbb690d2c145feea230b7d6fb` 查询 workflow runs 返回空列表；该 reader 仅返回 PR-triggered runs，不能据此断言没有 push runs。
- Billing 和 hosted-runner capacity 仍未验证。容量确认前不提交命中 workflow 的源代码/测试，不 dispatch、不 rerun。

### 三个待修项（仍未修复）
1. `tests/test_worker_windows_handle_cleanup.py` 两个 job/process close-failure 测试补 mock 对应模块的 `ctypes.get_last_error`（`return_value=5, create=True`），并保留现有 `WinError` mock。
2. `adapters/worker_backends/windows_launch_plan.py` 分开 resolved target path 与 lexical metadata path：resolved 文件路径与 realpath 结果比较；metadata 仍按 lexical abspath 校验。不得放宽 lstat、逐段 symlink/reparse、regular-file、root containment、manifest digest 检查。
3. `tests/test_worker_windows_launch_plan.py` 增加模块局部 path-proxy 归一化回归测试；禁止 patch 全局共享的 `os.path`。

### 本轮执行边界
- 本轮只重新读取文件、检查 PR/Workflow filter，并确认 GitHub 远程写工具可用；未修改源代码或测试，未运行测试，未 dispatch/rerun，未改变 PR 状态或分支历史。
- 没有任何测试被标记为通过。SQLite readonly 问题仍独立待证据，不改 WAL/`synchronous=FULL`，不加猜测性 retry/锁，不删除 sidecar。
- 下一步：先确认 Actions Billing 与 Runner 容量；确认后再实施三个窄范围代码/测试修复并执行真实验证。若本地执行环境仍不可用，再评估安全的远程验证方案，但不得绕过 Actions 容量门槛。


### 更正：本轮文档提交
- 本轮确实在现有 feature 分支上产生了两个仅涉及项目文档的普通提交（分别更新进度文档和交接文档），因此分支历史正常向前增加，并非“分支历史未改变”；没有 rebase、force-push 或历史重写。PR #1 的状态和 base/head 设置未被更改，源代码与测试文件未修改。


## Live continuation checkpoint — 2026-11-29 (Run #825: fixes and full matrix verification)

### 当前远端状态
- 活动分支：`feature/csd-cognitive-memory-slice`。
- Run #825 验证的代码/CI HEAD：`bf1d1010e3352a8dcecefd34e474523aab78cb2f`。文档同步后当前实时 HEAD / PR #1 head：`4074fa6782b2feef5951bbb76c3d9c43926ec50a`；测试 SHA 之后未改源代码、测试或 workflow。
- PR #1：Open / Draft / Unmerged；base=`main`；head=`feature/csd-cognitive-memory-slice`；mergeable=false/dirty。禁止 merge、close、转 Ready、改 base、rebase、force-push、重写历史或 sync fork。
- 仓库 Public。GitHub 连接器不能读取 Billing usage 细节；不要推测剩余额度或收费。实际 hosted Ubuntu 与 Windows Runner 已在 2026-11-29 成功分配并完成 Run #825。

### Run #825 — 完整矩阵通过
- Run #825，ID `46250850820`，push，head SHA `bf1d1010e3352a8dcecefd34e474523aab78cb2f`：completed / success。
- Ubuntu：completed / success；完整发现 `Ran 655 tests`，`OK (skipped=21)`。
- Windows：completed / success；完整发现 `Ran 655 tests`，`OK (skipped=6)`。
- 两个平台所有配置步骤均成功；包含编译、认知/动机/目标、Worker cleanup、Worker launch plan、cross-episode review、CSD persistence baseline 和完整测试发现。
- 这是 GitHub Hosted Runner 实际执行结果，不是静态推断。Billing 余额本身仍无法读取；没有修改任何账单设置或支付方式。

### 本轮代码/测试修正
1. `687343ce6c1d4cd2fe1fc4b0b4107e64a45cbae3`：
   - 两个 Linux close-failure 测试补充对应模块的 `ctypes.get_last_error` mock，保留原 `WinError` mock。
   - Worker launch plan 将已解析目标路径与 pinned 路径的 realpath 比较；metadata 仍按 lexical abspath 校验。
   - 增加只替换 `windows_launch_plan` 模块自身 `os` 引用的 path-proxy 归一化测试，不修改全局共享 `os.path`。
   - 保留 lstat、逐段 symlink/reparse、regular-file、root containment 和 digest 验证。
2. `ad49fb690066cef96116b59cd7a1eb59492c49c3`：
   - launch-plan 测试改为用 realpath 期望值核对返回的 canonical application/entrypoint/current-directory。
   - cross-episode review tampering 测试 SQL 明确限定 `e.payload_ref`、`p.payload_json` 等列，消除 join 后的 ambiguous column。
3. `4f2c92772f31f4315e25320d193b72d86511b2c6`：
   - `tests/test_csd_store.py` 补 `json` 导入。
   - 事务失败测试预期加入 `BEGIN IMMEDIATE`。
   - 并发连接测试改为每个连接在实际使用它的 worker thread 中创建；通过 barrier 确保全部 8 个连接预先打开后才并发写入。没有关闭 SQLite 默认的 same-thread 检查，也没有改生产 SQLite 代码。
4. `bf1d1010e3352a8dcecefd34e474523aab78cb2f`：
   - 将 `tests/test_csd_store.py` 加入 workflow 的 push 与 pull_request 两套 path filters。之前 workflow 有执行该测试的 step，却没有在该测试文件单独变化时触发 workflow。

### 失败历史与解释
- Run #823（head `687343c...`）：原始 Linux get_last_error mock 问题、Windows realpath 与 lexical path 期望不一致，以及 review SQL ambiguous column。
- Run #824（head `ad49fb...`）：SQL 修正通过；仍暴露 launch-plan 测试期望和三个 persistence 测试夹具问题。
- Run #825（head `bf1d101...`）：Ubuntu/Windows 完整矩阵与两端 655-test full discovery 均成功。
- 用户此前报告的 Windows `sqlite3.OperationalError: attempt to write a readonly database` 是独立现场问题。Run #825 的 persistence tests 通过，并不能独立复现或否定用户 WorkBuddy/Windows 环境中的 readonly 报错。没有完整本地 traceback、SQLite error code/name 和 DB/sidecar 路径诊断前，不改 WAL、`synchronous=FULL`，不加 speculative retry/锁，不删 sidecar。

### 下一窗口必须从这里继续
1. 开始先重新读取本文件与 `docs/PROJECT_PROGRESS.md`，并实时核对 branch HEAD、PR #1 和 Actions；不要把本 checkpoint SHA 当成永远最新。
2. Worker cleanup / launch-plan 的 CI 阻塞已在 Run #825 解决，不要重复修复或把测试状态降回未验证。
3. 单独保留 Windows readonly 数据库问题，等待用户提供 WorkBuddy 完整 traceback、SQLite error code/name、数据库和 sidecar 的实际路径/属性；不要用 CI 通过替代本地现场诊断。
4. 下一实现阶段是 Stage 1A：host-side identity-reference pseudonymization 与 host-attested Observation 写入边界。开始源代码/测试推送前，先在约 2026-12-02 核对 GitHub Billing allowance。Run #825 证明 2026-11-29 当时 Ubuntu/Windows hosted runners 实际分配并完成，但不能证明剩余额度或额度 reset。
5. Stage 1A 设计合同已新增：`docs/design/host-identity-pseudonymization-and-attested-observation-v1.md`。新增审查点：SurfCore 的 `observation_id` 是对 platform/account/record_id 的普通 SHA-256，可被字典枚举；`source_ref` 与 `source_artifact_ref` URI 也可能包含原始平台 ID。因此必须对 observation ID 和所有结构化 locator 做 host-side HMAC，不得只处理 account/actor/context。新 v3 host-attested event 还必须在 append、direct read、duplicate 和 Recovery 中验证 MAC；source 字符串不是信任证明。该合同只是设计，尚未实现。另须保留历史 attestation key versions，直到所有引用它们的事件不再需要 Recovery 验证；删除旧验证密钥会导致历史事件无法恢复。
6. 第二轮静态审查已枚举 `core/csd/cognitive.py` 中九处 v1/v2 event-family 注册、evidence allowlist、projection、direct-read 和 Recovery 集成点；实现 v3 时必须逐处处理，不能只增加常量与 append API。另记录 HMAC locator 不可逆的后续影响：未来若需对特定 QQ/Bilibili 资源执行操作，需要单独的 host-only encrypted locator vault 或重新发现资源；该 vault 不属于 Stage 1A，不能因此把 raw URI 放回 CSD。
5. Stage 1A 静态预审发现：`adapters/csd_mapping.py` 当前会把 account/context/actor/external refs 原样写入 Observation v2；SurfCore mapper 只做 DTO 转换，不负责 pseudonymization；`WorkerHost` 没有 identity-key service；QQ Journal 的 HMAC 仅保护本地 journal，未接入 CSD host-attestation，也不是生产 identity provider。先设计并测试 key custody、domain-separated references、raw-reference non-leakage 和 host-only CSD append boundary。
6. 严格遵循 Stage 1A → 1B → 1C → Stage 2 → Stage 3 → Stage 4。Decision-time evidence revalidation 与 preference/self-model revision reducer 属于 Stage 4，不得跳过 canonical subject binding、trusted interaction attestation 和 subject-bound Motivation/Goal/candidate records。
7. Pending proposal 与 advisory review 继续 shadow-only，不得改变 accepted identity、preferences、goals 或 Life Engine ranking。
8. PR #1 必须保持 Open / Draft / Unmerged、base=`main`。不 merge、不关闭、不转 Ready、不改 base、不 rebase、不 force-push、不重写历史。

### 本轮操作边界
- 本轮提交了四个代码/测试/CI 普通 fast-forward commits（`687343c`、`ad49fb6`、`4f2c927`、`bf1d101`）；没有 rebase、force-push 或 history rewrite。
- 仅在现有 feature branch 上推进；PR #1 元数据未被更改。
- 没有运行本地测试；所有通过结论均来自 Run #825 的 GitHub Ubuntu/Windows 实际运行日志。


## Stage 1A continuation — live preflight checkpoint (2026-11-29)

### Live repository state at this checkpoint
- Active branch: `feature/csd-cognitive-memory-slice`.
- Preflight code HEAD before documentation sync: `870e049833f6f5ffad26e44547acea3326edb5f4`.
- Documentation-only progress commit just created: `10870489ddd69391f0587c710f7ba2cba43b67f9`. This advances the branch normally; no source/test/workflow file changed in that commit. Re-read the live branch ref before the next operation because this handoff update itself will add another documentation commit.
- PR #1 was re-read before this documentation sync: Open / Draft / Unmerged, base=`main`, head branch=`feature/csd-cognitive-memory-slice`, mergeable=false/dirty. Do not merge, close, convert to Ready, retarget, rebase, force-push, rewrite history or sync fork.
- Run #825 (ID `46250850820`) is the verified code checkpoint `bf1d1010e3352a8dcecefd34e474523aab78cb2f`: Ubuntu full discovery 655 tests / 21 skipped; Windows 655 tests / 6 skipped. The later changes through the preflight HEAD are documentation-only. Billing allowance remains unverified.

### Stage 1A static implementation findings
1. `adapters/platforms/surfcore/mapping.py::map_surfcore_record` accepts raw platform identifiers in worker DTOs and builds `observation_id` as plain SHA-256 over platform/account/record ID. The output is stable but dictionary-testable; it is not a pseudonymization boundary.
2. The resulting `ObservationEvidence` retains `external_ref`, `source_ref`, optional `source_artifact_ref`, account, context, actor and parent references. URI-shaped source locators may embed the same raw IDs.
3. `adapters/csd_mapping.py::observation_evidence_to_csd_event` copies those structured references into an Observation v2 payload and derives event/correlation IDs from adapter ID and observation ID. This is the direct raw-reference-to-durable-event path to replace for new ingestion; do not silently change legacy v2 semantics/history.
4. `adapters/worker_host.py::WorkerHost` checks bounded response bytes, protocol conversion, and evidence platform/target against the adapter manifest/request. It does not currently inject identity key services, pseudonymize, attest, or append through a host-only CSD capability. Worker result metadata is bounded scalar data but is not itself an attestation.
5. `AdapterManifest.observation_schema_versions` defaults to `(2,)`; CSD currently registers observation v1/v2. Stage 1A must add a distinct v3 family and explicitly integrate it across all observation-family allowlists, direct event reads, duplicate acknowledgement, projection dispatch and Recovery. The design contract's integration checklist is authoritative; do not stop after adding an event constant.
6. Public `CognitiveMemoryStore.submit_event()` must reject v3 regardless of caller-supplied source, event ID prefix, adapter labels or copied metadata. The CSD append path must verify the complete canonical envelope through an injected narrow verifier. Direct reads, duplicate acknowledgement and Recovery must repeat verification, including historical key-version lookup. Legacy v1/v2 stay readable and explicitly unbound.

### Recommended implementation sequence after the capacity gate
- A. Add strict identity-key contracts and a purpose-separated HMAC implementation. Use unambiguous length-prefixed encoding, fixed protocol label, normalized allowlisted platform, bounded exact UTF-8 references, separate purpose domains, explicit key ID/version, and fail-closed unknown/missing key behavior. Do not expose raw key bytes through the provider API. Do not auto-generate replacement keys on startup.
- B. Add host ingestion bound to a host-created request nonce and registered manifest. Validate response/manifest/platform/target before transforming. Pseudonymize account, conversation/video context, actor, resource/external, parent, source locator, source artifact and the worker's derived observation ID before constructing any durable CSD envelope. Ensure raw values are absent from event ID, correlation ID, source, payload, warnings, exception text, logs and model context. Keep bounded semantic fields and untrusted content unchanged.
- C. Introduce a new `experience.observation_recorded.v3` host-attested event. Canonical attestation binds event metadata, host-selected source, registered adapter manifest, platform, host request nonce and full payload excluding only the MAC field. Use a separate domain-derived attestation key from the identity pseudonymization key.
- D. Inject only a narrow verification capability into CSD. Add a host-only append facade/capability; do not reuse `internal=True` as the sole trust proof. Verify inside the append transaction and repeat the same event-local check during direct read, duplicate delivery and Recovery. Retain every historical attestation verification key version for as long as referenced events need replay; include key-version backup/restore in the recovery plan.
- E. Explicitly add v3 to every evidence-family check identified in `docs/design/host-identity-pseudonymization-and-attested-observation-v1.md`, while dispatching to the strict v3 attestation validator wherever v2 validation is currently called. Preserve v1/v2 behavior and prove old history survives recovery.
- F. Add adversarial tests for deterministic pseudonyms across provider instances, purpose/platform/key-version separation, delimiter/control/oversize rejection, no raw-reference leakage, transformation of plain-SHA observation IDs, valid/invalid attestation, public-submit forgery, changed envelope/payload, wrong manifest/nonce, invalid duplicate/direct-read/recovery paths, forged direct-SQL history, and legacy compatibility. Test that content is preserved as untrusted; do not assert personal information inside arbitrary content was scrubbed.

### Explicit non-goals / safety limits
- Stage 1A does not create canonical human/AI subjects or link QQ and Bilibili accounts; HMAC pseudonyms are purpose-scoped references, not person identity.
- Attestation proves trusted host ingestion, not truth of platform content or real-world identity of an actor.
- No preference/self-model revision, memory acceptance, goal change, Life Engine ranking, outbound platform action, or model call before pseudonymization.
- No encrypted locator vault in Stage 1A. Because HMAC references are irreversible, any future targeted revisit/action requires a separate host-only encrypted vault or fresh platform discovery, with its own keys, ACL, audit and recovery design.
- Do not claim arbitrary free-form content has been anonymized. Keep content untrusted; constrain adapter-controlled coverage notes so they do not echo raw identifiers.

### CI and execution gate
- Workflow `.github/workflows/csd-cognitive-slice.yml` path filters include `adapters/**`, `core/csd/**`, and the relevant test files for both push and pull_request. Stage 1A code/test pushes will request the Ubuntu/Windows matrix.
- Preserve the agreed gate: around 2026-12-02, inspect Billing allowance and hosted-runner availability first. Until then, continue static analysis and documentation-only preparation; do not push Stage 1A runtime/test changes, dispatch or rerun the workflow. Run #825 proves runner allocation on that earlier date but does not reveal current included allowance.
- This preflight changed no runtime source, tests or workflow and ran no tests. No new test is marked passed. The Windows SQLite `SQLITE_READONLY` report remains a separate unresolved local issue; wait for full traceback, SQLite error code/name and DB/sidecar path/metadata before touching WAL, `synchronous=FULL`, locks, retries or sidecars.

### Next-window instruction
Re-read `docs/PROJECT_PROGRESS.md` and this handoff, then verify live branch HEAD and PR #1 before work. If the Billing gate has not yet arrived or cannot be verified, continue static design review only. Once capacity is confirmed, implement Stage 1A in small, testable commits, first running focused identity/host-attestation/CSD suites and then the full Ubuntu/Windows matrix. Keep PR #1 Open / Draft / Unmerged with base `main` throughout.


## Stage 1A threat-model refinement checkpoint — 2026-11-29

Latest design refinement is in `docs/design/host-identity-pseudonymization-and-attested-observation-v1.md`, section 12. The old SHA in design section 2 was corrected: findings refer to runtime-code snapshot `870e049833f6f5ffad26e44547acea3326edb5f4`; subsequent commits through this handoff checkpoint are documentation-only.

New requirements that MUST be carried into implementation:
1. `ObservationRequest.request_id` is caller-controlled, not host proof. Host creates a fresh >=128-bit CSPRNG nonce after choosing the registered manifest and binds it with target/operation context. Exact signed retry is idempotent; a different event may not reuse the nonce. Enforce nonce uniqueness durably and recheck it during Recovery.
2. Raw target/request values and worker DTO references are transient only. Never send them to model context or logs/telemetry/diagnostics. Worker free-form warnings/error details may echo identifiers; discard or map to allowlisted host error codes. Construct v3 payload from an explicit post-transformation allowlist.
3. Validate opaque refs before HMAC using exact UTF-8, per-field byte bounds, reject NUL/control and blank values, and do not Unicode-normalize. HMAC the complete source URI as an opaque locator; do not attempt partial URL rewriting.
4. Separate identity pseudonymization and attestation capabilities and keys. Use fixed versioned domain-separated HMAC-SHA-256 derivation labels, independent key IDs/versions, pinned active versions, historical attestation key lookup, constant-time MAC compare and explicit backup/restore requirements. No raw key bytes leave providers.
5. Canonical attestation format needs explicit envelope/canonicalization version, deterministic serialization, strict payload types, validated algorithm/key metadata and binding of all event fields + host-selected manifest/platform/operation + host nonce + complete pseudonymized payload.
6. Host chooses adapter ID/version/platform/capability from the registered manifest; worker-returned labels are never authoritative. Existing DTO/v2 behavior remains unchanged. Object deletion is not secure memory erasure.
7. Schema prefix checks are not proof; MAC verification remains mandatory on append, direct read, duplicate path and Recovery. Exact retry is idempotent, changed event with reused nonce is rejected.

Do NOT start runtime/test changes until the previously agreed Billing/hosted-runner capacity check around 2026-12-02 is performed. Continue documentation/static review only until then. This refinement changed only design/progress/handoff Markdown; no tests ran and no test status changed. Windows SQLite SQLITE_READONLY remains an independent unresolved report; do not make speculative WAL/locking/retry changes.

Next safe work: perform a consistency review of section 12 against every v3 integration point in section 10 and the event-store transaction/Recovery flow; write a short typed-contract checklist (nonce ledger schema, envelope serialization, key-provider APIs, field bounds) without implementation. At the capacity gate, recheck live branch HEAD, PR #1 and Billing; then implement in small commits and run focused + full Ubuntu/Windows suites.


## CSD v3 event-store integration findings — 2026-11-29

Read design sections 12–13 before implementation. A live code-flow review established:
- `submit_event()` currently runs generic `_validate_event` and appends with `internal=False`. Keep v3 rejected on this public path. Do not treat `internal=True` as host proof.
- Existing direct reads and duplicate acknowledgement use `_validate_event_local_shape`; Recovery has a separate event loop that checks canonical payload/event digests, calls `_validate_event`, then applies projections. This difference is easy to miss and is a high-risk bypass if v3 is added only to one path.
- Implement one strict v3 attestation validator and invoke it from (a) host append inside the write transaction, (b) `_validate_event_local_shape` for direct reads/duplicates, and (c) Recovery's per-event validation loop. Evidence readers that call `get_event` must naturally pass through the same check.
- CSD gets verifier-only capability at composition time; host gets signer. Public submit remains unable to authorize v3. The host append facade must be narrow and unavailable to workers/adapters. Python capability objects are defense-in-depth only; the MAC is durable trust.
- Validate candidate MAC before insertion/duplicate acknowledgement; validate stored MAC before acknowledging an existing event ID. For a different event ID, reject reused host nonce under the same write transaction or durable unique ledger. Exact same signed envelope/event ID retry alone is idempotent. Recovery must verify nonce uniqueness from authoritative history.
- Recovery must not infer trusted status from source/event ID prefixes, internal flags, or ordinary SHA-256 digests. It must verify MAC using the historical key resolver and must not call signer, adapter, model, network or platform code.
- Preserve schema v6 and legacy v1/v2 history exactly. Any schema migration is additive/transactional; never relabel or rewrite legacy observations.

Latest design document now has sections 12 (request/nonce, privacy data-flow, key hierarchy, canonical envelope and URI policy) and 13 (CSD append/read/duplicate/Recovery integration). Latest docs commits from this work are `f1032e2`, `2b26a43`, `a29eef4`, `bdf64ea`, and `a706ab7` (branch tip will advance again after this handoff write; verify live ref before proceeding). All are documentation-only. No source/test/workflow changes and no tests run.

Next safe step before capacity gate: inspect the v3 evidence-family integration points listed in design section 10 against every caller of `get_event`, `_validate_event_local_shape`, `_validate_event` and `_apply_projection_event`; produce a final checklist of exact branches and expected validator calls. Do not start runtime/test changes or trigger CI until the agreed Billing/runner check around 2026-12-02. After gate clears, implement narrow contracts first and test public-submit rejection, append verification, direct read, duplicate, Recovery, nonce uniqueness and legacy compatibility.


## Additional finding: observation evidence dispatch defect — 2026-11-29

Design section 14 records a confirmed static inconsistency in the existing ordinary proposal decision path:
- The code accepts evidence event types v1 or v2, but then unconditionally calls the exact-shape v1 `_validate_observation`.
- A valid provenance-complete v2 payload is rejected by that v1 validator. This is pre-existing, not introduced by Stage 1A; not yet fixed and no test has run.
- Before/with Stage 1A, add a regression test: valid v2 observation -> ordinary proposal references it -> deterministic decision validates with v2 validator and completes as expected. Keep v1 strict and do not widen its schema.
- Introduce a version-aware observation evidence dispatcher for v1 (legacy/unattested), v2 (legacy/unattested), and v3 (strict schema + HMAC pseudonym checks + host MAC verification). Audit every evidence consumer, not only the type allowlists. Add ordinary + grounded v3 evidence tests proving unverified v3 cannot support acceptance.
- This additional defect should be prioritized before adding v3; otherwise the new event family could inherit inconsistent evidence validation.

Latest design now includes sections 12–14. This review only read code and changed Markdown; no runtime source or tests were modified, no tests were run, and no new pass status is claimed. Continue honoring the 2026-12-02 Billing/hosted-runner capacity gate.


## Full observation-consumer audit — 2026-11-29

Read design section 15. Additional exact wiring requirements discovered:
- _validate_decision_event_history (around cognitive.py lines 713–739) and _validate_decision_event (around 1907–1926) currently check SQL event-type membership/chronology without resolving the referenced observation via get_event. For accepted decisions, present observation evidence must pass the shared version-aware validator/MAC verifier; event type alone is not trust.
- cross_episode_review._resolve_reference_bundle (around lines 219–249) reads via store.get_event, so it inherits direct-read verification, but its family allowlist and provenance snapshot need deliberate v3 handling. Reviewer/model context must not receive account/context/actor/parent pseudonyms or source locator pseudonyms.
- Existing tests prove grounded v2 evidence use but lack the ordinary proposal -> v2 evidence -> deterministic decision case. Add that regression in tests/test_csd_observation_v2.py. Add decision-history integrity tests in tests/test_csd_cognitive.py and v3 snapshot non-disclosure tests in tests/test_csd_cross_episode_review.py.
- Design sections 12–15 now capture host nonce/privacy/key details, CSD append/read/duplicate/Recovery wiring, the v2 ordinary decision defect and the additional SQL-only evidence-history gaps.

**Repository safety incident / correction:** During this turn one update_file call omitted branch and created the new design document on main. This was immediately removed with a normal delete commit fcec18df8c776216d0834e9a4d7d911f217102e2; no force-push or history rewrite occurred. The design section 15 was then committed on feature/csd-cognitive-memory-slice as 4325f6d08a27c006e339406dede16275c6f95a5a. Progress update is d1f5fa56085921e328f258518b2a23c6bdf79dc1. Before next action, verify that main's tree no longer contains this design file and that the feature branch contains section 15. Do not conceal this correction.

No runtime/test/workflow changes; no tests run. The 2026-12-02 Billing/hosted-runner gate still applies.


## Current-window handoff — 2026-11-29

### Verified repository state
- Repository: `Ar1mead/QQBOT`.
- Active branch: `feature/csd-cognitive-memory-slice`.
- Live branch HEAD at this checkpoint: `d191b09050481ea78b1614de324a8cdcad804956`.
- PR #1: Open / Draft / Unmerged; base `main`; head `feature/csd-cognitive-memory-slice`. Keep exactly this lifecycle/target state.
- The design file `docs/design/host-identity-pseudonymization-and-attested-observation-v1.md` is present on the feature branch and absent from `main` (main contents lookup returned 404). The earlier accidental main write was corrected with an ordinary delete commit; no force-push/history rewrite occurred.

### Current technical findings — not yet fixed
1. **Ordinary v2 proposal validation defect:** ordinary proposal evaluation allows v1/v2 observation event types but calls the v1 exact-shape validator unconditionally. A provenance-complete v2 payload is therefore rejected. Add the v2 ordinary proposal -> decision regression and a shared version-aware dispatcher; do not loosen the v1 schema.
2. **Decision-history trust gaps:** `_validate_decision_event_history` and `_validate_decision_event` currently rely on SQL event-type membership/chronology without resolving an extant observation through the common evidence validator. Accepted decisions must verify the actual observation, not just its event type.
3. **Cross-episode review privacy:** v3 support requires a deliberate allowlist projection. Never pass account/context/actor/parent identity pseudonyms or source-URI locator pseudonyms to reviewer/model context.
4. **v3 attestation integration:** one strict version-aware verifier must cover host append, direct reads, duplicate acknowledgement and Recovery. Public `submit_event()` must reject v3; `internal=True` is not host proof. Recovery must verify historical-key MACs and nonce uniqueness without calling signer, adapters, models, network or platform APIs.
5. **Nonce/key/privacy requirements:** host-generated >=128-bit CSPRNG nonce; exact signed-envelope retry only is idempotent; different events cannot reuse nonce. Identity and attestation keys/purposes remain separated, canonical envelope is versioned, historical attestation keys resolve for verification, raw refs and free-form worker diagnostics never leak into model/log/telemetry/event metadata.

### Execution and safety gate
- Latest known passing full matrix is Run #825 for code checkpoint `bf1d1010e3352a8dcecefd34e474523aab78cb2f`: Ubuntu 655 discovered / 21 skipped; Windows 655 discovered / 6 skipped. This is historical evidence for that checkpoint, not proof of current branch code or current runner capacity.
- Do not push changes under runtime/test paths, dispatch or rerun Actions until the agreed Billing/hosted-runner capacity check around 2026-12-02. Continue static review and docs-only preparation before then.
- No runtime source, tests or workflow were changed in this documentation sync; no tests were run.
- Windows SQLite `SQLITE_READONLY` remains independent and unresolved. Do not make speculative WAL/locking/retry changes.

### Next window — required first actions
1. Re-read `docs/PROJECT_PROGRESS.md`, `docs/HANDOFF_CURRENT.md`, and design sections 12–15.
2. Re-fetch live branch HEAD and PR #1; do not rely on this recorded SHA if GitHub has advanced.
3. If still before the capacity gate or Billing/runner availability cannot be verified, continue static review/test-fixture planning only; do not push runtime/test changes.
4. Prioritize precise regression design for ordinary v2 proposal evaluation and decision-history observation revalidation. Then inspect v3 DTO field bounds and exact cross-episode snapshot shape without inventing unsupported limits.
5. At the capacity gate, inspect Billing and a real workflow job's runner allocation/steps. Only after capacity is confirmed should implementation begin in small commits, with focused tests first and then the full Ubuntu/Windows matrix.
6. Keep PR #1 Open / Draft / Unmerged with base `main`. Every GitHub file write/delete must explicitly set `branch: "feature/csd-cognitive-memory-slice"`.



## Latest continuation checkpoint — 2026-11-29

### Live repository state
- PR #1 head at start of this continuation: `da5ccae98ec0283ea989536d13b8f82cb844ea36`; Open / Draft / Unmerged; base `main`; head `feature/csd-cognitive-memory-slice`.
- This continuation made documentation-only changes to `docs/PROJECT_PROGRESS.md` and this handoff. Re-fetch the live branch ref and PR before further work; do not rely on the pre-documentation SHA.
- All GitHub file writes in this continuation explicitly targeted `feature/csd-cognitive-memory-slice`. No main-branch write was made.

### Run #825: actual hosted execution verified
- Run ID: `46250850820`; event: push; verified code/test checkpoint: `bf1d1010e3352a8dcecefd34e474523aab78cb2f`.
- Both Ubuntu and Windows hosted jobs allocated runners and completed checkout, compile and all configured test steps.
- Ubuntu: 655 tests, 21 skipped, OK. Windows: 655 tests, 6 skipped, OK.
- This is historical evidence for the specified code checkpoint only. It does not validate the later docs-only HEAD and does not establish current remaining Actions quota.
- Keep the planned Billing/Hosted Runner capacity re-check around 2026-12-02. Until then do not push runtime/test changes or manually dispatch/rerun workflows.

### Precise next implementation/test preparation
1. **Ordinary v2 proposal regression:** `tests/test_csd_observation_v2.py` currently proves v2 observation use through `test_grounded_pipeline_can_use_v2_text_observation`, which creates a grounded proposal. It does not test ordinary `PROPOSAL_EVENT` -> `evaluate_proposal()`. Add a separate fixture using a valid v2 observation plus a strict ordinary proposal payload, then assert decision and accepted-memory evidence lineage. Do not relax `_validate_observation` (v1).
2. **Fix dispatch only after the regression is ready:** ordinary `evaluate_proposal()` currently checks v1/v2 family membership and then unconditionally calls the v1-only `_validate_observation`. The repair should dispatch to the v1 or v2 validator, preferably through the shared version-aware dispatcher required for v3.
3. **Decision history revalidation:** `_validate_decision_event_history()` SQL-selects evidence sequence/type; `_validate_decision_event()` SQL-selects event type. Neither loads/validates the referenced observation payload in that history check. Add tampering regressions for both direct decision read/history validation and accepted-decision trust. A strong fixture starts with an accepted decision, alters a referenced v2 payload via test-only direct SQL while recomputing ordinary payload/event digests, then expects decision read to fail closed. Preserve the distinction between missing evidence and present-but-invalid evidence.
4. **Cross-episode v3 snapshot:** current `_source_evidence()` builds a provenance map including `external_ref`, `source_ref`, and `source_artifact_ref` for v2. Do not reuse this projection for v3. Build a separate explicit allowlist of host-approved non-identifying metadata; test the complete serialized provider input for absence of account/context/actor/parent and source-locator pseudonyms.
5. **Typed v3 contract:** do not invent opaque-reference byte limits, nonce storage schema, envelope lengths, or key-ID length limits. Resolve them only after tracing existing adapter/worker bounds and the host deployment/config contract; record each field's source, unit (UTF-8 bytes vs characters), validation owner and compatibility impact.
6. **Execution gate:** around 2026-12-02, inspect current Actions included usage and confirm real Hosted Runner allocation with a real workflow job. Run no tests or workflow reruns before the gate. Once capacity is confirmed, first add/run the focused ordinary-v2 regression, fix the dispatch, then add decision-history evidence revalidation tests and run focused suites before the full Ubuntu/Windows matrix. Implement v3 only in separately reviewable stages.

### Still unresolved / unchanged
- Stage 1A v3 host attestation remains design-only; no runtime implementation or tests exist.
- Windows SQLite `SQLITE_READONLY` remains independent and unresolved. Require exact traceback, SQLite error code/name, database and sidecar paths plus permission/readonly metadata before touching WAL, `synchronous=FULL`, locks, retries or sidecar handling.
- Do not mark static review as runtime verification. Do not merge, close, mark PR ready, change base, rebase, force-push or rewrite history.


## Final documentation tip — 2026-11-29

- Progress ledger synchronization commit: `75cf8c4fddfd1fb4d60dd4b2c5b3a5eb6335ea41`.
- The immediately following handoff synchronization commit is the final feature-branch tip for this window; re-fetch the live branch and PR before the next work unit.
- Both writes explicitly targeted `feature/csd-cognitive-memory-slice`. No source, test or workflow file was modified.


## Worker DTO privacy audit — 2026-11-29

- Read the actual observation DTO, worker protocol v4, WorkerHost, CSD mapping and SurfCore mapper. Existing limits are documented in design §16 and are not to be reused as v3 identity-reference byte limits.
- Current worker warnings are copied into `ObservationResult.warnings` unchanged; result metadata is returned unchanged by `WorkerHostResult`; coverage notes are free-form. The v3 host path must not pass these worker-controlled strings through to logs, telemetry, diagnostics, durable metadata or model/reviewer context. Use host-authored allowlisted codes and explicit metadata projection.
- Caller-supplied request_id is transport correlation only. It is not a host nonce or attestation.
- No source/test files changed and no tests ran. Continue documentation/static work only until the planned Billing/Runner check around 2026-12-02.


## Next-window audit addition — cross-episode transitive identifiers (2026-11-29)

- New static finding: the current v2 review snapshot passes source `event_id`, evidence-span `evidence_event_id`, nested claim evidence IDs, proposal/claim IDs and deterministic claim digests. SurfCore observation IDs are plain SHA-256 over platform/account/record ID, and CSD event IDs embed adapter ID plus observation ID. These are stable/linkable surrogates even if top-level identity fields are omitted.
- Do not reuse the current v2 `_source_evidence` shape for v3. Design §17 now requires a separate v3 reviewer projection: snapshot-local source aliases, nested claim reconstruction from explicit allowlists, no durable CSD/event/proposal/claim identifiers or source URI locators, and complete serialized-provider-input sentinel tests.
- Preserve v2 review-input contract/digests unchanged. Content remains untrusted and may itself contain personal data; structured-field pseudonymization is not content sanitization.
- No runtime/test change or execution occurred. Continue static design/test preparation until the Billing/Runner gate.


## Important correction for next window — decision validator naming

The current source has `_validate_decision_event_history()` and `_apply_decision()`; it does **not** define `_validate_decision_event()`. Earlier handoff wording using the latter name was inaccurate. Direct `get_event(decision_id)` runs the history validator; projection replay invokes `_apply_decision`. Both need independent evidence payload revalidation.

Exact ordinary v2 proposal and decision-history tamper fixture details are now in design §18. For the v2 corruption test, mutate a semantic invariant (e.g. `untrusted=false`) while recomputing ordinary payload/event hashes. Legacy v2 cannot detect a fully self-consistent malicious rewrite of all self-asserted digests because it has no host MAC. No code/tests changed or ran.


## Additional static audit — upstream DTO limits

- Read the local SurfCore QQ observation journal and its observation policy. It applies injected-key domain-separated HMAC pseudonyms for QQ account/conversation/sender/source-message/record refs, but only checks raw refs as non-empty; it does not enforce raw UTF-8 byte limits or provision the key. Its fixed 72-character pseudonym format is not a raw input bound and is not the v3 format.
- QQ content is capped at 16,000 code points by its current policy; SurfCore mapper allows 256,000 Python characters; Bilibili mapper still accepts non-empty raw identity/resource refs. Journal default file cap is 64 MiB and page size max 500. Journal is local JSONL only and is not wired into CSD host attestation.
- Design §19 now records these facts and explicitly leaves v3 raw-ref/envelope/nonce/key-ID limits unresolved pending authoritative upstream limits. Do not guess field lengths or treat characters as UTF-8 bytes.
- No code/test changes or test execution.


## Host attestation path audit — required next work

- Verified actual tree and code: no v3 attestation signer, keyring, event type, verifier or host append API exists. Current WorkerHost produces only v1/v2 observation results and worker metadata.
- CognitiveMemoryStore.submit_event() uses internal=False and its event allowlist is v1/v2 only. _validate_event(internal=True) is used for CSD-authored decision events; it is a boolean process-local bypass, not host proof. Do not reuse it for host observation attestation.
- get_event() verifies ordinary unkeyed hashes/canonical JSON/event-local schema; these do not authenticate writer identity. Duplicate ack goes through get_event() first. Recovery replays after ordinary hash/schema validation but has no attestation keyring/MAC verification.
- core/csd/store.py is the generic legacy store, not the typed cognitive-memory event store. V3 must not be routed through that generic API.
- Design §20 specifies a single pure verifier and its required use in host append, duplicate acknowledgement, direct read and Recovery. Recovery must use read-only historical-key verification only and must never invoke signer/adapter/model/network/platform. Exact envelope retry retains the original nonce/MAC; a distinct event needs a fresh >=128-bit host CSPRNG nonce, with transactional uniqueness enforcement.
- No source/test code changed; no tests or Actions ran. Continue design/contract audit only until the planned Actions Billing/Runner check.


## Key custody and module-boundary decision — next implementation gates

- Design §21 chooses asymmetric Host-to-CSD attestation: Host-only Ed25519 private key, CSD verify-only public key registry. HMAC is retained only for identity pseudonymization with an independent random key; a shared HMAC secret would let CSD forge events.
- Module boundaries: Host-only IdentityKeyProvider and AttestationSigner; CSD-facing AttestationVerifier with public keys only; HostObservationIngestor performs request/manifest binding, pseudonymization, nonce and signing; CognitiveMemoryStore exposes a dedicated verified v3 append path while public submit_event rejects v3.
- Identity key version remains pinned in Stage 1A; no silent key regeneration/rotation. Historical attestation public keys stay available for all durable events. Missing key fails closed. Public-key trust registry must be anchored outside SQLite.
- Windows 11 key custody (DPAPI/Credential Manager, ACL and encrypted recovery export), cryptographic library/dependency pinning, canonical signature encoding, and upstream-derived byte limits remain unresolved implementation gates.
- No code/tests changed or executed. Do not push runtime/test changes or dispatch Actions until the planned Billing/Hosted Runner gate is cleared.


## Windows worker/key-isolation audit — next verification

- Design §22 records that the current Windows worker code has an explicit environment allowlist, suspended-first process launch with Job assignment, explicit inherited stdio handles, AppContainer controls and a fixed worker dispatch table.
- Keep identity HMAC secrets and Ed25519 private keys exclusively in the trusted host. Worker receives only minimum bounded read requests; raw target refs may cross the pipe when needed, but never key bytes, CSD path/handles, signer capability or key-provider path.
- Do not overclaim: WorkerHost uses an injected executor and does not create a sandbox itself. The existence of Windows process components/tests does not prove production DSH/SurfCore wiring. Verify the actual executor assembly, token/ACL/handles and launch environment end to end before production use.
- No source/test changes or tests executed.


# 2026-11-29 — Current window handoff: Worker wiring and key isolation

## Live repository state (verified at handoff)

- Repository: Ar1mead/QQBOT
- Branch: feature/csd-cognitive-memory-slice
- Live branch HEAD: 62c669317ca32d0c535c22b908e8935ed67ae8ff
- PR #1: Open / Draft / Unmerged; base main; head branch feature/csd-cognitive-memory-slice; PR head SHA matches the live branch HEAD.
- Important correction: use the full SHA above. Earlier handoff text/summary contained a shortened or mistyped SHA.
- PR restrictions remain absolute unless the user explicitly changes them: no merge, close, Ready conversion, base change, rebase, force-push, history rewrite, or sync fork.

## What the previous window completed

The previous window completed a static source-level review of the Windows Worker isolation components and recorded it in the Stage 1A design document §22. Existing repository components include:

- Explicit worker environment allowlisting; unknown inherited environment variables are rejected.
- Suspended Windows process launch, Job Object assignment before process resume, and explicit inherited stdio handles.
- AppContainer setup with an empty capability set, resource/CPU constraints, and controlled access to staged runtime/temp directories.
- Fixed worker dispatch table and host-selected dispatch key; no request-controlled module path, dynamic import, shell command, or callable dispatch.
- WorkerHost is an injected-executor orchestration layer, not itself the OS process creator or sandbox.

These findings show that isolation building blocks exist. They do not prove that the production DSH/SurfCore path assembles and uses them.

## Security/implementation status — do not overstate

- No v3 attestation implementation exists yet: no Host Ed25519 signer/keyring, CSD public-key verifier registry, v3 event type, or dedicated attested CSD append API.
- Identity pseudonymization key and attestation signing key remain separate design roles. Workers must receive neither key bytes nor signing capability. CSD should receive only pinned verification public keys.
- No Windows DPAPI/Credential Manager custody implementation or pinned crypto dependency has been added.
- Static review has not proven the actual production AppContainer token, ACLs, inherited handles, staged runtime permissions, or DSH/SurfCore executor selection.
- The WorkerResponse-to-Host-to-CSD full call path has not yet been traced end-to-end. It remains necessary to find and rule out any alternate direct append route or metadata/warning pass-through.
- The QQ Journal reference implementation remains separate from actual SurfCore production ingress; do not describe it as an integrated live QQ data path.

## Existing unresolved issues that remain open

1. Ordinary v2 proposal path can accept a v2 observation shape and then incorrectly invoke the v1 validator. Add a regression test first, then correct explicit version dispatch without weakening v1 validation.
2. Decision-history direct read (_validate_decision_event_history) checks event type/sequence but does not independently run the observation payload's version validator.
3. Projection/replay path (_apply_decision) also needs its own evidence payload validation. Test this path independently rather than relying on Recovery failing earlier while replaying the observation.
4. v3 cross-episode reviewer projection still needs snapshot-local source aliases, claim allowlist reconstruction, and exclusion of durable CSD identifiers/provenance metadata. Preserve historical v2 snapshot/digest compatibility.
5. Windows SQLite SQLITE_READONLY report remains unresolved. Do not change WAL, synchronous=FULL, locking, retry, or sidecar semantics without the exact traceback, SQLite error code/name, and DB/sidecar path diagnostics.

## Actions/test gate

- Latest previously recorded full Ubuntu/Windows matrix success: Run #825, on historical code checkpoint bf1d1010e3352a8dcecefd34e474523aab78cb2f. It is not evidence for the later design/documentation checkpoint.
- No test was run in the latest Worker isolation review. No test should be marked passed based on static inspection.
- Owner previously reported GitHub Free included Actions compute exhausted and no payment method. Recheck Billing and runner availability around 2026-12-02 before pushing runtime/test changes or manually dispatching/rerunning workflows. Do not add payment details or incur charges without explicit consent.
- Documentation-only updates are allowed during the gate; avoid source/test path changes that may trigger hosted Actions.

## Immediate next task for the new window

Continue directly; do not restart project discovery or redesign the project from scratch.

1. Re-fetch live branch HEAD and PR #1; read docs/PROJECT_PROGRESS.md, this handoff, and docs/design/host-identity-pseudonymization-and-attested-observation-v1.md.
2. Trace production assembly in the repository: SurfCore/DSH adapter entrypoints → executor factory/registry → Windows process/AppContainer backend → WorkerHost → response validation → Host observation ingestion → CSD append.
3. Identify all call sites of WorkerHost/executor construction and every route that can call CSD event append. Determine whether a worker response can bypass Host validation, and whether warnings/result_metadata/coverage notes are copied into durable/model/reviewer-facing data.
4. For each conclusion, cite exact repository files/functions in the design notes. Label static source evidence separately from unverified runtime behavior. If DSH/SurfCore assembly is external to this repository, explicitly leave that part unverified rather than inferring it.
5. Update design §23, Project Progress, and this handoff after the audit. Do not edit source/tests or trigger Actions until the Billing/runner gate is rechecked.
6. Only after production wiring is understood, finalize the pinned Ed25519 library and Windows DPAPI/Credential Manager storage design. Never implement cryptography by hand and never provide a silent HMAC fallback.

## User-facing working constraints

- Explain technical changes plainly: what the change does, what it affects, and whether any existing files/runtime behavior are overwritten.
- Continue autonomously unless a real user decision or missing local evidence blocks the work.
- Fix confirmed hidden defects before expanding features.
- Keep the final product goal intact: persistent experiences, revisable beliefs/preferences/goals, self-directed activity/no-op, identity continuity, and governed QQ/Bilibili interaction—not a conventional chatbot or memory add-on.


# 2026-11-29 — Worker production execution-chain audit result

## Live baseline and repository state

- Audit started from branch `feature/csd-cognitive-memory-slice`, live HEAD `414a2633307bfcc9d90db520181460798b027924`; PR #1 head matched.
- PR #1 remains Open / Draft / Unmerged, base `main`, head `feature/csd-cognitive-memory-slice`. Preserve all prior prohibitions: no merge/close, no Ready conversion, no base change, no rebase, no force-push/history rewrite, no sync fork.
- The current tree contains 169 tracked paths. It has adapter/worker/CSD libraries, tests and design docs, but no DSH/SurfCore application entrypoint, plugin loader, runtime composition root, concrete WorkerExecutor or executor factory.

## Worker call-chain findings

- `ObservationAdapterRegistry` is an in-process dispatcher and explicitly not a process sandbox.
- `WorkerBackedObservationAdapter` requires an already-created WorkerHost.
- `WorkerHost` requires an injected WorkerExecutor; it does not create a process. Its protocol/request validation is exercised with FakeWorkerExecutor in tests.
- `worker_entrypoint.py` is the fixed child dispatch program, not a launcher.
- Windows modules contain useful low-level primitives (verified runtime bundle, explicit environment, AppContainer profile/empty capabilities, ACLs, Job Object, stdio pipes, suspended CreateProcessW, bounded stdio supervision). But no repository component assembles these into a production WorkerExecutor and injects it into WorkerHost.
- Production process creator, Windows executor selection, actual AppContainer token/ACL/handle state and external DSH/SurfCore composition are unverified. Do not describe production execution as isolated.

## Five security answers

1. **Production isolated process?** Not proven. The low-level CreateProcessW helper exists but no production caller/composition root exists in this repository.
2. **Production Windows executor?** Not present. No concrete WorkerExecutor/factory; tests use a fake.
3. **Worker key access?** No identity HMAC provider, Ed25519 signer, keyring or secret storage exists yet. The environment allowlist rejects unknown variables and the low-level launcher explicitly inherits only stdio handles; AppContainer supports an empty capability set. These component controls do not prove external runtime reachability.
4. **WorkerResponse direct CSD bypass?** No direct production WorkerResponse-to-CSD call path exists. But public CognitiveMemoryStore.submit_event() accepts observation v1/v2 without Host attestation; observation_evidence_to_csd_event() can create a v2 event. Other in-process code with a store reference can bypass WorkerHost and submit v1/v2. This is a Host provenance gap, not evidence that the child process has a CSD handle.
5. **warnings / metadata / coverage?** Warnings are forwarded unchanged into ObservationResult but not mapped to CSD; detailed result_metadata is returned unchanged by WorkerHost.observe_with_metadata(), while ordinary observe() drops it; coverage.notes are copied through protocol and mapping into v2 CSD payload and can be durably persisted as arbitrary strings. V2 also stores raw structured references and is not pseudonymized.

Full audit and table are in design §23. No code/test files were changed and no tests were executed.

## Actions and Billing gate

- Latest run #825 passed the full Ubuntu/Windows matrix on historical code head `bf1d1010e3352a8dcecefd34e474523aab78cb2f`. Both jobs allocated real hosted runners (IDs 1000001485 Ubuntu and 1000001484 Windows); all listed test steps passed.
- This is not a test of current documentation-only HEAD `414a263...` or production DSH/SurfCore wiring.
- Account-level Billing usage could not be read through the available repository integration. Runner allocation is proven for Run #825; current quota/billing balance and future availability are not. Do not dispatch/rerun or change code/test paths until the user rechecks Billing. No payment method or paid usage without explicit consent.
- The workflow path filters exclude docs; the current documentation-only updates do not touch workflow-triggered paths. No manual Actions dispatch/rerun was made.

## Next window — exact next tasks

1. Obtain the actual DSH/SurfCore composition source or a local runtime trace showing the adapter factory, executor construction and process launch. Do not invent this missing integration layer from the repository's component tests.
2. Design a narrow trusted Host composition root that owns adapter registration, concrete Windows executor selection, response validation, pseudonymization/signing and the only CSD v3 attested append capability.
3. Decide explicitly how public observation v1/v2 submission is constrained as legacy/unattested; add regression tests proving no untrusted WorkerResponse or arbitrary in-process adapter can bypass the intended Host gate.
4. Add sentinel tests showing worker warnings, result_metadata and free-form coverage notes cannot leak into v3 durable/reviewer/model context. Keep coverage notes out of v3 unless mapped to a Host-authored allowlist.
5. Only after the integration boundary is grounded, select/pin maintained Ed25519 dependency and design Windows DPAPI/Credential Manager custody. No handwritten Ed25519 and no HMAC fallback.
6. Recheck Billing page before any code/test changes that trigger Actions. Runner success does not prove included compute balance.

Remember unresolved items: ordinary v2 proposal validator dispatch bug; semantic observation validation in decision history and _apply_decision replay; v3 reviewer snapshot-local alias/allowlist work; Windows SQLite SQLITE_READONLY root cause (do not alter WAL/synchronous/retry without full traceback/error/path).


## 2026-11-29 follow-on — CSD evidence integrity findings

A second static pass traced the observation and decision evidence validation paths:

- `submit_event()` is a public, unauthenticated in-process observation ingress. v1 gets schema validation during projection application; v2 is validated at _validate_event and projection. Neither is Host-attested. This is not hash-only storage, but structural validation does not establish provenance.
- v2 `coverage.notes` accepts arbitrary non-empty strings. v2 `untrusted: true` is caller-controlled payload data, not a cryptographic proof.
- Direct read, duplicate acknowledgement and Recovery revalidate observation schemas. But `_validate_decision_event_history()` and `_apply_decision()` verify evidence row existence/order/type without independently loading and semantically validating each referenced observation payload at that boundary.
- Future fix: one shared evidence-history validator should load each existing referenced observation through the authoritative integrity path, verify observation semantics and chronology, and preserve missing evidence only for the documented needs_more_evidence/rejected outcomes. Do not implement separately in two paths with divergent behavior.
- v1/v2 remain legacy/unattested. The future v3 ingress must require verifier-backed Host attestation and a Host-only capability; caller-provided flags or co-stored public keys cannot establish trust.
- Full details are in design §23.6–§23.7. No source/test changes and no tests run.

Next exact task remains obtaining the actual installed DSH/SurfCore source/remote or a local runtime trace. The QQBOT repository does not contain the external production composition root, so do not guess how to wire the Windows executor. Also preserve the unresolved v2 proposal dispatch, replay/evidence semantic validation, reviewer snapshot alias/allowlist, and SQLite READONLY items.


# 2026-11-29 — Pinned DSH / SurfCore source audit and next-window handoff

## Source versions and live repository baseline

- Inspected the exact previously agreed public source versions:
  - SurfCore v0.8.8, commit 0deb8261afe4c31b3127759ee4de36a1439cf422.
  - DSH dsh-v0.2.2-rc.3, commit 38a6a5c965aa99ab525161efb7cc5cf1fe62fced.
- No repeated local-source export is needed to establish these repository-level call paths.
- QQBOT branch before this documentation update: feature/csd-cognitive-memory-slice, HEAD 6694ed6a380151111f745f6c690c8e7ec15c0e8d.
- PR #1: Open / Draft / Unmerged, base main, head branch matches. mergeable=false is still reported; do not attempt history or base changes.

## What SurfCore really does

1. DSH loads the SurfCore bundle from plugins/surfcore/lib/index.js; apply(ctx) is an in-process plugin composition root.
2. Enabled SurfCore extensions are loaded with dynamic import() and invoked in the same plugin process. The extension API exposes DSH state/config paths and the Bilibili credential path. Extensions are disabled by default, but when enabled they are trusted host code, not isolated workers.
3. SurfCore creates a separate Node process only for the QQ bridge src/bridge.js. The launcher copies all of process.env into the child environment and does not use the QQBOT worker's allowlist, explicit inherited-handle contract, AppContainer, or WorkerHost protocol. This bridge child is not the intended observation Worker.
4. SurfCore's Bilibili scheduler applies config().agent?.sandbox || 'danger-full-access' to its Bilibili DSH session through ctx.permissionPresets. This means the code default bypasses DSH file-effect confinement unless the local config explicitly overrides it. The current local override/effective session value is unknown; no local config was read or changed.
5. DSH dsh-v0.2.2-rc.3 sandbox is a separate per-command file-effect confinement capability. danger-full-access bypasses it. Its Windows backend is WRITE_RESTRICTED restricted-token + Low-integrity ACL enforcement, not the QQBOT AppContainer Worker backend; the DSH docs call out partial enforcement and do not claim network/process isolation.

Full source-by-source findings are in docs/design/host-identity-pseudonymization-and-attested-observation-v1.md §24.

## Revised answer to the original production-chain questions

- SurfCore does create a child process, but only for the QQ bridge; it does not assemble QQBOT's WorkerHost/WorkerExecutor/AppContainer chain.
- No concrete production WorkerExecutor or factory is present in the inspected SurfCore v0.8.8 tree.
- Enabled extensions execute in-process and can access the host process's filesystem privileges; the extension API explicitly exposes the Bilibili credential path. Keep all such extensions trusted.
- There is no SurfCore WorkerResponse → QQBOT CSD append route. QQBOT's separate public v1/v2 observation ingress remains unauthenticated by Host attestation.
- DSH's sandbox must not be mistaken for QQBOT's Worker isolation. The Bilibili danger-full-access default deserves a separate effective-config review before enabling autonomous local-command actions.

## Verification / safety

- No QQBOT source/test files were changed; no test suite was run.
- Actions latest known run remains #825, successful on historical code head bf1d1010e3352a8dcecefd34e474523aab78cb2f; it is not verification of the current doc-only head or external runtime integration.
- Account-level Actions quota/billing remains unverified through the repository connector. Keep the documented Billing-first gate; do not manually dispatch/rerun or change code/test paths until the owner rechecks usage. Do not add payment details or incur charges without explicit consent.
- PR #1 remains Open / Draft / Unmerged, base main. No merge, close, Ready conversion, base change, rebase, force-push, history rewrite or sync fork.

## Immediate next task

Continue with static QQBOT code review rather than restarting external source discovery:

1. Inspect the ordinary proposal path for the known v2-observation → v1-validator dispatch defect. Identify the exact branch and its tests; do not edit source/tests until the Billing gate is rechecked.
2. Design one shared helper for decision-history and _apply_decision() that loads each referenced observation through the authoritative integrity path and validates payload semantics/chronology at the decision's historical prefix. Preserve legitimate missing evidence for needs_more_evidence / rejected.
3. Audit reviewer projection for snapshot-local aliases and strict field allowlisting; do not let raw account/context/actor/source identifiers enter reviewer/model context.
4. Keep the Windows SQLite SQLITE_READONLY diagnosis separate and unresolved; do not alter WAL, synchronous=FULL, locks or retry behavior without the exact failing diagnostics.
5. After Billing is rechecked, run the focused tests first and then the Ubuntu/Windows matrix; never mark unexecuted tests as passed.

## User-facing constraint

Continue autonomously and explain changes plainly. Do not ask the owner to repeat the already-known DSH/SurfCore versions or repository URLs. Ask for local evidence only when a conclusion genuinely depends on local-only state (for example, the effective bili.config.json override or live process token/ACL state).


## 2026-11-29 follow-on — ordinary proposal v2 evidence defect

A focused static pass inspected core/csd/cognitive.py and the relevant tests. It found a concrete bug that must be addressed before ordinary observation-backed memory proposals can safely consume v2 adapter events:

- The append/history path accepts both observation v1 and v2 and calls get_event() for existing references, which validates the correct schema by event type.
- evaluate_proposal() explicitly allows both observation event types but then unconditionally calls the v1-only _validate_observation() function. The v1 validator requires exactly six legacy fields; valid v2 payloads contain additional required provenance fields and fail that check.
- The ordinary proposal pipeline tests use v1 observations only. The v2 observation tests prove v2 append/Recovery and grounded-v2 proposal evaluation, not ordinary MemoryProposalPipeline evaluation with v2 evidence.
- This is a confirmed static dispatch defect; no test was run or runtime reproduction claimed. Future fix: a shared event-type-aware v1/v2 validator dispatcher and focused positive/negative ordinary-proposal v2 regression tests.

Immediate next step: inspect the other previously identified CSD integrity gaps (decision-history and _apply_decision() referenced evidence semantic validation; reviewer snapshot-local aliases/allowlist). Do not edit source/test paths or trigger Actions until the Billing/runner gate is rechecked. Keep PR #1 Open / Draft / Unmerged, base main.


## 2026-11-29 follow-on — reviewer DTO persistent-identifier leakage

A focused audit of core/csd/cross_episode_review.py, core/csd/accepted_claim_references.py and tests/test_csd_cross_episode_review.py found that the existing reviewer input is only partially minimized:

- The pipeline excludes account_ref, but it passes proposal_id/proposal_event_id, full persisted claim objects (including claim_id and nested evidence event_id), source event_id, evidence_event_id, observation_id, adapter_id, external_ref, source_ref, source_artifact_ref and content_digest to the provider.
- Stable support/counter reference keys exist, but they do not replace the persistent identifiers elsewhere in review_input.
- The existing test only asserts account_ref is absent. It does not inspect the other persistent identifiers or nested evidence objects.
- This is a model-input privacy/linkability gap. It does not grant the provider direct CSD mutation or action capability; it discloses persistent identifiers in the data projection.

Next code design should create a reviewer-only allowlisted DTO and snapshot-scoped aliases for proposal/claim/source/evidence references. The alias-to-canonical map must remain Host-local and must not enter provider input, provider output, durable review payloads or logs. The rebuilt DTO must remain deterministic at the same historical boundary so digest validation/recovery can reproduce it without exposing persistent IDs.

No source/test changes or tests were run. Continue static review of decision-history evidence validation and the actual CSD append/replay boundaries. Billing/Actions gate remains unchanged.


## 2026-11-29 follow-on — decision evidence validation boundaries

The next static pass confirmed the previously noted evidence-history gap at both decision boundaries:

- get_event() checks the decision event's own durable envelope and then calls _validate_decision_event_history(). That history validator verifies proposal lineage and evidence references, but for existing evidence rows it only queries sequence/event_type; it does not integrity-read the referenced observation payload.
- _apply_decision() also checks evidence IDs and event types via direct SQL but does not validate the referenced observation's payload/envelope before applying the decision projection.
- Recovery's sequential observation replay does validate observation events on their own path. Do not misstate this as Recovery accepting corrupt observation history. The gap is that the decision boundaries themselves do not share an authoritative referenced-evidence validator, leaving direct decision reads and alternate projection entrypoints weaker.
- Future fix: one transaction-aware evidence helper shared by _validate_decision_event_history() and _apply_decision(), with historical sequence checks, authoritative event integrity/schema validation, v1/v2 dispatch, and explicit missing-evidence rules. A corrupt existing event must never be downgraded to "missing evidence".

No source/test changes or tests were run. Continue documenting before code edits while Actions/Billing remains gated.


## Final live-ref checkpoint for this work unit

- Immediately before this handoff refresh, live branch HEAD was 973ff6a78c374830d44a7e16ed4b2602b1568f37 and PR #1 head matched it.
- PR #1 was rechecked as Open / Draft / Unmerged, base main, head feature/csd-cognitive-memory-slice. GitHub reported mergeable=false; no merge/base/history operation was attempted.
- The 12 commits since 6694ed6a380151111f745f6c690c8e7ec15c0e8d changed only the three project documents; compare reported no source/test path changes.
- Latest Actions run remains #825 (success) on historical source head bf1d1010e3352a8dcecefd34e474523aab78cb2f. Docs-only changes do not match the workflow push/PR path filters. No workflow was dispatched or rerun.
- This final handoff refresh is documentation-only. At the next window, read the live branch ref and PR head rather than assuming the pre-refresh SHA above is still HEAD.


# 2026-11-29 — latest work-unit handoff (supersedes older next-step lists)

## Live repository state at handoff refresh

- Repository: Ar1mead/QQBOT
- Branch: feature/csd-cognitive-memory-slice
- Live HEAD before this documentation refresh: dda083e40e293c1bf9981fc73b0826401b980d73
- PR #1: Open / Draft / Unmerged; base main; head branch matches; head SHA matched the live branch.
- GitHub reports mergeable=false. Do not try to resolve by rebasing, changing base, force-pushing, rewriting history, or syncing fork.
- The final progress/handoff refresh below is documentation-only; read the live ref again at the next window rather than assuming the SHA above remains HEAD.

## Latest completed audit — read design §24–§27

### 1. DSH / SurfCore source audit

Exact public source baselines already inspected; do not ask the owner to repeat them:

- SurfCore v0.8.8: 0deb8261afe4c31b3127759ee4de36a1439cf422
- DSH dsh-v0.2.2-rc.3: 38a6a5c965aa99ab525161efb7cc5cf1fe62fced

Findings:
- SurfCore plugin entrypoint is an in-process DSH plugin composition root.
- Enabled extensions are dynamically imported and invoked in-process; they are trusted host code, not isolated workers. Their API exposes DSH state/config and the Bilibili credential path.
- SurfCore does spawn a child process for the QQ bridge, but that launcher inherits the full parent process.env and does not apply QQBOT's worker allowlist/handle/AppContainer controls. It is not the intended observation Worker.
- No production composition connects QQBOT WorkerHost → concrete Windows AppContainer executor → Host validation → CSD attested append.
- SurfCore Bilibili scheduler uses config().agent?.sandbox || 'danger-full-access'; the effective local override is unknown. Do not change local configuration without the user's authorization.
- DSH's sandbox is a separate per-command file-effect mechanism, not QQBOT's AppContainer boundary.

### 2. Four CSD issues now established by static source inspection

1. **Ordinary proposal v2 validator dispatch:** evaluate_proposal() permits observation v1/v2 evidence types but unconditionally calls the v1-only _validate_observation(). Valid v2 payloads have extra fields and fail the v1 exact-key schema. Existing tests lack ordinary proposal + v2 evidence coverage.
2. **Reviewer input persistent identifiers:** reviewer DTO excludes account_ref but exposes proposal IDs, claim IDs, event/evidence IDs, observation IDs, adapter IDs, external/source/artifact refs and content digests; it also passes complete persisted claim mappings. Existing test only asserts account_ref is absent.
3. **Decision evidence integrity:** _validate_decision_event_history() and _apply_decision() query referenced evidence sequence/type without independently integrity-reading each existing referenced observation. Recovery does validate observation events as it replays them; the gap is specifically the decision-boundary helper/read/application path.
4. **Host provenance:** CSD v1/v2 public in-process observation ingress remains unattested. Future v3 needs verifier-backed Host attestation and Host-only append capability; caller flags or self-supplied keys must not establish trust.

Full analysis and exact code-path descriptions are in docs/design/host-identity-pseudonymization-and-attested-observation-v1.md §§23–27. docs/design/cross-episode-evidence-and-preference-revision-contract.md remains relevant to reviewer semantics.

## Immediate next work

Continue with the QQBOT internal correctness audit, not another round of generic SurfCore source discovery:

1. **Design one shared, transaction-aware observation evidence validator** usable by ordinary proposal evaluation, _validate_decision_event_history(), and _apply_decision(). It must dispatch by event type (v1/v2), resolve evidence at the correct historical prefix, check chronology and authoritative envelope/payload integrity, and never downgrade a corrupt existing event to "missing".
2. Preserve legitimate missing-evidence semantics for needs_more_evidence and rejected; distinguish missing, wrong-type, malformed, corrupt, and unattested evidence explicitly.
3. Design the reviewer-only allowlisted DTO and snapshot-local alias mapping. Persistent IDs and alias-to-canonical mapping must remain Host-local and never enter provider input/output, durable review payloads, or logs. Add leakage tests and cross-proposal alias-isolation tests.
4. Once Billing/Actions is confirmed available, implement the focused regression tests first, run them, then run the Ubuntu/Windows matrix. Do not mark unexecuted tests as passed.
5. Keep the Windows SQLite SQLITE_READONLY issue unresolved until exact traceback, SQLite error code/name and DB/sidecar paths are available. Do not alter WAL, synchronous, locking or retry behavior speculatively.
6. Later, design the missing Host-only v3 attested append and production Worker composition; do not put untrusted extensions inside SurfCore's in-process loader.

## Actions / Billing gate

- Latest known Actions run: #825, success, historical source head bf1d1010e3352a8dcecefd34e474523aab78cb2f.
- It does not validate current HEAD or any of the above fixes.
- Account-level quota/billing could not be verified from the repository connector. No manual workflow dispatch/rerun was made.
- Until the owner confirms the included compute quota has reset / is available, do not change source/test paths or trigger a workflow. Never add payment details or incur charges without explicit consent.

## Safety and workflow constraints

- Keep PR #1 Open + Draft + Unmerged + base=main.
- No merge, close, Ready conversion, base change, rebase, force-push, history rewrite or sync fork without explicit user authorization.
- Continue explaining work in plain Chinese, fix concrete correctness/privacy problems before expanding features, and update both progress and handoff docs after each substantial work unit.
- No source/test changes or test execution occurred in the just-completed audit. Do not describe any finding as fixed.


# 2026-11-29 — current-window handoff refresh (live HEAD 22a50f1)

## Verified repository state before this documentation-only refresh
- Repository: `Ar1mead/QQBOT`
- Branch: `feature/csd-cognitive-memory-slice`
- HEAD: `22a50f1f8675ddee3f1a52727073fef6ec62821e`
- PR #1: Open / Draft / Unmerged; base `main`; head matches branch.
- GitHub reports `mergeable=false`; compare against `main` is diverged, 1,746 ahead / 10 behind. Do not rebase, merge, retarget, force-push or rewrite history. This is recorded as a separate integration risk, not permission to fix it.
- Repository visibility: Public.

## Actions and Billing
- Latest run: #825, ID `46250850820`, success on Ubuntu and Windows.
- Run head SHA: `bf1d1010e3352a8dcecefd34e474523aab78cb2f`; the code/test checkpoint is `4f2c92772f31f4315e25320d193b72d86511b2c6`. Full test discovery: 655 tests per OS; Ubuntu 21 skipped, Windows 6 skipped.
- This is real hosted execution evidence for that checkpoint only. It does not verify any later source changes.
- Billing usage could not be read through the connected GitHub interface. Runner allocation in #825 does not prove remaining quota. Keep the planned ~2026-12-02 owner-side Billing check. Until the owner confirms included compute availability, do not modify source/test paths, manually dispatch or rerun Actions, add payment details or incur charges.

## Current source findings (rechecked at HEAD)
1. `core/csd/cognitive.py::evaluate_proposal()` accepts v1/v2 observation event types but always calls the v1-only `_validate_observation()`. A valid v2 observation can therefore fail ordinary proposal evaluation. No shared type-dispatch helper exists.
2. `_validate_decision_event_history()` and `_apply_decision()` check referenced evidence sequence/type but do not independently integrity-read every existing observation reference and validate its v1/v2 payload at the decision boundary. Sequential Recovery still validates observation events as it replays them.
3. `core/csd/cross_episode_review.py::_build_review_snapshot()` and `_source_evidence()` send stable proposal/claim/event/observation/adapter IDs, external/source/artifact references, content digests, event sequence/time and complete source lineage into reviewer input. Existing tests only establish that `account_ref` is absent.
4. `adapters/csd_mapping.py` copies raw/reference fields into the public Observation v2 event path. `adapters/worker_host.py` has an injected executor but no production identity-key provider, attestation verifier or Host-only CSD append capability. Legacy v1/v2 observations remain unattested/untrusted; do not infer trusted identity from their provenance fields.
5. SurfCore v0.8.8 / DSH dsh-v0.2.2-rc.3 findings remain as recorded above: no production WorkerHost→AppContainer→Host-attestation→CSD composition; enabled extensions run in-process; Bilibili sandbox defaults to `danger-full-access` unless local config overrides (effective local setting unknown).

## Immediate next work — design-only until Billing confirmation
1. Define one transaction-aware observation evidence resolver shared by ordinary proposal evaluation, decision-history validation and decision application. It must dispatch v1/v2 by event type, resolve at the correct historical prefix, verify chronology and full event/payload integrity, and distinguish missing, wrong-type, malformed, corrupt and unattested evidence. A corrupt existing event must fail closed and must never be downgraded to “missing”. Preserve missing-evidence outcomes only for the existing legitimate `needs_more_evidence` / `rejected` semantics.
2. Add a focused design contract clarifying that this legacy memory-path integrity fix is distinct from the future Stage 4 cross-episode preference-revision adjudicator. Do not reorder Stage 1A→1B→1C→2→3→4 for identity-bound revisions.
3. Define a reviewer-only allowlisted DTO. Remove persistent IDs, resource references and stable digests from provider-visible input/output. Use snapshot-scoped aliases, deterministic reconstruction at the same historical boundary, and no alias-to-canonical mapping in model input/output, durable records or logs. Cross-proposal alias isolation must be proven, including the same source event reused in two proposals. Coordinate alias key/version retention with Host key custody and Recovery; do not assume positional labels alone are sufficient.
4. After owner confirms Billing quota availability, implement the shared evidence helper and focused tests first; then implement reviewer DTO and leakage tests. Run targeted suites before the Ubuntu/Windows matrix. No unexecuted test is a pass.
5. Only after these correctness/privacy tasks, continue Host-only v3 attestation/key custody and production Worker composition in the documented Stage 1A sequence.

## Still unresolved
- Windows SQLite `SQLITE_READONLY`: no speculative WAL/locking/retry changes. Require exact traceback, SQLite error code/name and DB/sidecar paths.
- No real QQ/Bilibili production integration or autonomous external activity execution is established. CSD remains authoritative; Recovery must never replay external side effects.
- PR #1 must remain Open / Draft / Unmerged, base `main`. Never merge/close/mark Ready/change base/rebase/force-push/rewrite history/sync fork without explicit authorization.

## Work performed in this window
- Re-read the four required project/design documents and re-fetched current branch/PR/Actions state.
- Re-inspected the relevant source paths at live HEAD.
- No source/test changes, no local test execution, no Actions dispatch/rerun, and no Billing/payment changes. This handoff refresh itself is documentation-only.


## Follow-up source-path precision — existing partial evidence helper

A deeper current-HEAD inspection refined the implementation plan:

- `_validate_existing_evidence_history()` already exists and is called from ordinary and grounded proposal event-local validation. It checks that present evidence precedes the proposal and calls `get_event()` for v1/v2 observations. It currently skips existing wrong-type records and returns no structured result; it is not yet the shared decision-boundary resolver.
- `get_event()` already performs payload existence/type checks, payload digest verification, JSON object validation, canonical serialization verification, event-envelope digest verification, and event-local schema validation through `_validate_event_local_shape()`.
- `get_event()` reuses the active CSD SQLite transaction when one exists. For a wrong-type reference, the future resolver can call `get_event(event_id, _validate_decision_context=False)` within the caller's transaction: this suppresses recursive decision-history validation but retains envelope and event-local validation. The resolver must still enforce the caller's historical sequence boundary itself.
- `evaluate_proposal()` currently calls `get_event()` first, which already dispatches v2 to the v2 event-local validator, then incorrectly invokes the v1-only validator again. The shared resolver should eliminate this redundant second validation and centralize classification/dispatch.
- Do not duplicate low-level digest/canonicalization code. Extend the existing helper/read path, and verify that the passed transaction connection is the store's active connection before relying on the same-snapshot guarantee.



## 2026-11-29 — Host-only v3 attestation and trusted-write audit

### Current source findings
Rechecked the current branch implementation:
- `WorkerHost` only orchestrates an injected `WorkerExecutor`; it has no process launcher, key provider, signer, pseudonymizer, CSD handle or append path.
- Worker protocol v4 validates response framing/schema and binds response request ID plus adapter ID/version to the request. The generic Host layer does not itself validate the evidence platform and external target; `WorkerBackedObservationAdapter` performs those checks after WorkerHost returns. The future attestor must own and complete this validation before signing.
- Worker response evidence includes worker-supplied observation ID and raw provenance references. SurfCore mapping computes observation IDs with ordinary SHA-256 from platform/account/record ID, not keyed Host pseudonymization.
- `adapters/csd_mapping.py` uses adapter ID + observation ID for CSD event/correlation IDs and copies account/context/actor/external/source/artifact references into v2 payloads.
- CSD public `submit_event()` accepts legacy v1/v2 observations. There is no v3 event family, Host signer/keyring, verifier capability, or dedicated attested append method. v3 remains closed by the current typed event allowlist.
- `internal=True` is an internal CSD decision control, not a cryptographic Host proof.
- Windows worker isolation components exist (allowlisted environment, suspended process + Job Object, AppContainer empty capabilities, explicit pipes, fixed dispatch), but no production composition root wires them with WorkerHost, key custody, signing, verification and CSD v3 append.

### Critical architecture decision
Do not put Host identity/signing secrets in a DSH/SurfCore extension process: SurfCore extensions are loaded in-process. The production trust root should be a dedicated QQBOT Host process/service. DSH/SurfCore acts only as a narrow local IPC bridge/caller. The QQBOT Host owns CSD, key providers, signer and trust anchor; resolves all adapter/operation permissions from its own allowlist; launches the isolated Worker; validates the full request/manifest/platform/target binding; pseudonymizes and signs; and alone calls the dedicated CSD attested append API.

Local IPC peer authentication, message schema, ACL and replay protections are not yet specified and are a mandatory design gate. Same-user named-pipe ACL alone must not be assumed to identify the intended process.

### Attestation meaning and legacy boundary
Host signature proves only that the trusted Host accepted and signed this exact normalized envelope. It does not prove that external content is true or that an actor/source identity is authentic. Content and source claims remain untrusted evidence. v1/v2 remain legacy/unattested and must never be silently upgraded to v3.

### Work performed
Documentation-only static audit. No source/test changes, no test execution, no workflow dispatch/rerun, no billing/payment change. Actions account quota remains unverified. PR #1 restrictions remain unchanged.


## Local IPC boundary follow-up
- The dedicated QQBOT Host must treat DSH/SurfCore as an untrusted caller, including same-user callers.
- Only expose a bounded observation-request API. Host-owned policy resolves allowed platform, target and modality scopes. Never expose arbitrary command execution, arbitrary URL fetch, filesystem paths, caller-selected manifests/dispatch keys, CSD handles/queries, signer methods or side-effect capabilities.
- Host generates its own request/worker identities. Caller IDs are correlation hints only. Bound message size, timeout, concurrency and per-scope rate.
- Windows named-pipe ACL and remote-client rejection are transport controls, not proof of which plugin inside DSH connected. Verify PID/token/image where possible, but enforce capability through Host-side scope authorization. Never put shared secrets in DSH environment variables.
- A separate minimal bridge process is only acceptable after its binary and launch identity are verifiable. The existing SurfCore QQ bridge must not be assumed suitable.
- No IPC implementation exists. Peer verification, scope-consent policy and the narrow request schema remain pre-implementation design gates.


## Current continuation audit — 2026-11-29 (live source HEAD eb636697)

### Live repository / PR / Actions
- Branch `feature/csd-cognitive-memory-slice` HEAD: `eb6366979ca0cb1ae51bd0360e4e10393785721f`.
- PR #1 head matches branch HEAD. PR remains Open / Draft / Unmerged, base `main`; GitHub reports `mergeable=false`. Do not merge, close, mark Ready, change base, rebase, force-push, rewrite history or sync fork.
- Latest repository Actions run is #825 (ID `46250850820`), success on both Ubuntu and Windows. Both jobs allocated real runners and completed all workflow steps, including the full test-discovery step (655 tests discovered per OS; Ubuntu skipped 21, Windows skipped 6). Run #825 tested `bf1d1010e3352a8dcecefd34e474523aab78cb2f`, not the current HEAD or the findings below. Older #816–#824 failures are not the latest run.
- Account-level Billing/remaining included usage remains unreadable through the connected GitHub interface. Run #825 proves capacity at its execution time only. Preserve the approximately 2026-12-02 owner-side Billing check; no source/test edits, workflow dispatch/rerun, payment or billing-setting changes until owner confirms quota availability.

### Current-HEAD source audit — reviewer DTO privacy
- Re-fetched `core/csd/cross_episode_review.py` and `tests/test_csd_cross_episode_review.py` at this HEAD.
- `_build_review_snapshot()` currently sends proposal ID, proposal event ID, proposal sequence, and state version to the reviewer. The support/counter reference bundles also include claim IDs and claim digests.
- `_source_evidence()` includes stable event IDs, event type, sequence, occurrence time, source, and provenance fields including observation ID, adapter ID/version, platform, external/source/artifact references, timestamps, coverage, extraction metadata, content digest and trust marker. Claim rows also include claim ID, claim digest and evidence event ID. Only `account_ref` is currently explicitly tested absent.
- Positional labels such as `support-01` are not snapshot-scoped opaque aliases while canonical IDs remain elsewhere in the same provider input. The planned transient alias-to-canonical map is not implemented. No alias isolation across proposals is established.
- `record_review()` persists proposal linkage, proposal sequence, proposal digest, review-input digest and a review ID derived from that payload. These are durable internal audit bindings, not provider-safe identifiers; keep the distinction explicit. The reviewer DTO must not leak them, and future durable review schema should retain only the minimum CSD-owned binding required for integrity/Recovery.
- Existing test `test_review_input_excludes_account_reference` asserts only that the literal field name `account_ref` is absent. It does not recursively inspect the serialized provider input for canonical IDs, source references, stable digests or cross-proposal correlation.
- Required implementation remains the §3.36 contract: a complete allowlisted reviewer-only projection, deterministic snapshot reconstruction, per-snapshot aliases with no cross-proposal correlatability, transient Host-local alias map, provider-output alias validation, and no canonical IDs/alias map in provider input/output, durable review events, diagnostics or logs. Add recursive serialization and shared-source/two-proposal regression tests.

### Current-HEAD source audit — ordinary and decision evidence validation
- `evaluate_proposal()` still permits both Observation v1 and v2 event types, but unconditionally calls the v1-only `_validate_observation()` after `get_event()`. Since `get_event()` already dispatches v1/v2 through `_validate_event_local_shape()`, this is a redundant v1-only call and can reject valid v2 evidence.
- `_validate_decision_event_history()` and `_apply_decision()` check evidence row existence, sequence/type and outcome-specific missing/wrong-type semantics, but do not integrity-read every existing evidence reference at those decision boundaries. Sequential Recovery still validates observation events during their own replay; do not describe this as Recovery skipping observation validation.
- Reuse the existing transaction-aware `_validate_existing_evidence_history()` / `get_event()` path as specified in cross-episode contract §3.37. The shared resolver must use the active CSD connection/snapshot, call `get_event(event_id, _validate_decision_context=False)` for every existing reference (including intact wrong-type records), enforce the caller's historical sequence boundary, and preserve distinct missing / wrong-type / malformed / corrupt classifications. Do not duplicate payload or envelope digest logic. Remove the redundant v1-only validator from `evaluate_proposal()` and centralize v1/v2 dispatch.
- Preserve current legitimate missing-evidence outcomes (`needs_more_evidence` / `rejected`) and rejected wrong-type semantics, while ensuring corruption is never downgraded to missing. Legacy v1/v2 remain explicitly unattested/untrusted; do not imply that integrity validation proves Host attestation or source truth.

### Work performed / gates
- Static GitHub source, test and Actions inspection only. No source/test files changed; no tests executed; no Actions dispatch/rerun; no Billing/payment changes.
- Windows SQLite `SQLITE_READONLY` remains unresolved; require exact traceback, SQLite error code/name, and DB/sidecar paths before changing SQLite behavior.
- The next permitted code work remains after owner-side Billing confirmation: implement the shared evidence resolver and focused tests first; then implement the reviewer DTO/alias boundary and recursive leakage tests; run focused suites before the Ubuntu/Windows matrix. Never mark an unexecuted test as passed.


## Next-window exact starting point
1. Re-read this handoff, PROJECT_PROGRESS and design contracts §§3.35–3.38 plus Host design §§28–29.
2. Re-fetch live branch HEAD and PR #1 before relying on any SHA; docs-only updates will move HEAD after this audit.
3. Keep the 2026-12-02 owner-side Billing check as the gate. Until confirmed, continue static review/design only; no source/test path edits or workflow runs.
4. When the gate opens, fix the v1/v2 resolver dispatch and decision-boundary integrity gaps first, with focused regression tests; then implement the allowlisted reviewer DTO and snapshot-scoped aliases with recursive leak/cross-proposal tests.
5. Keep PR #1 Open / Draft / Unmerged, base main. No history or PR-state changes.


### Evidence resolver call-chain refinement — 2026-11-29
- _validate_existing_evidence_history(db, ...) queries with the supplied connection but calls self.get_event(), which always reads via self._db. All current inspected callers use the store connection, so no current cross-connection failure is established; nevertheless, the invariant is not enforced. Future shared resolver must require db is self._db and db.in_transaction, or explicitly make get_event use the supplied connection.
- The helper currently calls get_event() only for v1/v2 observation types. Existing wrong-type rows are skipped after chronology validation. evaluate_proposal() later integrity-reads each reference, but decision-history and _apply_decision() currently classify existence/type/sequence without an equivalent common read. The resolver should integrity-read every existing row before type classification so corrupt wrong-type evidence fails as corruption, not as a clean wrong-type or missing reference.
- get_event() already dispatches v1/v2 via _validate_event_local_shape(). evaluate_proposal() then redundantly calls v1-only _validate_observation() for both, creating the v2 false-rejection risk.
- Recovery validates earlier events at their own replay boundary; do not describe this as Recovery wholly skipping observation validation. The inconsistency is at proposal/decision reference boundaries.
- Required tests: valid v1/v2, missing semantics, clean wrong-type, corrupt wrong-type, corrupt observation, future chronology, and foreign/non-transactional connection rejection. No tests have run for these cases.


## Immediate next static/code gate
Before any code edit, use the §3.37/§3.39 regression matrix as the implementation checklist. Keep connection ownership explicit: the evidence resolver's DB reads and get_event integrity reads must share the same active self._db transaction. Do not claim Recovery skips event-local observation validation. The valid-v2 evaluator false-rejection and the corrupt wrong-type decision-boundary gap are separate regression cases.


## Live continuation correction — Actions quota does not block standard public runners (2026-11-29)

This supersedes the earlier next-window instruction to wait for the 2026-12-02 included-compute reset before source/test work.

- Live GitHub repository visibility is **Public**. .github/workflows/csd-cognitive-slice.yml uses only standard ubuntu-latest and windows-latest runners, not larger runners.
- GitHub's current billing documentation says standard GitHub-hosted runners in public repositories are free and do not draw down included compute usage. The prior exhausted $12/$12 included-compute amount applies to eligible private/internal repository runner usage, not this current public-repository workflow. This conclusion changes if repository visibility or runner class changes.
- Run #825 (46250850820) actually allocated Windows runner 1000001484 and Ubuntu runner 1000001485. Both jobs completed all 52 workflow steps successfully, including complete test discovery: 655 tests discovered on each OS (Ubuntu skipped 21; Windows skipped 6).
- Run #825 tested bf1d1010e3352a8dcecefd34e474523aab78cb2f. Comparing it with live HEAD 139296860ac754b17d22dd927e235d444f3b5b78 shows 92 commits affecting only four Markdown documentation files. There are no source/test changes after the tested code commit, so current source/test contents match the code tree verified by #825.
- No billing/payment/repository visibility/runner setting was changed. No workflow was manually dispatched or rerun in this continuation. Future source/test changes under the workflow path filters will automatically start the normal push workflow; standard public-repository runner usage is free under the cited GitHub rule.
- Keep reassessing if the repository becomes private, the workflow selects a larger runner, or new paid storage/services are introduced. The 12/02 owner Billing check is no longer a prerequisite for this exact workflow configuration.

### Next implementation step

Proceed with the shared evidence resolver in core/csd/cognitive.py and focused tests in tests/test_csd_cognitive.py:
1. Enforce db is self._db and db.in_transaction (or explicitly pass the connection through the integrity reader) so chronology and get_event() share one snapshot.
2. For every existing reference, call the authoritative integrity read with decision-context recursion disabled before classifying observation v1, observation v2, or intact wrong-type.
3. Preserve missing-reference outcomes and clean wrong-type rejection; corruption must fail closed.
4. Remove the redundant v1-only _validate_observation() call in ordinary evaluate_proposal() after the shared v1/v2 dispatch.
5. Use the resolver at proposal, decision-history, and _apply_decision() boundaries. Add the documented regression matrix; do not mark tests passed until Actions actually executes them.

Then tackle the reviewer DTO privacy gap and recursive alias-isolation tests. Windows SQLITE_READONLY remains separate and unresolved; do not change WAL, synchronous=FULL, or retry behavior without the exact local diagnostic evidence.

PR #1 must remain Open / Draft / Unmerged, base main. Do not merge, close, mark Ready, retarget, rebase, force-push or rewrite history.


## Latest handoff — resolver implemented; reviewer privacy dependency identified (2026-11-29)

### Verified repository state before this documentation update
- Branch HEAD: 3b30c13f63673764c627a56741ddbe41fa0b2042.
- PR #1 head matched branch HEAD; PR state open, draft=true, merged=false, base=main. Do not merge, close, mark Ready, retarget, rebase, force-push or rewrite history.
- Latest Actions Run #828 (ID 46272538927), SHA 3b30c13f63673764c627a56741ddbe41fa0b2042: Ubuntu and Windows both success, 52 workflow steps each, 663 tests discovered on each OS. Run #827 also passed 660 tests/OS after a test-only assertion correction. Run #826 was a test postcondition error explained in PROJECT_PROGRESS; it was not a resolver failure.
- The current public repository workflow uses standard ubuntu-latest/windows-latest runners. GitHub's documented public-runner free-use rule supersedes the old 2026-12-02 included-compute gate for this exact configuration. Reassess if repository visibility or runner class changes.

### Completed in this continuation
1. Implemented the shared evidence resolver in core/csd/cognitive.py. It enforces the active store connection and transaction, reads every existing reference through get_event with decision-context recursion disabled, and enforces chronology in one SQLite snapshot.
2. Reused the resolver at ordinary proposal evaluation, decision-history validation and _apply_decision(), preserving missing and clean wrong-type semantics while failing closed on corruption.
3. Removed the redundant v1-only validator after the existing v1/v2 event-local dispatcher.
4. Added regressions for valid v2 ordinary proposal use, connection/transaction ownership, future chronology, clean wrong-type evidence, corrupt wrong-type evidence at decision boundaries, and corrupt v1/v2 observation evidence at proposal/decision boundaries.
5. Run #828 passed the full Ubuntu/Windows matrix with 663 tests discovered on each OS.

### Next issue: Reviewer DTO privacy (do not implement with a shortcut)
Current core/csd/cross_episode_review.py sends canonical proposal/event/claim/source identifiers, stable digests, sequences/timestamps, and source/external/artifact provenance to the reviewer provider. The existing privacy test only checks the literal account_ref field name. record_review() also persists canonical proposal linkage and stable digests in its current durable review event schema.

The required per-snapshot aliases depend on a Host-only versioned HMAC key provider and Recovery key lookup. The Host identity design already specifies IdentityKeyProvider and key retention, but no implementation or production Host composition root exists in the current source tree. The reviewer snapshot/Recovery path has no key-provider injection. Do not substitute SHA-256, positional labels, or a key held by a DSH/SurfCore extension; those would violate the approved trust boundary.

Next safe work:
1. Inspect and implement the dedicated Host process/Host-only IdentityKeyProvider/key custody prerequisite from the Host design, without putting keys in DSH/SurfCore.
2. Define a snapshot-scoped alias operation with explicit key ID/version and historical key lookup, accessible to both live review and Recovery only inside the trusted Host.
3. Redesign the reviewer DTO as a complete allowlist; redesign durable review event identity and minimal CSD-owned audit binding so canonical IDs and alias maps are not persisted or exposed.
4. Add recursive serialized-input/output/event/log/diagnostic leak tests, same-source cross-proposal unlinkability, deterministic historical snapshot reconstruction, and invalid/duplicate/cross-snapshot/type-confused alias tests.

Until this is complete, do not connect a remote provider to the current cross-episode review pipeline. Keep this feature shadow-only and treat its privacy boundary as unresolved.

Windows SQLite SQLITE_READONLY is still unresolved and separate. Do not change WAL, synchronous=FULL, lock, or retry behavior without the exact local traceback, SQLite error code/name, and DB/sidecar paths.


## Handoff checkpoint — 2026-11-29 (after Run #828)

Continue repository `Ar1mead/QQBOT` on branch `feature/csd-cognitive-memory-slice`.

### Mandatory state to verify at the next window
- Last verified source/test HEAD: `01963ced08ea5d3acb6396531889b16f691ca0f1`. This continuation will add a documentation-only commit, so fetch the actual branch HEAD before doing anything.
- PR #1 was verified Open + Draft + Unmerged, base `main`, head matched branch HEAD, mergeable=false. Preserve these constraints: no merge, close, Ready conversion, base change, rebase, force-push, history rewrite, or sync-fork without explicit permission.
- Latest relevant code CI is Run #828 (ID `46272538927`) on source/test commit `3b30c13f63673764c627a56741ddbe41fa0b2042`: Ubuntu and Windows both passed, 52 steps per job, 663 tests discovered per OS. Run #827 also passed 660 tests per OS. Run #826's test assertion failure and correction are documented in PROJECT_PROGRESS.
- No source/test modifications occurred after the code commit tested by Run #828; the current continuation only updates docs.
- Do not treat successful public hosted runner jobs as proof of owner-specific Billing allowance. Billing page and future nonstandard/paid runner costs remain unverified unless the user supplies current account evidence.

### What is complete
- Shared evidence resolver is implemented in `core/csd/cognitive.py`, with regression coverage for transaction/connection ownership, chronology, missing/wrong-type semantics, corrupt wrong-type evidence at decision boundaries, corrupt v1 observation at proposal/decision-history boundaries, valid ordinary v2 evidence, and corrupt v2 observation at proposal evaluation.
- Run #828 passed the Ubuntu/Windows matrix with 663 discovered tests on each OS. Do not rerun merely for reassurance.
- PR #1 remains a draft and must stay that way.

### Current implementation gate — Host service lifecycle

The earlier Host prerequisite audit is complete and the initial package/SCM shell has been added. The Host is still not production-runnable: there is no composition root, installer, key provider, CSD ownership wiring, Worker executor factory or Named Pipe server.

The privacy boundary requirements remain unchanged:
- Host-only CSD DB ownership and Host-only IdentityKeyProvider/key custody;
- purpose-separated, versioned HMAC aliases with historical-key retention;
- live review and Recovery use the same trusted alias reconstruction;
- per-snapshot aliases unlinkable across distinct proposals;
- strict allowlisted Reviewer DTO and privacy-safe durable review events;
- recursive leak and unlinkability tests across provider inputs/outputs, events, logs and diagnostics.

The direct next task is to review `qqbot_host/windows_service.py` failure/cleanup paths and execute the committed `tests/test_windows_service.py` from a full checkout under CPython 3.12. Then add CI coverage when runner/billing constraints allow and validate real Windows 11 service install/start/stop/restart, dedicated service identity, service-SID ACLs and DPAPI profile behavior. Only after that may the Host open CSD or provision production keys.

Do not implement superficial redaction, SHA-256 aliases, generic RPC, or connect the remote Reviewer Provider before the full privacy boundary is implemented and tested.

### Separate unresolved issue
Windows local SQLite `SQLITE_READONLY` remains unresolved. Do not modify WAL, `synchronous=FULL`, lock or retry behavior until the exact local traceback, SQLite error code/name, and DB/sidecar paths are available.

### Required reading at start of next window
1. `docs/PROJECT_PROGRESS.md`
2. `docs/HANDOFF_CURRENT.md`
3. `docs/design/host-identity-pseudonymization-and-attested-observation-v1.md`
4. `docs/design/cross-episode-evidence-and-preference-revision-contract.md`

After reading, verify live branch HEAD, PR #1 and latest Actions jobs. Never trust a prior SHA without checking GitHub.


## 最新交接 — 独立 Host 部署前置条件审计完成（2026-11-29）

### 实时状态（本轮重新核实）
- 仓库：`Ar1mead/QQBOT`
- 分支：`feature/csd-cognitive-memory-slice`
- 本轮审计开始时 HEAD：`6dc19ce11dbd9e56990de66de47b8b2877808ceb`；本轮仅追加文档，之后必须再次读取实时分支 SHA。
- 最近源代码/测试提交：`3b30c13f63673764c627a56741ddbe41fa0b2042`。
- `01963ced08ea5d3acb6396531889b16f691ca0f1` 与 `6dc19ce` 相对该测试提交均为文档变更；没有未测试的源代码差异。
- Run #828（ID `46272538927`）真实执行 checkout、compile、测试步骤；Ubuntu/Windows 均通过，每个平台 52 个 workflow steps，完整测试发现 663 项。不要为 reassurance 重跑。
- PR #1：Open / Draft / Unmerged，base=`main`，head 与分支一致，mergeable=false。严格保持；不得 merge、close、Ready、改 base、rebase、force-push、重写历史或 sync fork。
- 本轮没有执行测试、Actions dispatch/rerun、安装服务或修改本地 DSH/SurfCore 配置。

### 本轮独立 Host 审计结论
1. 仓库 169 个 tracked paths；根目录只有 README.md。没有 Python package/install manifest、依赖锁定文件、Host 可执行入口、安装器、Windows service 定义、named-pipe server 或生产 Host composition root。
2. `runtime_bundle_builder.py` 构建的是 CPython 3.12 离线 Worker Bundle，不是 Host 安装包。
3. `WorkerHost` 需要注入 WorkerExecutor，本身不创建进程。Windows AppContainer、Job Object、CreateProcess、pipe、ACL 等是底层组件；没有生产 WorkerExecutor/factory，也没有把它们与 CSD、Host 密钥服务连接起来的生产调用链。
4. SurfCore 插件在 DSH 进程内运行；启用的 extensions 由 ExtensionHost 动态 import 并在同一进程执行。QQ bridge 虽是独立 Node 子进程，但继承完整 parent process.env，也不是 QQBOT 隔离 Worker。不能把 extension 或现有 bridge 当作 Host 信任边界。
5. 因此现在不能安全实现 Reviewer alias：Host 的进程和密钥托管边界还不存在。

### 已确定的最小生产 Host 形态
- 一个专用、低权限 Windows service 是权威 Host 和唯一 CSD 数据库所有者。
- Host 持有 Identity HMAC pseudonymization、Ed25519 private signer、pinned public-key verifier registry、Host policy、Worker lifecycle 和专用 CSD v3 append。
- DSH/SurfCore 只通过一个有界 named-pipe observation request 调用 Host；Host 自己选择 adapter/operation/dispatch/runtime/权限。所有来信按不可信数据处理，服务端进行 peer PID/token/session 检查和 Host-owned target scope 授权。
- Worker 和 DSH/SurfCore 都不能得到密钥、CSD 文件路径/句柄或 signer 能力。不要建设通用 RPC。
- 普通同 Windows 用户会话下启动的进程只作为开发 harness；不能当作生产密钥隔离，因为同用户 DSH extension 拥有相同用户权限。
- Windows service identity/service-SID ACL、named-pipe ACL/remote rejection、DPAPI/credential-store 在服务身份下的行为，必须在 Windows 11 实测。DPAPI/Windows Credential Manager 目前只是候选，不是已选方案。

### 密钥生命周期约束
- 首次 provisioning 是明确安装/配置步骤，在 Host service identity 下生成独立 256-bit identity HMAC key 与 Ed25519 signing keypair。
- 正常启动绝不自动生成替代密钥；密钥缺失/损坏/不可用时停止新 ingestion 并 fail closed。
- Stage 1A 固定 identity key ID/version；历史 identity keys 为历史 snapshot alias 重建保留；历史 Ed25519 public keys 为 CSD direct read/Recovery 保留。
- Identity key 轮换需要显式 alias migration；签名私钥轮换也必须保留旧公钥。数据库和完整历史 key set 必须作为同一恢复集合备份，恢复后验证所有历史签名。
- 具体 OS secret provider、service wrapper/API 尚未选定；不得把明文密钥放入 SQLite、环境变量、Worker Bundle、DSH/SurfCore 状态或日志。

### 下一窗口直接任务
1. 在不改动现有 Worker bundle 语义的前提下，设计最小 Python package/install/dependency manifest。
2. 对比并选定 Windows service lifecycle 实现方式；验证专用 service identity、service SID ACL 和密钥存储/恢复。
3. 建立最小 Host bootstrap 与单一 named-pipe typed observation API，不做通用 RPC。
4. 让 Host 独占 CSD 数据库并组装真实 WorkerExecutor；完成 Host→Worker→pseudonymize→Ed25519 sign→CSD v3 append 的 Windows 端到端测试。
5. 之后再做 snapshot-scoped reviewer aliases、严格 DTO allowlist、durable review event 隐私重构和递归泄露/不可关联性测试。

### 独立未解决问题
- Windows SQLite `SQLITE_READONLY` 仍未解决。未取得精确 traceback、SQLite error code/name、DB 与 sidecar 路径前，不改变 WAL、`synchronous=FULL`、锁或重试策略。
- Host v3 attestation/ingestion 尚未实现；Reviewer Provider 继续保持断开。
- PR #1 必须继续 Open / Draft / Unmerged，base=`main`。


## 最新交接 — Python 包元数据第一步完成（2026-11-29）

- 最新分支已增加根目录 `pyproject.toml`，distribution name=`qqbot-individual`，version=`0.1.0`，要求 CPython `>=3.12,<3.13`，setuptools 构建；仅发现/打包现有 `adapters*` 与 `core*`，排除 tests；当前无外部 runtime dependencies。
- README 已说明：该元数据不等于 Windows Service、Host 命令、密钥初始化或生产运行时。
- 仅做了 TOML 解析和关键字段断言（Python 3.13.5 tomllib）。没有构建 wheel、pip install、Python 3.12 测试或 CI 验证。没有触发 Actions，避免不必要的潜在费用。
- 没有添加 Host CLI/service lifecycle，没有打开 CSD DB，没有生成/保存密钥，也没有改变现有运行时行为。
- 下一步先比较 Windows SCM 直接实现、pywin32 和固定版本外部 service wrapper，检查 CPython 3.12 支持、服务身份与 service-SID ACL、stop/restart、安装升级/卸载和打包复杂度；确认后再实现最小 fail-closed Host lifecycle。
- 当前代码测试 checkpoint 仍为 Run #828 验证的 `3b30c13f63673764c627a56741ddbe41fa0b2042`；本次 `pyproject.toml` 属于新增构建元数据，未由现有 workflow 验证。不要声称本次 Host 已经可执行或生产就绪。

## 最新交接 — Windows Host Service 方案选择（2026-11-29）

- Python 包元数据已添加（`pyproject.toml`），仅本地 TOML 解析验证，没有 wheel build、install 或 CI。
- 已比较三种服务托管方式：直接 SCM + stdlib `ctypes`、pywin32、WinSW。第一阶段选择直接 SCM + `ctypes`，避免额外 Python native extension 和外部 wrapper 二进制进入 Host 信任边界。pywin32 作为后备；WinSW 作为外部包装备选。
- 服务身份目标为专用虚拟账户 `NT SERVICE\\QQBOTHost`，不使用 LocalSystem、管理员、交互用户或共享 LocalService。需要 service-specific SID 和精确 ACL；restricted/unrestricted SID 模式还未决定。
- DPAPI 用户范围保护（服务身份下）是优先候选；必须在 Windows 11 验证 profile 可用、服务停止/启动/重启后可解密及备份恢复。不要默认改用 machine-scope DPAPI。
- Named Pipe 必须 explicit DACL、拒绝远程客户端、检查 PID/token/session/process identity，检查 impersonation 结果并 fail closed；单独用户 SID 不能证明对端一定是 DSH。
- 下一步仅实现 SCM lifecycle shell：dispatcher、control handler、状态转换、优雅停止、异常退出映射、native handle cleanup 和 fake-API 单元测试。暂不连 CSD、Worker、密钥或 Named Pipe。
- 以上为文档/官方资料审查，不是 Windows 实机验证。未安装或启动服务，未触发测试或 Actions。



## 最新交接 — Windows SCM 生命周期壳已添加（2026-11-29）

- 新增 `qqbot_host/__init__.py`，`pyproject.toml` 已包含 `qqbot_host*` 包。
- 新增 `qqbot_host/windows_service.py`：直接通过标准库 ctypes 调用 SCM dispatcher、注册 control handler、报告 START_PENDING/RUNNING/STOP_PENDING/STOPPED、处理 STOP/SHUTDOWN/INTERROGATE、创建 stop event 并清理 native handle。
- 服务 body 必须先初始化资源，再调用 `mark_running`，之后等待 stop signal 并关闭自己持有的资源。20 秒 STOP_PENDING wait hint 只是 SCM 状态提示，不是代码强制的 shutdown timeout；后续 Host composition 必须实现有界关闭和必要的 checkpoint。
- 新增 `tests/test_windows_service.py` 六个 fake-SCM 测试用例。一个临时本地 harness（镜像相同生命周期逻辑）在 Python 3.13.5 下通过 6 项；但本轮没有在完整仓库 checkout 上执行已提交测试文件，也没有 Windows 原生 SCM 验证。
- 没有安装/启动服务，没有服务账户、service SID、ACL、DPAPI 或 named pipe 实测。没有 CSD、Worker、密钥或 Reviewer alias 生产连接。当前只有生命周期壳，不是可运行的生产 Host。
- 没有改 workflow path filters，也没有触发 hosted Actions。新文件未纳入现有 workflow 的触发路径，因此新测试不能标记为 CI 通过。
- 下一步：先审查 SCM 绑定和失败路径，在完整 checkout + Python 3.12 执行已提交测试；随后在 runner/billing 允许时再增加 Windows workflow，最终在 Windows 11 用专用虚拟服务账户验证安装、启动、停止、重启、service SID ACL 和 profile/DPAPI 行为。



## 2026-12-01 handoff — accepted memory-retrieval direction

### Owner decision

The project owner approved a long-term memory-retrieval direction after reviewing the limitations observed in SurfCore's large-store/small-card and keyword-retrieval behavior. Future CSD work must follow the accepted target architecture in `docs/design/memory-retrieval-contract.md` §6.

### Required direction for future implementation

- Build **hybrid retrieval**, not vector-only search: combine lexical/exact, semantic/vector, entity/relationship association, temporal, and structured metadata/privacy filtering.
- Keep immutable CSD event history and accepted cognitive decisions authoritative. Vector embeddings, search indexes, relationship indexes, summaries and caches are derived/rebuildable projections only.
- Use candidate generation → fusion/deduplication → reranking/diversity → provenance-preserving context assembly. Rank by relevance, importance/salience, evidence reliability/epistemic status, temporal relevance, revision/conflict state and privacy scope; do not let recency automatically erase important older experiences.
- Avoid a system-wide fixed memory count. Apply explicit model-token budgets and adaptive retrieval; allow bounded iterative expansion/source tracing when the first retrieval pass is insufficient.
- Preserve source-event and accepted-decision traceability; never treat semantic similarity as proof or invent autobiographical facts. Retrieval remains read-only.
- Define and run a versioned Chinese/English evaluation set. Gate completion on Recall@K, MRR/NDCG, false-positive rate, provenance/epistemic preservation, contradiction/supersession behavior, token-budget handling, read-only invariants and index rebuild reproducibility.
- Keep embedding and vector-store providers replaceable. No vendor/database choice has been made; do not add a vector database merely to satisfy the word "vector".

### Current implementation truth — not yet at target

- `get_memories()`: substring search plus structured filters; no vector semantics.
- `build_prior_memory_context()`: lexical-overlap ranking; defaults to 8 items, 1,200 characters/item, 8,000 total characters.
- That selector currently feeds grounded memory-proposal generation only. It is not yet connected as general memory recall for ordinary chat.
- The local top-8 limit is not a 8-record storage cap and must not be generalized into the future recall policy.
- Semantic/vector, relationship and general temporal retrieval, adaptive token-budget assembly, and ordinary-chat integration remain unimplemented. This documentation update does not claim any implementation or test pass.

### Next memory-retrieval work when scheduled

1. Turn §6 into explicit query classes, privacy rules, context-budget rules and a versioned evaluation corpus.
2. Establish a baseline using the current lexical selector and representative failure cases.
3. Design provider-neutral index/retrieval interfaces and versioned, rebuildable derived indexes.
4. Implement and evaluate hybrid candidate retrieval, reranking and provenance-grounded context assembly in small testable slices.
5. Integrate general recall into ordinary model request paths only after the retrieval/read-only/privacy gates pass.

This memory-retrieval roadmap is a standing architectural requirement for future windows unless the owner explicitly revises it.
