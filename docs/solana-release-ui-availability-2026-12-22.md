# Solana release 界面可用性扫描（2026-12-22）

基线：官方远端 release `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`。按源码固定快照扫描，不读取工作分支作为 release。当前 `solanaNetwork: 0`，本报告按该开关开启、用户选中 Solana 后的界面判断。角色为只读源码审查，使用 frontend:gmx-interface-review 的入口→消费者方法；未修改业务、Linear、PR，未启动浏览器、交易、远端故障注入或全量测试。以下“确认”指源码控制流确认，不是本轮页面复现。

当前三项发布准备实施见[交付记录](#三项发布准备的实施与交付2026-12-22)；下文扫描保留历史观察。

## 发布前需要处理的可见入口

| 编号 | 级别/环境 | 入口与触发 | 实际行为、证据与建议 |
| --- | --- | --- | --- |
| UI-01 | Medium；预览可见，生产有缓存风险 | Trade → Market graph；已保存 MARKET_GRAPH 或从其他网络切入 | Chart 按 isDevelopment 提供入口，但 activeTab 仅取缓存值，不按环境或网络归一化。DebugMarketGraph 混用 SDK EVM token 表与共享 Solana route，Best swap path 对 tokens[step.tokenInAddress/outAddress].symbol 无保护。建议 Solana 隐藏页签，渲染前把不可用选择回退 Price；覆盖 Swap 分支。 |
| UI-02 | Medium；生产也可见 | Earn → Portfolio；连接有 GM/GLV/GT 的 Solana 钱包 | useSolanaEarnData 固定 isLoading=false、gt/lp=undefined、assets=[]，不读取真实资产。SolanaAssetsList 因此显示 No GM or GLV yet，统计值 unavailable；Earn 根入口也因空 holdings 总是跳 Discover。建议发布前暂时隐藏/隔离未接通 Earn，并保留路由级说明；如要发布 Earn，应由 TRD-115 接真实 producer 后验收，不用零值伪装。 |
| UI-03 | Medium；生产也可见 | Earn → Discover → Buy GM / Buy GLV | 两张卡均链接 /pools；SolanaRoutes 没有 Pools 页面，该路径落入 EVM_ONLY_PAGE_PATHS，显示 EVM networks only。它是完整提示的死路，不是组件崩溃。建议禁用/隐藏这两个 CTA，或待真正 Solana Pools 合入并验收后开放。 |
| UI-04 | Medium；生产也可见 | Earn → Discover → Manage GT；Portfolio → Current sellable GT | 分别链接占位路径 /gt-points/my 和 /gt-points/buyback；SolanaRoutes 无对应路由，落入 PageNotFound。Current sellable GT 的链接不依赖 gt 数据是否可用。建议在正式 GT 路由/业务交付前隐藏/禁用入口，不能因其他开发分支已有实现认定 release 可用。 |
| UI-05 | Low；仅开发/预览 Debug | Settings → Debug → Markets monitoring / Oracle keeper monitoring / Permits testing | 入口无网络筛选；/monitor、/oracle-keeper-debug 落 EVM notice，/permits 在 Solana 无路由而 404。RPC monitoring 不属此问题，/rpc-debug 有 Solana 分支。建议只保留当前网络可用工具，其他入口标明 EVM 或隐藏。 |

UI-02/03/04 属同一 Earn 外壳开放后，数据与下游页面未交付的不同消费者后果，不应报成多个独立底层故障。此前记录见 [TRD-115](issues/TRD-115.md) 与 [DES-88](issues/DES-88.md)。建议本轮发布准备优先关闭 Market graph，并对尚未交付的 Earn 采取一致的入口/路由策略；具体发布范围由 Kenny 确认，扫描不构成修改授权或整体验收。

## 固定版本源码证据

- [Chart.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/TVChart/Chart.tsx#L56)：页签列表、localStorage、Swap 内容分支。
- [DebugMarketGraph.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/DebugMarketGraph/DebugMarketGraph.tsx#L238)：Best swap path 直接按 route token 地址访问 SDK token 表。
- [GmsolSyntheticsStateProvider.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/domain/gmsol/GmsolSyntheticsStateProvider.tsx#L335)：globals.chainId 保留 EVM settlement chainId，Solana 数据进入共享 state。更正早先口头归因：不能断言 Solana 下 getWrappedToken(chainId) 必然 undefined，更不能把 wrappedToken.address 当作截图已验证堆栈。
- [useSolanaEarnData.ts](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/Earn/Solana/useSolanaEarnData.ts#L7)：明确未接数据，固定空返回值。
- [SolanaAssetsList.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/Earn/Solana/SolanaAssetsList.tsx#L81)：空数组到 No GM or GLV yet。
- [SolanaEarnRedirect.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/Earn/Solana/SolanaEarnRedirect.tsx#L10)：空 holdings 选择 Discover。
- [EarnProductCard.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/Earn/Discovery/EarnProductCard.tsx#L60)：Buy GM/GLV 和 Manage GT 的链接。
- [solanaEarnTypes.ts](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/Earn/Solana/solanaEarnTypes.ts#L9)：GT 占位路径。
- [GtPanel.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/Earn/Solana/GtPanel.tsx#L64)：数据 unavailable 时仍存在的 Buyback 链接。
- [MainRoutes.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/App/MainRoutes.tsx#L209)：Solana 明确路由、EVM notice 和 404 的顺序。
- [DebugSettings.tsx](https://github.com/gmx-io/gmx-interface/blob/bdc90bd99d18ebe53e4f5203249b21cdda25e4b0/src/components/SettingsModal/DebugSettings.tsx#L113)：预览设置中的监控/permit 链接。

## 扫描范围与排除的误报

实际读取路由、桌面/移动共用 SideNav、Trade chart/Price/Depth/Net rate 入口、TradeBox 与能力配置、Positions 菜单、图表下单菜单、Trades/Claims 的网络分支和导出、钱包 modal 主入口及移动/桌面子视图、Settings 的 Trading/Display/Notifications/Debug 分支、Earn 的路由/数据/卡片。查阅功能分支/历史文档仅作去重，未将其当作 release 能力。

| 检查项 | 源码观察 | 本轮证据边界 |
| --- | --- | --- |
| Stop Market / TWAP / 限价加仓附带 TP/SL | features 为 false，菜单/表单按能力过滤；图表菜单也筛选 Stop Market | 未复跑浏览器及持久化模式跨网络回归；不是整体验收 |
| Express / One-Click / GMX Account | Solana capabilities 为 false，Express section 不挂载、钱包以 walletOnly 展示 | 未交易 |
| Wallet Send / Receive / Export private key | MainView 的 Solana 分支隐藏这些 EVM 操作 | 网络切换时残留 modal view 的边界未运行验证，不报已确认可达故障 |
| 手动 Funding Claim / Price Impact Rebate | Claims 使用独立 SolanaFundingClaims，展示自动结算金额和历史，不挂 EVM 手动操作 | 数据/真实 settlement 未重新验收 |
| Trades / Claims CSV | Solana 下 export 按钮与 modal 不显示 | 已拆分未做，但不属于暴露的坏入口 |
| Pools / Referrals / Stats / Leaderboard 主导航 | SideNav 按 SOLANA_NAV_KEYS 过滤；直接 URL 返回 EVM notice | Earn 的绕行链接另报 UI-03 |
| Price / Depth / Net rate | 有 Solana 数据/计算或 networkId 接入；Net rate snapshots 用 Solana SDK networkId | 不以单个静态依赖证明所有线上市场都有数据；未发现与 Market graph 同类确定入口缺口 |
| 支持聊天 | Solana 下 useShowSupportChat 返回不可用，入口隐藏 | 未验证第三方服务 |
| 设备推送 | 明确注明仅 Arbitrum；Solana 无 EVM 钱包时提示先切 Arbitrum | 这是有明确范围说明的 EVM 设备设置，不报 Solana 交易推送已实现或按钮无响应 |
| 仓位分享 | useAffiliateCodes 对 Solana address 跳过 EVM 查询，不挂创建 EVM referral 表单；分享动作允许不带推荐码 | 未上传图片或调用第三方分享；不报整项分享不可用 |

本轮不扩展为资金安全、报价准确性或全部迁移功能的验收。网络费展示、TP/SL 后续 PR、订单历史拆分属于其他任务，未把缺功能或已知逻辑缺陷混入“可见坏入口”数量。

## 实施与验证建议

优先完成 UI-01、UI-02/03/04 的发布范围收敛和 solanaNetwork 全量开启；UI-05 为预览 QA 清理。只改页面入口不能替代路由保护和持久化选择归一化。定向验证：Solana 新访问/老缓存、EVM→Solana、Swap、desktop/mobile，以及不可用 Earn 深链；保留 EVM 原行为。未启动全量测试、生产构建或浏览器，不把本报告称为 QA 通过。

审查建议：NEEDS CHANGES（发布入口收敛），不代表已发布外部 review。未查询/修改任何 Trading issue 当前状态。

## 三项发布准备的实施与交付（2026-12-22）

Kenny 明确授权本次只处理三项：Solana 隐藏 Market graph、不可用的持久化页签选择回退 Price（含 Swap 和切网）、solanaNetwork 全量开启；Earn 与 Debug 链接均排除。无 Linear 编号，使用本地任务 solana-rollout-ui，不新建或修改 Linear。

开发从个人基础 3e472ae327 派生，独立签名合入当时 release a4a2a8d463，保留基础上他人尚未提交的 TRD-413 文档。开发业务提交 bc0061ec12；交付时 release 新合入 #3486，故基于 19c87c5458 精确转入一个业务提交，交付 head 82a9a5d6eb668ea0279b878e051db76e007d4cac。交付仅 index.html、Chart.tsx、其既有 Chart.spec.tsx、config/ab.ts 四文件，不带个人工具、知识或开发 merge。

实现：用当前 networkId 过滤已有页签，渲染前按可用列表解析 activeTab，菜单高亮、普通内容和 Swap 分支共用；不增加 effect/镜像 state，不改写用户原有 EVM 调试选择。solanaNetwork 从 0 改 1，复用原 loadAbStorage 对旧 false 的迁移；HTML 解析阶段按全量开启后的保存网络判断 EVM ui-flags 预取，避免旧 false 缓存与应用初始化结论不一致。保留独立 solanaTrading 交易门控。#3471 同样修改 AB 和 HTML startup，应在后续合并时保留全量 Solana 语义，不把仅 release 预览默认开实验等同正式开放。

| 经验/规范 | 触发路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04：入口过滤也要处理缓存恢复/切网 | 存 MARKET_GRAPH → Solana → EVM → Solana | 真实 Chart/Tabs/Suspense，position 与 Swap | 一个正式回归覆盖两种模式，原 release 因找不到 Price 失败；修复通过，保留 EVM debug；已保护 |
| RL-01：复用现有状态 owner | tabsOptions → activeTab | 高亮与两条内容分支 | 无新增状态或迁移 effect，直接推导有效页签；已保护 |
| RL-04：迁移必须核对最早读取方 | HTML 预取 → ab.ts 旧 false 迁移 → 当前网络选择 | EVM keeper 预取、Solana network helper | 12 种缓存/选择/环境组合的临时检查通过，EVM 用户不被自动切网；已保护 |
| RL-05：验证应区分原缺陷 | 同一正式测试替换回原 Chart 源码 | Price 内容与 debug 页签 | 原版1项因预期行为失败（其余2项跳过），fixed源码已恢复；不是导入或编译失败 |

开发目录37项正式测试和12组合scratch检查通过；交付19c新组合也实跑相同37项正式测试（6文件）及1项scratch，合计7文件38项通过。修改源码 ESLint/Prettier、diff及GPG验签通过。HTML未带入原有无关JSON格式调整。App及Landing类型检查最终均通过；Landing期间曾因临时文件先被移出而报TS6053，清理结束后对干净最终目录重跑两项目类型检查通过，无业务修改。未运行全量、生产build、浏览器或钱包QA。临时检查已移出两处业务目录，源码保留在/tmp/solana-rollout-startup.scratch.spec.ts供本机会话复查。

Ownership按release@a4a2a8d463/90天的1530提交与当前open PR核对：Chart的近期主要作者为Tano/Qwinn，config/HTML关联Divhead、Tim，CODEOWNERS为gmx-interface-devs；#3373/#3471有相关路径重叠。此次为复用既有配置与局部入口修复，无新共享owner/协议契约，不代发咨询、review请求或外部评论。代码可供人工review，不等于获准发布或整体验收。

交付完成：[Draft PR #3527](https://github.com/gmx-io/gmx-interface/pull/3527)，base release、head codex/solana-rollout-ui-release/82a9a5d6eb，单业务commit已推origin，GitHub验证签名valid。PR保持Draft，无主动review请求，正文明确全量开关及#3471的合并交集；新CI待完成，不宣称已通过。开发/交付目录均clean，恢复从已登记本地task进入；后续修复先回开发线，再精确转入同一delivery。

## AB 开关全量开放与毕业历史核验（2026-12-22）

Kenny追问solanaNetwork的开放方式是否符合历史。本轮只读查询Git历史、提交关联PR与官方当前发布文档，没有改#3527、业务代码或外部开关，没有运行新测试。

官方[发布流程 Flags](https://github.com/gmx-io/gmx-kits/blob/main/kits/frontend/docs/onboarding/release-process.md#flags)本轮通过GitHub contents读取确认：AB只用share 0/1，中间比例每浏览器分配一次、不会持续重抽；流程为0隔离→preview开/关验证→随release以share1发布→再一个release后删除flag。AB需要UI部署，keeper UI flags是独立运行时控制，不混同。

| 证据 | 历史实际修改 | 对当前方案的含义 |
| --- | --- | --- |
| Divhead [d7c52a877e](https://github.com/gmx-io/gmx-interface/commit/d7c52a877e63a062734d77ac96fa704191aa10d9)，2025-05-26，属于已合并[#1657](https://github.com/gmx-io/gmx-interface/pull/1657) | enable sponsored call for all，将testSponsoredCall从0改1；其余仅import整理 | 与#3527把solanaNetwork从0改1的全量开放方式一致 |
| [cfd5a685ae](https://github.com/gmx-io/gmx-interface/commit/cfd5a685aecf8e58f823518651f64dcd954bc278)，2026-05-01，属于已合并[#2307](https://github.com/gmx-io/gmx-interface/pull/2307) | Fix AB flag 100% rollout not enabling for existing users：配置为1时把存储的enabled:false迁移成true | #3527复用已有修复，不新增迁移逻辑；此前12组合已验证实际行为。旧时代0→1提交本身不代表当时已正确覆盖旧用户 |
| Divhead [e1bda7b459](https://github.com/gmx-io/gmx-interface/commit/e1bda7b459b71a0910b758a67a687e196dd89a6d)，2026-05-20，已合并[#2477](https://github.com/gmx-io/gmx-interface/pull/2477) | 删除值已为1的testMultichain/testSponsoredCall等配置及业务检查 | 明确存在后续删除flag的清理阶段；这个历史实例间隔长于一个release，不伪称历史全部严格按现行时点执行 |
| Divhead [3d5ba2f2a6](https://github.com/gmx-io/gmx-interface/commit/3d5ba2f2a6e660fba57b14ec7a834e485e12aff1)，已合并[#1654](https://github.com/gmx-io/gmx-interface/pull/1654) | 直接删除testExternalSwap:0.5及UI/quote的AB gate，保留其他可用性条件 | 历史也有直接去门控的rollout；现行文档明确建议先1后清理，不为模仿早期做法把本次扩成全路径移除 |
| Divhead [af3ba7845d](https://github.com/gmx-io/gmx-interface/commit/af3ba7845d8b1355694a3206d707968decd0e57c)，已合并[#2127](https://github.com/gmx-io/gmx-interface/pull/2127) | 删除testRpcFallbackUpdates配置及旧tracker/条件分支 | 毕业可包括旧实现清理，范围比开启默认值大，不能只删配置却保留读取 |

结论：#3527符合当前规范的全量开放阶段，无须为了毕业立即删除所有Solana gate。正式生效时间是该改动随release进入生产UI部署；合入release只更新集成版本。后续稳定发布周期再单独清理AB配置、helper及所有消费者；始终保留按实际网络选择的条件和独立solanaTrading交易许可。没有新增一次“毕业服务”或服务端AB配置步骤的证据。历史PR/提交合并与具体生产部署/验收分开，本轮未重建那些旧生产部署。


## #3527 与最新 release 的冲突解决（2026-12-23）

Kenny 授权实施。同步官方 release `4403c448f6`，确认冲突来自已合并 #3471/TRD-385 与 #3476/TRD-330，只有 index.html 与 Chart.tsx。先在既有 development 解决并验证，再在 delivery 合入同一 release 并精确使用 development 的已验证内容；两端最终五个业务文件逐字一致。保留原提交和上游历史，未 rebase、聚合、强推或修改他人分支。development 签名 merge `3928fd1948` 与存储回归完善 `a682eca528` 已推 my-gmx 原开发分支；delivery 签名 merge `9bae086d7c` 与对应完善 `2f24ca8d9d` 已推 origin，更新同一 [PR #3527](https://github.com/gmx-io/gmx-interface/pull/3527)。新提交本地 G，GitHub verified/valid；PR 已为非 Draft，本轮保持原状态，未请求 reviewer、发评论或合并。

HTML 保留上游 __getStartupAbFlags、预取/错误上报两个消费者，以及其他实验项的 release alias/override/production-preview 规则；在同一读取入口反映 Solana share=1，匹配应用初始化会迁移旧 false（包括旧 override）的现有规则。Chart 从环境已有 TABS_OPTIONS 再过滤 Solana Market graph，activeTab 同时保护生产环境禁用项和网络禁用项，普通内容/Swap/菜单共享。没有增加状态、effect、缓存或开关框架。原 solanaTrading 门控未改。

原有 appStartup/TRD-385 矩阵随正式全量语义更新，并加入生产/alias 的旧 disabled override 两行；保留其他实验默认值不持久化的保护。正式回归直接覆盖 HTML 预取→ab 初始化→启动错误上报。未新增独立测试套件，临时 production Chart 探针未入 PR。

| 经验/规范 | 当前触发路径 | 消费者/效果 | 证据与结论 |
| --- | --- | --- | --- |
| RL-04 最早消费者与迁移保持一致 | HTML 旧 false → share=1 迁移 → startup reporter | 无多余 EVM 预取，错误事件记录与应用开关一致 | 两个 saved-disabled 场景移除 HTML 适配后均因多发两次 EVM 请求失败，恢复后通过；已保护 |
| RL-04 保留上游环境及网络限制 | 缓存 MARKET_GRAPH → Solana/EVM/Swap | Price 回退与 EVM 开发调试入口 | 既有正式 Chart 回归通过，临时生产模式 3 项通过；已保护 |
| RL-07 冲突解决保留历史契约 | release 默认实验项 → 手动 override/production-preview → storage | 其他实验策略保留，默认值不写成用户持久化选择 | 既有启动矩阵 10 种组合通过，getAbFlags、storage 与 HTML reporter 联合断言；已保护 |

开发和交付各 6 文件 56 项定向测试通过；最终存储断言完善后，两端既有启动矩阵 10 项复验通过（属于前述用例，不累计为新增覆盖）。交付 SDK 声明产物生成、最终 App/Landing 类型检查、改动源码与正式测试 ESLint 零 warning、Prettier 和 diff 检查通过。临时生产 Chart 3 项通过，移除 startup adaptation 的反证 2 项按目标断言失败并已恢复。未启动本地全量、生产 build、浏览器/钱包验收。PR 相对 release 只有 5 个业务文件，原主目录两份 dirty 文档未触碰。推送后 GitHub MERGEABLE，新的 CI/预览已启动，不能沿用旧 head 绿灯宣称新检查通过；人工 review 和发布验收仍开放。
