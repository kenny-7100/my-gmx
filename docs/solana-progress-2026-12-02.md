# Solana 迁移现状核对（2026-12-02）

北京时间22:14开始核验；角色：只读项目现状调查。结论：共享网络/钱包/数据/图表与数学基础已合入，交易主线正在重构后 review、release 集成及组合验收收口；后续产品已有更多代码和明确负责人，但完整迁移尚未完成。

## 相对12月1日的主要变化

- #3337 已从8b7dbfc更新至58669046a411351e06c2c25af3d25a6490408553，包含独立solana-order-path-rewrite/cdfbc5b287全部历史，并追加3条提交：保留price-only编辑的full-close size、类型化发送/确认事件、统一shared transaction sender。compare为ahead3/behind0，不能继续称重构只在独立分支。仍OPEN/non-Draft/REVIEW_REQUIRED/CONFLICTING，当前仅两个Pages成功可见，无正式reviews。旧head的全量检查不代表当前head全套CI。
- Pools已发布Draft #3407/b55e15ba108161e1a31ca815e5c66ea77a7e0305；含GM/GLV页面/当前估值、wallet+staking持仓、存取及兼容GM Shift、pending恢复、GLV真实Price历史。PR和既有116记录含真实开发版本钱包/keeper验收；余额slot floor与ABI修复已交付。仍依赖3337，release冲突未解决/未验证merge result，多步prepare部分成功后的失败/重载组合证据由用户延期，尚非已确认缺陷。当前仅两个Pages成功可见。不能继承旧线证据为最终release通过。
- DES-88/89/90于12月1日标Done，正式UI PR3211/3220/3226仍OPEN/REVIEW_REQUIRED；各当前七项检查成功。产品及体验评审评论支持设计承接，不能等同真实数据、交易、功能交付完成。TRD-115/113/114仍Backlog/未分配。
- TRD-151为Todo/Rainer/3点：可从release独立做聊天、上下文、指标/Tier及Intercom验证；交易错误求助保持151内Deferred，等交易正式进入release，不导入3337。volume事件范围仍需确认。新TRD-272只记录未决定实施的增强候选，不算已承诺完整迁移分母，也不阻塞151。
- TRD-210为Todo/Sulliven/5点；双链Privy session、当前连接意图与单链断开/恢复已写入需求。当前5点是Linear团队值，下方历史个人8点建议并未写入Linear；无已核实专属PR，未核验控制台或真实embedded签名。
- API main已至6b49b614706adee0de036537270792c687874ca3，package.json的@gmx-io/sdk和@gmx-io/sdk-next均指向3.0.1；Solana positionRecords仍实际消费sdk-next财务计算。393/395/396已合入，旧101所写EVM2.8.0/Solana2.9.3不再描述当前源码。生产部署SHA和新版本财务/消费者验收本轮未知，不判定兼容或不兼容。

## 当前主线与交付边界

| 工作包 | 当前事实 | 剩余 |
| --- | --- | --- |
| 网络/外部钱包/余额/市场/共享状态/Price-Depth/SDK数学与WASM | 已有合入基础；参见101和12月1日报告 | 随最终交易组合复核，不能由单项Done推定整链路完成 |
| 开仓/TP-SL/发送/状态/平仓/改单撤单，70/72/78/84 | #3337 OPEN、58669046a4 | review、release冲突、当前版本钱包及失败恢复/执行刷新组合验收 |
| 保证金83 | #3335 OPEN、f82c912793；当前两个Pages成功 | review、前置接续、release组合验证；本轮mergeability返回UNKNOWN，不当作可合或已冲突 |
| SOL保护158/222 | 158 In Progress；222 Todo；当前sender仍有签前真实模拟/费用余额校验 | 指定文案、失败归因、已有账户不误拦及订单/保证金矩阵；其余动作随所属产品验收 |
| API107/108与109准备 | 均In Progress；384已合入 | 生产容量/延迟/恢复、受控TP-SL开仓→改单→平仓每步minContextSlot消费者验收、四钱包/flags准备 |
| Swap110/收发213 | #3377/70b096c、#3378/051672d均OPEN/REVIEW_REQUIRED；当前仅Pages成功 | 共享交易前置与review/合入/真实执行和余额回刷验收；不重复算92父项 |
| Net Rate91 | #3362 OPEN/d278ca5，六项检查成功 | preview/历史覆盖验收及合入；11月19日开始采集不等于完整30天 |
| Pools116/269 | 116 Draft见上；269 Refining/未分配 | release集成；269另补历史APY/performance/GM Price/Fee APR/质押收益归属及对账，不阻塞116当前范围 |
| 历史89/Claims90/TradFi117/后续Earn-GT-Referrals | Refining或Backlog | 需求契约/实现/验收，不能由设计Done视为完成 |

## 时间与推进判断

当前Trading Cycle2为11月30日–12月14日。实时101正文仍保留12月4日必需实现、7–9日组合验收、10日验收后公开、11–14日观察；该正文最新实质状态仍来自11月27日，最新项目周报为11月28日。没有新的11月30日里程碑完成证据；既有12月1日用户反馈已记其错过。本轮不重新认定完成或保证12月10日可达。

优先收口最新3337/release集成与review，再接续3335和依赖消费者，保持API107/108验证同行推进；不要立刻组织另一轮旧代码钱包测试。12月1日用户转述Divhead要求暂缓live wallet pass、待重构ready后通知，本轮未发现其已解除的证据。151独立部分与210能力接线可按负责人并行；它们不自动扩大交易首发范围。

## 统计、覆盖与估计限制

本轮实时Unification共90条、hasNextPage=false，逐条读取全部正文和关系；排除普通维护207后89条项目相关记录，仍包含历史、重复、取消、父项、设计与未承诺候选，不能按Done条数计算迁移完成率。272未决定实施，不能强加为必需工作。

分页读取前端全部3387条PR记录、API全部398条PR记录；分页枚举前端333、API299、ADR21、协议49、SQD3、个人镜像25个分支。定向读取9个主要前端PR当前head/checks/正文与文件清单、3337正式/inline review、重构包含关系、release占位页、sender及API主线SDK/持仓/indexedRead源码；读101/107/108/109/116/151/210与三设计任务实时评论、INF-4及当前cycle/最近项目更新。跨团队Solana关键词搜索一页hasNextPage=false，未审计所有相关其他项目与协议需求；未穷举所有分支真实代码或ADR/协议/SQD历史PR。

在线release=6d6adcab20f0ab5cd19754ed74c59623ef8bded7；API main如上。本地主目录起点4ca80bc180，已有skill/review-lessons两处不属本轮的dirty修改，未暂存或改写；116v3和delivery现场干净，未移动其分支。未fetch/pull、测试、构建、浏览器、生产部署核验、签名交易、修改Linear或发布消息。

| 口径 | 本轮结果 | 原因 |
| --- | --- | --- |
| 现有有效迁移需求工作量 | 不给百分比 | 尚未完成全分支代码归并和可靠权重，不能使用Linear周报67%或历史40%替代 |
| 已确认完整迁移工作量 | 不给百分比 | 除上述限制外，完整迁移验收/部署和未建单缺口映射尚不完整 |

已确认事实置信度较高；上线就绪度与整体工作量数字证据不足。本轮属于有限现状核验，保存原始证据但不更新完整成功评估latest。

## English status

The shared network, external-wallet, data, chart and SDK foundations are merged. Core trading now includes the order-path refactor in PR #3337, but review, release integration and combined acceptance remain open. Collateral, Swap, transfers and Net Rate are still unmerged. Pools has advanced to Draft PR #3407 with focused fixes and development-version live acceptance, but depends on #3337 and has unresolved release conflicts. Earn, GT Points and Referrals designs are Done, while their UI PRs and functional delivery remain open. Support chat and embedded wallets are now assigned Todo work. API main has moved to SDK 3.0.1; current deployment and financial/consumer acceptance of that revision were not verified. December 10 remains an acceptance-dependent public trading target, not a confirmed release date. This review does not establish either workload completion percentage.
