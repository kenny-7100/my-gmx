# Solana release 界面可用性扫描（2026-12-22）

基线：官方远端 release `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`。按源码固定快照扫描，不读取工作分支作为 release。当前 `solanaNetwork: 0`，本报告按该开关开启、用户选中 Solana 后的界面判断。角色为只读源码审查，使用 frontend:gmx-interface-review 的入口→消费者方法；未修改业务、Linear、PR，未启动浏览器、交易、远端故障注入或全量测试。以下“确认”指源码控制流确认，不是本轮页面复现。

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
