# Solana Pools 可实施范围与前置依赖 — 2026-11-30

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
