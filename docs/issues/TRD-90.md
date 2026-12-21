# TRD-90 — Solana Claims

## 最新复审状态（2026-12-21 复核）

[#3464](https://github.com/gmx-io/gmx-interface/pull/3464) 当前 head `08b1f62f4f`，Divhead 已批准，PR 尚未合并。12月21日只读复核仍为 APPROVED/CLEAN、无合并冲突，实际运行检查均成功，未见新增人工 review/comment。12月17日曾复查 GitHub、QA #3469 和 Linear，未发现新增反馈；本轮未重查 Linear。Rainer 提到的空筛选时 Market 控件消失，Tano 已在此版本的 Arbitrum 和 Solana 预览复测。Divhead 要求核对的自动结算、余额刷新及 Claims 入账，已在 QA `5677542eba` 的 Solana 主网全平样本完成并回复。[批准](https://github.com/gmx-io/gmx-interface/pull/3464#pullrequestreview-6347677354) · [筛选复测](https://github.com/gmx-io/gmx-interface/pull/3464#issuecomment-7727439871) · [主网验证回复](https://github.com/gmx-io/gmx-interface/pull/3464#issuecomment-7767095458)

Auto Claimed 每 60 秒重新扫全历史是 Divhead 已提出的非阻塞性能项。下方本地优化仅减少每页字段，尚未进入 #3464，也仍保留全历史扫描。跳过重读需先确认能覆盖历史数据更正或补录的 SQD 版本契约。[原反馈](https://github.com/gmx-io/gmx-interface/pull/3464#pullrequestreview-6347886665) · [当前回复](https://github.com/gmx-io/gmx-interface/pull/3464#issuecomment-7767681756)

## 执行目标：降低 Auto Claimed 前端刷新开销（2026-12-16）

按 Kenny 要求，撤回此前自行选定的 5 分钟刷新间隔，恢复每 60 秒校准一次。汇总查询只返回游标、short-token 数量和执行价，按全 Store 市场范围逐笔舍入后累加。此改动降低单次全扫的响应体积，每轮分页请求数与原来相同。可靠地判断历史无变化并跳过重读，仍需要确认 SQD 的快照版本或更正契约。[Divhead 的性能反馈](https://github.com/gmx-io/gmx-interface/pull/3464#pullrequestreview-6347886665)

本地分支 `codex/trd-90-solana-claims` 的签名提交 `43027f888d` 恢复原刷新逻辑。相对 #3464 当前远端版本，差异只涉及汇总查询字段和定向测试。复跑 2 个 Vitest 文件共 11 项通过，覆盖 501 条事件的跨页汇总、逐笔舍入及 Claims 历史。

## 自动 Funding 与余额刷新实测（2026-12-16）

在 Kenny Chrome 的 [#3469 QA 联调预览](https://codex-solana-trade-qa-releas.gmx-interface.pages.dev/trade)，由 Kenny 签名开立 DOGE/USD 市价多单并全额市价平仓。平仓前面板显示待领 0.000007 USDC。北京时间 18:13 的 Solana 主网减仓执行已 finalized，slot 为 482167880。回执显示 4.997180 USDC 减仓款与 0.000026 USDC Funding 一起到账，合计 4.997206 USDC。钱包链上余额从 39.272303 更新到 44.269509 USDC，与 Phantom 页面精度下的 44.26951 USDC 一致。

页面未手动刷新，仓位自动更新为 0。首次切到 Claims 时最新记录尚未出现，稍后再次打开 Claims 可见同一笔平仓的 Auto claimed funding fees 记录，显示小于 $0.01，Accrued 为 $0.00。验收覆盖这次市价全平触发的自动结算、钱包余额更新和历史索引回填。此前开立的测试空单属于支付 Funding 一侧，已由 Kenny 签名平掉。

## 自动 Funding 成交样本复核（2026-12-16）

在 Kenny Chrome 的 [#3469 联调预览](https://codex-solana-trade-qa-releas.gmx-interface.pages.dev/trade) 检查 Solana，确认当天 DOGE/USD 减仓成交已出现在 Claims 的自动领取历史。Solana mainnet 的 finalized 交易回执确认减仓执行成功，包含 0.000001 USDC 的额外转账，并与减仓款一起进入收款账户。复核时钱包无未平仓位，Accrued 为 $0.00。该样本可核对已发生的自动领取与历史展示，实时观察成交后的持仓和钱包余额刷新仍需有正 Funding 的仓位。本轮未准备或发起新交易。

## 当前接续点（2026-12-15）

Kenny 确认自动 Funding 切片可以视为阶段性完成。[PR #3464](https://github.com/gmx-io/gmx-interface/pull/3464) 的 head 为 `08b1f62f4f`，目标为 `release`，当前 Open、已转为可审查、仍需 review。适用的 GitHub 检查已完成并通过，另有两个重复检查条目跳过。[Linear TRD-90](https://linear.app/gmx-io/issue/TRD-90) 在拆分后的线上状态为 In Review。

- **已交付**：GMX 共享 Claims 界面上的 Solana Accrued、Auto Claimed 和自动领取历史，沿用现有交易自动结算。已修复 Solana 市场筛选、零结果清除入口、分页重置、历史数据局部缺失和签名查询降级。Accrued 在持仓快照追赶期间显示未知。
- **验收证据**：Kenny 已在此前版本完成自动 Funding 界面验收。与 GMTrade 使用同一钱包，顶部均为 $0.25，排除 TradFi 后按市场、页面显示时间及笔数比对均为 37 笔。修复提交复查生产索引仍为 48 笔全 Store、37 笔 GMX 支持市场，汇总仍为 $0.25。该提交通过 12 项定向测试、类型检查、改动文件 ESLint 和 Lingui 编译。新提交的浏览器交互和真实成交后的同步未重新验收。
- **接续范围**：手动 Funding Settle/Claim、价格冲击返还的余额、详情、历史和手动领取，以及两类手动动作的 SOL 费用保护已迁至 [TRD-381](TRD-381.md)（Cycle 3），本期验收聚焦自动 Funding。CSV 导出和单列领取代币是已知界面差异。维护取舍沿用[实施决定表](../trd-90-review-findings.md#实施目标与逐项决定2026-12-15)，恢复时按原编号接续。
- **团队同步**：实施取舍、验收证据和后续范围已发布到 [TRD-90 评论](https://linear.app/gmx-io/issue/TRD-90/support-solana-claims-in-gmx#comment-388c4d8b-0ef5-4196-ba11-3e57050678b2)。

## 团队后续 refining 全局复核（2026-12-01）

仍Refining/未分配。细化funding自动结算与手动同额Settle/Claim、rebate实际可领状态/5天/keeper授权/历史。最新SQD源码有rebate resolver，但本轮公开base endpoint query introspection没有对应rebate查询，不证明所有服务没有，也不证明已部署可用；先确认权威入口和真实样本。 完整排序、版本和证据见[本轮报告](../solana-refining-priorities-2026-12-01.md)。角色为只读调研；未修改Linear、业务、配置或执行钱包操作。

2026-11-24，参与角色：只读 refining 调研，未认领实现。[Linear](https://linear.app/gmx-io/issue/TRD-90)。

已沿 TRD-170 追到 SQD #44，于 11/23 merged；main 有 rebateBalances/rebateClaimSources/rebateClaims，含 READY/SYNCING、revision、source/授权量与分页，不能称返还后端不存在。但默认关闭/重放/生产启用未证明，Keeper #475 仓库本轮无法解析，合并与部署未知。funding 自动结算/手动同额动作与 rebate claim 分开核实；五天不证明链上可领取。

完整固定版本、代码/PR/生产查询证据及排序理由见 [11 月 24 日 refining 调研](../solana-refining-priorities-2026-11-24.md)。本文未完成业务实现或验收；恢复时刷新受影响依赖。

## 全局实施候选复核（2026-11-27）

角色：只读就绪调查。仍 Refining / 未分配；正文明确keeper五天规则与实际claimable数据前置，旧SQD不用于证明GMX前置满足。 完整证据、优先顺序和验证边界见 [本轮报告](../solana-readiness-2026-11-27.md)。未开发、运行页面/交易或修改 Linear。

## 首发实施条件复核（2026-12-14）

角色为只读就绪核验。截图中 Divhead 提议评估首发纳入 Claims。实时 [TRD-90](https://linear.app/gmx-io/issue/TRD-90) 为 Todo，Linear 负责人 Kenny，无直接 blockedBy、评论或关联 PR。需求沿用共享 Claims，保留改仓位大小、调整保证金时自动领取正 funding。手动 Settle 和 Claim 展示同一余额并执行同一结算领取动作，状态同步且金额只计一次，历史需覆盖自动和手动结果。价格冲击返还针对减仓时超过市场上限的负价格冲击，五天规则以实际授权及可领状态为准。手动签名前须计实际费用、必要 rent 及适用 keeper fee，覆盖 SOL 不足和足额，保留 EVM 行为。

- 远端 `release` 为 `2155cc0ee81a0b14128288bd3e03ac41dd0ca8a1`。[#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 已合入订单交易和 SOL 保护基础。共享 Claims 卡片及历史可复用，Solana `fundingClaims` 仍关闭，旧 Claims 交易及索引路径为 EVM。固定 WASM 声明有正 funding 待领估值，公开 SQD TradeEvent 暴露自动领取相关字段，旧站自动领取历史使用 TradeEvent。仍需核实手动 funding 的 Solana 指令或订单形式、准确金额、独立领取权限与历史标识。
- [TRD-170](https://linear.app/gmx-io/issue/TRD-170) 已 Done，[SQD #44](https://github.com/gmsol-labs/gmtrade-sqd/pull/44) 已合入。Ethan 将端到端验证移到仍为 Todo 的 [TRD-245](https://linear.app/gmx-io/issue/TRD-245)。[TRD-347 讨论](https://linear.app/gmx-io/issue/TRD-347#comment-a13f9c61-017c-47bd-b73e-ab9dc520a5bb) 确认 SQD 已提升到生产，同时将偶发 BACKFILLING 跟进留在 TRD-245。本轮直查 GMX 配置的生产 [SQD](https://gmx-solana-sqd.squids.live/gmx-solana-base:prod/api/graphql)，其公开 schema 已有 rebateBalances、rebateClaimSources 和 rebateClaims。GMX Store 下的抽样余额和历史返回 READY 与完整空历史，尚未验到非零可领样本、领取参数或成功交易。Keeper #475 当前账号不可读取，GMX 要采用的领取构造、签名契约及 USD 估值口径仍应确认。
- 可开始共享 UI 接入、返还余额和历史的真实读链路、自动 funding 历史的字段核对。完整首发验收仍取决于手动 funding 的交易契约和返还的真实可领、签名费用、上链及成功刷新证据。没有运行钱包交易或修改业务和 Linear。

### 按 GMTrade 已有能力划定首批范围（2026-12-14）

Kenny 明确优先复用 GMX 已有 UI 和逻辑，按 GMTrade 已支持的主流程开工，暂搁确认阻塞或尚无支持的非核心功能。固定 GMTrade main `1fa49d5bc4c5defc5f17ffc163e1beeee8407df7` 的 Claims 页面展示待领取正 funding、已自动领取金额和自动领取历史，历史使用 SQD TradeEvent。[GMTrade #463](https://github.com/gmsol-labs/gmx-solana-interface/pull/463) 明确改仓位大小或保证金时自动领取，页面无手动 funding 领取。旧页面也展示 rebate 信息，但所查最新实现没有手动 rebate 交易入口，旧文案不得继承到 TRD-90。

判断：按 GMTrade 已有能力，funding 主流程具备开工条件。复用 GMX Claims 卡片、持仓 funding 计算、历史表格与分页，在数据层适配 Solana 持仓和 SQD 自动领取事件。使用钱包、Store 及网络范围，保留明确的加载、空和失败状态，历史行按实际 token 数量和价格计算并正确标记 Auto Claim。沿用订单现有自动结算，不新增交易。生产 schema 已核对字段，追加的近期非零 TradeEvent 样本查询超时，尚待使用真实钱包事件验证金额、网络切换和 EVM 回归。

手动 funding Settle/Claim 保留为原 AC 待办。Rebate 余额与历史可用生产 SQD 独立推进，待同一钱包的非零样本核对后再开放对应展示，并以实际可领余额为准。Rebate 手动交易仍待确认构造签名路径以及 TRD-245 的真实领取和刷新证据。如首发验收仍要求完整 TRD-90，需保留这两项交易 AC，不能把首批范围视为整单 Done。

### 自动 Funding 交付（2026-12-14）

从远端 release `2155cc0ee8` 建立独立分支 `codex/trd-90-solana-claims`，提交 `3554c53bfd` 已签名，[Draft PR #3464](https://github.com/gmx-io/gmx-interface/pull/3464) 目标为 release。复用 GMX Claims 卡片、表格、筛选和分页，展示持仓已累计的正 funding 和自动领取事件。localhost `http://127.0.0.1:3032/trade` 已启动，待 Kenny 在 Solana 钱包下手工验收。类型、相关 ESLint、Prettier、Lingui 及 10 条 Claims 历史和导出用例通过。手动资金费、返还余额与领取、历史总计及 Solana CSV 待后续。

生产 SQD 中金额条件的 OR 与钱包、Store、游标平铺时，游标实际未生效并重复返回第一页。最终查询用显式 AND 包住共同过滤条件和金额 OR。真实钱包只读复核两页各五条，钱包和 Store 均匹配，两页无重叠，首批五条均匹配执行签名。展示使用协议事件的最小单位金额和执行价格，分别保留 long、short 两笔协议转账，含同 mint 市场。

本地验收反馈 Solana 单张 Accrued 卡片右侧出现竖线。原共享卡片按父容器的最后一个子元素隐藏右框，紧随卡片的历史表使该规则失效。将桌面竖线移到 EVM 卡片行，仅作用于并排卡片之间。已校验本地 Tailwind 生成的选择器，相关 ESLint 和 Prettier 通过，修复 `a13d84f5b3` 已推送原 Draft PR。

按 Kenny 提供的 GMTrade 和 EVM 截图，Solana Claims 复用 EVM 的双卡框架，桌面左侧 Accrued、右侧 Auto Claimed，窄屏纵向排列。右侧通过现有 SQD 条件按钱包和 Store 翻页汇总全部已执行资金费，独立于历史筛选。只读生产样本返回 74 条唯一事件且汇总为正，类型、格式、lint、Lingui 与 10 个相关用例通过，浏览器目视待复验。签名提交 `33f2e22ddc` 已推送 [Draft PR #3464](https://github.com/gmx-io/gmx-interface/pull/3464)。

同一钱包的 Auto Claimed 验收截图中，GMTrade 为 $0.25，GMX 为 $0.46。复核 [GMTrade 数据映射](https://github.com/gmsol-labs/gmx-solana-interface/blob/1fa49d5bc4c5defc5f17ffc163e1beeee8407df7/app/src/hooks/statsHooks/useClaimHistoryData.ts#L74) 与[汇总](https://github.com/gmsol-labs/gmx-solana-interface/blob/1fa49d5bc4c5defc5f17ffc163e1beeee8407df7/app/src/components/ExchangeNew/ExchangeList/ClaimHistoryList.tsx#L95)，查询虽取出 flags，映射未写入 isLong，汇总会固定取 short token 金额，并在逐笔格式化后相加。GMX 按各自执行价格汇总两笔资金费，Store 执行分别传入并转出两个金额，同 mint 市场亦可有两笔转账。截图没有地址，尚未逐笔归因 $0.21 差额。未改业务代码。

Kenny 要求顶部 Auto Claimed 与 GMTrade 一致，签名提交 `ae59e6566e` 已推送原 Draft PR。顶部只汇总 short token，逐笔按 GMTrade 方式保留两位小数再累加，金额用普通美元格式。历史明细保留两笔真实资金费。对同一生产查询的 74 条样本按两种实现复算均为 $0.01，类型、lint、本地化与 10 条相关测试通过。截图对应钱包的 $0.25 仍待刷新复验。

Kenny Chrome 两个已打开页面使用同一钱包，Claims 顶部均显示 $0.25。GMTrade 三页 75 行，排除 NATGAS/USD、WTI/USD、USD/CHF 共 20 行后剩 55 个显示行。按市场和显示时间对齐，同组 Long/Short 展开行合并并保留同一分钟的重复领取后有 37 笔，与 localhost 两页逐组一致。此为页面层验收，GMTrade 表格无签名可供逐笔比对。

Kenny 确认本次实际界面验收看起来无问题，范围为 Draft PR #3464 的 Solana 自动 funding 展示和历史。对照当前验收项，手动 funding Settle/Claim、价格冲击返还余额与详情/历史/手动领取，以及两类手动交易的 SOL 费用保护仍待实现。Solana CSV 导出未接入，当前历史表不单列领取 token。Linear 仍为 Todo，#3464 仍为 Draft。

复核 GMTrade 现网 Solana Claims，当前界面仅展示 Positive Funding Fees 的 Accrued、Auto Claimed 及历史。GMTrade main 的 [ClaimOther](https://github.com/gmsol-labs/gmx-solana-interface/blob/1fa49d5bc4c5defc5f17ffc163e1beeee8407df7/app/src/components/ExchangeNew/ExchangeList/components/ClaimOther/ClaimOther.tsx#L40) 将价格冲击返还的展示代码注释掉，未发现现网手动领取入口。旧前端需求 TRD-61 仍为 Backlog，后端端到端验证 TRD-245 为 Todo，生产 SQD 的读接口可用性沿用前述核验。

## PR #3464 深度自检（2026-12-14）

对 head `ae59e6566e`、release `2155cc0ee8` 完成目标审查，结论为需修改。[问题记录表](../trd-90-review-findings.md#问题记录表) 记录 R01–R15 和历史经验、消费者验证。验收钱包按 GMTrade 算法的 $0.25 中，$0.15 来自历史未展示的市场。另发现 Solana 市场筛选接 EVM 池数据、零结果失去清除入口、已支持市场临时缺少 metadata 或签名补全失败时的列表退化，以及交易确认后旧 accrued 金额可能持续显示至索引追上 slot。新增本地化文字尚未翻译。手动 Claims 与返还仍沿用已确认后续范围。

2026-12-15 在同一 PR head 上做维护性专项复审。沿用 R06、R10、R13，补充可删减的路径。新增 R16 记录 release 已有的 EVM 卡片与历史加载耦合，作为可选项。重跑 10 条 Claims 历史及导出用例通过。仍为需修改，精简顺序及兼容边界见[专项复审](../trd-90-review-findings.md#维护性专项复审2026-12-15)。


## Cycle 2 / Cycle 3 现状复核（2026-12-17）

自动 funding #3464 已获批准，当前 In Test。实资验收需覆盖加减仓、加减保证金与全平后仅结算一次。TRD-381 实际无 cycle。 [两周期现状与证据](../solana-cycles-2-3-2026-12-17.md)
