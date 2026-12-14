# TRD-90 · PR #3464 深度自检

2026-12-14，北京时间。对象为 [Draft PR #3464](https://github.com/gmx-io/gmx-interface/pull/3464)，head `ae59e6566e`，远端 release `2155cc0ee8`。GitHub 合并树 `a48e6560a3` 与本地 head 一致。风险为 T2，改动涉及历史数据身份、金额与共享页面。结论为 **需修改（NEEDS CHANGES）**。

[TRD-90](https://linear.app/gmx-io/issue/TRD-90) 仍为 Todo。当前 PR 的交付范围是 GMTrade 现网自动 Funding 展示与历史。Kenny 已确认本地页面基本行为。手动 Settle/Claim、价格冲击返还及两类手动动作的 SOL 费用保护是后续验收项。Solana CSV 和独立领取代币列是已知界面差异。按用户决定保留 GMTrade 汇总算法。固定版本无人工 review、inline comments 或 Linear 评论。已有边框、SQD 游标和顶部金额对齐问题沿用原 issue 记录。

## 问题记录表

| 编号 | 级别与状态 | 触发、影响及证据 | 最小修正与关闭条件 |
| --- | --- | --- | --- |
| R01 | P2 · 已确认，口径需确认 | Auto Claimed 包含全部 Store 市场，历史按当前已解析市场丢掉行。验收钱包生产数据有 48 次领取。当前配置支持 37 笔，按 GMTrade 同一算法为 $0.10。排除的 11 笔贡献 $0.15，因此顶部 $0.25 包含历史中无法找到的部分。数值与旧站一致是已确认决定，差额来自市场范围。当前 tooltip 只解释 short token。 [汇总读法](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/gmsol/fetchGmsolFundingClaims.ts#L88) · [历史市场限制](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/claimHistory/useGmsolFundingHistory.ts#L65) | 若保留旧站完整总额，明确顶部含当前表格未覆盖的市场。若产品要求同范围，按已确认市场清单筛选并更新验收预期。用本样本核对 $0.25、$0.10、$0.15 三个数字。 |
| R02 | P2 · 已确认，Solana 数据入口 | MarketFilterBase 用 Synthetics 的 chainId 请求 EVM GM token 数据。Solana provider 在该字段保留 Arbitrum，排序 helper 按池地址和 EVM token map 取交集，取不到的市场会被筛掉。已有 Solana 行的页面可以显示市场筛选图标，却没有对应 Solana 选项。SQD 的市场过滤本身用真实样本验证有效。 [筛选 UI](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/TableMarketFilter/MarketFilterBase.tsx#L40) · [排序及地址交集](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/trade/useSortedPoolsWithIndexToken.ts#L30) | 把 Solana 市场选项接到真实 Solana market metadata，复用筛选 UI，移除这一入口对 EVM 池估值的依赖。验证选中一个真实 SOL/DOGE/BTC 池后发送原始 base58 地址，匹配记录并可恢复 All markets。 |
| R03 | P2 · 已确认，继承行为在新增入口可达 | 历史查询成功且结果为空后，表头随整张表卸载。清除市场选择的控件也消失，页面保留原筛选并提示无匹配。实际 ClaimsHistory DOM 探针从有记录点击筛选，再返回空结果，验证筛选控件消失。Action/Market 共用这一表头。在已有数据的范围选择零结果市场即可触发。 [表头渲染条件](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimsHistory.tsx#L190) | 保留已选市场的清除入口，或在无匹配状态复用已有清除入口。从有数据进入零结果后，无需重载就能清除并恢复数据。R02 修复后务必在同一个 Solana UI 路径验证。 |
| R04 | P2 · 已确认，真实 Hook 反例 | 有效 SQD 事件依赖当前市场快照补标签。单个已支持市场的 metadata 暂时不在快照时直接返回空数组。真实 SWR Hook 探针中，服务返回一笔，最终 `claimActions=[]` 且无错误，表格会显示 No claims yet。同时历史查询冷启动要等待市场数据。与 R01 的有意市场范围区分，此条处理已支持市场的临时缺数。 [请求及映射](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/claimHistory/useGmsolFundingHistory.ts#L44) | 明确首发支持市场集合。已支持事件的行情/metadata 缺失时保留记录或提示部分不可用。用正常、仅一个市场缺失、恢复三个状态观察最终列表。 |
| R05 | P2 · 已确认，错误边界耦合 | 主事件列表已返回后，第二个 instructionRelations 请求抛错会让整页拒绝。缺少单笔关系已允许展示无链接记录，关系查询整体失败却使金额与历史也不可用。既有本地验收曾出现 history 无法加载且卡片正常，尚无证据归因为此请求。 [探测链路](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/gmsol/fetchGmsolFundingClaims.ts#L73) | 将签名补全失败限制到链接，并保留诊断及可恢复性。分别验证事件查询失败、签名查询失败及恢复，确认后两种保留事件金额及历史。 |
| R06 | P3 · 已确认，继承的分页状态 | `usePagination` 只按账户重置。用户从第 4 页改日期或市场至仅 2 页时，slice 被裁到第 2 页，分页控件仍收到第 4 页，返回到原筛选还会保留页码。 [调用处](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Claims/ClaimsHistory.tsx#L78) · [现有分页 Hook](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/components/Pagination/usePagination.ts) | 按实际查询身份重置页码，并统一有效页码。用较短且仍有多页的过滤结果验证表格、按钮、禁用状态一致。 |
| R07 | P3 · 已确认，请求成本 | 每次 Auto Claimed revalidation 从头扫描全历史，每 500 笔一页并重复获取当前计算用不到的字段。还有单独的历史轮询和签名查询。活跃账户的请求数量随账户历史增长，当前两笔样本均小于一页，未量化线上负载。 [全量扫描](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/gmsol/fetchGmsolFundingClaims.ts#L88) · [刷新配置](https://github.com/gmx-io/gmx-interface/blob/ae59e6566e/src/domain/synthetics/claimHistory/useGmsolFundingHistory.ts#L116) | 优先限定重复扫描频率和体积，复用合适的现有读契约。仅在有已确认的增量终态定义时采用游标增量或服务端汇总。用 500+ 事件验证对账、翻页数和刷新行为。 |
| R08 | P3 · 验证缺口 | 当前 CI 和 10 条定向用例成功。PR 改动测试只补 EVM fixture 的 mocks。Solana 查询、汇总金额、分页和异常路径缺少长期回归。现有单钱包浏览器通过与本轮临时探针对范围有界。 [实际测试 diff](https://github.com/gmx-io/gmx-interface/pull/3464/files) | 复用现有 fixture 补最小的 Solana 真实 Hook 和 UI 回归。优先覆盖 R02–R05 及钱包切换迟到、汇总范围和 cents 舍入。验证修复前复现、修复后通过。 |
| R09 | P3 · 交付正文过时 | PR 将汇总描述为 all indexed funding claims，未说明实际金额为逐笔短币腿舍入，且仍写本地钱包检查 pending。当前有 Kenny 的页面验收，筛选能力仍见 R02。 [PR 正文](https://github.com/gmx-io/gmx-interface/pull/3464) | 按最终实现写入口、统计口径、范围边界、已完成 QA 和其限制。R01 的产品决定在此同步，无需另开统计问题。 |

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
