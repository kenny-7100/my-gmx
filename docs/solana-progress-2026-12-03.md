# Solana 集成项目现状（2026-12-03）

北京时间22:06–22:14取证；角色：只读项目调查。结论：共享基础已成型，核心交易已有新预览及当前head自动检查证据，正在从重构收口转向真实钱包和release组合验收；完整产品迁移仍有较多已开发未交付和未实施范围。不能据此确认12月10日可公开交易，也不能用Linear周报67%代表实际工作量或上线就绪度。

## 相对12月2日及今日协调快照的变化

- 交易[#3337](https://github.com/gmx-io/gmx-interface/pull/3337)最新`5ef58eead94b8085306e42351d03b7ebbfc8da1a`，OPEN、非Draft、REVIEW_REQUIRED、无正式review，七项检查SUCCESS；替代今天较早`a54b8489ff`的AccountDashboard失败结论。TRD-101已明确要求Reflectiv在[12月3日预览](https://d1de0e58.gmx-interface.pages.dev/trade)做真实钱包验收，Kenny独立核对size-only改单精度、原子TP/SL开仓及pending恢复不重提。12月1日“等重构ready再测”的历史安排不能继续当作当前全面暂停理由。
- 保证金[#3335](https://github.com/gmx-io/gmx-interface/pull/3335)已CLOSED、未合并，TRD-83仍Sulliven/In Review。TRD-101明确保证金在3337上验收；指定head源码`buildOrderActions.ts`有存入/取出构建，provider使用共享发送器。此证据证明存在能力接线，不证明旧3335最终版本全部等价迁入或83完整AC已通过。3337 PR正文仍写保证金独立，已落后于实时101和源码；协调以更新事实为准。
- 3337报告同步的release为`8d7bff4ce8`；在线release现为`891cc0d0bd9711d48a92459da4a0817019b58e1c`。GitHub compare显示其后新增24条commit、behind=0，来自已合并Stats #3396。3337及Pools/Swap/收发/Net Rate接口均报告mergeable=false/dirty；PR接口的base SHA仍分别返回旧值，不能将其冒充当前release。最终release组合尚未验证，本轮未本地解冲突。
- Pools Draft [#3407](https://github.com/gmx-io/gmx-interface/pull/3407)已到`7d0c942dd484809c3bb5e9cb8f9d41d5d06a6322`。今天的余额归属、估值/持仓职责、controller整理及keeper历史恢复修复见[116记录](issues/TRD-116.md)；最新R049已闭合，不沿用上午旧开放缺陷清单。仍实际集成3337祖先`58669046a4`，未接最新前置。PR记录对8d7bff4ce8有24文件冲突，最终release又已变化；两项Pages成功不证明最新release组合。R017、R039、R044仍需证据或决定，不以多轮局部自审代替完成。
- TRD-151已Rainer/In Progress/Cycle2，210仍Sulliven/Todo/5点。151独立范围可从release开展，volume口径待确认、基础交易错误求助待正式交易进入release；272增强仍未承诺实施。210正文相对昨日差异只有附件签名URL刷新，不能误报产品范围新变动。
- API main现`11381174e66550f1f5e40cd7e9d89252603ce18b`。#399移除sdk-next别名和versionedSdk，main的单一`@gmx-io/sdk`现为3.1.1，Solana positionRecords直接消费该包；不再沿用昨日“双SDK 3.0.1”或101的更旧2.8.0/2.9.3描述。#401 v1 replay、#402 opt-in snapshot预取（默认off）、#404重叠部署重试文档已合入。该main的GitHub Solana deploy检查SUCCESS，部分test仍in_progress；本轮未独立核对实际运行revision、流量分配、预取配置或该版本财务/消费者验收。
- 另一个Analytics项目的[ECO-57](https://linear.app/gmx-io/issue/ECO-57)/[#3396](https://github.com/gmx-io/gmx-interface/pull/3396)已合入release：新Stats读真实Stats API并在总量中包含Solana，Solana模式仍保留EVM-only入口提示。它不等同于已取消FESOL-79重新完成，也不代表Solana菜单已开放Stats。ECO-57实时仍In Progress；PR检查含一项FAILURE，本轮未追查其失败归因或生产页面验收。

## 按成果与剩余工作归并

| 工作包 | 当前成果和状态 | 主要剩余 |
| --- | --- | --- |
| 网络、外部钱包、余额、市场、共享状态、Price/Depth、数学、单位与自建WASM | 已有release合入基础，主要需求Done；旧架构探索不重复计量 | 在最终交易版本核对四钱包、切网切钱包、错误/未知语义、桌面移动与EVM兼容 |
| 核心交易70/72/78/84，保证金83 | 统一3337有市场/限价、TP/SL、发送/生命周期、平仓、改单撤单及保证金；当前head七检查成功 | 人工review、release组合、真实keeper执行/触发、失败恢复、余额/持仓/订单刷新与四钱包记录；保证金SOL/WSOL、Max和限制验收 |
| SOL保护158/222 | 158 In Progress/Kenny，222 Todo/Kenny；101记录签前订单检查已有实现 | 指定文案、预检/链上失败归因、已有账户rent高估误拦、保证金真实检查和矩阵；222随所属非永续产品逐一验收，不重复做通用sender |
| API107/108与主网准备109 | 均In Progress/Divhead；真实链上读、历史财务参考和有限读取样本已有证据，优化持续合并 | 生产延迟/容量、持续恢复、真实开仓附TP/SL→改单→平仓后每步minContextSlot一次读取的payload验收、consumer sign-off及钱包/flags准备 |
| Swap110与收发213（92父项不重复计量） | Sulliven/In Progress；#3377 `8b1c7e9793`、#3378 `77d3362f4a`均OPEN/REVIEW_REQUIRED | 最新共享前置接续、review/合并、真实交易/余额刷新；两PR当前各六成功一失败，日志均为AccountDashboard缺SyntheticsStateContextProvider，不据此归因为Swap/Send产品缺陷 |
| Net Rate91 | Rainer/In Review；#3362 `d278ca5d51`，六检查成功，未合并 | release接续、preview/缺口与历史覆盖验收；11月19日开始采集不等于完整30天 |
| Pools116 | Kenny/In Progress；Draft3407有GM/GLV页面/当前数据/含staking持仓/存取、额外GM Shift及GLV真实Price历史；历史开发版真实钱包证据 | 最新3337消费契约、release冲突及组合、executed-but-not-closed keeper恢复证据/owner方案、staking发现RPC支持成本、USD/价格影响/高影响确认约定。Earn相关验收本cycle延期 |
| Pools历史与收益269 | Refining、未分配；从116拆出，保留范围 | APY/performance、GM Price、Fee APR、staking前后收益归属/对账和真实数据契约；不阻塞116当前范围 |
| 客服151与embedded210 | 151 Rainer/In Progress；210 Sulliven/Todo | 151 volume定义、真实Intercom及后续交易求助；210双链共享Privy session、连接意图/恢复/断开与真实embedded签名及收发。未核实专属PR不等于没有本地实现 |
| Trades89、Claims90、TradFi117 | 89/90 Refining，117 Backlog，均未分配 | 历史事件/财务口径；返利五日可领取状态与keeper数据；TradFi V8/V11价格、市场开闭/风险参数/API及相关产品约定。crypto-only首发不完成这些范围 |
| Earn115、GT/staking113、Referrals114 | 业务均Backlog/未分配；DES-88/89/90 Done，正式UI PR3211/3220/3226均OPEN/REVIEW_REQUIRED，各七检查成功 | 承接UI、真实数据、经济归属、链上动作与验收；设计完成和Tester认可不代替功能完成 |
| SDK事务核心223、升级通知118、listing dates69 | Backlog；223由Divhead负责，后两项按原归属 | 223在交易主线/重构稳定后接续，不为整理另做交易核心；118/69依计划非首发阻塞，后续仍应跟踪 |

## 时间和协调判断

实时101已在12月3日接续11月30日未完成的组合里程碑：新预览可进入真实验收，但review/合并/验收均开放。12月4日必需实现、7–9日全链路验收修复、10日验收后公开、11–14日观察仍是原计划。距4日只剩一天，158、83及API关键门槛还未关闭，10日应按有风险的条件目标协调，不保证达成或自行宣布延期。

建议先固定3337验收head与实际release组合，Reflectiv负责计划中的真实钱包pass，Kenny核对size-only edit、原子TP/SL、pending恢复及158，Sulliven确认83保证金完整AC；同时由Divhead推进107/108和109。preview可以支持当前head验收，合并前仍要验证最终组合。当前playground PR3318仍旧head`c71a99a0ad`，136 Done证明探路环境已建立，不证明该环境已接最新交易，也不能替代新preview验收。

116继续按原需求线收口三类开放证据/决策，选定最终前置后一次适配消费者和release组合；不把已修R049当开放缺陷，也不因测试数量继续无目标扩大自审。151独立范围、210接线及后续UI承接可按负责人推进。完整迁移还包括历史、Claims、TradFi、收益、GT/质押与Referrals，不能用交易首发覆盖全项目完成标准。

跨团队：INF-4仍Refining、无实际assignee，恢复/陈旧数据数字边界与Infra审查需约定；不能擅自提升为零停机首发要求。[INF-127](https://linear.app/gmx-io/issue/INF-127)为Rust SDK/CLI client TLS的Urgent/Backlog/Paydon事项，本轮未核验实际修复及运行影响，不能泛称浏览器WASM已有同一缺陷。Analytics/外部报表/GT EVM proxy属于相关项目，应按具体消费者纳入，不能把所有Solana关键词项都加到前端迁移分母。

## 两个进度口径与证据边界

| 口径 | 本轮结论 | 置信度与原因 |
| --- | --- | --- |
| 当前有效Linear迁移需求的实际工作量 | 不给无依据百分比 | 尚未完成所有相关分支代码归并、去重与可靠权重；90条项目记录包含父项、旧探索、重复、取消和设计，不能按Done计算 |
| 已确认完整迁移标准的全部工作量 | 不给无依据百分比 | 上述限制外，全部消费者、未建单缺口、部署和完整验收映射仍不完整；不能使用旧40%或周报67%替代 |

已确认的需求、PR/head/检查和读取到的源码事实置信度较高；整体工作量数字和上线就绪度证据不足。本轮为有限现状核验，不更新完整成功评估latest指针。

覆盖：实时枚举Unification90项、hasNextPage=false，取得全部完整正文与关系响应；复用12月2日全量基线并比较正文/状态/负责人/estimate/关系，定向重读关键需求，排除207普通维护，272不作为已承诺必做。读取101/107/108/109/83/158/116/151/210全部评论，无下一页；读取项目定义和最近3条更新（最新仍11月28日，历史还有下一页）。跨团队Solana关键词100项、hasNextPage=false，补读INF-4/127及ECO-57。未穷举全部其他项目。

GitHub在线分页枚举前端3395条PR、API406条PR；六仓分支分别前端331、API306、ADR21、协议49、SQD3、个人镜像25。定向核对9个主要迁移PR及Stats3396、API399/401/402/404、3337review/comments（均空），读取指定SHA的交易provider/保证金builder/共享transport、release路由、API package/positionRecords/indexedReads及ADR15。PR commits/files API存在100项截断，不据该列表宣称全量逐提交审计。未穷举所有分支真实代码、协议/ADR/SQD历史PR、生产资源或所有设计附件。

本地主目录`solana-integration`起点`bc304941a1`干净并与个人remote一致；116开发/交付分别`641508b662`/`7d0c942dd4`，开发已有8处其他dirty差异，保留原样；delivery干净。旧本地交易checkout仍`aa9d17d129`，不能当作线上3337最新head。原始响应在忽略目录`.local/solana-progress/20261203-current/`。本轮未fetch/pull、切业务分支、测试、构建、浏览器、生产负载探针、部署、签名交易、改Linear或发布消息。

## English status

The shared foundations are merged, and core trading has a new preview with all seven checks passing on PR #3337 head 5ef58eead9. Live-wallet acceptance has now been explicitly scheduled in the current plan. Review, final release integration and combined acceptance remain open; GitHub currently reports conflicts. Collateral PR #3335 is closed without merging, and collateral acceptance continues on #3337. Pools has advanced to Draft #3407 with focused fixes and historical development-version live tests, but still needs the latest trading prerequisite, release integration, keeper-recovery evidence, staking-query operational evidence and price-impact presentation decisions. Swap, transfers and Net Rate remain unmerged; support chat is In Progress and embedded wallets are Todo. Earn, GT/staking, Referrals, history, Claims and TradFi still require functional delivery. API main now uses a single SDK 3.1.1; its Solana deployment check passed, but the running revision and financial, consumer, load and recovery acceptance of that revision were not independently verified. December 10 remains an at-risk, acceptance-dependent public trading target. This review establishes neither workload completion percentage.
