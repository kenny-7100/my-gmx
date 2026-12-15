# TRD-90 · PR #3464 深度自检

2026-12-14，北京时间。对象为 [Draft PR #3464](https://github.com/gmx-io/gmx-interface/pull/3464)，head `ae59e6566e`，远端 release `2155cc0ee8`。GitHub 合并树 `a48e6560a3` 与本地 head 一致。风险为 T2，改动涉及历史数据身份、金额与共享页面。结论为 **需修改（NEEDS CHANGES）**。

[TRD-90](https://linear.app/gmx-io/issue/TRD-90) 仍为 Todo。当前 PR 的交付范围是 GMTrade 现网自动 Funding 展示与历史。Kenny 已确认本地页面基本行为。手动 Settle/Claim、价格冲击返还及两类手动动作的 SOL 费用保护是后续验收项。Solana CSV 和独立领取代币列是已知界面差异。按用户决定保留 GMTrade 汇总算法。固定版本无人工 review、inline comments 或 Linear 评论。已有边框、SQD 游标和顶部金额对齐问题沿用原 issue 记录。

## 问题记录表

| 编号 | 级别与状态 | 触发、影响及证据 | 最小修正与关闭条件 |
| --- | --- | --- | --- |
| R01 | P2 · 已确认，口径需确认 | Auto Claimed 包含全部 Store 市场，历史按当前已解析市场丢掉行。验收钱包生产数据有 48 次领取。当前配置支持 37 笔，按 GMTrade 同一算法为 $0.10。排除的 11 笔贡献 $0.15，因此顶部 $0.25 包含历史中无法找到的部分。数值与旧站一致是已确认决定，差额来自市场范围。当前 tooltip 只解释 short token。 [汇总读法](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/gmsol/fetchGmsolFundingClaims.ts#L88) · [历史市场限制](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/claimHistory/useGmsolFundingHistory.ts#L65) | 若保留旧站完整总额，明确顶部含当前表格未覆盖的市场。若产品要求同范围，按已确认市场清单筛选并更新验收预期。用本样本核对 $0.25、$0.10、$0.15 三个数字。 |
| R02 | P2 · 已确认，Solana 数据入口 | MarketFilterBase 用 Synthetics 的 chainId 请求 EVM GM token 数据。Solana provider 在该字段保留 Arbitrum，排序 helper 按池地址和 EVM token map 取交集，取不到的市场会被筛掉。已有 Solana 行的页面可以显示市场筛选图标，却没有对应 Solana 选项。SQD 的市场过滤本身用真实样本验证有效。 [筛选 UI](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/TableMarketFilter/MarketFilterBase.tsx#L40) · [排序及地址交集](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/trade/useSortedPoolsWithIndexToken.ts#L30) | 把 Solana 市场选项接到真实 Solana market metadata，复用 TableOptionsFilter、币对与池名 formatter。让 Solana 使用已有 MarketsInfoData 生选项，EVM 保留既有供给量排序。一个负载图和地址交集的修正一起验收。验证选中一个真实 SOL/DOGE/BTC 池后发送原始 base58 地址，匹配记录并可恢复 All markets。 |
| R03 | P2 · 已确认，继承行为在新增入口可达 | 历史查询成功且结果为空后，表头随整张表卸载。清除市场选择的控件也消失，页面保留原筛选并提示无匹配。实际 ClaimsHistory DOM 探针从有记录点击筛选，再返回空结果，验证筛选控件消失。Action/Market 共用这一表头。在已有数据的范围选择零结果市场即可触发。 [表头渲染条件](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimsHistory.tsx#L190) | 保留已选市场的清除入口，或在无匹配状态复用已有清除入口。从有数据进入零结果后，无需重载就能清除并恢复数据。R02 修复后务必在同一个 Solana UI 路径验证。 |
| R04 | P2 · 已确认，真实 Hook 反例 | 有效 SQD 事件依赖当前市场快照补标签。单个已支持市场的 metadata 暂时不在快照时直接返回空数组。真实 SWR Hook 探针中，服务返回一笔，最终 `claimActions=[]` 且无错误，表格会显示 No claims yet。同时历史查询冷启动要等待市场数据。与 R01 的有意市场范围区分，此条处理已支持市场的临时缺数。 [请求及映射](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/claimHistory/useGmsolFundingHistory.ts#L44) | 明确首发支持市场集合。已支持事件的行情/metadata 缺失时保留记录或提示部分不可用。用正常、仅一个市场缺失、恢复三个状态观察最终列表。 |
| R05 | P2 · 已确认，错误边界耦合 | 主事件列表已返回后，第二个 instructionRelations 请求抛错会让整页拒绝。缺少单笔关系已允许展示无链接记录，关系查询整体失败却使金额与历史也不可用。既有本地验收曾出现 history 无法加载且卡片正常，尚无证据归因为此请求。 [探测链路](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/gmsol/fetchGmsolFundingClaims.ts#L73) | 将签名补全失败限制到链接，并保留诊断及可恢复性。分别验证事件查询失败、签名查询失败及恢复，确认后两种保留事件金额及历史。 |
| R06 | P3 · 已确认，继承的分页状态 | `usePagination` 只按账户重置。用户从第 4 页改日期或市场至仅 2 页时，slice 被裁到第 2 页，分页控件仍收到第 4 页，返回到原筛选还会保留页码。 [调用处](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimsHistory.tsx#L78) · [现有分页 Hook](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Pagination/usePagination.ts) | 复用 TradeHistory 已有的查询身份分页方式，把账户、网络、日期和实际市场筛选贯通到同一个重置依据。两个读取 Hook 的 pageIndex 只有内部判断使用，结果可删除该字段，并用 loadMore 隐藏 SWR setSize。用较短且仍有多页的过滤结果验证表格、按钮、禁用状态一致。 |
| R07 | P3 · 已确认，请求成本 | 每次 Auto Claimed revalidation 从头扫描全历史，每 500 笔一页并重复获取当前计算用不到的字段。还有单独的历史轮询和签名查询。活跃账户的请求数量随账户历史增长，当前两笔样本均小于一页，未量化线上负载。 [全量扫描](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/gmsol/fetchGmsolFundingClaims.ts#L88) · [刷新配置](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/claimHistory/useGmsolFundingHistory.ts#L116) | 优先限定重复扫描频率和体积。复用已核实的 wallet/Store/游标/执行状态筛选。汇总只需游标和 short leg 的数量、执行价，已有分页表使用不同范围和刷新需求。仅在有已确认的增量终态定义时采用游标增量或服务端汇总。用 500+ 事件验证对账、翻页数和刷新行为。 |
| R08 | P3 · 验证缺口 | 当前 CI 和 10 条定向用例成功。PR 改动测试只补 EVM fixture 的 mocks。Solana 查询、汇总金额、分页和异常路径缺少长期回归。现有单钱包浏览器通过与本轮临时探针对范围有界。 [实际测试 diff](https://github.com/gmx-io/gmx-interface/pull/3464/files) | 复用现有 fixture 补最小的 Solana 真实 Hook 和 UI 回归。优先覆盖 R02–R05 及钱包切换迟到、汇总范围和 cents 舍入。验证修复前复现、修复后通过。 |
| R09 | P3 · 交付正文过时 | PR 将汇总描述为 all indexed funding claims，未说明实际金额为逐笔短币腿舍入，且仍写本地钱包检查 pending。当前有 Kenny 的页面验收，筛选能力仍见 R02。 [PR 正文](https://github.com/gmx-io/gmx-interface/pull/3464) | 按最终实现写入口、统计口径、范围边界、已完成 QA 和其限制。R01 的产品决定在此同步，无需另开统计问题。 |
| R10 | P3 · 新增，组件职责 | 共享 ClaimsHistory 同时执行 EVM/Solana 读取 Hook、EVM CSV 控制、Action 筛选、分页和布局。Solana 仍建立 EVM 导出订阅、状态和清理 effect，EVM 仍建立 Solana 读取 Hook。现有 key 保护避免并发业务查询。CSV 单独由用户点击触发，目前没有证据表明 Solana 会发起导出请求。 [读取挂载](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimsHistory.tsx#L43) · [导出挂载](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimsHistory.tsx#L132) | 沿已有 Claims 网络分支放置两套薄接线。共享查询条件与表格，EVM 导出入口独立挂载，选中一个历史数据源。优先先移动 CSV hook 与按钮/Modal 到现有导出职责，接入 R02/R06 时一起收敛网络差异。用 Solana Claims、EVM Trade 和 EVM Account Dashboard 三个入口核对筛选、分页、导出及一次加载。 |
| R11 | P3 · 新增，经局部差分验证的删减 | Solana 适配器同时构造 amounts/tokenPrices 平行数组和已经计算好的 claimItems USD。行总额又乘一遍，tooltip 则使用后者。Solana 的两份金额从同一批腿生成，现有行可用相同精确 breakdown 表达。原 EVM 未执行 settlement 可能有金额输入而没有 breakdown。 [Solana 映射](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/claimHistory/useGmsolFundingHistory.ts#L68) · [行总额](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimHistoryRow/getFormattedTotalClaimAction.tsx#L4) | 让 Solana 已执行历史行总额和明细共用一份规范化数据，或在现有转换处一次生成明确 totalUsd。保留 EVM pending/cancelled 的已有来源，别全局按 claimItems 计算，别套用 GMTrade 顶部 short 腿舍入。两项临时真实 formatter 差分分别证实可删减边界与 EVM 反例。 |
| R12 | P3 · 新增，行数据语义 | Solana 适配器输出普通 ClaimFunding，跨三层透传 isSolana 后才补回 Auto Claimed 语义并指定 Solscan。未知签名写成空字符串。调用方遗漏布尔值时类型允许，行就会显示 EVM 的动作及浏览器链接。当前 Trade 调用路径正确。 [适配](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/claimHistory/useGmsolFundingHistory.ts#L78) · [最后消费者](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimHistoryRow/ClaimCollateralHistoryRow.tsx#L39) | 在 R10 网络接线或 R11 适配器确定行的动作和链接来源，让共享行消费明确的动作和可选链接。根据实现选一个表示即可，保留 EVM 原文案和 chain override，保留 R05 缺签名语义。勿将 Solana 新动作塞进 EVM 索引器过滤枚举。 |
| R13 | P3 · 新增，卡片 props | ClaimableCardUI 的 buttonText / onButtonClick 独立可选，允许出现无标签的可点击按钮。showUsdWithoutSign 同时控制格式和正值颜色。实际三处调用目前均成对传入，Solana 两张只读卡也符合验收。 [卡片类型与展示](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimableCardUI.tsx#L10) | 保留双卡与共享 Section，把两个按钮字段收成一个可选 action，金额表现用明确的现有展示组件或本地模式。继续覆盖 EVM 已知金额的按钮禁用、Solana 只读卡的中性金额，以及窄屏排列。无需扩展全局 NumericValue。 |
| R16 | P3 · 继承的耦合，可选收敛 | EVM Trade 的卡片额外挂载一次无筛选 `useClaimCollateralHistory`，只消费 `isLoading`。余额来自 position 和 claimable selectors。冷缓存下历史索引慢会把已有数据的金额卡片和按钮一起藏起来。表格另有历史 Hook，初始无筛选时可共享缓存，筛选后两个 key 不同。 [卡片](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/Claims.tsx#L102) · [表格](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimsHistory.tsx#L53) · [release 基线](https://github.com/gmx-io/gmx-interface/blob/2155cc0ee8/src/components/Claims/Claims.tsx#L40) | R10 收敛时保留现有 EVM 行为。若后续解除耦合，先验证现有 selector 的余额就绪条件，卡片和动作资格跟随余额数据，表格独立处理历史加载。对照余额已就绪而历史慢或失败，以及余额本身未就绪。 |

## 维护性专项复审（2026-12-15）

复核对象为 head `ae59e6566e`、release `2155cc0ee8`，GitHub 合并树和本地业务树均为 `a48e6560a3`。沿用 TRD-90 已确认的首批范围，展示 Accrued、Auto Claimed 和自动领取历史。手动资金费、返还及相关 SOL 费用保护继续按原验收项追踪。审查结论仍为需修改，阻塞来自原有 P2。此轮补充 R06、R10、R13 的删减路径，仅新增继承问题 R16。

1. **在现有网络入口选择历史数据源（R02、R03、R06、R10）。** 让网络接线选择一个读取 Hook，EVM 的 CSV 状态随控件挂载。Account Dashboard 保留直接调用 EVM 历史入口。共享日期、筛选、分页、表格和 skeleton。复用 TradeHistory 按查询身份重置 `usePagination` 的做法，继续保留同账号同网络跨筛选的 skeleton 几何。把 `setSize` 收进读取 Hook，移除两个结果中无人读取的 `pageIndex`。在此结构下可删 EVM Hook 唯一由 Solana 传入的 `disabled`。现行 EVM Hook 读取 SWR `error` 却未返回，现有共享错误提示实际只收到 Solana 的错误。EVM 独立错误状态需在原入口另行验收。
2. **规范化一次行金额、动作和链接（R05、R11、R12）。** 由 Solana adapter 表达已执行的 Auto Claimed 和可选链接，共享行使用同一份精确两腿明细计算金额及 tooltip。缺签名时保留事件和金额。EVM pending/cancelled 仍需原金额来源，已有差分探针验证空 breakdown 会改变 EVM 结果。顶部继续按已确认的旧站短币腿逐笔舍入口径。现有 EVM mapper 按 mint 判腿，Solana 同 mint 市场需要保留两条实际转账。
3. **缩小卡片输入（R13）。** 新增的两组单 section 数组只供普通 `ClaimableCardUI` 就地解构，可以直接构造。四处 `ClaimableCardUI` 调用的所有 section 均提供 tooltip，使用 `StandardTooltip` 已有的 `content`，可省去仅转发 ReactNode 的 callback 和空 tooltip 分支。按钮文案和 handler 收敛为一个可选 action。沿用 `DeltaUsdValue` 与 `UsdValue` 的现有展示方式。

| 历史经验或规范 | 当前触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-01、#3193，沿真实消费者减掉重复流程 | ClaimsHistory 同时挂两个历史 Hook 和 EVM 导出 Hook | Solana Trade、EVM Trade 和 EVM Account Dashboard | 源码追满三个入口。`getSubsquidGraphClient` 已对 Solana 返回 null。R10 可减少额外订阅和分支，保留现有 SWR 和 lazy fetcher。本轮未测量网络流量。 |
| RL-02、#3424，输入可用性由实际消费者决定 | EVM 历史 gate、Solana 签名补全与成交后 slot floor | 卡片金额、领取行与浏览器链接 | R16 的 gate 来自 release。R05 和 R14 已有同 head 的反例，分别由链接补全和仓位同步边界修复。 |
| RL-04、RL-06，保留身份与精度 | 钱包与筛选变化、同 mint 两腿、旧站顶部舍入 | 分页、skeleton、行金额与顶部 | R06 有 TradeHistory 的现成分页方式。R11 有 formatter 差分及 EVM 反例。SQD 保留显式 AND 的钱包、Store 和游标条件。独立的无筛选汇总仍供顶部消费。 |
| RL-05、RL-07，核对真实入口与最终树 | Claims 历史和导出、GitHub 合并树 | 历史布局、导出及交付状态 | 本轮重跑 8 条历史及 2 条导出用例，全部通过。GitHub 7 项检查和 4 个签名通过，diff 检查通过。Solana 长期回归继续见 R08。 |

新增判断来自源码和消费者追踪。R02–R05、R11、R14 沿用同一 head 的临时探针及生产对账。本轮未运行候选实现、再次验收钱包或运行全量测试。参考 [#3193 的复用和请求意见](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554)、[#3424 的实际输入意见](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094542)、[#3337 维护性复盘](pr-3337-maintainability-review.md) 和 [review 经验](review-lessons.md)。

## 维护性专项复查（2026-12-14）

### 同一 head 补充复核（2026-12-14）

新增 R14，其他 R01–R13 沿用上文编号与结论。本轮沿 confirmed transaction 的 requireSlot → positions snapshot → shared SyntheticsState → Claims card 追踪数据新鲜度，并检查新增 Lingui catalog 的实际译文。

| 编号 | 级别与状态 | 触发、影响及证据 | 最小修正与关闭条件 |
| --- | --- | --- | --- |
| R14 | P2 · 已确认，成交后同步状态 | refreshGmsolAccountDataAfterTransaction 在成交终态将 slot floor 传给 positions tracker。GmsolSyntheticsStateProvider 在旧位置快照低于 floor 时保留该 accepted snapshot，同时通过 positionsInfo.isSyncing 暴露追赶状态。Claims 卡片只读取 isLoading 和 positionsError，selector 从所有仓位直接累加 pendingClaimableFundingFeesUsd。仓位调整已自动领取正 funding 后，旧快照仍可能显示成交前 accrued 金额，直至索引追到确认 slot。独立的 SQD Auto Claimed 汇总不是同一快照，两个卡片可在这段时间同时显示旧 accrued 与尚未索引的旧总额。依据 [Claims 消费](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/Claims.tsx#L43)、[Synthetics selector](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/context/SyntheticsStateContext/selectors/claimsSelectors.ts#L13)、[Solana snapshot 的 syncing 状态](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/gmsol/GmsolSyntheticsStateProvider.tsx#L219) 和 [slot tracker](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/gmsol/api/GmsolAccountSlotTracker.ts#L82)。这是基于生产状态 owner 和消费者的源码追踪，本轮未签名或广播交易实测。 | 在实际接线处把 isSyncing 纳入 Accrued 金额的可用条件，保持最后已接受金额在其他适用状态的既有行为。使用 accepted snapshot 高于/低于 required slot 的 provider fixture，断言同步中不把旧 accrued 当当前值、追上后显示新值，并核对 EVM 的既有行为。 |
| R15 | P3 · 已确认，本地化目录未翻译 | PR 新增 Auto Claimed、Auto claimed funding fees、Unable to load claims history、两个 tooltip。对应新增 PO entry 在 de、es、fr、ja、ko、pseudo、ru、zh-tw、zh 的 msgstr 均为空。执行 Lingui extract/compile 可通过，但现有语言用户会看到英文原文。依据本地化规范和 [中文目录改动](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/locales/zh/messages.po#L6124)。 | 为当前支持的语言提供等义译文并按现有 Lingui 流程编译；逐语种核对上述新字符串均有译文。 |

### 需求与历史经验账本补充

| 经验或规范 | 当前触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02 / RL-04 成交后 freshness 与状态生命周期 | 成交确认提高 positions slot floor → tracker 保留旧 accepted data 并报告 syncing → shared selector 计算 accrued → Solana Claims 显示 | Accrued 与 Auto Claimed 两张卡 | Provider 和 tracker 明确产出 isSyncing，Claims 没有读取它。R14 是源码路径确认，尚无真实成交跟踪时的浏览器探针。 |
| 用户可见字符串遵循项目 Lingui 本地化规范 | PR 新增标题、action、tooltip 和失败文案 → 各 locale PO → 对应 Claims 页面 | 所有新增文字 | R15 确认 en 外九份 PO 的新 msgstr 为空，英文原文会成为其他语言的显示文案。 |

### 验证记录补充

- 同一 head 额外运行 Claims 页面中旧 accrued 值在 positionsInfo.isSyncing 状态仍被消费的定向探针，以及 loading/error 空金额状态探针，2 项均通过。同步状态结果确认 R14 的可达性，不是仅凭代码相邻推测。
- 初次跨域的 SQD hook scratch 测试因项目旧 testing-library 版本没有 renderHook、cross-fetch stub 位置不符而未通过；该临时探针已删除。不得把 scratch failure 当生产代码缺陷或验证通过。上文所述 R02–R05 的实际临时测试和原有 26 项定向测试分别按其记录计。
- 临时文件已清理，业务 worktree 保持干净。本轮没有修改 PR、Linear、业务代码、预览或钱包状态。

复核 head 同为 ae59e6566e，release 2155cc0ee8，TRD-90 验收正文无变化。结合 RL-01、RL-02、RL-06、#3337 和 #3424 复盘，先检查哪个实际消费者拥有状态、哪些字段可以删除、切掉依赖后能否保留 EVM 语义。PR #3193 的人工 review 还实测过 Solana 无 EVM RPC、multicall 或 subsquid 请求。R02 沿这一检查追到市场筛选的 EVM 池读路径，现网请求数量未重新测量。R02/R06/R07 在原行补充实现路径。本轮新增 R10–R13。 [#3193 review](https://github.com/gmx-io/gmx-interface/pull/3193#pullrequestreview-5789044554) · [#3424 检查实际必要输入的 review](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094542)

建议一轮收口 R02/R03/R06/R10，范围是网络接线、查询身份、共享筛选与表格。R05 先明确签名补全的失败语义，再结合 R11/R12 减少共享行需要知道的协议细节。R13 属于局部类型清理，独立价值较低。

复用的边界已逐项核对。现有 EVM createClaimCollateralAction 通过 token 地址推断 long/short，同一 mint 会被归到同一腿，不能直接搬给 Solana。现有 CSV fetchAllHistoryExportPages 面向导出与偏移分页。Solana 用事件 ID 作游标，汇总和 history 也消费不同范围。保留已有 GraphQL 参数化、动态导入、单一 fetchFundingEvents 和显式 AND。Chart trades 有近似的 HTTP/GraphQL 包装，但接收可注入 HTTP 并负责 widget 独立缓存。没有发现值得引入跨功能查询框架的兼容收益。

本轮新增两个临时 Vitest 差分，使用实际 getFormattedTotalClaimAction 和 USD formatter。已执行两腿数据的独立预期是 $0.80，使用 breakdown 与现行金额一致。空 breakdown 且已有报价输入的 EVM pending fixture，现行 $0.10 与直接求和的 $0.00 不同。探针通过并已清理。候选网络接线和卡片签名仍是源码方案，尚未实现或跑组合 UI。上一轮同 head 的测试与生产对账证据可复用。审查结论仍为需修改。

## 需求与历史经验账本

| 经验或规范 | 当前触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02 TRD-116 总额完整性 | 按 Store 读汇总，对照历史的市场集合，依次看完整与临时缺市场 | Auto Claimed、历史及空状态 | R01 生产样本复算，R04 实际 Hook 缺市场反例。按 scope 分别判断。 |
| RL-01 / RL-03 #3424 只消费动作需要的数据 | Solana 使用共享筛选，签名关系和市场来源分别失败 | 筛选选项、历史金额行、Solscan 链接 | R02 已追到底层 EVM 地址交集。R05 已追到 promise 拒绝。EVM CSV 控件仍维持原入口，Solana CSV 保留为既定差异。 |
| RL-04 / 旧 GMTrade #1110 保证 key 和实际快照归属一致 | 钱包 A 尚未返回，B 返回后 A 迟到。市场、日期以及后续游标变化 | 渲染行和分页 | 实际 Hook + SWR 探针验证 B 持续显示。生产日期及市场筛选返回目标事件，前后各 5 笔零重叠。共享分页身份依然欠缺，见 R06。未重验真实浏览器断线和网络切换。 |
| RL-06 / #3463 保留精确数量和显示金额的差异 | SQD 两腿最小单位乘执行价格，summary 逐笔按 cents，row 保留完整两腿 | 金额卡片、行 tooltip | 实际 Hook 用独立整数预期验证两腿 USD，生产样本另核对汇总。既定 GMTrade 舍入和 token 分行差异保留。 |
| RL-05 / RL-07 最终消费者与最终版本 | 真实合并树、源码、监控 Checks 和 EVM 空布局 | UI 和交付状态 | 已核对 4 个 GitHub Verified 签名、当前 CI 与 Cloudflare 预览。现有测试通过，Solana 长期覆盖缺口见 R08。 |

## 验证与交接

- 本轮实际运行 2 个现有文件 10 项测试，另运行 4 项临时 SWR Hook 探针，覆盖两腿金额、缺市场副作用、初始错误、切钱包迟到。另用现有 ClaimsHistory 测试夹具运行零结果清除控件的临时 DOM 反例，新反例与其余 8 项均通过。临时反例断言当前缺陷，测试通过表示复现。临时文件已清理。生产仅作正常只读对账。范围和线上数据来自当前目标版本。固定版本的 CI、组件测试及预览通过。当前 mergeable，仍为 Draft。
- 既有浏览器验收确认同一钱包顶部 $0.25、排除 TradFi 后 37 笔按市场和显示时间对应。此轮未用浏览器再次跑网络切换、离线或实际钱包交易。相关实际 UI 覆盖继续见 R08。
- 已承接 [#3337 品味复盘](pr-3337-maintainability-review.md)、[同类历史问题](review-lessons.md)、[Divhead 实际消费者反馈](https://github.com/gmx-io/gmx-interface/pull/3424#discussion_r4825094542)、[Qwinn 状态复用反馈](https://github.com/gmx-io/gmx-interface/pull/3292#discussion_r4615490315)。保留共享卡片、表格和现有 EVM 账户页契约。签名补全、市场选项和游标状态各修其实际 owner，无需另建交易服务。
- Ownership 指向 `gmx-interface-devs`。共享 Claims 与历史候选为 Qwinn，Solana 事件数据候选为 Divhead。问题表和审查结论保存到个人基础，业务与 PR 外部状态按只读 review 处理。

## 实施目标与逐项决定（2026-12-15）

目标是在 #3464 修复会误导金额或阻碍历史浏览的问题，保留已验收的 GMTrade 汇总口径和 EVM 行为。完成条件是 16 项逐项有证据和去留决定，入选修改通过定向回归，发布到原 Draft PR。当前版本为 `08b1f62f4f`。

| 编号 | 真实性与用户影响 | 成本、风险、收益和搁置代价 | 实施决定 |
| --- | --- | --- | --- |
| R01 | 生产对账确认汇总有 11 笔超出历史范围。金额会让用户误以为可从历史表复算。 | 修改说明成本低、风险低。改变汇总范围会破坏 $0.25 的既有验收结果。搁置说明会保留歧义。 | 保留 GMTrade 汇总，tooltip 明确包含表格范围外市场。 |
| R02 | Solana 字段保留 EVM chainId，旧选项与 Solana 地址无交集。 | 局部复用筛选成本低。大改市场组件的调用方风险较高。搁置会使筛选不可用。 | 使用已有 market metadata 生成 Solana 选项，禁用此入口的 EVM 池数据请求。 |
| R03 | 旧探针复现空结果卸载控件。 | 小范围表格条件，成本和风险低。搁置会让用户卡在筛选状态。 | 有筛选时保持表头，回归覆盖清除后恢复。 |
| R04 | 有效记录可随元数据消失，暂缺与不在首发范围的市场混在一起。 | 按既有配置限制查询并暴露缺失成本中低。另造历史市场解析成本高。搁置可能误报无记录。 | 历史按现有 Solana 市场配置查询，与元数据并行加载。缺失时保留已有行并报告错误，待元数据恢复补齐。 |
| R05 | 补签名失败会丢整页，签名只供链接使用。 | 局部处理成本低。保留明细收益高。搁置会把链接故障扩大到历史。 | 捕获签名查询失败、保留遥测和历史，重查成功恢复链接；主查询错误继续传递。 |
| R06 | 日期和筛选改变后旧页码仍生效。 | 复用查询身份成本低，影响局限在 Claims。搁置可能出错页或多读页。 | 重置键加入账户、链、日期和筛选，删除无人消费的返回页码。 |
| R07 | 每分钟全扫，成本随钱包历史增长。 | 目前无长历史或负载数据。增量状态须处理索引重放与重组，成本和风险中高。搁置保留既有读取成本。 | 暂缓增量、服务端汇总和查询框架。以大钱包请求数或延迟为重新评估依据。 |
| R08 | Solana 专项长期保护不足。 | 两个针对性用例成本低，编写完整矩阵成本高。搁置将留下已复现回归。 | 保留空结果清除、签名失败到恢复及市场过滤用例。钱包／浏览器复验另跟踪。 |
| R09 | PR 描述的汇总和本地验收状态已过时。 | 文档修改成本低。搁置增加人工审查误读。 | 同步 PR 正文、验证范围和剩余工作。 |
| R10 | 两套历史 Hook 同时挂载，Solana 还建立 EVM 导出状态。请求 key 已限定来源。 | 移动导出成本低。完全拆网络接线需重铸三入口，风险中等。搁置完整拆分主要是少量订阅和分支维护成本。 | 将导出状态和控件一起限制到 EVM，延后 Hook 拆分。 |
| R11 | 行重复表示金额，两个 EVM 状态不能直接共用已执行明细公式。 | 改共享数据契约需复核多个 EVM 行消费者，风险高于当前删减收益。搁置仅保留重复计算。 | 沿用当前精确两腿计算，暂缓金额模型迁移。 |
| R12 | `isSolana` 透传影响动作名与链接。现有生产入口传值正确。 | 迁移和 R11 共享类型耦合，成本中等。搁置需要以后新增入口明确传参。 | 跟随下一次实际行模型扩展，当前暂缓。 |
| R13 | 独立可选的按钮标签和回调允许非法组合。现有入口成对。 | 本地卡片类型修正成本低，能删除 tooltip 转发，验证范围小。 | 收成可选 action，复用既有 tooltip 内容入口。 |
| R14 | 成交后旧快照可能继续读为当前 Accrued。 | 消费已有同步信号成本低。搁置会短暂显示已领取的旧金额。 | 同步时保持金额未知，追上后使用已接受快照。真实成交后刷新待浏览器复验。 |
| R15 | 新词条空译文会回退英文。 | 仅新增词条，成本低。搁置影响现有语言的页面一致性。 | 补 8 种用户语言，pseudo 保持项目生成规则。 |
| R16 | EVM 卡片等待历史符合现有 release 行为。 | 修改就绪策略需验证多个 EVM 状态，收益与当前 Solana 范围关联低。搁置保留原冷启动等待。 | 暂缓，保留 EVM 已有行为。 |

验证覆盖 12 项定向 Vitest、TypeScript、改动文件 ESLint、Lingui 编译和 diff 检查。生产样本确认 48 笔全 Store 事件、37 笔支持市场历史，顶部保持 $0.25。localhost HTTP 200。新提交的浏览器交互和真实成交后同步待复验。

Kenny 确认本轮可阶段性收尾。R01–R06、R08–R09、R13–R15 已处理。R10 仅收口 EVM CSV 的挂载。R07、R11、R12、R16 暂缓。原 PR 已转为可审查状态。现行状态、验收边界和后续业务范围见 [TRD-90 当前接续点](issues/TRD-90.md#当前接续点2026-12-15)。
