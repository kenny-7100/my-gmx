# Trading Cycle 1 任务状态核对（2026-12-08）

## Unification 范围再次核对（2026-12-08 17:42，北京时间）

角色：只读计划与周期调查。实时读取 [TRD-101](https://linear.app/gmx-io/issue/TRD-101) 完整正文、关系和评论（空），以及 Trading cycles；精确筛选 Trading / GMX and GMTrade Frontend Unification / Cycle 1、2，包含归档，两份清单均 hasNextPage=false。补读 Cycle 2 全部16条活跃任务完整正文、关系与评论，评论均分页结束。本轮不核验 GitHub、代码、部署或实际功能，不将正文所列 PR 状态当作本轮 GitHub 观察。

- Cycle 1 仍16条：14 Done、2 Duplicate，无活跃任务。清单沿用下方同日表格。
- Cycle 2 现18条：5 In Test、7 In Review、4 In Progress、1 Done、1 Duplicate；活跃16条。TRD-207虽属项目但为普通Ecosystem维护，单独标明；119的本地化范围保留在101，不代表完成。
- 核心70/72/78/83/84已In Test，标签QA Rainer；负责人仍依assignee区分Kenny/Sulliven。158、116、151已In Review，305已归Cycle 2。
- 额外回读222：Canceled、cycleId=null，已不在Cycle 2；取代本页15:59时“原Cycle 2保留”的历史观察。非永续SOL保护回归116/110/213/90/113/114，158保留永续与保证金。取消不代表实现或验收完成。
- 101 updatedAt=2026-12-04T12:20:59.313Z，仍Divhead/In Progress/无cycle、无附属独立文档；正文仍以12月10日为验收后的条件目标，明确12月4日里程碑未完成。正文含旧状态、222独立Cycle2安排及旧preview/SDK版本说明，不能替代实时任务字段或最新GitHub与部署。
- 发布验收仍包含真实钱包、开仓附TP/SL→改单→平仓及每步minContextSlot消费者核验、保证金、SOL安全、pending/recovery、钱包网络切换与EVM回归、桌面移动、本地化、发布监控与回滚。107/108/109仍In Progress。
- 91/110/213/116等在本cycle并行推进，不因此改写101“After trading”范围或承诺同步公开；151独立聊天可先交付，交易错误Contact support仍待正式交易进入release，305负责自测/review修复/测试跟进。父子任务行保留，不将行数当独立功能数。

| 需求 | 内容（Linear 原文） | 负责人 | 状态 |
| --- | --- | --- | --- |
| [TRD-83](https://linear.app/gmx-io/issue/TRD-83/adapt-solana-position-and-order-actions-to-gmx) | Adapt Solana Position and Order Actions to GMX | Sulliven An | In Test |
| [TRD-84](https://linear.app/gmx-io/issue/TRD-84/close-positions-edit-and-cancel-orders-on-solana) | Close positions, edit and cancel orders on Solana | Sulliven An | In Test |
| [TRD-78](https://linear.app/gmx-io/issue/TRD-78/show-solana-market-order-sending-and-filling-status) | Show Solana Market Order Sending and Filling Status | kenny | In Test |
| [TRD-70](https://linear.app/gmx-io/issue/TRD-70/adapt-perp-order-entry) | Adapt Perp Order Entry | kenny | In Test |
| [TRD-72](https://linear.app/gmx-io/issue/TRD-72/build-check-and-send-solana-order-transactions-with-the-gmsol-sdk) | Build, check and send Solana order transactions with the gmsol SDK | kenny | In Test |
| [TRD-158](https://linear.app/gmx-io/issue/TRD-158/complete-sol-insufficiency-feedback-and-balance-check-edge-cases-for) | Complete SOL insufficiency feedback and balance-check edge cases for perpetual actions | kenny | In Review |
| [TRD-116](https://linear.app/gmx-io/issue/TRD-116/integrate-solana-pools-and-liquidity-actions-into-gmx) | Integrate Solana Pools and liquidity actions into GMX | kenny | In Review |
| [TRD-110](https://linear.app/gmx-io/issue/TRD-110/support-solana-swap-in-gmx) | Support Solana Swap in GMX | Sulliven An | In Review |
| [TRD-213](https://linear.app/gmx-io/issue/TRD-213/send-and-receive-sol-and-spl-tokens-from-the-solana-wallet) | Send and receive SOL and SPL tokens from the Solana wallet | Sulliven An | In Review |
| [TRD-305](https://linear.app/gmx-io/issue/TRD-305/self-test-review-fixes-and-testing-follow-up-for-solana-support-chat) | Self-test, review fixes and testing follow-up for Solana support chat | Sulliven An | In Review |
| [TRD-151](https://linear.app/gmx-io/issue/TRD-151/support-the-support-chat-on-solana) | Support the support chat on Solana | Rainer | In Review |
| [TRD-207](https://linear.app/gmx-io/issue/TRD-207/update-the-gmx-ecosystem-page-links-removals-and-new-partners) | Update the GMX Ecosystem page: links, removals and new partners | timgmxio@gmail.com | Done |
| [TRD-107](https://linear.app/gmx-io/issue/TRD-107/load-check-the-solana-service) | Load-check the Solana service | Divhead | In Progress |
| [TRD-109](https://linear.app/gmx-io/issue/TRD-109/prepare-mainnet-testing-lookup-tables-and-ui-flags) | Prepare mainnet testing: lookup tables and UI flags | Divhead | In Progress |
| [TRD-108](https://linear.app/gmx-io/issue/TRD-108/switch-solana-positions-to-the-gmsol-variants-of-the-sdk-trade-math) | Switch Solana positions to the gmsol variants of the SDK trade math | Divhead | In Progress |
| [TRD-92](https://linear.app/gmx-io/issue/TRD-92/support-solana-wallets-and-asset-transfers) | Support Solana wallets and asset transfers | Sulliven An | In Progress |
| [TRD-91](https://linear.app/gmx-io/issue/TRD-91/support-the-solana-net-rate-chart-in-gmx) | Support the Solana Net Rate Chart in GMX | Rainer | In Review |
| [TRD-119](https://linear.app/gmx-io/issue/TRD-119/technical-side-multilingual-alignment) | [Technical side] Multilingual alignment | 未分配 | Duplicate |

后续变更（北京时间15:59）：用户决定将非永续 SOL 保护纳入各产品验收，TRD-222 已 Canceled，原 Cycle 2 保留。下方15:09/15:17清单与统计保留为当时快照；本次确认的变化使其中18条活跃项减少为17条，未重新枚举全部任务以排除其他并发变化。承接范围与操作证据见 [TRD-222 关闭记录](issues/TRD-222.md#已取消保护要求回归产品需求2026-12-08)。

北京时间约 15:09，角色：只读任务状态调查。通过已连接的 Linear MCP 查询 Trading 全部 cycle，并按 Cycle 1 UUID 全量列举任务，包含归档项，83 条，`hasNextPage=false`。补查 Cycle 2 的 GMX and GMTrade Frontend Unification 项目，20 条，`hasNextPage=false`。未修改 Linear。

## 周期与统计

- [Cycle 1](https://linear.app/gmx-io/team/TRD/cycle/1)：北京时间 2026-11-16 08:00 至 2026-11-30 08:00，已结束。
- [Cycle 2](https://linear.app/gmx-io/team/TRD/cycle/2)：北京时间 2026-11-30 08:00 至 2026-12-14 08:00，当前周期。
- 当前仍归属 Cycle 1：83 条，79 Done、2 Canceled、2 Duplicate，没有活跃项；其中 Unification 16 条，14 Done、2 Duplicate。GMTrade 旧项目及其他工作保留在全团队清单中，不计作迁移成果。
- 这只是本次查询时的周期归属与状态，不是 Cycle 1 最初承诺范围的完成率。没有审计移出/滚动历史，也没有将当前 Cycle 2 全部任务称为 Cycle 1 延期项。
- 当前 Cycle 2 的 Unification 有 18 条活跃项：10 In Review、7 In Progress、1 Todo；另有 TRD-207 Done（普通 Ecosystem 维护，不计迁移进展）、TRD-119 Duplicate。

## Cycle 1 全部 83 条任务

任务名称保留 Linear 原文，负责人沿用实时 assignee；未分配不推定负责人。每条独立一行。

### Solana Unification（16 条）

| 需求 | 内容（Linear 原文） | 负责人 | 状态 |
| --- | --- | --- | --- |
| [TRD-63](https://linear.app/gmx-io/issue/TRD-63/display-solana-markets-in-the-gmx-market-dropdown-and-primary-header) | Display Solana markets in the GMX market dropdown and primary header | kenny | Done |
| [TRD-65](https://linear.app/gmx-io/issue/TRD-65/feed-the-solana-trade-state-from-gmx-api) | Feed the Solana trade state from gmx-api | Sulliven An | Done |
| [TRD-75](https://linear.app/gmx-io/issue/TRD-75/add-gmsol-variants-to-the-sdk-trade-math) | Add gmsol variants to the SDK trade math | Rainer | Done |
| [TRD-77](https://linear.app/gmx-io/issue/TRD-77/build-the-gmsol-sdk-from-v0100-in-gmx-ci-and-replace-the-pinned-build) | Build the gmsol SDK from v0.10.0 in GMX CI and replace the pinned build | kenny | Done |
| [TRD-80](https://linear.app/gmx-io/issue/TRD-80/display-solana-positions-and-open-orders) | Display Solana Positions and Open Orders | Sulliven An | Done |
| [TRD-85](https://linear.app/gmx-io/issue/TRD-85/support-solana-price-and-depth-charts-in-gmx) | Support Solana Price and Depth Charts in GMX | Rainer | Done |
| [TRD-98](https://linear.app/gmx-io/issue/TRD-98/show-solana-balances-from-the-gmx-rpc) | Show Solana balances from the GMX RPC | Rainer | Done |
| [TRD-99](https://linear.app/gmx-io/issue/TRD-99/call-the-solana-api-through-the-sdk-client) | Call the Solana API through the SDK client | Divhead | Done |
| [TRD-100](https://linear.app/gmx-io/issue/TRD-100/add-sdk-unit-conversions-for-solana-order-inputs) | Add SDK unit conversions for Solana order inputs | Sulliven An | Done |
| [TRD-102](https://linear.app/gmx-io/issue/TRD-102/write-the-solana-api-spec-and-sample-responses) | Write the Solana API spec and sample responses | Divhead | Done |
| [TRD-103](https://linear.app/gmx-io/issue/TRD-103/add-a-lazy-solana-balance-hook-with-network-scoped-caching) | Add a lazy Solana balance hook with network-scoped caching | 未分配 | Duplicate |
| [TRD-104](https://linear.app/gmx-io/issue/TRD-104/read-raw-solana-wallet-balances-through-the-gmx-rpc) | Read raw Solana wallet balances through the GMX RPC | 未分配 | Duplicate |
| [TRD-105](https://linear.app/gmx-io/issue/TRD-105/add-network-aware-token-lookup-for-solana-mints) | Add network-aware token lookup for Solana mints | Sulliven An | Done |
| [TRD-106](https://linear.app/gmx-io/issue/TRD-106/isolate-solana-trade-cache-and-storage-keys-by-network) | Isolate Solana trade cache and storage keys by network | Sulliven An | Done |
| [TRD-136](https://linear.app/gmx-io/issue/TRD-136/enable-lightweight-local-testing-of-real-solana-trades-before-upstream) | Enable lightweight local testing of real Solana trades before upstream rollout | kenny | Done |
| [TRD-142](https://linear.app/gmx-io/issue/TRD-142/follow-up-the-solana-pages-tradebox-entries-and-chat-gaps-left-by) | Follow up the Solana pages, TradeBox entries, and chat gaps left by FESOL-48 | Sulliven An | Done |

### 其他 Cycle 1 任务（67 条）

| 需求 | 内容（Linear 原文） | 负责人 | 状态 |
| --- | --- | --- | --- |
| [TRD-17](https://linear.app/gmx-io/issue/TRD-17/preserve-usd-size-when-switching-from-limit-to-market) | Preserve USD size when switching from Limit to Market | Qwinn | Done |
| [TRD-18](https://linear.app/gmx-io/issue/TRD-18/account-for-collateral-paid-costs-with-split-receive) | Account for collateral-paid costs with split receive | Qwinn | Done |
| [TRD-19](https://linear.app/gmx-io/issue/TRD-19/preserve-close-destination-after-third-party-credits) | Preserve close destination after third-party credits | Qwinn | Done |
| [TRD-21](https://linear.app/gmx-io/issue/TRD-21/gm-deposits-include-price-impact-when-quoting-from-receive) | [GM deposits] Include price impact when quoting from Receive | Qwinn | Done |
| [TRD-22](https://linear.app/gmx-io/issue/TRD-22/switch-the-interface-and-sdk-to-the-221-contracts-at-each-networks) | Switch the interface and SDK to the 2.2.1 contracts at each network's cutover | Qwinn | Done |
| [TRD-24](https://linear.app/gmx-io/issue/TRD-24/bug-gm-glv-and-shift-boxes-keep-the-amount-after-a-send-so-a-second) | Bug: GM, GLV and shift boxes keep the amount after a send, so a second click sends again | Qwinn | Done |
| [TRD-25](https://linear.app/gmx-io/issue/TRD-25/count-the-buyback-wallet-in-the-stats-page-treasury-figure) | Count the buyback wallet in the stats page Treasury figure | timgmxio@gmail.com | Done |
| [TRD-26](https://linear.app/gmx-io/issue/TRD-26/approve-and-act-in-one-wallet-confirmation-on-wallets-that-support) | Approve and act in one wallet confirmation on wallets that support batching (EIP-5792) | Qwinn | Done |
| [TRD-27](https://linear.app/gmx-io/issue/TRD-27/sign-the-token-permit-inside-classic-trades-and-gmglv-buys-instead-of) | Sign the token permit inside Classic trades and GM/GLV buys instead of an approval transaction | Qwinn | Done |
| [TRD-28](https://linear.app/gmx-io/issue/TRD-28/generate-one-click-keys-locally-instead-of-deriving-them-from-a) | Generate One-Click keys locally instead of deriving them from a signature | timgmxio@gmail.com | Done |
| [TRD-29](https://linear.app/gmx-io/issue/TRD-29/hide-the-rpc-provider-keys-behind-a-proxy) | Hide the RPC provider keys behind a proxy | timgmxio@gmail.com | Done |
| [TRD-31](https://linear.app/gmx-io/issue/TRD-31/mobile-entire-pay-modal-scrolls-when-scrolling-the-token-list) | Mobile - Entire "Pay" modal scrolls when scrolling the token list | Qwinn | Done |
| [TRD-32](https://linear.app/gmx-io/issue/TRD-32/share-trade-modal-copy-link-doesnt-work-because-image-upload-to) | Share trade modal: Copy link doesn’t work because image upload to `share.gmx.io/api/upload` is blocked by CORS | tanoeth@proton.me | Done |
| [TRD-37](https://linear.app/gmx-io/issue/TRD-37/bug-classic-arbitrum-transactions-revert-with-insufficientexecutionfee) | Bug: Classic Arbitrum transactions revert with InsufficientExecutionFee when the wallet adds a priority fee | timgmxio@gmail.com | Done |
| [TRD-39](https://linear.app/gmx-io/issue/TRD-39/express-sign-only-the-estimate-made-for-the-order-on-screen) | [Express] Sign only the estimate made for the order on screen | timgmxio@gmail.com | Done |
| [TRD-40](https://linear.app/gmx-io/issue/TRD-40/close-close-the-size-shown-in-the-close-field) | [Close] Close the size shown in the Close field | timgmxio@gmail.com | Done |
| [TRD-41](https://linear.app/gmx-io/issue/TRD-41/positions-value-tbtc-and-wsteth-collateral-at-the-index-price-in-the) | [Positions] Value tBTC and wstETH collateral at the index price in the liquidation price and Loss % | timgmxio@gmail.com | Done |
| [TRD-42](https://linear.app/gmx-io/issue/TRD-42/close-stop-withdrawing-collateral-on-partial-twap-closes) | [Close] Stop withdrawing collateral on partial TWAP closes | timgmxio@gmail.com | Done |
| [TRD-43](https://linear.app/gmx-io/issue/TRD-43/edit-limit-swap-keep-the-limit-in-the-orders-own-direction-after) | [Edit limit swap] Keep the limit in the order's own direction after prices cross | timgmxio@gmail.com | Done |
| [TRD-44](https://linear.app/gmx-io/issue/TRD-44/bug-tpsl-and-order-actions-charge-the-wallet-for-gmx-account-positions) | Bug: TP/SL and order actions charge the wallet for GMX Account positions | timgmxio@gmail.com | Done |
| [TRD-45](https://linear.app/gmx-io/issue/TRD-45/show-when-a-market-is-closed-in-the-market-list-trade-box-and) | Show when a market is closed in the market list, trade box and positions | timgmxio@gmail.com | Done |
| [TRD-46](https://linear.app/gmx-io/issue/TRD-46/closed-market-states-design-with-pasha) | Closed market states: design with Pasha | tanoeth@proton.me | Done |
| [TRD-48](https://linear.app/gmx-io/issue/TRD-48/bug-gmx-iosdkutilserrors-imports-from-the-sdk-docs-do-not-resolve) | Bug: `@gmx-io/sdk/utils/errors` imports from the SDK docs do not resolve | tanoeth@proton.me | Done |
| [TRD-49](https://linear.app/gmx-io/issue/TRD-49/bug-sdk-tickersresponse-type-doesnt-match-the-oracle-api-pricestickers) | Bug: SDK TickersResponse type doesn't match the Oracle API /prices/tickers response | tanoeth@proton.me | Done |
| [TRD-50](https://linear.app/gmx-io/issue/TRD-50/show-est-pnl-when-editing-a-take-profit-or-stop-loss) | Show Est. PnL when editing a Take-Profit or Stop-Loss | timgmxio@gmail.com | Done |
| [TRD-51](https://linear.app/gmx-io/issue/TRD-51/allow-changing-tpsl-receive-mode-from-the-order-edit-modal) | Allow changing TP/SL receive mode from the order edit modal | timgmxio@gmail.com | Done |
| [TRD-52](https://linear.app/gmx-io/issue/TRD-52/notifications-on-a-device-the-app-side-behind-debug-controls) | Notifications on a device: the app side, behind debug controls | Qwinn | Done |
| [TRD-53](https://linear.app/gmx-io/issue/TRD-53/close-the-docs-assistants-security-and-review-follow-ups-before) | Close the docs assistant's security and review follow-ups before docs.gmx.io switches to it | Qwinn | Done |
| [TRD-137](https://linear.app/gmx-io/issue/TRD-137/design-system-tables-review-and-test-pashas-pr-3265) | Design System tables: review and test Pasha's PR #3265 | tanoeth@proton.me | Done |
| [TRD-138](https://linear.app/gmx-io/issue/TRD-138/bug-tabs-opened-before-the-221-switch-keep-trading-on-the-old-routers) | Bug: Tabs opened before the 2.2.1 switch keep trading on the old routers | Qwinn | Done |
| [TRD-139](https://linear.app/gmx-io/issue/TRD-139/bug-a-failed-express-order-sends-its-failed-metric-hundreds-of-times) | Bug: A failed Express order sends its `failed` metric hundreds of times | Qwinn | Done |
| [TRD-140](https://linear.app/gmx-io/issue/TRD-140/serve-the-221-contracts-on-gmx-api-v2-before-22c-is-turned-off) | Serve the 2.2.1 contracts on gmx-api /v2 before 2.2c is turned off | Qwinn | Done |
| [TRD-141](https://linear.app/gmx-io/issue/TRD-141/bug-referrals-tier-admin-page-fields-are-white-on-white-in-the-dark) | Bug: Referrals tier admin page fields are white on white in the dark theme | tanoeth@proton.me | Canceled |
| [TRD-143](https://linear.app/gmx-io/issue/TRD-143/pools-page-data-is-not-sorted-after-clicking-on-columns-with-sorting) | Pools page - Data is not sorted after clicking on columns with sorting for markets matching search request | tanoeth@proton.me | Done |
| [TRD-145](https://linear.app/gmx-io/issue/TRD-145/bug-error-multicall-failed-shows-in-the-console-on-page-loads) | Bug: "Error: Multicall failed" shows in the console on page loads | timgmxio@gmail.com | Done |
| [TRD-146](https://linear.app/gmx-io/issue/TRD-146/save-ask-ai-conversations-in-the-browser-so-readers-can-resume-them) | Save Ask AI conversations in the browser so readers can resume them | Qwinn | Done |
| [TRD-147](https://linear.app/gmx-io/issue/TRD-147/deposit-to-the-gmx-account-with-a-token-permit-instead-of-an-approval) | Deposit to the GMX Account with a token permit instead of an approval transaction | Qwinn | Done |
| [TRD-148](https://linear.app/gmx-io/issue/TRD-148/bug-express-trades-and-closes-ask-for-a-gas-token-approval-transaction) | Bug: Express trades and closes ask for a gas token approval transaction instead of a permit | Qwinn | Done |
| [TRD-149](https://linear.app/gmx-io/issue/TRD-149/bug-swap-routing-goes-through-the-pool-of-a-closed-market-so-the-swap) | Bug: Swap routing goes through the pool of a closed market, so the swap cannot execute | timgmxio@gmail.com | Done |
| [TRD-150](https://linear.app/gmx-io/issue/TRD-150/bug-gmx-api-and-sdk-swap-routing-go-through-the-pool-of-a-closed) | Bug: gmx-api and SDK swap routing go through the pool of a closed market | timgmxio@gmail.com | Done |
| [TRD-152](https://linear.app/gmx-io/issue/TRD-152/usdg-batch-3a-7-frontend-list-markets) | [USDG Batch 3A] 7 - Frontend: list markets | timgmxio@gmail.com | Done |
| [TRD-153](https://linear.app/gmx-io/issue/TRD-153/investigate-and-resolve-prolonged-redis-write-connection-waits-and) | Investigate and resolve prolonged Redis write-connection waits and real-time candlestick delays | Ethan CC | Done |
| [TRD-154](https://linear.app/gmx-io/issue/TRD-154/investigate-and-fix-abnormal-production-candlestick-charts) | Investigate and fix abnormal production candlestick charts | Ethan CC | Done |
| [TRD-155](https://linear.app/gmx-io/issue/TRD-155/bound-price-candle-data-gaps) | Bound price candle data gaps | Ethan CC | Canceled |
| [TRD-156](https://linear.app/gmx-io/issue/TRD-156/investigate-and-reproduce-candle-data-gaps) | Investigate and Reproduce Candle Data Gaps | Ethan CC | Done |
| [TRD-160](https://linear.app/gmx-io/issue/TRD-160/design-system-tooltips-review-and-test-pashas-pr-3278) | Design System tooltips: review and test Pasha's PR #3278 | tanoeth@proton.me | Done |
| [TRD-161](https://linear.app/gmx-io/issue/TRD-161/tell-users-which-network-to-choose-in-the-wallet-receive-warning) | Tell users which network to choose in the wallet Receive warning | tanoeth@proton.me | Done |
| [TRD-163](https://linear.app/gmx-io/issue/TRD-163/fix-upside-down-and-incorrectly-scaled-landing-page-rwa-cards-in) | Fix upside-down and incorrectly scaled landing page RWA cards in Safari | kenny | Done |
| [TRD-164](https://linear.app/gmx-io/issue/TRD-164/track-how-users-turn-on-device-notifications) | Track how users turn on device notifications | Qwinn | Done |
| [TRD-165](https://linear.app/gmx-io/issue/TRD-165/rollup-for-release-136) | Rollup for Release 136 | Qwinn | Done |
| [TRD-166](https://linear.app/gmx-io/issue/TRD-166/speed-up-the-pr-linting-type-checking-and-tests-ci-check) | Speed up the PR "Linting, Type Checking, and Tests" CI check | Qwinn | Done |
| [TRD-168](https://linear.app/gmx-io/issue/TRD-168/bug-deposit-to-gmx-account-hangs-on-loading-network-fees-when-the) | Bug: Deposit to GMX Account hangs on "Loading network fees…" when the Stargate USDT route is paused | Qwinn | Done |
| [TRD-169](https://linear.app/gmx-io/issue/TRD-169/remove-all-telegram-entry-points-from-the-gmtrade-website) | Remove all Telegram entry points from the GMTrade website | kenny | Done |
| [TRD-170](https://linear.app/gmx-io/issue/TRD-170/provide-price-impact-rebate-data-and-claim-support) | Provide Price Impact Rebate Data and Claim Support | Ethan CC | Done |
| [TRD-175](https://linear.app/gmx-io/issue/TRD-175/bug-express-order-cancel-fails-with-execution-reverted-relay-fee-too) | Bug: Express order cancel fails with "execution reverted" (relay fee too low) | Qwinn | Done |
| [TRD-176](https://linear.app/gmx-io/issue/TRD-176/make-the-release-e2e-and-regression-runs-pass-on-the-current-app) | Make the release E2E and regression runs pass on the current app | Qwinn | Done |
| [TRD-186](https://linear.app/gmx-io/issue/TRD-186/verify-the-pool-and-trading-hotfix-in-interface-pr-3331) | Verify the pool and trading hotfix in interface PR #3331 | Divhead | Done |
| [TRD-189](https://linear.app/gmx-io/issue/TRD-189/support-chainlink-data-streams-v8-and-v11-reports) | Support Chainlink Data Streams V8 and V11 reports | Jiang | Done |
| [TRD-191](https://linear.app/gmx-io/issue/TRD-191/docs-update-docsgmxio-for-the-usdg-pools-funding-ceilings-tickers-and) | Docs: update docs.gmx.io for the USDG pools, funding ceilings, tickers and fee refunds | tanoeth@proton.me | Done |
| [TRD-209](https://linear.app/gmx-io/issue/TRD-209/do-not-offer-tpsl-with-a-limit-order-that-opens-a-new-position-after) | Do not offer TP/SL with a limit order that opens a new position after liquidation | timgmxio@gmail.com | Done |
| [TRD-211](https://linear.app/gmx-io/issue/TRD-211/usdg-batch-3-old-pool-wind-down-show-xmr-pepe-sui-bnb-and-doge-old) | [USDG Batch 3] Old-pool wind-down: show XMR, PEPE, SUI, BNB and DOGE old pools as closing on 8 Dec | timgmxio@gmail.com | Done |
| [TRD-214](https://linear.app/gmx-io/issue/TRD-214/complete-the-candle-service-migration-to-keeperpc) | Complete the candle service migration to Keeper/PC | Ethan CC | Done |
| [TRD-217](https://linear.app/gmx-io/issue/TRD-217/update-the-contract-addresses-on-docsgmxio-and-in-the-gmx-ai-skills-to) | Update the contract addresses on docs.gmx.io and in the gmx-ai skills to v2.2.1 | tanoeth@proton.me | Done |
| [TRD-218](https://linear.app/gmx-io/issue/TRD-218/each-chart-theme-switch-leaves-an-extra-candle-poller-running-chrome) | Each chart theme switch leaves an extra candle poller running (Chrome 158+) | timgmxio@gmail.com | Done |
| [TRD-219](https://linear.app/gmx-io/issue/TRD-219/gmx-api-remove-the-v1-signing-routes-now-that-v2-serves-221) | gmx-api: remove the /v1 signing routes now that /v2 serves 2.2.1 | Qwinn | Done |
| [TRD-221](https://linear.app/gmx-io/issue/TRD-221/docs-borrow-rates-of-the-six-new-usdg-markets-and-the-live-signed) | Docs: borrow rates of the six new USDG markets and the live signed prices response | tanoeth@proton.me | Done |
| [TRD-240](https://linear.app/gmx-io/issue/TRD-240/in-app-announcement-release-134-to-137-highlights) | In-app announcement: Release 134 to 137 highlights | timgmxio@gmail.com | Done |

## 当前 Cycle 2 的 Solana 未完成项（补充范围）

以下按当前周期归属列出，不推断其全部来自 Cycle 1。

| 需求 | 内容（Linear 原文） | 负责人 | 状态 |
| --- | --- | --- | --- |
| [TRD-305](https://linear.app/gmx-io/issue/TRD-305/self-test-review-fixes-and-testing-follow-up-for-solana-support-chat) | Self-test, review fixes and testing follow-up for Solana support chat | Sulliven An | In Review |
| [TRD-151](https://linear.app/gmx-io/issue/TRD-151/support-the-support-chat-on-solana) | Support the support chat on Solana | Rainer | In Review |
| [TRD-116](https://linear.app/gmx-io/issue/TRD-116/integrate-solana-pools-and-liquidity-actions-into-gmx) | Integrate Solana Pools and liquidity actions into GMX | kenny | In Progress |
| [TRD-72](https://linear.app/gmx-io/issue/TRD-72/build-check-and-send-solana-order-transactions-with-the-gmsol-sdk) | Build, check and send Solana order transactions with the gmsol SDK | kenny | In Review |
| [TRD-210](https://linear.app/gmx-io/issue/TRD-210/support-privy-embedded-solana-wallets) | Support Privy embedded Solana wallets | Sulliven An | In Progress |
| [TRD-213](https://linear.app/gmx-io/issue/TRD-213/send-and-receive-sol-and-spl-tokens-from-the-solana-wallet) | Send and receive SOL and SPL tokens from the Solana wallet | Sulliven An | In Review |
| [TRD-110](https://linear.app/gmx-io/issue/TRD-110/support-solana-swap-in-gmx) | Support Solana Swap in GMX | Sulliven An | In Review |
| [TRD-158](https://linear.app/gmx-io/issue/TRD-158/complete-sol-insufficiency-feedback-and-balance-check-edge-cases-for) | Complete SOL insufficiency feedback and balance-check edge cases for perpetual actions | kenny | In Progress |
| [TRD-222](https://linear.app/gmx-io/issue/TRD-222/extend-insufficient-sol-checks-to-remaining-solana-transaction-flows) | Extend insufficient-SOL checks to remaining Solana transaction flows | kenny | Todo |
| [TRD-107](https://linear.app/gmx-io/issue/TRD-107/load-check-the-solana-service) | Load-check the Solana service | Divhead | In Progress |
| [TRD-84](https://linear.app/gmx-io/issue/TRD-84/close-positions-edit-and-cancel-orders-on-solana) | Close positions, edit and cancel orders on Solana | Sulliven An | In Review |
| [TRD-109](https://linear.app/gmx-io/issue/TRD-109/prepare-mainnet-testing-lookup-tables-and-ui-flags) | Prepare mainnet testing: lookup tables and UI flags | Divhead | In Progress |
| [TRD-108](https://linear.app/gmx-io/issue/TRD-108/switch-solana-positions-to-the-gmsol-variants-of-the-sdk-trade-math) | Switch Solana positions to the gmsol variants of the SDK trade math | Divhead | In Progress |
| [TRD-78](https://linear.app/gmx-io/issue/TRD-78/show-solana-market-order-sending-and-filling-status) | Show Solana Market Order Sending and Filling Status | kenny | In Review |
| [TRD-70](https://linear.app/gmx-io/issue/TRD-70/adapt-perp-order-entry) | Adapt Perp Order Entry | kenny | In Review |
| [TRD-92](https://linear.app/gmx-io/issue/TRD-92/support-solana-wallets-and-asset-transfers) | Support Solana wallets and asset transfers | Sulliven An | In Progress |
| [TRD-83](https://linear.app/gmx-io/issue/TRD-83/adapt-solana-position-and-order-actions-to-gmx) | Adapt Solana Position and Order Actions to GMX | Sulliven An | In Review |
| [TRD-91](https://linear.app/gmx-io/issue/TRD-91/support-the-solana-net-rate-chart-in-gmx) | Support the Solana Net Rate Chart in GMX | Rainer | In Review |

## 证据边界

本轮读取周期、任务清单、状态、负责人、项目及 Cycle 1 标签等字段；没有逐条重读正文、评论、关系、PR、代码、CI、部署或真实交易验收。Done 是 Linear 状态；In Review 不自动证明已有 PR 或已通过验收。未判断未完成项的最新阻碍，也不将历史文档里的 PR/阻碍当作本次重新核实的结果。跨团队 Design、未排入该 cycle 的总计划和发布验收不在本次清单范围。

## 逐任务 PR 映射补充（2026-12-08 15:17 北京时间）

角色：只读状态/PR 对照调查。逐条回读前述 34 条需求的完整正文、关系、附件及全部评论（均无下一页）；查询 GitHub gmx-interface 最近 430 条、gmx-api 最近 120 条和 gmx-adrs 全部 33 条 PR，并按缺失编号补做定向搜索。列表按创建时间截取，不声称穷举仓库所有历史 PR。PR 状态为本轮 GitHub 实时结果；不重新验证 CI、部署或真实交易。

UI = gmx-interface；API = gmx-api；ADR = gmx-adrs。Open 未标 Draft 的项，本轮 isDraft=false。已关闭未合并与已合并分开；多条需求共享一个 PR 时不重复计交付数。未找到独立 PR 不证明负责人没有本地工作。

### Cycle 1（16 条）

| 需求 | 负责人 | Linear 状态 | 对应 PR / 说明 |
| --- | --- | --- | --- |
| [TRD-63](https://linear.app/gmx-io/issue/TRD-63) | kenny | Done | [UI#3201](https://github.com/gmx-io/gmx-interface/pull/3201) 已合并 |
| [TRD-65](https://linear.app/gmx-io/issue/TRD-65) | Sulliven An | Done | [UI#3193](https://github.com/gmx-io/gmx-interface/pull/3193) 已合并 |
| [TRD-75](https://linear.app/gmx-io/issue/TRD-75) | Rainer | Done | [UI#3242](https://github.com/gmx-io/gmx-interface/pull/3242) 已合并；后续共享数学整理 [UI#3285](https://github.com/gmx-io/gmx-interface/pull/3285) 已合并 |
| [TRD-77](https://linear.app/gmx-io/issue/TRD-77) | kenny | Done | [UI#3314](https://github.com/gmx-io/gmx-interface/pull/3314) 已合并；旧 [UI#3259](https://github.com/gmx-io/gmx-interface/pull/3259) 已关闭未合并 |
| [TRD-80](https://linear.app/gmx-io/issue/TRD-80) | Sulliven An | Done | [UI#3286](https://github.com/gmx-io/gmx-interface/pull/3286) 已合并；旧 [UI#3238](https://github.com/gmx-io/gmx-interface/pull/3238) 已关闭未合并 |
| [TRD-85](https://linear.app/gmx-io/issue/TRD-85) | Rainer | Done | [UI#3223](https://github.com/gmx-io/gmx-interface/pull/3223) 已合并；旧 [UI#3210](https://github.com/gmx-io/gmx-interface/pull/3210) 已关闭未合并 |
| [TRD-98](https://linear.app/gmx-io/issue/TRD-98) | Rainer | Done | [UI#3195](https://github.com/gmx-io/gmx-interface/pull/3195) 已合并，包含 reader/hook；旧 [UI#3190](https://github.com/gmx-io/gmx-interface/pull/3190) 已关闭未合并 |
| [TRD-99](https://linear.app/gmx-io/issue/TRD-99) | Divhead | Done | [UI#3197](https://github.com/gmx-io/gmx-interface/pull/3197)、[UI#3205](https://github.com/gmx-io/gmx-interface/pull/3205)、[UI#3207](https://github.com/gmx-io/gmx-interface/pull/3207) 均已合并 |
| [TRD-100](https://linear.app/gmx-io/issue/TRD-100) | Sulliven An | Done | [UI#3287](https://github.com/gmx-io/gmx-interface/pull/3287) 已合并；旧 [UI#3243](https://github.com/gmx-io/gmx-interface/pull/3243) 已关闭未合并 |
| [TRD-102](https://linear.app/gmx-io/issue/TRD-102) | Divhead | Done | [ADR#27](https://github.com/gmx-io/gmx-adrs/pull/27)、[API#333](https://github.com/gmx-io/gmx-api/pull/333) 均已合并 |
| [TRD-103](https://linear.app/gmx-io/issue/TRD-103) | 未分配 | Duplicate | 归并 TRD-98：[UI#3195](https://github.com/gmx-io/gmx-interface/pull/3195) 已合并；原 [UI#3190](https://github.com/gmx-io/gmx-interface/pull/3190) 已关闭未合并 |
| [TRD-104](https://linear.app/gmx-io/issue/TRD-104) | 未分配 | Duplicate | 归并 TRD-98：[UI#3195](https://github.com/gmx-io/gmx-interface/pull/3195) 已合并；原 [UI#3190](https://github.com/gmx-io/gmx-interface/pull/3190) 已关闭未合并 |
| [TRD-105](https://linear.app/gmx-io/issue/TRD-105) | Sulliven An | Done | 由 [UI#3193](https://github.com/gmx-io/gmx-interface/pull/3193) 承载，已合并；未找到独立 PR，已核对 tokenLookup.ts 等改动 |
| [TRD-106](https://linear.app/gmx-io/issue/TRD-106) | Sulliven An | Done | 由 [UI#3193](https://github.com/gmx-io/gmx-interface/pull/3193) 承载，已合并；未找到独立 PR，已核对 networkId 存储 key 与 tradeboxStorage.ts 改动 |
| [TRD-136](https://linear.app/gmx-io/issue/TRD-136) | kenny | Done | [UI#3318](https://github.com/gmx-io/gmx-interface/pull/3318) Open / Draft，实验集成 PR；旧 [UI#3288](https://github.com/gmx-io/gmx-interface/pull/3288) 已关闭未合并，不作正式产品交付完成证明 |
| [TRD-142](https://linear.app/gmx-io/issue/TRD-142) | Sulliven An | Done | [UI#3294](https://github.com/gmx-io/gmx-interface/pull/3294) 已合并；[UI#3120](https://github.com/gmx-io/gmx-interface/pull/3120) 为已合并的原前置 |

### Cycle 2 未完成项（18 条，补充范围）

| 需求 | 负责人 | Linear 状态 | 对应 PR / 说明 |
| --- | --- | --- | --- |
| [TRD-70](https://linear.app/gmx-io/issue/TRD-70) | kenny | In Review | [UI#3337](https://github.com/gmx-io/gmx-interface/pull/3337) Open；原 [UI#3317](https://github.com/gmx-io/gmx-interface/pull/3317)、[UI#3262](https://github.com/gmx-io/gmx-interface/pull/3262) 已关闭未合并，由 #3337 接续 |
| [TRD-72](https://linear.app/gmx-io/issue/TRD-72) | kenny | In Review | [UI#3337](https://github.com/gmx-io/gmx-interface/pull/3337) Open；原 [UI#3315](https://github.com/gmx-io/gmx-interface/pull/3315)、[UI#3258](https://github.com/gmx-io/gmx-interface/pull/3258) 已关闭未合并，由 #3337 接续 |
| [TRD-78](https://linear.app/gmx-io/issue/TRD-78) | kenny | In Review | [UI#3337](https://github.com/gmx-io/gmx-interface/pull/3337) Open；原 [UI#3316](https://github.com/gmx-io/gmx-interface/pull/3316)、[UI#3261](https://github.com/gmx-io/gmx-interface/pull/3261) 已关闭未合并，由 #3337 接续 |
| [TRD-116](https://linear.app/gmx-io/issue/TRD-116) | kenny | In Progress | [UI#3407](https://github.com/gmx-io/gmx-interface/pull/3407) Open / Draft |
| [TRD-158](https://linear.app/gmx-io/issue/TRD-158) | kenny | In Progress | [UI#3424](https://github.com/gmx-io/gmx-interface/pull/3424) Open；堆叠在前置 [UI#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 上 |
| [TRD-222](https://linear.app/gmx-io/issue/TRD-222) | kenny | Todo | 未找到独立 PR；不把 [UI#3424](https://github.com/gmx-io/gmx-interface/pull/3424) 的永续检查算成本任务交付 |
| [TRD-83](https://linear.app/gmx-io/issue/TRD-83) | Sulliven An | In Review | 现由 [UI#3337](https://github.com/gmx-io/gmx-interface/pull/3337) Open 承接保证金操作；原 [UI#3335](https://github.com/gmx-io/gmx-interface/pull/3335) 已关闭未合并（#3337 正文仍有旧的 separate 描述） |
| [TRD-84](https://linear.app/gmx-io/issue/TRD-84) | Sulliven An | In Review | [UI#3337](https://github.com/gmx-io/gmx-interface/pull/3337) Open；原 [UI#3293](https://github.com/gmx-io/gmx-interface/pull/3293) 已关闭未合并，由 #3337 接续 |
| [TRD-110](https://linear.app/gmx-io/issue/TRD-110) | Sulliven An | In Review | [UI#3377](https://github.com/gmx-io/gmx-interface/pull/3377) Open |
| [TRD-213](https://linear.app/gmx-io/issue/TRD-213) | Sulliven An | In Review | [UI#3378](https://github.com/gmx-io/gmx-interface/pull/3378) Open |
| [TRD-305](https://linear.app/gmx-io/issue/TRD-305) | Sulliven An | In Review | 未找到独立 PR；自测/review 修复/测试跟进对应父项 TRD-151 的 [UI#3427](https://github.com/gmx-io/gmx-interface/pull/3427) Open |
| [TRD-92](https://linear.app/gmx-io/issue/TRD-92) | Sulliven An | In Progress | 父任务：[UI#3110](https://github.com/gmx-io/gmx-interface/pull/3110)（钱包连接）、[UI#3195](https://github.com/gmx-io/gmx-interface/pull/3195)（资产）已合并；子任务收发 [UI#3378](https://github.com/gmx-io/gmx-interface/pull/3378) Open；未找到父任务独立 PR |
| [TRD-210](https://linear.app/gmx-io/issue/TRD-210) | Sulliven An | In Progress | 未找到独立 PR；[UI#3378](https://github.com/gmx-io/gmx-interface/pull/3378) 是收发资产，不是 embedded wallet 实现 |
| [TRD-91](https://linear.app/gmx-io/issue/TRD-91) | Rainer | In Review | [UI#3362](https://github.com/gmx-io/gmx-interface/pull/3362) Open；[API#341](https://github.com/gmx-io/gmx-api/pull/341) 已合并 |
| [TRD-151](https://linear.app/gmx-io/issue/TRD-151) | Rainer | In Review | [UI#3427](https://github.com/gmx-io/gmx-interface/pull/3427) Open；后续收尾另由 TRD-305 跟踪 |
| [TRD-107](https://linear.app/gmx-io/issue/TRD-107) | Divhead | In Progress | [ADR#33](https://github.com/gmx-io/gmx-adrs/pull/33) Open；[API#329](https://github.com/gmx-io/gmx-api/pull/329)、[API#331](https://github.com/gmx-io/gmx-api/pull/331)、[API#332](https://github.com/gmx-io/gmx-api/pull/332)、[API#334](https://github.com/gmx-io/gmx-api/pull/334)、[API#335](https://github.com/gmx-io/gmx-api/pull/335)、[API#361](https://github.com/gmx-io/gmx-api/pull/361)、[API#362](https://github.com/gmx-io/gmx-api/pull/362)、[API#364](https://github.com/gmx-io/gmx-api/pull/364)、[API#365](https://github.com/gmx-io/gmx-api/pull/365)、[API#366](https://github.com/gmx-io/gmx-api/pull/366)、[API#373](https://github.com/gmx-io/gmx-api/pull/373)、[API#380](https://github.com/gmx-io/gmx-api/pull/380)、[API#384](https://github.com/gmx-io/gmx-api/pull/384)、[API#402](https://github.com/gmx-io/gmx-api/pull/402)、[API#409](https://github.com/gmx-io/gmx-api/pull/409) 均已合并；早期 [API#336](https://github.com/gmx-io/gmx-api/pull/336) 仍 Open |
| [TRD-108](https://linear.app/gmx-io/issue/TRD-108) | Divhead | In Progress | [API#340](https://github.com/gmx-io/gmx-api/pull/340) 已合并；数学/数据实施已有交付，需求仍等待消费者与受控交易序列验收 |
| [TRD-109](https://linear.app/gmx-io/issue/TRD-109) | Divhead | In Progress | [UI#3325](https://github.com/gmx-io/gmx-interface/pull/3325) 已合并（冻结 LUT）；flags/参考钱包等准备仍需单独收口 |

核验说明：TRD-105/106 的 #3193 归属来自该 PR 的实际 diff（tokenLookup、networkId keys、tradeboxStorage），不是依据编号猜测。TRD-83 当前接续依据 TRD-158 的现行正文及 12 月 3 日范围评论，原 #3335 的 GitHub 状态为 Closed；#3337 Summary 的 collateral separate 描述仍是旧文案，本次不修改线上 PR。TRD-305 按其父项/范围对应 #3427，未声称它已绑定独立 PR。TRD-107 的实现/优化 PR 大多合并，但 ADR#33、API#336 仍 Open；不能由合并数量推断负载或交易后新鲜度验收完成。
