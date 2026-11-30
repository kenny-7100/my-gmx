# Solana Pools 可实施范围与前置依赖 — 2026-11-30

> 2026-11-30 16:18 已按用户授权执行Linear拆分：[TRD-116](https://linear.app/gmx-io/issue/TRD-116)保留当前可独立交付范围；[TRD-269](https://linear.app/gmx-io/issue/TRD-269)承接历史指标/收益。Fee APR图虽可开始适配，为避免未确认口径阻塞基础交付，正式交付归269。两条双向relatedTo，不设置269阻塞116；下方调查可行性与最终需求归属分别理解。详情见[拆分记录](issues/TRD-116.md)。

## 当前结论：允许使用 GMTrade SQD 后的重新核验（北京时间约16:05）

本节取代下方14:55调查中“旧SQD不可用作来源”及“尚未发现Solana历史源”的结论。用户明确允许前端直接依赖GMTrade SQD；仍沿用此前明确的 **EVM前端走API的功能，Solana也走API；EVM直连SQD的功能，Solana可直连SQD** 标准。本次是调查目标，不恢复业务开发目标，不修改Linear或发布消息。

结论：已有基础信息、RPC总持仓和原生存取继续可做；**GLV历史Price图已有可直接接入的数据，Fee APR历史图已有可开发与对账的实际源，不应继续笼统等待新API**。APY/performance的SQD底层数据存在，但既定API路径与GMX指标契约尚未齐备；GM历史价格与用户质押收益另有实质口径问题。允许访问某服务，不等于其中所有同名字段与GMX等价。

“可推进”表示前端有条件开始/继续实质实施，不代表已实现、已交付或完整验收。“有阻塞”只约束相应正式指标/扩展范围，不阻止独立代码和数据对账工作。

### 可推进

| 功能 | 来源/可实施内容 | 状态与验收边界 |
| --- | --- | --- |
| GM/GLV列表与详情、搜索/筛选/排序、详情直达及移动布局 | 复用GMX共享组件与需求分支路由 | 已有主体；依赖缺失指标的排序随该指标接入，不把布局完成称为完整功能完成 |
| 当前池信息、TVL、Supply、当前LP价格/估值 | GMX API市场config/values＋RPC池/mint/GLV账户＋既有报价/WASM | 继续现有实现；GLV底层GM不重复统计TVL，数据过期/缺失不能当0 |
| Balance＝钱包ATA＋质押本金、对应当前USD | 已验证RPC owner Position发现、PDA/controller/vault校验及批量钱包ATA读取 | 待补业务selector；多仓位求和、切钱包、部分/全部解押仍需实现验收；可交易余额只取钱包可用LP |
| 当前组成、About、容量和Last rebalance | 当前池/GLV状态＋SDK/WASM | 已有实现可收口；容量不冒充保证成交数量 |
| 支持GM/两个crypto GLV的原生存取及报价 | RPC＋SDK/WASM＋已有GMTrade keeper执行路径 | 已有真实交易切片；异常、拒签、pending恢复和SOL资金保护可继续完善，不等待历史指标 |
| **GLV详情Price历史图** | 直接查询SQD `glvPriceHourlies`，底层`GlvPricing.value / supply` | **新增可接入范围**。两只支持GLV均有历史；按真实事件时间显示稀疏点、转换精度、处理无事件区间，不伪造每小时价格；当前报价继续用实时路径 |
| **GM/GLV详情Fee APR历史图的数据接入与原生APR适配** | 直接查询`marketGmInfoDailies`/`glvInfoDailies`的`apr`；当前配置所有mint都有真实记录 | **可开始实质开发/对账，不必等新REST端点**。这是每日记录的滚动7天单利APR，不能将日均值直接充当GMX任意时间窗Fee APY；正式验收前需完成费用组成、单位和时间窗语义对账，若需改变GMX指标含义则按AC确认，不默认为已同义验收 |
| 历史查询公共适配、时间窗/分页/缓存/错误与缺失状态 | 已有SQD endpoint、共享图表与Pools provider | 可开发数据读取/转换并复用图表；APY/performance正式UI仍按API约束接入，不用另写前端算法绕过 |
| Pools/Earn导航接缝、网络/钱包隔离与EVM回归 | 共享路由、session与已有状态 | 独立工作可做；完整Earn组合验收接续正式UI/数据，不能以此认领Earn完成 |

### 有真实前置，暂不能完成相应正式能力

| 功能 | 已发现的真实前置/差异 | 谁需协助、解除条件 |
| --- | --- | --- |
| GM/GLV Fee APY（列表、详情、各时间窗） | SQD有apy/apr，但处理器固定滚动7天，旧站列表平均最近90个日APR；GMX API按所选时间窗取fee+borrowing APR后用`exp(apr)-1`。不是同名字段直接替换。正式Solana `/v1/apy`仍404，且当前源码无Solana对应实现 | **GMX API＋指标契约**。可以复用SQD，但要提供7d/30d/90d/180d/total等实际消费窗口、费用组成/精度/新池规则与真实样本；若原始历史不足才需SQD补充，不预设必须改SQD |
| Annualized performance数值/排序 | SQD已有普通与V2字段，且值不同；不是GMX `uniswapV2Performance`返回契约。现有API的Solana路径仍404 | **GMX API＋基准/算法对账**。明确普通/V2/total及历史长度不足处理，提供mint级同义结果；不把LP涨跌幅替代表现 |
| Performance图及列表hover曲线 | SQD每小时保存30/90/180d/total滚动年化结果，不自动等于GMX选定区间内的performanceSnapshots | **GMX API＋序列契约**。提供时间戳、所选区间内同义performance序列，验证起点、基准、年化/非年化及采样；有raw数据不等于已有可直接消费的序列 |
| **GM详情Price图按GMX LP估值语义完成** | GM的`gmPrice`由存入投入价值÷minted或取出输出价值÷burned计算，可能含费用/价格影响；小时表选每小时首个存取事件，没有事件就没点。未证明与GMX历史LP价格快照同义。GLV则是value/supply，必须分开判断 | **数据/指标口径**。确认可接受成交隐含价则可前端直连；若要求历史NAV/上下界，需要SQD或其他既有正式历史源提供可验证的同义估值。当前未证明仅靠已有字段能无损还原，不能直接把成交隐含价标为同义净值 |
| GM累计/7d已赚费用，覆盖stake/unstake | `marketGmUserHourlies.totalFees/totalFees7d`可查询，但处理器明确说明settled/accrued逻辑不能跨stake/unstake追踪收益；stake/unstake事件存在不等于收益视图已关联owner与vault | **收益归属修复＋既定GMX API出口**。覆盖部分解押、多仓位、7天边界、历史回填/去重，与实际样本对账；允许直连并不修复结果。不能断言技术上永远不能由前端重放，但当前没有已验证、完整、可消费的收益模型 |
| GM hover的365d预估 | 公式可由前端实现：当前总持仓USD×7d APY；缺的是上面的正确APY输入 | **随7d APY解除**。不依赖累计/7d个人历史收益接口修复，可单独接入 |
| 任意非ATA钱包账户的全部余额（如纳入） | 已验证RPC方法限制仍在当前证据范围；SQD `tokenBalances`是变更历史，不是已验证的全账户实时发现/余额契约，公开schema没有独立account字段。不能把其最近一行当owner总额 | **RPC账户发现或经验证的正式发现能力**。不阻塞已支持ATA＋登记质押本金；本轮未重新跑RPC，不将历史查询说成本轮新验收 |
| Shift、额外RWA池、EVM专属激励/Express等完整覆盖（条件范围） | 需求分支只登记两个crypto GLV、Shift禁用；这些不是同一个“SQD缺接口”问题，不能默认全部支持或全部不支持 | **产品支持矩阵及对应协议/报价能力**。按TRD-116 AC确认适用/省略/适配；现有原生存取不因此暂停 |

### 新增实证与可复核事实

1. **最新来源一致**：本次`ls-remote`核实release `700fa44a16381eb76d29abce6ab5caf45dd8d580`；API main `95c55c7ddcb9af81076d56b3540d9dfbc3f91e1d`；SQD main `66f39989670647d0d99ad3530af44d0d3e19d323`；旧前端 main `8229ee1b2c73c3fac14ca5f9f5856a5bc333d87e`。本地相应参考checkout一致，未移动。需求worktree `solana-pools-trd-116`仍`1c8a1f975d7fa3daa963a754af3bc05ffec65c93`且clean。
2. **Linear实时**：TRD-116仍Kenny/Refining，updatedAt `2026-11-27T11:30:59.261Z`；正文仍要求复用GMX、完整列表/详情/存取、余额/费用/预览、网络钱包切换、不支持能力先经Chloe确认；blockedBy TRD-92。评论仅一条建议拆子需求。状态/关系本身不证明当前实现阻塞。
3. **已有直连先例**：[#3223](https://github.com/gmx-io/gmx-interface/pull/3223) MERGED，2026-11-25T18:30:57Z合入release。`src/config/indexers.ts`新增硬编码URL常量（不是env变量）；`createGmsolChartTradesFetcher`直查tradeEvents；provider已接线。API `src/config/protocolStats.ts`默认也指向同一SQD，protocolStats service引用gmtradeSquidSource；仅证明源码/默认配置，未核实线上环境覆盖。
4. **线上SQD**：`https://gmx-solana-sqd.squids.live/gmx-solana-base:prod/api/graphql`在2026-11-30 08:00 UTC左右HTTP200、`Access-Control-Allow-Origin: *`，查询没有GraphQL errors。Python urllib曾403，curl成功，不能把前者当整体不可达。实时schema含下述实体，不含EVM的`prices`、`aprSnapshots`、`annualizedPerformance`、`performanceSnapshots`同名顶层查询。
5. **按当前配置逐mint查询**：需求分支静态配置63个GM、2个GLV，逐一按mint查询price/apr/performance的最早与最新各一条，三类均63/63、2/2有记录。不是全历史完整性验证，也不等于所有配置池均当前启用。APR最新均11月30日00:00Z，performance最新均06:00Z；GM事件价格最新分布7月10日–11月30日，说明部分池长期无新样本，不能视为实时价格。不能以事件旧就断定索引故障。
6. **GLV真实样本**：WSOL-USDC `7r3XADNMW12k8QiLPaFjW1giYMJNZzUjmDA5HiK7hAPu`最早2025-03-14T12:00Z、最新2026-11-29T11:00Z（实际事件11:00:56Z），raw price `126006292827`；USD/最小LP单位精度20、LP精度9，转换整枚LP USD为`1.26006292827`，再适配GMX USD30。USDC-USDC `7uwzUKKbXHNmpC5x67apE7JgAmPoWWQpCf7jJZRTqjMk`最新11月29日12:00Z，raw `185021433439`＝`1.85021433439` USD/LP。是历史事件估值，不与今日实时价对账。
7. **实际窗口而非cleanup注释**：从2026-06-03起至查询时，WSOL-USDC GLV有301条小时price记录、180条APR日记录；GM `DAY6Qr1FKgJQFvjJAhFUZUWHzx8UbbbkRmt6G6AYswWG`有180条APR日记录。源码虽有90天cleanup意图，线上仍查到更早数据，不能据注释断言180d不可用，也不能据一个样本承诺永久保留。
8. **同名指标不等义**：WSOL-USDC GLV同一06:00Z行，`annPerformance30d=-0.11552822170396211`，`annPerformance30dV2=0.05937942173896721`，两者甚至异号。APR日记录`apr=0.0005334096738579282`表示0.05334096738579282%，不是已乘100的数。旧站365d以用户7d费用外推；GMX以当前持仓×7d APY估算，不能复用旧站这条计算。
9. **质押原始事件可读**：公开owner `23Q3xyAvpD5FqkcQ1WBeppHSyyLqfpwjfA1FFbUVceX9`本次查到stake/unstake的owner/mint/position/amount/timestamp；同时可读用户fee视图。未做相同mint全生命周期收益重放/链上对账，样本某两行totalFees=0不作为收益丢失的实证。缺口依据是处理器和视图未修正的归属逻辑。
10. **API缺口复核**：正式Solana `/v1/apy?period=7d`、`/v1/performance/annualized?period=90d`、`/v1/performance/snapshots?period=90d`、`/v1/yield/gm-user-earnings?account=<上述owner>`本轮仍404。结合最新源码的Solana路由及API开放PR标题/分支筛选未见专项，不覆盖未公开/未提交工作，不以404断言全部底层数据不存在。

### 代码与继续工作的入口

- SQD [schema](../gmtrade-sqd/squids/core/schema.graphql)：`MarketGmInfoDaily`/`GlvInfoDaily`、`MarketGmPriceHourly`/`GlvPriceHourly`、`*AnnPerformanceHourly`、`StakeGmGlv`/`UnstakeLp`。
- GM价格：[market-price-processor.ts](../gmtrade-sqd/squids/core/src/utils/market/market-price-processor.ts)、[小时采样](../gmtrade-sqd/squids/core/src/utils/market/market-gm-price-hourly-processor.ts)；GLV价值/供应量：[glv-info-processor.ts](../gmtrade-sqd/squids/core/src/utils/glv/glv-info-processor.ts)。GM价格raw是20位美元除9位LP raw，适配整枚LP USD30需乘`10^19`，不可直接把11位raw当USD20整币价格。
- APR：[GM处理器](../gmtrade-sqd/squids/core/src/utils/market/market-gm-info-processor.ts)固定7天费用因子差/平均价并年化；[GLV处理器](../gmtrade-sqd/squids/core/src/utils/glv/glv-info-processor.ts)类似。GM `feesPerGmForApy`只累计TradeEvent/SwapExecuted，相关计算包含给池的order/liquidation/borrowing部分；不能将其字段名解释成不含borrow。GLV用feesPerGlv。费用组成/分母/时间权重需与GMX对账，不能用“字段叫apr”代替对账。
- EVM/API [getBaseApys](../gmx-api/src/domain/market/marketService.ts)、[statsService](../gmx-api/src/domain/stats/statsService.ts)、[PerformanceController](../gmx-api/src/routes/v1/performance/PerformanceController.ts)；前端[MarketGraphs](../src/components/MarketStats/MarketGraphs.tsx)的Price取min/max中价，APR取aprByFee＋aprByBorrowingFee后转百分比。
- 用户收益：[userFeeHourly.view.ts](../gmtrade-sqd/squids/core/src/model/userFeeHourly.view.ts)；GM处理器多处stake/unstake警告，GLV处理器同样有。RPC当前余额路线见[TRD-115](issues/TRD-115.md)。
- 旧站仅作计算/查询参考：[poolsSquidOverview](../gmx-solana-interface/app/src/components/Pools/Hooks/poolsSquidOverview.ts)、[poolsSquidDetail](../gmx-solana-interface/app/src/components/Pools/Hooks/poolsSquidDetail.ts)。不复制旧零值兜底、无上限全表查询或旧后端运行依赖。

建议顺序：先补总Balance，再接GLV Price历史；同时实现/对账SQD Fee APR适配。另向API/索引侧提供APY、两类performance和质押收益的明确契约缺口。GM Price要先确定历史价格定义。若用户随后明确撤销“EVM走API则Solana也走API”，再重新评估APY/performance前端计算路线；本次不擅自把允许SQD扩大为撤销该标准。

本轮完成只读源码/远端/Linear/GraphQL/REST核验；未运行浏览器、业务测试/构建、钱包签名或交易。原始响应临时留本机`/tmp/trd116-sqd-recheck/`，持久证据为本节的版本、查询实体、样本与限制；不要求接手者依赖临时文件。既有真实交易与RPC余额证据沿用其原范围，完整TRD-116 AC仍未通过。

## 以下为14:55历史调查（来源限制已被上文取代）


核验时间：北京时间 2026-11-30 14:55。角色：范围拆分与就绪调查；未实施业务、修改 Linear、创建 PR、运行测试/构建或执行钱包/链上写入。用户明确创建本轮调查目标，范围已确认是 **Pools 列表＋GM/GLV 详情＋相关存取操作**，Earn 只查直接关联。不将此前首发交易范围中 Pools 后移的安排用于排除本次详情页。

## 产品口径与拆分原则

- 复用现有 GMX 布局、组件、交互，覆盖桌面和移动；详情包含列表点击、直达、头部、图表、组成、About 和存取。
- GM/GLV Balance 显示钱包＋质押总持仓；总持仓和可直接卖出的钱包余额分开，不能把质押本金当作可直接取出的钱包 LP。
- hover 沿用 GMX：GM 保留累计、7d 已赚费用和365d预估；GLV 不额外迁入旧 GMTrade 收益 hover。Earn GLV 历史收益不是 Pools GLV 当前余额前置。
- 缺正式数据的对应字段/图表接入先等待数据侧，其余继续推进；不删除原AC，不用0、Arbitrum池历史、旧GMTrade后端/SQD或新第三方服务补缺。
- “能做”指已有技术和数据前置，仍可能需实现、验证与交付；“暂不能做”指完整真实数据接入受明确外部能力约束。UI布局、空态和接口消费准备本身可做，不把它们冒充真实指标完成。

## 现在能做

| 工作块 | 覆盖页面/交付内容 | 已核实的可用前置 | 当前状态与边界 |
| --- | --- | --- | --- |
| 列表与详情基础流程 | GM/GLV列表、搜索/切换、行点击、详情直达、返回、桌面/移动布局 | 共享PoolsContent/PoolsDetailsContent；需求分支SolanaPools及路由回归已有；TRD-116明确要求详情 | 已有实现，继续复用和验收；不等待新设计或历史指标，不代表已经合入release |
| 当前池信息与估值 | 列表/详情的池名、资产、TVL/supply、当前GM/GLV价格 | 正式Solana markets/config与values实调200；链上mint/market/GLV；固定WASM估值和现有报价适配 | 已有实现；TVL不重复相加GLV底层GM。当前LP价格可做，不等于历史Price图可做 |
| 钱包＋质押总持仓 | GM/GLV列表Balance、详情Balance/当前USD；仅质押也保留资产 | 官方RPC按owner发现Position可用；固定协议Position/controller/vault与当前LP价格；同日批量账户身份/余额证据见TRD-115 | **待补实现**，当前业务selector仍只取walletBalance。限已支持mint的钱包ATA＋登记质押本金；多仓位、刷新一致性、钱包切换和部分/全部解押仍需验证 |
| 组成及About当前数据 | Backing/Market composition、GLV组成GM、Buyable/Sellable、Last rebalance | 共享composition/About；当前GLV账户含组成、余额、调仓时间；协议SDK reserve/PnL容量与GLV限额已有适配 | 已有实现可收口；静态容量不是包含费用/价格影响的成交承诺；不用EVM公式替代Solana上限 |
| GM原生存入/取出 | 共享表单、直接支持抵押币、SOL/WSOL、报价、确认、完成及余额刷新 | 固定SDK/WASM、官方RPC、builder/模拟/keeper终态追踪已实现；11月27日DOGE GM往返有finalized成功证据 | 当前支持路径可继续完善；历史单池单钱包样本不等于全部池/四钱包/异常场景通过 |
| GLV原生存入/取出 | 当前支持GLV的底层GM选择、报价、存取、原生SOL输出、状态刷新 | 两个已登记crypto GLV全部组成已核对；GLV四类builder之一及报价有实现；11月27日WSOL-USDC GLV/AAVE路径真实往返成功 | 可推进当前支持范围；不扩为旧站全部RWA GLV，也不包括用户Shift |
| SOL资金保护与异常恢复 | 签名前网络费、keeper费、rent检查；拒签、失败、pending恢复、上下文隔离 | prepare/send已有资金检查、两次模拟和签名校验；TRD-222规定统一文案及逐步签名前验证 | 可直接补齐统一文案和错误映射、校验每次签名时机及异常矩阵；当前字符串尚不满足完整222要求，不等待收益API |
| 时间窗、占位与网络隔离 | 30d/90d/180d/Total选择和90d默认、列表详情共享持久化、缺失指标明确不可用、保留EVM | 共享usePoolsTimeRange和localStorage已有；Solana provider明确unavailable，详情已有历史指标占位 | 可复用/完善，不造假曲线、不把错误当0；已有选择器不意味着对应数据已提供 |
| Pools/Earn导航接缝 | Pools内导航及与Earn的入口/目标约定、基于正式UI接续 | Earn正式UI #3211可读、相关链接/路由已有参考；现有授权允许在需求线接核验过的前置代码 | 可做导航/组合适配；#3211仍开放未合并，业务hook未接数据，完整Earn页面与收益不属于本行完成声明 |

## 有前置依赖，暂不能完成真实数据接入

| 暂缓项 | 影响位置 | 已核实的缺口/真实前置 | 恢复接入的条件 |
| --- | --- | --- | --- |
| GM/GLV Fee APY | 列表APY、详情头部APY、相关当前指标 | EVM useGmMarketsApy依赖OracleKeeper /apy；正式Solana /v1/apy?period=7d返回404，当前Solana controller无同义实现，未确认其他可直接消费的正式源 | 数据侧确认按GM/GLV mint的APY、时间窗/费用口径、精度、freshness与缺数据规则，提供可验证入口/样本 |
| Annualized performance数值 | 列表和详情表现值/排序 | /v1/performance/annualized返回404；当前价无法生成对Uniswap V2式基准的同义年化表现 | 正式基准与算法、各时间窗、历史起点和年化值契约＋部署数据 |
| Performance历史序列 | 列表snapshot/hover、详情Performance图 | /v1/performance/snapshots返回404；与年化值是不同消费数据，只有一个结果数值不足以画历史曲线 | 与年化同口径的timestamp/performance序列、采样/时间窗/无数据规则与真实GM/GLV样本 |
| LP Price历史图 | 详情Price tab | EVM usePriceSnapshots消费官方EVM SQD的prices，不是底层资产蜡烛图；未确认Solana可直接消费的正式LP历史序列 | 数据侧确认正式API/索引入口，LP mint/min/max price/timestamp、历史覆盖与采样；当前LP估值不能补造过去价格 |
| Fee APR历史图 | 详情Fee APR tab | EVM useAprSnapshots消费官方EVM SQD的aprSnapshots；当前Solana borrowing/funding rates不是同义LP手续费APR | 正式Solana LP APR时间序列，确认手续费/借贷费等组成及精度、采样/历史覆盖；不借用EVM历史或质押GT奖励APY |
| GM累计及7d已赚费用 | 列表Balance hover、详情GM收益字段 | EVM /v1/yield/gm-user-earnings返回lifetimeFeeUsd/recent7dFeeUsd，Solana同路径404；现有服务校验EVM地址且依赖EVM subgraph。旧SQD明确stake/unstake历史归属缺口 | 正式base58 owner/mint历史费用契约，包含质押/解押时间及费用归属、部分解押、去重/回填、仅质押与跨7d窗口对账；当前质押数量相加不能替代历史收益 |
| GM 365d预估费用 | GM Balance hover相应项 | 前端使用当前总持仓价值×过去7d APY估算；计算可实现，但当前缺正式Solana APY输入 | APY正式提供后结合新的总持仓计算；可与累计/7d接口分别接入，不能把它描述成收益接口直接返回或保证收益 |
| 任意非ATA钱包账户持仓（如要求完整覆盖） | “全部钱包持仓”范围 | 官方RPC当前getTokenAccountsByOwner实测-32004 Method is not supported；已知ATA批量读取可用，owner质押发现可用，不能据此覆盖任意非ATA账户 | 官方RPC开放合适的账户发现方法或确认可用正式发现入口；这是范围扩展的真实限制，不阻塞上表已支持ATA＋质押切片 |

## 不应误列为数据阻塞的范围与验收

用户Shift、旧站另外4个RWA GLV及EVM专有桥/GMX Account/Express/奖励活动，不能因本分支尚未实现就统称后端阻塞。当前明确只有存取、两个登记GLV，Shift禁用；RWA新增需要逐池确认组成/市场/报价和协议支持。未取得完整支持矩阵或确认新增范围，不声称全部能做，也不以笼统等待API理由归入上述历史数据等待项。按TRD-116 AC由产品确认无法支持能力的处理，后续逐项核实。

GMX布局的可复用性不证明Solana完整AC已满足。完整导航验收仍受正式Earn组合版本影响；真实多钱包/动态stake-unstake/异常场景由相应实施切片完成，钱包签名与广播需另有授权。本轮不以历史成功扩大当前验收，也不为了调研重复跑构建或全套测试。

## 核验依据与版本

- Linear实时读取TRD-116/115/222全文、关系、评论；项目88项已结束分页，用于交叉查相关/新增项。116为Kenny/Refining，115为Backlog；226再次读正文，带GMTrade标签并指定旧 /v2/cache/daily/annPerformance，不作本项目正式数据来源。
- 官方interface release `700fa44a16381eb76d29abce6ab5caf45dd8d580`、API main `95c55c7ddcb9af81076d56b3540d9dfbc3f91e1d`，与今日已核实基线一致。业务开发线`solana-pools-trd-116`/`1c8a1f975d7fa3daa963a754af3bc05ffec65c93`，clean；本轮直接复读列表/详情/provider/余额selector/GLV组合/交易费用与发送路径。
- 实调solana.gmxapi.io：markets/config和markets/values为200；apy、performance annualized/snapshots、gm-user-earnings上述路径均404。结合源码路由及两仓全部开放PR标题/分支核对，未发现专项交付。只证明已查正式路径/成果尚不可消费，不证明未公开工作或所有可能服务均不存在。
- Earn正式[#3211](https://github.com/gmx-io/gmx-interface/pull/3211)仍OPEN、待approval、返回checks成功，head `61a50ac83b83471406cecbef030008b66feeb2a8`；今日既有源码核查业务hook为空。TRD-116全状态编号搜索只返回playground #3318，未发现独立交付PR；不能用此证明没有其他人的本地工作。
- 协议最新官方HEAD `85fd39764b5dedc21bfb0b2a909aab834da90169`；liquidity-provider/src/lib.rs的Git blob `1b71d46d49591a92f991606338685edda4b4dba0`与固定pin `7fe4008292ff`一致，因此今日[质押RPC方案](issues/TRD-115.md#solana-钱包质押-rpc-方案深查2026-11-30)相关布局证据仍有效，不扩为整个协议无变化。
- 本轮官方RPC `https://rpc.gmx.io/solana/dev` + Origin localhost:3010，用curl复核owner过滤Position查询：slot475668698，公开样本owner返回3项；getTokenAccountsByOwner仍-32004。不重做今日已核验的PDA/controller/vault及同批钱包ATA对账。Python urllib曾403、同入口curl成功，不能将前者误报为RPC整体故障。
- 源码入口：业务线`src/pages/Pools/SolanaPools.tsx`、`src/pages/PoolsDetails/{PoolsDetails,PoolsDetailsHeader,PoolsDetailsAbout}.tsx`、`src/components/MarketStats/MarketGraphs.tsx`、`src/domain/gmsol/pools/{GmsolPoolsDataProvider,composeGlvs,prepareLiquidityTransactions,sendLiquidityTransactions}`、余额selector及`usePoolsTimeRange`；数据侧`src/routes/solana`、v1 APY/Performance/Yield、gmUserEarnings域。

既有实质实现/真实交易证据接续[TRD-116](issues/TRD-116.md)，持仓/历史收益分界接续[TRD-115](issues/TRD-115.md)，SOL保护接续[TRD-222](issues/TRD-222.md)。本报告只拆范围，不自动拆建/更改线上需求或通知数据侧。
