# DES-88 — Solana Earn 设计代码交接

## release 入口重新开放核验（2026-12-22）

角色：只读原因调查。官方 release `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`；[UI PR #3211](https://github.com/gmx-io/gmx-interface/pull/3211) 已由 timgmxio 于 2026-12-22 11:18:05 UTC（北京时间 19:18:05）合入，merge `74d2401f87962bc440d624338527d0b9fd35e40f`。此前 OPEN 结论保留为历史。

对比 merge 第一父提交：SideNav 原先仅对 Solana 放行 trade/wrapped，本次新增 earn；MainRoutes 新增 Solana `/earn`、`/earn/portfolio`、`/earn/discover`，匹配顺序早于仍含 `/earn` 的 EVM_ONLY_PAGE_PATHS。因此当前开放由本次 UI 合并直接引入，并非原菜单过滤遗漏；原 EVM-only 拦截已被新增精确路由优先匹配绕过。

合入 UI 不等于业务接通：release 的 useSolanaEarnData 仍仅返回钱包会话、gt/lp undefined、assets=[]、isLoading=false。PR 正文明确无 Solana 数据源，`/gt-points/my`、`/gt-points/buyback` 为占位，GM/GLV 目标仍 EVM-only；release SolanaRoutes 未提供 GT Points 路由，落入 PageNotFound。对应用户截图的入口可见、数据未开放和 GT Points 404，源码原因一致。未做浏览器、钱包或完整功能验收，未修改业务、Linear、PR 或外部评论；后续关闭入口或加门控需作为明确实现处理。

## Earn 前端交接就绪评估（2026-12-04）

角色：需求与代码交接分析，非完整 PR 自审或功能验收。核对正式 UI head `61a50ac83b83471406cecbef030008b66feeb2a8` 与 TRD-115 全文、DES-88 产品/体验确认、正式 review；当前 release 固定为 `265d90247546a5934759d8033a8deab03239f9d4`。

结论：**设计主体可承接，前端现在可做 refining、数据映射并在需求分支接续实现；正式 UI PR 尚未完成技术收尾，不能称已合入或 Earn 功能完成。** 不要求设计师先实现 TRD-115 的数据能力，不从零重写已交付 UI。DES-88 Done 可解释为设计交付完成，无需仅因业务未接而退回；PR 收尾与业务接入分别跟踪。

- 已有 Solana Portfolio/Discover 路由、两 tab、Summary、GT/LP 面板、GM/GLV 资产卡片与 FAQ；Chloe/Tano 的设计确认可复用。`useSolanaEarnData` 仍只有钱包会话，`gt/lp=undefined, assets=[], isLoading=false`，不存在真实资产/收益交付。
- UI PR 内最小收尾：处理[余额未知误显示零资产的未解决 review](https://github.com/gmx-io/gmx-interface/pull/3211#discussion_r4773590128)、同步 release 解决冲突、完成技术 review。只读 `git merge-tree --write-tree` 确认当前冲突仅在十份 `src/locales/*/messages.po`，MainRoutes/FAQ 自动合并；未实际解决或验证合并产物。七项 CI 成功只覆盖现有 PR，不能证明解冲突后的组合通过。
- 接入边界：`SolanaEarnAsset` 沿用 EVM 的 `GlvOrMarketInfo`/多链 balances，`GmGlvAssetCard` 仍使用 `PLATFORM_TOKEN_DECIMALS=18`、ContractsChainId 和 `/pools/details` 的旧路径/查询参数；不可直接传 Solana 原始 9 位 LP 数量。接入方须适配精度、链标识/徽标、目标页面及 Buy/Sell 行为，尽量扩展既有组件，避免另造平行卡片。
- `SolanaEarningsOverview` 的 portfolioBreakdown 被 `!gt || !lp` 一并阻断：只有持仓/估值可用、GT 或 LP 历史暂不可用时，总资产也显示 N/A。接入应按模块表达 loading/unavailable/error/confirmed-zero，不让独立的持仓估值依赖收益齐全；资产列表/入口 redirect 也需使用真实已知状态，不能把未知余额认作零。
- GT decimals=7 带待确认注释，GT 两个导航与文档链接明确占位；types 是消费者字段清单，非已确认上游契约。这些属于接续对齐项，不因有链接或 bigint 类型即判可用。

数据接入/跨任务依赖集中见 [TRD-115 本轮评估](TRD-115.md#earn-前端交接与实施切片2026-12-04)。本轮仅静态追踪真实调用链与合并预演，未新跑浏览器、构建、测试或链上交易，未修改他人分支、Linear、PR 或发布评论。

## web3 UI 交付状态复核（2026-12-04）

角色：只读交付调查。实时Linear已Pasha/Done，completedAt为12月1日23:52北京；这关闭设计任务，不代表PR或真实功能完成。正式[#3211](https://github.com/gmx-io/gmx-interface/pull/3211)仍OPEN/非Draft/REVIEW_REQUIRED/CONFLICTING，head `61a50ac83b`，返回7项SUCCESS；12月1日记录的MERGEABLE已过期。timgmxio于12月3日01:50北京留[inline评论](https://github.com/gmx-io/gmx-interface/pull/3211#discussion_r4773590128)：余额不可用时不应对所有已连接钱包显示No GM or GLV yet，应显示N/A并仅对确认零余额显示空态；不是批准。PR正文仍明确数据未接、N/A/占位链接。对应TRD-115仍Backlog/未分配/无cycle，未发现专属业务交付PR。

读取对应DES/TRD正文、关系与全部评论（均无下一页），正式PR状态/body/comments/reviews/checks及作者全状态PR列表。Tester继续仅供设计评审，不作为合并或真实交易证据；本轮未修改Linear/PR、未执行页面/测试/签名广播。

2026-11-24，角色：只读调研，未认领实现。结合用户提供的 Chloe 聊天截图、Linear 正文/全部评论、GitHub PR 和源码核对。

- [需求](https://linear.app/gmx-io/issue/DES-88)：Pasha / In Progress。Pasha 在 Linear 发布的 PR/预览与 GitHub `user-web3` 作者相互对应，支持其为设计交付账户；GitHub 个人资料未填写姓名。
- 正式 [PR #3211](https://github.com/gmx-io/gmx-interface/pull/3211)：`des-88` → `release`，head `b2467ec7b17da959ec0f35f5e6bfcab2a5e6c677`，Open、非 Draft、REVIEW_REQUIRED，未合入。独立 [Tester #3216](https://github.com/gmx-io/gmx-interface/pull/3216) 明确不合并。
- 已有 Portfolio/Discover、资产与收益汇总、GT 面板、GM/GLV 卡片、FAQ、Tooltip 和移动端布局代码。Chloe 确认内容；Tano 11-20 确认调整并表示 good to go；Pasha 11-23 表示 ready for dev review。设计/体验确认不等于真实功能验收，GitHub 当前无正式 review 记录。
- `src/components/Earn/Solana/useSolanaEarnData.ts` 只读取钱包会话，`gt/lp` 为 undefined，`assets` 为空；`solanaEarnTypes.ts` 是页面需要的数据形状，不能当作已确认服务端契约。`SolanaAssetsList.tsx` 复用 `GmGlvAssetCard`，并未证明其 EVM 依赖和操作已适配 Solana。
- [TRD-115](TRD-115.md) 接续真实资产/LP 收益/GT/回购数据、已质押与未质押合并和收益连续性、池详情与 GT 导航、加载/失败/刷新及钱包隔离。GT 文档链接仍为占位。
- 三个 UI PR 均修改 MainRoutes/SideNav，合并需同时保留 Earn、GT Points、Referrals 的路由和菜单；不能以 Tester 分支的完整 diff 认定全为 Pasha 实现，其中含同步 release 的他人成果。

边界：核对源码和远端状态，未运行页面、构建、测试或真实交易；未核实所有目标数据源的当前就绪情况。按用户与 Chloe 对话，可先做前端 refining，正式实现承接 UI 交付；本记录不授权修改他人分支或合入 PR。
