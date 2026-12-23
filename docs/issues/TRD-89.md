# TRD-89 — Solana 个人 Trades 历史




## #3523 EVM / Solana 错误与 Retry 对照复审（2026-12-23）

角色：只读实现审查，未修产品、发布 review/comment 或改 PR/Linear。[PR #3523](https://github.com/gmx-io/gmx-interface/pull/3523) head `31f5f1e7d4640d8e228805bb7f4034eb0f9a41bd`，base `bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`。使用现有交付目录 `/Users/kenny/.codex/worktrees/evm-trades-history-error/gmx-interface`，起止业务源码未改。当前 release `d60d38bcefd5a49fc0167f22096dfc2db7cb47dc` 相对 base 没有 TradeHistory/tradeHistory/Pagination/swrConfig 路径变化；本轮运行对象仍为 PR head，未冒充最新 merge tree 验证。

结论：当前范围可请求人工 review（APPROVE 为本地建议，非 GitHub 批准）；未发现需要修改的正确性或可维护性问题。PR 只修改共享组件错误条件、hook 的 EVM retry 返回值和既有回归。EVM 与 Solana 在失败不冒充空态、有记录仍显示错误、Retry 期间禁用按钮、成功后移除错误方面复用同一组件。Solana 生命周期解析错误仍走原 mutate。两端分页恢复算法有必要区别：EVM offset/totalCount 通过无参数 `mutate()` 重新验证已请求的所有页；Solana cursor 通过原 revalidate 谓词补未缓存/partial 页，按错误情况刷新 head，避免无必要重扫。核对安装的 SWR infinite 实现确认无参 mutate 设置全页重验证；保留 `() => mutate()`，避免 React 点击事件误作为 mutate 数据参数。hook 另一生产消费者 useShareSuccessClosedPosition 只取 tradeActions，不消费 retry，原行为不变。

| 经验/规范 | 当前路径 | 最终消费者 | 证据与结论 |
| --- | --- | --- | --- |
| RL-02 失败不等于空/零 | Envio/SQD error → history.error → showHistoryLoadError | 共享错误区及成功空态 | 已保护：正式有/无筛选、重复失败及成功空数组用例通过；未加入平行 EVM UI |
| RL-04 重试须保留数据/身份 | SWR key 含 source/account/chain/filter → bound mutate → paginationKey | 当前表格行、页码、Retry 资格 | 已保护：临时真实组件检查 EVM offset100 失败→第3页 Retry 待返回→保持 trade-50/页码、按钮禁用→恢复后可到第5页 older-trade；EVM/Solana 两种网络均验证旧账户 Retry 晚失败不污染新账户空态 |
| RL-07 修改后保留历史行为 | 原 Solana cursor/lifecycle retry 原文保留 → 同一 hook/表格 | Solana 原四项组件回归、分页及最后加载页 | 已保护：现有正式 suite 通过；未把 EVM offset 策略套入 Solana，未改 Last/预取或全仓自动重试配置 |

本轮实际执行：4个正式文件25项全部通过（TradeHistory.loadError、useTradeHistoryPagination、useTradeHistory、BottomTablePagination）；另1个临时文件2项通过，第二项内部表驱动 EVM/Solana 账户切换。临时探针最初错误地直接寻找分页按钮5（该控件只展示邻近页），改为从第3页点两次 Next 后通过；此为探针导航修正，不是产品缺陷。正式与临时日志 `/tmp/pr3523-20261223-focused.log`、`/tmp/pr3523-20261223-parity.log`。临时源码移到 `/tmp/pr3523-20261223-parity.scratch.spec.tsx`，不进入产品 diff；交付目录保持 clean。未重跑全仓、构建/类型检查、真实浏览器故障注入或钱包；此前类型/lint/格式检查记录按对应 head 复用。

同阶段 GitHub 已核对无人工 review/inline 线程；CI 仍有 SDK keeper 4326 的15秒超时，1112项通过/1项失败，非本轮新增代码缺陷证据，不能称可合并。独立 review 和 CI 失败仍待闭合；没有因本地结论自动重跑 CI、转 Ready 或请求 reviewer。当前用户请求聚焦 EVM/Solana 实现对照，未重新进行完整 Linear/团队 ownership 调查；原 Divhead follow-up 要求是既有设计输入，不是当前 head 的独立批准。


## EVM Trades 错误状态后续调查（2026-12-22）

角色：只读问题核验及实施可行性调查，未实施产品修复。用户提供的群聊截图中Divhead明确要求Kenny用小型follow-up PR修复EVM Trades history error state。GitHub release当前固定为`bdc90bd99d18ebe53e4f5203249b21cdda25e4b0`（已合#3468）；经Contents API逐字节核对，TradeHistory.tsx、useTradeHistory.ts与既有TradeHistory.loadError.spec.tsx均和本次受测开发目录一致。

**已确认缺陷：** EVM Envio查询拒绝时，hook返回error并结束loading，但组件showHistoryLoadError被isSolana限定，失败被显示为“No trades yet”或“No trades match the selected filters”；hook.retry也仅Solana有值。已有行/后页失败时缺少错误告知是相同条件的静态结论，本轮未动态验证该场景。不能因成功空态相同便认为真实无记录，也不据本次反例宣称线上Envio当前故障或缺陷由#3468首次引入。

动态验证复用正式组件回归框架，真实TradeHistory/useTradeHistory/SWR/空态渲染，控制Envio client.query抛错以及钱包/market上下文；无筛选及日期筛选两项均先等到错误被渲染为空态，再在“应该显示失败提示”断言失败。真实成功空数组的两项对照通过，既有Solana四项（首屏两项、生命周期、后页Retry）通过，总计2文件8项：6通过、2预期业务断言失败。自动重试关闭以稳定隔离错误展示，不证明线上重试耗尽时长。测试在已有依赖的原开发目录执行（相关三个文件与固定release逐字一致）；先前隔离worktree的依赖symlink导致setup导入失败不计证据，Router harness缺失也不计业务失败。最终日志`/tmp/evm-history-investigation-20261222.log`、探针`/tmp/TradeHistory.evmError.investigation.20261222.spec.tsx`，仅本机；探针已精确移出原开发目录，原两份dirty文档未改动。

**可实施方案（待实施）：** 在共享组件移除对普通tradeHistoryError的Solana限制，保留Solana生命周期专属逻辑与已有行；在hook为EVM提供基于既有SWR mutate的手动重试入口，沿用当前自动重试/refresh配置。复用现有错误文案、Retry与EmptyTableContent；不更改Envio查询、offset/totalCount、分页/Last/预取或金融语义，不引入新的后端/API。EVM retry具体是否仅重取失败页或按现有mutate默认重验证应由受控后页/刷新测试确定，不直接套用Solana cursor revalidate条件。

验收矩阵：EVM首屏有/无筛选失败可辨识、真实空态保留、Retry失败/成功、后页失败保留已加载行/页码并可恢复旧记录、已有行后台刷新失败；保留四项Solana回归及相关分页suite。实施后执行改动文件lint、类型检查及定向测试；可补Kenny Chrome的只读请求阻断验收，无需签名/交易。当前无后端/数据契约硬阻碍，适合独立小型follow-up PR；本轮未建PR、修改Linear、外部发言、构建或浏览器/钱包验证。

## QA 按 release + #3468 + #3516 重建（2026-12-22）

已按绑定旧SHA的 `--force-with-lease` 更新 `origin/codex/solana-trade-qa-release`，远端head为 `5211bb60449a3dad46313c9fe7d6d439d6bf4dcc`。[Draft #3469](https://github.com/gmx-io/gmx-interface/pull/3469) 标题及英文正文已改为本次两个来源、验证和Solana入口限制；回读Open/Draft/Mergeable，CI和Pages已启动、尚未完成。本地重建分支已跟踪同一上游QA分支且clean。推送前回查release及两来源head均未变化。

Kenny 明确要求按最新 release 加 #3468/#3516 重建 QA 并强推。原 QA worktree clean，旧 head `e878cd64719b3f0a58e008a8e41d8ad06832e60d` 备份为本地 `codex/backup-solana-qa-e878cd6-20261222`。在原目录 `/Users/kenny/.codex/worktrees/solana-trade-qa-integration/gmx-interface` 新建本地 `codex/solana-trade-qa-rebuild-20261222`，基于 release `7ab7fe7e8d1a57d2d1bc21c59f6b1fbef039171f`，依次普通合并 #3468 `2f9d977bc995e0c6cca19369c1d4fb524790b11c` 与 #3516 `d82e599e59bdf021dafa6e5b8610cdd120b47673`。新 merge `43c596280b`、`5211bb6044` 均显式GPG签名且验为G，release之外33条提交均G；完整来源历史为祖先。两次无文本冲突，未改来源PR或额外拼入未合并需求。release已含#3463/#3464/#3466/#3475。

最终目录393项定向测试、22文件通过，覆盖Trades后页Retry/页码/生命周期/图表、限价及路由支付、共享订单批处理、Claims/Funding和恢复；修改源码ESLint零warning、Prettier、Lingui编译、diff检查通过。Vite原安装6.4.3与锁定6.4.6不符，immutable install同步到6.4.6后执行验证；安装包含SDK构建。8GiB生产App/GMSOL构建通过，保留已有Rollup注释/分包大小警告，未修改依赖锁。App/Landing类型检查通过。

组合核对：自动合并的共享validation保留release新增Express手续费检查，仅插入#3516的gmsol限价方向保护；Positions→Trades带tradeId/slot并使用网络account，后页错误/Retry、原分页Last及预取保留。release的AB配置、package/lock和测试workflow逐字一致。**部署验收限制：** release `solanaNetwork:0`，非development清除手工开启值；新Pages成功不证明Solana入口开放。未额外修改开关，本次无新浏览器/实资钱包QA。TRD-383费用展示第2项仍未纳入。

## Retry 本地浏览器验收（2026-12-22）

用户授权Kenny Chrome验收并保存桌面截图，解锁Phantom后继续。交付head仍 `2f9d977bc995e0c6cca19369c1d4fb524790b11c`、源码起止clean。原55546b68预览是旧1f981617；新Cloudflare交易应用9d501c1e对应修复head，但部署包零份额Solana入口被强制关闭，仅显示GMTrade跳转，不能验收。未修改公开flag，改在同一交付目录启动localhost:3029 development-app（8GiB Node、显式VITE_APP_VERSION），使用Kenny原生窗口与既有Phantom会话，真实交易来自生产SQD。

**本地桌面该修复验收通过。** 原生DevTools只阻断SQD GraphQL URL，先在第8页观察有行错误/Retry及解除后自动恢复、页码保留；随后用Last跳已加载第16页并触发后续失败，错误和Retry与真实行共存，Next禁用。解除规则并立即按屏幕已观察位置点击Retry，AX确认按钮disabled请求中，随后错误消失、选中16不变，Next恢复；点击进入17，显示更早真实交易。该阻断会影响当前标签全部SQD查询，并非仅cursor精确失败；只有正式组件回归严格隔离单后页。未据此声明全部历史完整性或产品全AC通过。

关键原图及说明保存 `/Users/kenny/Desktop/验收截图/3468-*`：01正常分页、02有行失败、03自动恢复第8页、05第16页失败、06手动Retry恢复第16页、07第17页旧交易、08清理后状态；04未生成，不补造。截图保留DevTools模拟/请求回执，未修改DOM内容。初期window.fetch/XHR/导入模块拦截没形成有效cursor失败，恢复并刷新清除；全Offline连带元数据导致失效，不计通过，改按仅SQD规则验证。Chrome活动窗口数次切到其他profile，只用菜单定位并重核Kenny，不操作其他网页。期间API503/扩展日志属环境观察，不报成本次展示缺陷。

最终删除本次唯一新增屏蔽规则、关闭blocking、No throttling、关闭DevTools，页面正常停17；Vite保留供用户查看。无签名/广播、移动端/逐语言布局或新预览Solana验收；未发外部评论或变更Linear/PR审核状态。

## 有行后页失败显示 Retry 已交付（2026-12-22）

Kenny 在本次讨论中明确选择尊重Divhead原文，允许针对后续页失败显示已有错误和Retry；这是本任务的明确UX例外，取代上一节“不新增入口”的方案建议，不扩展为其他Solana界面权限。按用户实施指令，原development `codex/trd-89-trades-history` 签名提交 `691c44433492eeff267876dde029ea0a501e44e8`，精确转入delivery为 `2f9d977bc995e0c6cca19369c1d4fb524790b11c`，patch-id均 `683a6f4280685e1e5278c036bbbb8d4e650cbc4f`、GPG G。已分别推送my-gmx开发备份及origin原PR分支，同一 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) head确认2f9d977bc9、正文更新。保持其原非Draft/Changes requested状态，未改reviewer/Linear、resolve线程或发评论。新CI/Pages待完成，不称通过。

生产仅3处条件调整：错误资格不再要求空列表；既有EmptyTableContent在空列表或有错误时显示；显示时明确isEmpty=true以复用容器。错误文案、按钮、retry回调、自动重试、分页、Last和预取均保留，未新增组件/样式/翻译/状态。已有行继续在原table显示，错误区在下方复用原样式。没有新增数据层策略或重新打开R06/TRD-397。

新增一个正式it，使用真实TradeHistory、SWR、hook、预取和Pagination，仅控制外部请求/上下文与行展示。首批50行、后页抛错，切第2页保留行与页码，显示错误/Retry；点击后延迟恢复期间保留当前内容，恢复得到第3页旧记录，当前选择不跳转、错误移除、健康head只取一次。原版在缺错误提示断言失败；修复后dev/delivery分别2文件13项通过（含既有9项分页与3项首批/生命周期）。测试关闭自动重试隔离手动按钮路径，不把它当生产自动重试耗尽；前轮生产onErrorRetry探针继续仅按既定范围有效。首次补测误假设Retry在await之后仍禁用；实际mutate会清除error并移除按钮，已保持原生产行为，测试改为验证真实用户内容/恢复结果，无新增业务修补。

两目录App/Landing yarn tscheck、两文件ESLint零warning、Prettier及diff检查通过。fresh release `ed223fde58` 的只读merge-tree无冲突，tree `d98f035c40d816b966bdf98df77bc4973bdf9361` 的组件/测试/hook/预取blob与受测delivery一致；不是整组合运行验收。PR相对release29条commit本地验签全G。原development两份dirty文档内容逐字节保留，未打包提交。未运行全仓测试、build、新浏览器/钱包验收，也未更新QA #3469。日志 `/tmp/trd89-retry-{before,dev-final,delivery-tests,dev-types,delivery-types}.log`（部分名称按实际存在为准），仅本机。

修复复审：错误展示→真实表格→失败后有行可见且Retry可达；缓存/页码→原hook/分页→重试期间及成功后不跳页/不重拉健康head；跨链→isSolana保护保留→本delta不改变EVM分支。结论本修复delta可供人工复审，非完整PR新验收/自动批准；仍需Divhead复审及新预览页面确认。

## EVM 对照与后续页恢复方案（2026-12-22）

Kenny 明确本轮方案约束：参考并尽可能复用 EVM 链路、逻辑和界面，不增加超过 EVM 的 Solana 交互组件。仍为方案调研，未获业务实施或外部发送授权。固定 PR head `1f981617c3`；fresh fetch 官方 release 为 `ed223fde589db8d5c9911259b0540ab6631202b8`。

**重要收窄：** 上轮确认的是“有行时没有错误/手动Retry”，不是“后续页失败无法自动恢复”。当时测试关闭 `shouldRetryOnError`，只能证明UI条件缺口，不能代表生产重试耗尽。当前主历史 useInfiniteSwr 在 EVM/Solana 都继承 App/swrConfig 的共享 SWR 默认错误重试：普通索引错误按指数退避重试，未配置 errorRetryCount 上限；TradeHistory 内两处 `errorRetryCount:2` 分别属于生命周期和签名补全，不属于主历史。错误时暂停正常轮询/预取不会取消SWR错误重试。EVM 默认会重读首批和缺缓存页，Solana 保留健康首批/后页缓存、续失败cursor；不应为统一实现而全量重拉Solana历史。

**EVM事实：** 最新release的TradeHistory已对空列表且historyError显示 Failed to load trade history，无Retry按钮；已有行时不显示额外错误/Retry。PR内EVM分支也无后续页错误UI。共享Pagination只有已有首尾/前后/页码，Last仍是最后已加载页。显式Retry与既定“Solana不超过EVM交互”不能同时通过新增Solana专属按钮满足；把按钮同时加到EVM会扩大产品范围，不能当作默认复用方案。

**真实组件验证：** 临时探针使用真实TradeHistory/useTradeHistory/SWR/预取/分页，外部来源和行展示受控。使用App的onErrorRetry，测试仅将重试间隔缩短为5ms、去dedupe、禁普通poll/focus以隔离恢复来源。首批50行后older cursor至少连续失败3次；确认实际主请求config.errorRetryCount为undefined；第2页已有行保留/Next禁用/无Retry。恢复来源后不点重试、不重挂载、不换筛选，自动补回older，仍停第2页，Next恢复，点击进入第3页看见oldest；健康首批只请求一次。最终同既有首批/生命周期3项一起执行，2文件4项通过，14.85秒。不是生产秒级耗时、浏览器、EVM真实组件或线上故障频率证据。另一个双网络hook探针因测试harness未实际推进批次/未触发失败而未形成有效对照，不计产品失败或通过；早期hoisted导入错误也非产品问题。全部scratch归档到交付目录忽略路径 `.local/pr3468-evm-recovery-20261222/`，业务起止clean。

**反复修改原因：** a04c17f3db加恢复与partial提示；4717e758b6按用户要求移除提示以对齐EVM；dae8c20ffa因首批异常恢复空态错误和Retry；72451b8b4c再补生命周期独立失败；Divhead现提出有行后页的显式Retry。历史R08早已记录有行缺提示且默认自动恢复；R06是成功返回partial而非抛错，已由Kenny按EVM基准接受并关闭。本轮不重开R06/TRD-397，不把两种错误合并。主要返工点是UX验收基准未固定，以及关闭自动重试/自建Retry的测试被误扩成生产结论。

**建议方案：** 生产链路继续使用共享SWR自动重试和现有分页；本次不增加Solana专属错误条/Retry，不新增定时器、状态owner或重试框架。保留既有首批/生命周期保护，不借本轮又撤一遍。正式成果优先在既有真实TradeHistory组件测试补一条自动恢复回归，断言失败期间当前行/页保留、来源恢复后自动补页、无需手动按钮及健康页不重复读取。必要的实现改动只在该回归暴露实际差异时提出，不预造业务补丁。对账户/网络/筛选切换复用既有缓存身份机制，实施时按真实受影响项补定向验证。

**review收口边界：** 这套方案符合Kenny当前EVM约束，但不等同于完成Divhead“show Retry alongside rows”的字面要求；交付前须向其说明EVM现状和恢复证据并对齐验收，不擅自发送、不宣称批准或关闭线程。如果最终仍强制显式Retry，则需要单独决定跨链共享UX变更或允许Solana例外，不能两边反复加删。后续合入最新release时，保留release已有的空列表错误提示；此事实不能用当前PR的旧EVM分支代替。

## Divhead 后续页失败 Retry 反馈核实（2026-12-22）

按 Kenny 要求只读验证 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 最新 head `1f981617c383491dec1d5f2bda2d0a260d55fcaf`，使用既有交付目录，工作区起止 clean。确认反馈真实存在：TradeHistory.tsx 的 `showHistoryLoadError` 要求 `isEmpty`，错误/Retry 又仅位于空态组件；已有交易行时隐藏。useTradeHistory 保留成功批次与 error，usePrefetchTradeHistory 在 error 时停止预取；数据与重试能力仍在 hook，但用户无法从表格触发恢复。现有分页 harness 自建 Retry，不能证明真实组件入口。

临时组件探针复用真实 TradeHistory、useTradeHistory、SWR、预取和分页，仅 mock 数据请求、外部上下文及行内展示：首批50行/每页25行，返回 older cursor；后续 cursor 拒绝，导航第2页，原行保留、Next禁用、无空列表文案，但错误与Retry均缺失。该用例两项soft断言按预期失败；沿用的3项首批/生命周期错误恢复用例通过，共4项中3通过1失败。测试关闭自动错误重试以确定性模拟重试耗尽后的状态，未验证真实SQD故障频率、浏览器或生产重试计时。命令为 `NODE_OPTIONS=--max-old-space-size=8192 yarn vitest run --project isolated src/components/TradeHistory/__tests__/TradeHistory.reviewProbe.spec.tsx`，9.63秒。探针/日志归档交付目录忽略路径 `.local/pr3468-retry-verification-20261222/`，正式测试与业务源码未改。

根因位于共享表格的错误展示条件，当前无需新API或协议支持即可修复；后续应保留当前页、已有行和 Last=最后已加载页，显示错误与Retry，并在真实组件验证恢复后加载更早行。本轮未实施修复、推送业务或修改外部状态，Linear保持原状态，技术建议仍需修改。

## QA 从最新 release 重新集成三个 PR（2026-12-21）

用户明确要求丢弃旧 QA 集成历史，从最新 release 仅合并 #3463/#3464/#3468，强推原 QA 分支。已备份旧 `98c8fd430f` 为本地 `backup/solana-trade-qa-before-rebuild-20261221`；在原 QA 目录创建 `codex/solana-trade-qa-rebuild-20261221`，从 release `ff9533e26a24f4b32f2ccea7679d60b40d8ac7ec` 顺序合并 `f289dffa8d`、`08b1f62f4f`、`1f981617c3`。三条新 merge 为 `9bc8559c78`、`217a884a88`、`e878cd6471`，均 GPG G；release 之外全部47条提交本地验签 G，保留源提交历史。三个合并均无文本冲突；核对自动合并的 OrderEditor、sender、Claims、Positions/Trades 接线，保留 release EVM 止损、导出和 workflow。旧 QA head 和额外 #3504 均非新 head 祖先。

新目标21文件311项定向测试、SDK构建、App/Landing类型、64文件ESLint、Lingui编译、固定WASM与8GiB生产构建通过，diff通过。原生命令格式检查剩一处 #3463 既有测试换行提示，文件blob与源PR一致。曾误用仓库 `yarn prettier` 触发全仓write，及时停止并精确撤销本次产生的13份格式改动；最终工作区clean，未产生格式提交。`yarn build-app` 的脚本级vite解析失败，改用同一checkout内Vite和env-cmd原生入口完成等价构建，未改依赖或配置。

已用绑定旧SHA的force-with-lease推送 `origin/codex/solana-trade-qa-release` 至 `e878cd6471`，同一 [Draft #3469](https://github.com/gmx-io/gmx-interface/pull/3469) 更新为三个来源及本次验证。分支预览 https://codex-solana-trade-qa-releas.gmx-interface.pages.dev/trade 待新部署完成；旧固定预览均非本组合。本轮无新浏览器/真实钱包验收、全量测试或外部评论，源PR审批和验收不因QA重建完成。交付前已再次核对release与三个源head未变化。

## 功能 PR 与 QA 状态复核（2026-12-21）

用户随后纠正：最近维护的四个 PR 为 #3463/#3464/#3466/#3468；#3469 是额外的 QA 集成，不计入这四个。Margin token #3466 已合入 release，见 [TRD-383](TRD-383.md)。本轮另核对 QA #3469 和 Pools #3407。当前 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) head `1f981617c3` 的实际运行检查全部成功，重复触发的 skipped 不计失败；无冲突，仍 CHANGES_REQUESTED/BLOCKED。Mint GT、ADL 两条旧线程均已有修复回复，仍 unresolved/outdated，未见新的 reviewer 确认。既有本地 All Time 样本读到2025年，不能把 Rainer 原反馈直接称为当前已证实缺陷；远端最新维护版仍待浏览器复核。

[QA #3469](https://github.com/gmx-io/gmx-interface/pull/3469) head `98c8fd430f` 仍 Draft、无冲突，预览 https://15af9be8.gmx-interface.pages.dev/trade 已部署。来源表包含 Trades `4a0f2e7549`，尚未同步最新 `1f981617c3`。当前综合检查失败：[失败日志](https://github.com/gmx-io/gmx-interface/actions/runs/50739692217/job/156571763825) 为 SDK markets daily volumes 与 trades 两个测试请求 GraphQL 返回 HTTP 504；不能据此判定 Solana 业务断言失败，也不能称 CI 全绿。组件、SDK standalone、回归、Audit 和两项部署成功。无本轮浏览器/钱包/全量测试、业务修改、部署或外部回复。

当前交付覆盖已执行活动展示、筛选、分页和单仓历史。建单、改单、撤单历史、整个 Solana Trades 导出及历史 GT VIP 折扣已确认延期。确认人、复用入口及验收项见 [TRD-397](TRD-397.md)。

## 五项维护性优化实施（2026-12-21）

交付已完成：[同一PR #3468](https://github.com/gmx-io/gmx-interface/pull/3468) 的远端HEAD为`1f981617c383491dec1d5f2bda2d0a260d55fcaf`，GitHub签名verified/valid，PR正文补维护性变更与35项定向验证。新HEAD CI及Cloudflare仍运行中，不称已全绿或已发布。任务本地delivery分支名仍为`codex/trd-89-load-error-delivery`，推送目标沿用`origin/codex/trd-89-trades-history-release`，两者SHA已核对一致；管理工具PR快照要求同名，故仅rebind实际HEAD，不为工具改名或伪造PR元数据。

按Kenny授权完成R35递归timeout、R36命名预取参数/窄类型、R27筛选选中类型去重、R30固定索引批简化、R17新增错误测试移入__tests__。原开发签名提交`e8c5254269`已推my-gmx，交付签名提交`1f981617c3`精确转入同一#3468，patch-id一致。开发35用例在两project共70项、delivery35项，以及两侧应用类型/改动ESLint/Prettier/diff通过；原开发两份dirty文档保持未改。最新release`ff9533e26a`合并无冲突，本次模块与合并tree一致。完整复验和问题子项处理见[原问题表实施节](../pr-3468-review-findings.md#维护性五项实施与复验2026-12-21)。R06/R34保持关闭，无新提示/partial恢复或范围扩张；QA #3469未同步此提交，新CI/preview及浏览器未计入本地验收。

## 七提交维护性与品味复审（2026-12-21）

按 Kenny 的新目标，审查同一 `f22d1ae16e..4a0f2e7549`，重点为简洁、职责、复用和删减。结论是小范围规范整理，未发现需重做架构的证据。新增 R35（新增首批轮询用 setInterval，不符递归 timeout 规范）、R36（预取 hook 扩为五个位置参数且依赖整份结果，建议命名对象及窄类型）。R27 接续三个重复选中类型收口，候选净减12行；R30 接续测试独占小页参数，生产100条等价候选仅净减5行，收益低、可不做。R17只保留独立测试位置规范，不重新引入已关闭的R06功能要求。完整方案、否决候选及证据见[原问题表本轮章节](../pr-3468-review-findings.md#七提交维护性与架构品味复审2026-12-21)。

临时候选适配/303组差分/分页29项、命名预取参数9项、真实组件类型收口3项通过；原/候选轮询各2项生命周期对照通过，应用类型检查通过。保留EVM默认、数据与未知类型校验、可见页签名、固定仓位快照和游标保护。未实施业务改动；临时文件已清理。R06/R34保持关闭，未修改Linear、PR或发送外部评论。

## R06 按 EVM 基准的处置（2026-12-21）

**已关闭。** 按 Kenny 明确指令，R06 两个子项从当前待办移除；关闭原因是接受现有 EVM 基准下的限制，未作业务修复。后续不凭相同证据重复提出。

Kenny 明确要求：本次问题若 EVM 也没有解决则不额外修复，有直接可借鉴的方案再借鉴。对照 EVM 缓存旧页/后端缺失恢复及空态后，R06 的“后续部分页不自动补齐”和“已知部分结果为空时普通空态”按现有基准接受，不再列当前必改或单独阻断本 PR。保留实测缺陷和数据边界，不宣称已修复，也未声称生产 EVM 实际复现了相同影响。EVM 保留原始页、依赖元数据重新转换的结构可作后续参考，但不能直接恢复 Solana 异步关联，不要求本次重构。具体依据和边界见[原问题表最终处置](../pr-3468-review-findings.md#r06-最终处置按-evm-基准接受2026-12-21)。未改业务代码或线上需求；此段取代下方自审阶段对 R06 的“需修改”优先级。

## R34 需求分页说明对齐（2026-12-21）

按 Kenny 明确授权，仅更新线上 [TRD-89](https://linear.app/gmx-io/issue/TRD-89/support-solana-trades-in-gmx) 的 Trades pagination 段落：复用 First/Previous/页码/Next/Last；First 回首页，Last 只跳已加载末页，随后仍可按游标获得更早记录；当前页前方剩余四页或更少时提前后台读取，加载保留行与选择，缓冲足够或耗尽时停止，不要求预先读完整历史。记录该决定于 12 月 21 日取代早先隐藏首尾按钮的决定，并链接 #3468。更新后回读确认除分页段落外正文无变化，线上 updatedAt 为 `2026-12-21T12:41:59.726Z`。R34 已关闭；状态、负责人及其他验收条件未改，R06/R17 自审结论不受此文档更新影响。

## 七提交深度自审结果（2026-12-21）

按 Kenny 明确要求创建并执行深度 review 目标，使用 gmx-pr-self-review 审 `f22d1ae16e..4a0f2e7549` 七个主线提交，结论 **需修改**。所有发现沿[同一问题表](../pr-3468-review-findings.md#七提交增量深度自审2026-12-21)接续，主要是 R06：后续部分页在来源恢复后仍不被自动重查；终页全不可表示时仍会显示普通无交易空态。前者真实 Hook/SWR 在多个刷新周期后仍缺行，直接调用现有 retry 才恢复；后者真实组件反例失败。R08 有行后页错误不显示/无手动 retry 仍是用户曾授权的 UX 取舍，不作为新永久卡死缺陷。R17 补测试 harness 自带 Retry 与真实产品入口不一致及新增测试位置问题；新增 R34 记录 Linear 隐藏首尾要求已落后于用户最新明确决定，不将已验收首尾实现误判为 bug。

当前 HEAD 正式定向 12 文件147项通过，六个临时探针得到四个保护/诊断对照通过、两个真实 UI 预期失败。首批变化重接 cursor、晚到签名补齐、清除 pending 单仓选择后旧响应隔离通过。实际 release `22acee27b2` 的无冲突合并 tree 为 `45715a05a4`，受审历史/分页/SWR模块与HEAD相同；没有新做浏览器、全量测试或生产负载。原业务树未修改；临时验证文件已清理。原“当前待办复核”只是线上状态查询，本节新增的受控反例是后续深审证据，优先采用本节结论。未修改 Linear/PR 或发外部评论。

## PR 当前待办复核（2026-12-21）

只读复核 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) head `4a0f2e7549`：实际运行的检查全部成功，重复触发中的 skipped 不计失败；无合并冲突，仍因 review 为 Changes requested 而 Blocked。GitHub 未见 12 月 17 日之后新增的人类 review/comment；Mint GT、ADL 两条旧行内讨论已回复修复但仍 unresolved/outdated，需 reviewer 确认收口。新独立预览为 https://ee8500a2.gmx-interface.pages.dev/trade 。

当前待完成的是最新远端预览的 All Time/首尾页确认、活仓 Positions 入口及单仓失败重试的浏览器复测、同步验收证据后复审。Rainer 的 2025 年记录反馈已有本地真实页面反证，不能继续列为已确认现存缺陷，也不能由单地址证明完整历史覆盖。QA #3469 已包含当前 head 并部署，故旧“QA 未更新”和“组件报告发布失败”不再是待办。跨交易执行/关单的 Swap 关联、旧市场元数据覆盖及清算返还明细仍是已知数据/对账边界；延期订单活动、CSV、历史 VIP 沿 TRD-397，不当作本 PR 新增漏修。本轮未改业务或线上状态，未进行新的浏览器验收。

## Swap + Trade QA 集成更新（2026-12-21）

发布完成：Cloudflare app [固定预览](https://15af9be8.gmx-interface.pages.dev/trade) 与 [分支预览](https://codex-solana-trade-qa-releas.gmx-interface.pages.dev/trade) 的 HTML build ID 均为 `1797832575000`，与 QA `98c8fd430f` 提交时间对应；Cloudflare 评论明确新 head `98c8fd4` 发布成功。Home 固定预览为 https://9938b650.gmx-interface-home.pages.dev。组件报告、Audit、SDK standalone、回归和两个 Pages 检查已成功；本次收尾时主 lint/types/tests job 仍在 Run SDK multicall tests，不称全绿。新预览可供 QA，未新做浏览器/钱包验收。

按 Kenny 要求刷新现有 [QA #3469](https://github.com/gmx-io/gmx-interface/pull/3469)，从旧 `e3229eaedd` 保留历史合入 release `6109d598f4`、#3463 `f289dffa8d`、#3468 `4a0f2e7549` 和 Swap 后续 [#3504](https://github.com/gmx-io/gmx-interface/pull/3504) `28157162e2`。Claims #3464 仍为 `08b1f62f4f`，无新增提交；路由 #3466、Swap QA #3494、滑点 #3482、净费率图 #3362 已由 release 接入。未额外加入钱包/延迟订单/Pools/GT/Referrals 等独立功能。最终 QA head `98c8fd430f8f469f513042c05bc69aa05d75dc06` 已推 origin，同一 Draft PR 正文来源及验收边界已重写。四个新增 merge 均 GPG G，GitHub head 验签 valid，无合并冲突；上游发布/批准状态不被 QA 集成改变。

冲突解决：OrderEditor 和 fixture 采用 #3463 已同步 release 的文件，保留 EVM 全仓止损与 Solana 精度、初始化行为；TradeBox 保留 release AutoCancel 与路由支付；Trades 三份冲突文件精确接续 #3468；十份 PO 保留双方条目。#3504 直接合并。当前 release 和四个来源 head 均为 QA 祖先，组件报告 workflow 与 release 一致。真实最终目录 16 文件 147 项前端定向测试、SDK Swap 2 项、SDK 构建、App/Landing 类型、72 个差异源码 ESLint、8 个冲突/分页文件格式、Lingui 编译、release diff 检查及 8 GiB heap 生产应用构建通过；未主动跑本地全量测试。首轮类型曾消费旧 SDK 生成声明失败，SDK 重建后完整复验通过，未为此改业务。保留原 localhost:3011 服务；本轮未做新组合浏览器/真实钱包验收。新 CI/Cloudflare 预览发布尚在运行，不称已部署或全绿。

## 首尾页本地验收目标（2026-12-21）

Kenny 完成本地长历史测试后反馈「看起来还行」，随后明确要求更新 PR。已将同一候选补丁应用到原开发线，签名提交 `b979c68abb745dc45a1ab0083ff4801cf8f5d453` 并推送 my-gmx；精确转入原交付线的签名提交 `4a0f2e75495aa6fb6232d0386b4a9c5503bac3a3` 已推送 origin 更新同一 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468)。交付 patch 与本地已验收候选逐字一致，GitHub 验签 valid，无合并冲突。开发两份定向测试在两个 Vitest project 执行共 24 项通过，实际交付目录两份共 12 项通过，三源码 ESLint、Prettier、diff 检查通过。PR 正文已补首尾行为、提前四页预取、局部测试与用户本地验收边界，修正此前 ADL 待浏览器核验的旧说法；当前 CI 启动中，review 仍 Changes requested，不宣称新 head 全绿或远端 preview 已复验。原开发目录既有两份未提交文档保持原样，不混入业务提交；工作流两角色 head 和当前目标已更新。未更新 #3469、部署、发评论或请求 reviewer。本地 3011 仍运行同一内容。

同日为长历史分页找公开样本：生产 SQD 当前 Store 下 `9STkV1YN7RGvwPnSBAiSpW3W3X3EYGKxHSUL3MaA7kbc` 有 3,011 条 TradeEvent，按当前本地 GMSOL 市场配置 marketToken_in 过滤后仍为 3,011；时间覆盖 2026-02-01 11:47:14 至 2026-03-27 12:27:35 UTC，最近 100 条市场均受支持。适合 All Time 连续分页，按 25 条/页约 121 页的索引事件量，但页面适配/过滤后实际页数待用户测试，不把事件计数等同最终 UI 行数。另候选 C51wA6WT2J7M6BCYYkNfnba1KFBe2Y5ETkLjvuhzaQAZ 有 39,770 事件，但最近 100 条均在当前配置外市场，未推荐作普通分页验收样本。未切换用户钱包或浏览器账户。

后续按 Kenny 要求优化预取并在已打开 localhost 实测。仅增加可配置的 pagesAhead，Solana 按现有 100 条批次 / 25 条 UI 页计算 4 页提前量；沿用单批在途、cursor、错误停机和页面身份隔离，EVM 分支未改。页数领先当前页超过 4 页时停止预取，按页数缓冲且批次整批追加，不保证恰好 100 条硬上限；稀疏批次保留原有继续扫描行为，未新增全历史扫描任务。首次列表显示后即可后台读取下一批，消费缓冲后再补。新增回归验证停在第一页便请求下一批、缓冲足够时停机、单批串行和首页选择不被迟到结果覆盖；连同既有分页及首次/单仓加载失败恢复，两文件共 12 项通过，目标三文件 ESLint、Prettier 和 diff 检查通过。

在原生 Kenny Chrome 已打开的 http://localhost:3011/trade，原 QA 地址 All Time 实测：刷新后仍在第 1 页，未翻页即由 4 页增长到 8 页，loadedBatchCount 从 1 到 2 后停机；点击真实尾页到缓存第 8 页约 35ms（两帧测量，单次样本）。继续读最后 cursor 主查询约 868ms、订单类型关联约 554ms，最终仍 8 页且 hasMorePages=false。页面已有 2025-09-03 成交，当前地址旧历史可访问，不再将 Rainer 反馈直接判当前缺陷。该地址/此轮样本不证明所有历史覆盖。提前预取不缩短 SQD 固有延迟，连续追上已加载边界仍会等待；不以此次缓存跳页耗时宣称后端查询提速。原生 DevTools 临时测量包装和源码调试日志均移除，关闭 DevTools 并恢复第一页，未操作钱包签名。三份源码仍为本地验收候选，未提交/推送或修改 #3468。

Kenny 新要求 Solana 显示首尾页，尽可能复用 EVM，并先给 localhost 验收；取代此前隐藏首尾按钮的本次产品决定。已在现有 #3468 delivery `6d18fc81de` 上放置未提交候选：Trades 移除 hideEdgeButtons 参数，保留原 cursor 预取及错误恢复；共用 Pagination 的尾页仍跳到当前已加载末页，预取完成后 pageCount 增长，不直接读取全量历史末页。定向分页测试切到真实首尾控件，新增尾页触发后续游标、保留当前选择、后续页可进入、游标耗尽禁用尾页及首页返回。此前 8 项通过；最终测试结果按任务 note 接续。候选尚未提交或推送到 PR，正式交付前回原开发线按单一路径提交后精确转入，不在两处独立实现。

本地服务在 delivery worktree 启动 start-app，http://localhost:3011/trade 与真实 TradeHistory 模块 HTTP 200；命令级 Node heap 8 GiB，SDK/WASM 和 Lingui 编译成功。启动脚本生成的十份 PO 差异已精确撤回，保留生成的本地运行产物，源码仅两个目标文件。当前 Chrome 活动窗口为 ji (jimao)，未操作非 Kenny 配置窗口，浏览器视觉与真实钱包连续翻页待用户验收。TRD-89 现有工作流目标已登记 localhost、目标目录、预取/首尾验收条件和下一步，未新建 Linear 或外部发布。

## Telegram 群讨论与未闭环项核对（2026-12-21）

同日为对照 EVM 分页，从当前公开 Envio 读取 Arbitrum 活跃账户并按地址查询历史数量。`0x99BB6489A7978a219edA324B1eEAA2a859465286` 返回 21,376 条索引 TradeAction，最早 2023-08-08 22:07:00 UTC，最新 2026-12-21 03:01:13 UTC。该数量为未应用前端隐藏规则的索引动作数，不等于 UI 成交笔数。可用 [公开 Trader 页面](https://app.gmx.io/traders/0x99BB6489A7978a219edA324B1eEAA2a859465286?network=arbitrum&v=2) 选择 Trades / All Time 观察；源码确认 Trader 历史复用同一 TradeHistory 组件，无需连接此地址的钱包。本轮只核对数据和入口，未打开浏览器确认页面效果。

同日按 Kenny「只解决本次问题」的决定，未交付独立 CI 修改，仅重跑 [原组件 workflow](https://github.com/gmx-io/gmx-interface/actions/runs/50296067087) 的失败 job。第 2 次运行在原 head `6d18fc81de` 完成，job `156484411353` 耗时 9m48s，组件测试、artifact 上传、Pages 报告发布及评论步骤均成功。实时 PR 七项检查全部 SUCCESS，原报告发布红灯已解除；review 仍为 Changes requested。独立候选仅保留本地，不推送或建 PR，未修改 #3468 代码。重跑处理本次竞争，不代表并发发布根因已消除。

同日定向调查 CI 红灯：确认 #3499 在 #3468 发布窗口内抢先更新 gh-pages，导致非快进拒绝；组件测试及报告 artifact 均成功。当前具备独立修复条件，未改业务或 workflow。既有候选、当前 release 核对与验证方案见 [组件报告发布调查](TRD-383.md#组件测试报告发布暂缓2026-12-16)。

随后按 Kenny 指令完成独立 CI 实施并本地签名提交 `2239c84650`，六项实际 Git 发布回归及 workflow 静态检查通过；未修改 #3468 分支、未推送交付或建 PR，原 CI 红灯仍待交付后处理。详细范围和实际 Actions 验证边界沿用上方调查链接。

角色：只读核对。通过 Telegram 原生窗口向上读取 Frontend Unification 话题，覆盖 12 月 11 日 Trades 空态反馈、14 日 SQD 来源确认，以及 15–18 日 #3468 的 review、QA 和延期讨论；群中最新可见消息为 12 月 18 日。12 月 18 日 04:49，Divhead 明确要求加载失败不能显示 No trades yet，并确认 All Time 分页，同时认可订单活动、CSV 与历史 VIP 折扣已移至 TRD-397。此前仅查 GitHub 普通评论的结果不完整，不能据此说只有 All Time 一项待确认。

当前远端 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 仍为 `6d18fc81de` / Changes requested。源码和现有测试确认已含首次失败提示/重试及单仓生命周期失败重试；普通历史在 `185b55706d` 有浏览器故障恢复证据，最新单仓修复只有既有定向测试证据，未在本轮重跑测试或浏览器。All Time 的历史查询层曾读到 QA 地址的 2025 年记录，当前预览连续翻页、与原 QA 样本对账仍未闭环，不据查询层成功宣称完整历史验收通过。Mint GT/ADL 两条线程已回复处理但仍未 resolve，尚无新批准。GitHub 普通评论中未见对 Rainer All Time 反馈的后续回复，也未见同步 12 月 18 日错误恢复修复的说明。

实时 [QA #3469](https://github.com/gmx-io/gmx-interface/pull/3469) 仍为 `e3229eaedd`，不包含 `dae8c20ffa` 的首次加载失败修复和 `72451b8b4c` 的单仓重试修复；若复用该组合环境，须先同步目标成果再做组合验证。本轮仅确认缺失，不修改业务、集成、部署或发消息。组件检查失败已核实为报告发布 push 被 gh-pages 远端更新拒绝，非测试断言失败；既有日志见下节。尚待完成的事项为最新预览 All Time 验收、单仓失败恢复浏览器复测、QA 组合更新及 reviewer 复审/讨论收口。

## #3468 同步 release 与翻译冲突（2026-12-18）

将远端 release `03f8cd0d41` 合入 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 的 `dae8c20ffa`，签名合并提交 `185b55706d` 已推送。10 份翻译目录保留 Wrapped 年度总结、Trades 保证金净变化与自动减仓，以及加载失败和重试译文。共享历史 hook 保留 release 的 EVM Envio 查询与排序和 Solana SQD 游标；两个 Solana 测试沿用新客户端名称。定向回归 15 个文件 179 项、翻译编译、改动测试的 lint 与格式和 diff 检查通过。Rainer 的 All Time 旧成交反馈仍需单独验收。

12 月 18 日 20:00（北京时间）复核，PR 仍为 Open、非 Draft。GitHub 已判定无合并冲突，当前 head 的 7 项检查与预览部署均成功，合并状态仍为 Blocked，Divhead 的 Changes requested 仍有效。Mint GT 与 ADL 已补改动并回复，两条行内讨论仍未关闭。TRD-89 仍为 Kenny 的 In Review，拆出的 TRD-397 为 Backlog。[检查结果](https://github.com/gmx-io/gmx-interface/pull/3468/checks) · [范围回复](https://github.com/gmx-io/gmx-interface/pull/3468#issuecomment-7801309422)

[Rainer 的 PR 反馈](https://github.com/gmx-io/gmx-interface/pull/3468#issuecomment-7808490613)显示 All Time 最早可见成交停在 2026-09-11。此前按 `f22d1ae16e` 重放原 QA 地址的生产 SQD 游标，第三批读到 11 条 2025 年仓位事件。当前 [`185b55706d` 预览](https://55cbab61.gmx-interface.pages.dev)尚无用该地址连续翻页的验证记录，是否仍截断及根因待确认。ADL 已在此前 `f22d1ae16e` 的真实地址页面验证，PR 正文中的 ADL 待测说明早于行内回复。

## #3468 首次加载失败空态（2026-12-18）

按 Divhead 的群反馈使用真实 Trades 组件和历史 hook 注入首次 SQD 请求失败，确认无筛选误显示 No trades yet，有日期筛选误显示 No trades match the selected filters。修复在 Solana 空表且请求失败时恢复原有失败提示、译文和重试入口，重试成功且确实无记录再显示空态。原开发签名提交 `289b7b3366`，交付签名提交 `dae8c20ffa` 已推送 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468)。交付目录定向 9 项、ESLint、Prettier、Lingui 编译及 diff 检查通过。All Time 旧记录反馈与 release 同步另行处理。

复审 `185b55706d` 通过 9 项现有定向测试，并用 4 个临时用例验证真实组件、SWR 和 SQD 适配器消费 GraphQL 错误的路径。修复前对照显示普通空态，当前无筛选与有日期筛选均显示失败并能按同一请求重试，成功返回空结果后才显示普通空态。Kenny 将 [#3468 的预览](https://55cbab61.gmx-interface.pages.dev/trade)切到 Solana 后，使用当前 Chrome 标签页的 DevTools 拦截生产 SQD URL 并刷新。Trades 显示「加载交易历史记录失败」和可用的「重试」。停用拦截后点「重试」，同一页面恢复 25 条真实成交行，错误提示消失。浏览器验证覆盖交易历史首次请求失败与恢复。

单仓历史曾有同类缺口。`solanaLifecycle.error` 停止加载骨架，错误空态只消费 `tradeHistoryError`，而生命周期未就绪时主成交查询尚未发出。活仓入口的 `SolanaPositionHistoryAnchor` GraphQL 错误由组件测试复现。在 [`185b55706d` 预览](https://55cbab61.gmx-interface.pages.dev/trade)，从 25 条已加载成交中的 DOGE/USD 行点「查看仓位历史记录」，浏览器临时拦截 SQD 时显示「没有交易符合选定筛选条件」，无重试。解除拦截后从同一行进入，显示 2 条真实成交。已删除拦截规则。两入口共享错误判断，影响单仓历史查看与对账，用户可清除筛选回到全账户历史。具体自然故障频率未测。

按 Kenny 决定修复单仓错误状态。仍在解析的所选仓位出错后，复用 Trades 的错误文案和按钮，重试当前仓位的生命周期 SWR 查询，在途禁用按钮。生命周期成功后继续按原范围查成交。定向回归在旧实现失败，修复后验证同一 owner、仓位及 revision 重试，成功以原范围加载、真实空结果及清除筛选。开发提交 `600865dc96`、`90adb48382`，交付提交 [`72451b8b4c`](https://github.com/gmx-io/gmx-interface/commit/72451b8b4c)、[`6d18fc81de`](https://github.com/gmx-io/gmx-interface/commit/6d18fc81de) 均有 GPG 签名。交付目录 36 项定向测试、应用类型检查、定向 ESLint、Prettier 和 diff 检查通过。核对与 `f310941dc8` 的 Git 合并树，本次行为相关文件与交付 HEAD 一致。

[新版交易页预览](https://2b90fbd1.gmx-interface.pages.dev/trade)已发布并核对页面提交号为 `6d18fc81de`。综合检查、Audit、SDK 构建、回归检查和两个 Cloudflare 部署通过。Playwright 组件用例通过，检查因向 `gh-pages` 推送报告时远端已更新而显示失败。新版未进行浏览器故障注入复测。[CI 检查](https://github.com/gmx-io/gmx-interface/pull/3468/checks) · [组件测试日志](https://github.com/gmx-io/gmx-interface/actions/runs/50296067087/job/155138005999)

## 历史 GT VIP 折扣拆分（2026-12-16）

Kenny 与 Chloe 确认将历史 GT VIP 折扣移出本期验收。该项已迁到 [TRD-397](https://linear.app/gmx-io/issue/TRD-397/complete-deferred-solana-trades-functionality)，原 [TRD-89](https://linear.app/gmx-io/issue/TRD-89) 验收正文已更新引用。后续确认延期的 Trades 功能可以加入 TRD-397。

## Solana Trades 后台预取（2026-12-16）

Kenny 复验后要求默认后台预取，并移除「加载更多成交」按钮。进入倒数第二个已加载页时开始查询下一批。每次只请求一个 SQD 游标批次，空批次或只补足当前页时按游标继续，直到下一页可用、游标耗尽或请求失败。分页栏保留左右箭头和真实页码，后台预取期间继续显示当前页，下一页可用后启用右箭头。错误提示提供重试，换账户或筛选时重置到第一页。

[Trades #3468](https://github.com/gmx-io/gmx-interface/pull/3468) 对应 `22b1d1fd03`，[QA 集成 #3469](https://github.com/gmx-io/gmx-interface/pull/3469) 对应 `9c393dfc3e`。定向回归覆盖第 3 页触发、第 2 页不触发、慢请求时停留、空/稀疏批次继续、失败重试、终页及切换账户/日期后旧请求迟到。开发目录 38 项定向测试、TypeScript、ESLint、Prettier 均通过。

## Solana Trades 游标翻页（2026-12-16）

目标记录在 TRD-89 的本地工作流。按照 Kenny 的决定，Solana Trades 去掉首尾页按钮，保留上一页、已加载页码，以及下一页或继续加载。已加载的页面直接切换。边界请求保持原有的 SQD 扫描预算，有真实下一页才自动前进。空批次或只补齐当前页时留在当前页并保留游标入口。失败保留已加载行并提供重试。请求期间手动翻页、换账户或改变筛选会取消自动前进意图。索引耗尽后停用后续分页。

旧预览 `778dfdfead` 在 QA 地址 `4zXZfPMdQULZ5YNkLqEGV1F2b82uUYfJ6T4gi9YXZsGa` 上复现：第 4 页点击继续加载后已有后续页，但仍选中第 4 页。继续读取后在第 8 页定位到 2025-09-03 成交，与 [Solscan](https://solscan.io/tx/2Tzp5pewtB4o26Mby7GMd8Qstu9qZ1UNaLQJGn6452Pcu8vUKhKFMaNbeg46pF7X7bth1M6NZKrSw91mHQm16PXS) 一致。取样证明该地址可读到旧记录。覆盖边界仍以各地址的 SQD 索引结果为准。

原需求线签名提交 `1e23fe6dcb`，同一补丁进入 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 的 `626de938bd` 和 [#3469](https://github.com/gmx-io/gmx-interface/pull/3469) 的 `f9822b43ac`。开发目录通过 TypeScript、定向 ESLint、Prettier 及 36 项定向测试，两交付目录分别通过 18 项定向测试。回归组合覆盖空批次、稀疏过滤、重复点击、末批、首次与后续失败重试，以及账号或页码切换后的迟到响应。

## Trades 和 Claims 标签语言切换（2026-12-15）

Rainer 的 QA 截图显示，切到英文后 Positions / Orders 已更新，Trades / Claims 仍显示中文。共享交易页在不依赖语言的 memo 中缓存了这两个已翻译的字符串，其中 Claims 只在没有数量徽标时受影响。按 Kenny 决定，在 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 的 `778dfdfead` 将两处改用随语言更新的 `<Trans>`，沿用现有译文，并同步到 [#3469](https://github.com/gmx-io/gmx-interface/pull/3469) 的 `20b29497ec`。两个目标的定向 lint、格式与 diff 检查通过。[QA 反馈](https://github.com/gmx-io/gmx-interface/pull/3464#issuecomment-7725833326)

## 订单创建、修改和取消历史（2026-12-16）

Kenny 确认将三类订单活动纳入当前 Trades 交付。前端读取 SQD 的 OrderUpdated 和实际取消的 OrderRemoved，并使用同一 ID 游标与成交混排。取消行使用取消前最近一次订单快照。缺少可用快照或必要字段的记录标记为部分结果。旧版事件缺失仍限制历史覆盖。

实现签名提交为 `17427ff6e6`，交付 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 为 `b65d28a754`，联调 [#3469](https://github.com/gmx-io/gmx-interface/pull/3469) 为 `02ee490669`。开发目录通过 188 项定向测试和类型检查，交付与联调各通过 84 项定向测试和改动文件 lint、格式检查。生产 SQD 联合查询返回成交、独立 Swap、订单更新和取消，另核对一笔取消可读取更早的订单快照。最新联调页面交互待复验。

## 六项剩余验收的 SQD 能力核验（2026-12-16）

对照 [SQD core schema 与处理器](https://github.com/gmsol-labs/gmtrade-sqd/tree/360cbc893171b65c1609cbadfaaff011a2a882d6/squids/core) 和项目配置的生产 GraphQL。生产返回旧版/V2 创建及修改指令，以及 `OrderUpdated.isCreate` 为 true 和 false 的事件。样本 V2 创建和修改都能与同指令的事件关联。旧版创建指令模型缺少交易参数，旧版修改可读部分参数，事件没有完整覆盖时不可把缺字段补成零。生产取消样本包含 `Cancelled/cancelled`，也有 `Cancelled/executed`，需要同时校验状态与原因。建单、改单、取消可开始前端接入，完整历史仍须对账。

导出属于前端消费可读索引数据的能力，继承各数据源的覆盖边界。单仓生命周期可沿 `TradeEvent.position`、仓位前后大小、trade ID 和 slot 查询，现有 Chart 已用开仓边界与活仓快照匹配，Trades 尚未接入，需验证平仓重开和历史缺口。生产 `TradeEvent` 没有逐笔 VIP 折扣字段，`UserGtInfo` / `UserGtInfoHourly` 有等级快照，未证实足以还原逐笔实际折扣。未修改业务或 Linear。

## ADL 历史空态修复（2026-12-16）

目标为修正 ADL 减仓无法展示时的历史空态，并保留同页可展示的成交。前端识别 `AutoDeleveraging` 后复用 `isPartial`；只有 ADL 且游标耗尽时使用现有历史加载失败提示。正式的 ADL 行展示留待确认共享成交类型及文案。[Divhead 的反馈](https://github.com/gmx-io/gmx-interface/pull/3468#discussion_r4926770196)

开发提交 `1d3e04600d`，交付 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 为 `dd3ca53265`，QA [#3469](https://github.com/gmx-io/gmx-interface/pull/3469) 为 `87fa879154`。两种新回归用例在旧实现均失败，修复后开发分支通过 60 项定向测试，交付与 QA 各通过 20 项并通过改动文件的 lint 和格式检查。

## ADL 漏行定位（2026-12-16）

针对 [Divhead 的 #3468 行内反馈](https://github.com/gmx-io/gmx-interface/pull/3468#discussion_r4926770196)，从项目配置的生产 SQD 查到当前 Store 的已完成 `OrderRemoved.kind = AutoDeleveraging`，再用与 PR 一致的 owner、Store 和日期筛选读到两条同订单地址的 `TradeEvent`。样本时间为 2026-11-12 19:42:40 / 21:24:42 UTC，两条都有执行价和 PnL，flags 为 3，且减仓后仓位数量下降。PR head `22b1d1fd03` 的适配器沿用 `626de938bd` 的转换，识别 kind 类型但共享映射没有 ADL 条目，返回 undefined 后未标记部分结果。可先用现有 `isPartial` 修正空页误报，正式显示 ADL 时需定义共享 action 和展示语义。样本证明生产 SQD 至少可提供该类型的成交和订单关联，完整历史覆盖未核验。本轮仅调查，未改 PR 或业务代码。

复核 #3468 的 `e44f70b632`，上述前端路径仍成立。关联查询按订单地址读取 kind，`GmsolOrderKind` 包含 ADL，但 `POSITION_ORDER_TYPES` 缺少对应映射。转换返回 `undefined` 后调用方只保留成功映射的行，未设置 `isPartial`，最终空页进入普通无交易提示。本轮额外访问生产 SQD 超时，生产数据证据沿用上段已取得的两笔样本。

## 首阶段实施：SQD 已执行仓位成交（2026-12-14）

在已有开发分支 `codex/trd-89-trades-history` 继续实施，保留原本地改动及 FESOL-56 文档现场。使用 Divhead 已确认的 GMTrade SQD，不等待 Envio。将协议查询与字段适配放在 `src/domain/gmsol/tradeHistory/`；共享 `useTradeHistory` 根据实际 networkId 动态加载该适配器，EVM 仍使用原 Subsquid 查询和原 chainId cache key。Trades 页面沿用 GMX 组件、日期/市场/方向筛选和分页；Solana 隐藏 GMTrade Trades 不提供的 action filter、CSV、PnL 分析和 position-lifecycle 入口，并显示当前历史仅覆盖已执行仓位成交的提示。

首阶段将 SQD `TradeEvent.flags` 解为方向、抵押侧和增减仓；关联 `OrderRemoved.kind` 得到真实的 market/limit/stop-loss/liquidation 类型，并由 `InstructionRelation.txHash` 补区块浏览器签名。USD、执行价、市场历史价、PnL、订单费、借贷费、资金费和清算费按 GMSOL/GMX 单位转换为共享 `TradeAction`。缺少订单 kind 时返回可见查询错误，缺少签名仍保留成交行但不显示区块浏览器入口。

本轮记录的行为取舍：GMTrade Trades 历史把 `pnlPnl` 和 `priceImpactValue` 相加显示为 RPNL，Solana 行沿用该显示口径并将 price impact 合入 `basePnlUsd`，避免共用 GMX 费用明细再次重复计入。其他费用字段沿共享 `TradeAction`/GMX 行组件计算与展示。GMTrade 历史按价格区间中点折算费用；共享 GMX 历史费用使用 `TradeAction` 中的 collateral min price。本首阶段选择复用 GMX min-price 费用口径，避免另建行组件或平行费用计算。GMTrade 历史列表不单列 VIP 折扣，SQD `TradeEvent` 也没有逐笔折扣金额，本轮不从当前 VIP 等级推算历史金额。用户可见的简短 RPNL/费用提示按网络说明上述口径差异。

首阶段不包含 swap 成交、仅调整保证金而仓位 Size 不变的活动、Auto Deleveraging、订单创建/改单/取消历史、逐仓生命周期筛选与导出。SQD IDL 明确旧版 `create_order` / `update_order` 不保证写入 `OrderUpdated`，完整订单创建/修改历史有索引覆盖缺口；不将缺失事件当作“没有活动”。市场 swap 与 ADL 没有映射到 GMX 现有共享订单语义，本轮也不冒充普通仓位成交。Tano 报告的 8 笔交易尚未逐笔拿到 owner/signature 并对账。该实现是可供人工验证的首阶段，不代表 TRD-89 完整 AC 通过。

本地验收服务从该开发 checkout 在 `http://localhost:3029/trade` 运行，服务健康及 Trade 路由 HTTP 200，Vite 成功转换动态适配模块和 Trade 页。定向适配及相邻 hook 测试为 34 项通过，修改文件 ESLint、Prettier、差异检查通过；未进行真实钱包逐笔对账或完整 Trades 交互浏览器验收。

## Tano 的上线反馈与前端根因（2026-12-14）

Tano 在 [#3337](https://github.com/gmx-io/gmx-interface/pull/3337) 手测报告 8 笔成交后个人 Trades 仍显示 “No trades yet”，列为上线前紧急项。[TRD-89](https://linear.app/gmx-io/issue/TRD-89) 已覆盖个人交易及订单历史、筛选/分页/导出和仓位生命周期，当前 Todo、未指派、无评论，未找到专属实现 PR。[TRD-101](https://linear.app/gmx-io/issue/TRD-101) 将其列入 Trading Cycle 3，同时要求保留个人历史访问。Tano 的优先级与现有计划的发布口径待团队对齐。

核对 #3337 head `21d7e59dd6`：桌面和移动均渲染共用 TradeHistory；Solana 在 `getSubsquidGraphClient` 返回 null，以免借用的 Arbitrum chainId 误查 EVM。没有 Solana 历史适配，`useTradeHistory` 的 SWR key 为 null，个人历史请求不发出，也无网络错误可以展示；可落入 “No trades yet” 空态。提交 `0bbea7967d` 引入该隔离。订单/仓位快照、keeper 回执和图表标记有各自入口，不会填充个人 Trades。当前 EVM 查询结果及解析依赖 `tradeActions` 结构，接入需适配 Solana 数据合同与不可用状态。

公开 Solana SQD 小样本在本次返回 `tradeEvents`、`orderUpdateds`、`orderRemoveds`，最近成交样本时间 `2026-12-14T03:32:52Z`。未按 Tano 的钱包核对 8 笔原单，未验全量覆盖。公开 Solana API 上 SDK 所用的 `GET /v1/trades?limit=1` 返回 404。[INF-155](https://linear.app/gmx-io/issue/INF-155) 提供候选 TradeEvent 数据源，范围和验收证据见 [INF-155 记录](INF-155.md)。最终数据源、事件与字段适配及发布安排仍待确认。本轮无业务改动。

2026-12-14，后端 Ethan CC 告知 Kenny，INF-155 是 SQD 到 Envio 迁移的第一阶段，完整迁移需要时间，期间继续使用所需的 SQD 数据。前端接入不应等待 Envio 全量迁移，也不能仅凭 #40 本地回填对账推定 Envio 生产端点已可用。完整证据见 [INF-155 记录](INF-155.md)。

## 实施条件复核（2026-12-14）

**可以开始实现 SQD 到共享 Trades history 的适配，但尚不能把全 AC 视为已具备验收证据。** 依据后端反馈，过渡期使用现有 SQD。主项目已配置公开 GraphQL 地址，并由 GMSOL chart trade fetcher 直接查询；本轮只读请求在 2026-12-14 04:42 UTC 返回近期 Solana `tradeEvents`，证明该入口当前可达，不代表历史完整性或每个钱包的数据均已对账。此前用户已允许新 GMX 前端按需求直接使用 GMTrade SQD，沿用该授权范围。

TRD-89 的范围高于单一成交事件。GMX 共用 `TradeHistory` 目前要求 Subsquid `TradeAction`，并由它承接账户/市场/方向/动作/日期/生命周期筛选、排序分页、CSV 导出及行内 PnL/费用展示。本地 `createGmsolChartTradesFetcher` 仅为图表消费部分 TradeEvent 字段，不能直接代替该 adapter。当前 SQD schema 有 `TradeEvent` 的 before/after 仓位、执行价、价格影响、PnL、费用及输出字段，也有 `OrderUpdated`、`OrderRemoved` 和 `Liquidate` 等实体/指令数据，可作为实现来源。字段单位、GMX 行项目口径、跨实体稳定合并分页、订单创建/修改/取消映射及同一 position account 多 lifecycle 分组仍需实现和独立核对。

具体未闭合条件：

- 当前 `TradeEvent` schema 包含费用分项，但没有显式 VIP discount 字段。schema 另有带时间戳的 `UserGtInfo.vip`，尚无证据证明它足以恢复每笔成交时适用的折扣及 GMX fee breakdown。实现前需确认协议公式及历史等级时间边界，或明确告知 Chloe 哪些行无法准确提供。
- 当前只重查到近期全局事件样本，尚未取得 Tano 8 笔交易对应的 owner/signatures 并完成逐笔对账；没有证明从初始化历史到持续跟头的覆盖、异常/缺字段状态与重复分页行为。
- 实时 TRD-89 为 Todo / Chloe，updatedAt `2026-12-08T09:23:10.304Z`；未见与 INF-155 的正式 Linear 关系。INF-155 为 In Review / Ethan CC。gmx-envio #40 当前仍 OPEN、非 Draft、四项所见 CI 成功，但它是迁移第一阶段，不能作为当前前端的部署依赖。

因此可先按已批准的 SQD 过渡来源实施数据读取、事件归一化、共享 UI 接线与确定性测试；全量验收前需完成历史金额字段与 VIP 折扣契约核对、真实用户事件对账、筛选/分页/CSV/position-lifecycle 组合验证，并对数据不可用/缺失显示明确状态。此判断不是要求等待 Envio 全量迁移，也不授权修改后端或 Linear。

## 本地空列表运行时根因（2026-12-14）

用户截图中的 Solana owner `3AJ51G2X6ah3mkxt7PcEfqXduJjCcBut2TjxJCEEpSjd` 在生产 SQD 以 `user` 和 GMSOL store 精确过滤，返回至少 100 条 TradeEvent；样本对应 `MarketIncrease` / `MarketDecrease`，并能分别关联 `OrderRemoved.kind` 和 `InstructionRelation.txHash`。因此空列表不是该 owner 没有索引成交。

发现 `SyntheticsPage` 将 wagmi `useWallet().account` 传入共享 `TradeHistory`，Solana owner 则保存在 `useSolanaWalletSession()`。TradeHistory 原先直接用传入账户生成 history 查询；它没有使用当前连接的 Solana session owner，Solana 查询可能使用 EVM/null 账户，导致空结果或根本不发请求。已修改 TradeHistory 在 Solana 网络选中时以 Solana session 地址作为 history account，并同步用于分页缓存键；EVM 仍使用原传入账户。类型检查、适配器定向测试、目标文件 ESLint/Prettier 与 diff 检查通过。当前本地服务返回 HTTP 200；需要刷新页面确认钱包 session 下的实际行渲染。此处验证仅覆盖该账户近期事件，不代表完整历史已对账。

## 移除 Mint GT（2026-12-16）

Kenny 与 Chloe 确认当前不需要个人 Trades 的 Mint GT 列。已移除表头、成交单元格、加载占位和逐页的 SQD Mint 事件与关联查询。签名提交已推送 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 的 `e44f70b632` 和 [#3469](https://github.com/gmx-io/gmx-interface/pull/3469) 的 `98e4f696f6`，两处各通过 91 项定向测试。[Divhead 的反馈](https://github.com/gmx-io/gmx-interface/pull/3468#discussion_r4926770177)

## Mint GT 范围核验（2026-12-16）

实时 [TRD-89](https://linear.app/gmx-io/issue/TRD-89/support-solana-trades-in-gmx) 正文明确排除 Trades 和 tooltip 的 GT mint/rewards，同时要求费用明细包含适用的 GT VIP 折扣。该单评论未见 Chloe 更新这项决定。[DES-65](https://linear.app/gmx-io/issue/DES-65) 的保留决定针对公共市场 Trades 面板。`22b1d1fd03` 仍有 Solana MINT GT 列及页面成交关联查询，源于沿用旧 GMTrade 的每笔 mint 展示，属本需求明确排除的范围。[Divhead 的反馈](https://github.com/gmx-io/gmx-interface/pull/3468#discussion_r4926770177) 要求移除该列和查询，或先在 TRD-89 记录更新后的产品决定。本轮仅核验范围。

## Mint GT 列与本地验收（2026-12-15）

参考 GMTrade 前端最新 `origin/stable`，核对版本为 `87af28e06e3f2850315dc293c86b47de5cd68b94`。该实现按 Trades 当前页查询 owner 的 `GtUpdated(kind: Mint)`，将 TradeEvent 与 GtUpdated 的 `InstructionRelation` 按 `txHash + parentId` 配对；多个 TradeEvent 共用同一执行时无法唯一归属的 Mint 不分摊给单行。

已在共享 Solana TradeHistory 实现同一数据关联，并新增 MINT GT 列。生产 SQD 查询验证 owner `3AJ51G2X6ah3mkxt7PcEfqXduJjCcBut2TjxJCEEpSjd` 的 TradeEvent `000481419368-GeQKt-000242-000005-000006` 与 Mint 更新 `000481419368-GeQKt-000242-000005-000002` 具有相同的 `parentId` 和 `txHash`，GT `receiverDelta` 为 `14997`。GMTrade stable 当前会读取 Store 的 GT decimals；本项目采用已部署 SQD 明确配置的 7 位精度（`gmtrade-sqd/squids/core/src/utils/gt/gt-units.ts`），避免这列额外读取 Solana RPC。少于 0.01 GT 显示 `< 0.01`；没有关联或执行关系无法唯一匹配时显示 `—`；确认有对应执行但无 Mint 更新时显示 `0.00`。

复用现有 Trades 表格骨架屏，并仅补齐 Solana Mint GT 单元格的简易 skeleton。通过本地 Kenny Chrome 的 `localhost:3029/trade` 实际页面核对，列已显示在 FEES 之后，当前页成交行显示 GT 数值。SQD helper 定向测试与 TradeHistory adapter 测试共 16 项通过，`tscheck:ci`、目标文件 ESLint、Prettier 和 `git diff --check` 通过。完整历史覆盖、订单活动类型、CSV、VIP 折扣及不同生产部署 GT decimals 仍未由此功能验证。

## 独立 Swap 成交历史（2026-12-15）

Solana Trades 已接入 SQD 的已成交独立 Swap。先按当前账户和 Store 查询已完成的 MarketSwap/LimitSwap，再用对应执行指令和事件关联核实换入换出金额。仓位操作附带的换币不会作为独立 Swap 行。Swap 和仓位成交共用历史游标和 GMX Trades 表格，独立 Swap 的 Mint GT 暂显示为不可用。

本地用原钱包仅选择 Swaps，页面显示 3 笔 Market Swap。其中一笔为 2026-12-07 17:23（北京时间）的 2 USDC 换 0.031737975 WSOL，交易签名与 SQD 一致。[链上样本](https://solscan.io/tx/2ovHYVK2M1BSq74odWbr9evoLYNreAw9LWJDwvBR5socaBbpyamk88WzyKcYJhnftjXJG4dGVdmN8a2HQUYJeC9x)

页面验收覆盖已成交的单跳 Market Swap。已成交 LimitSwap、多跳成交、跨交易关闭订单和无法还原完整路线的历史数据仍待生产样本核对。当前只显示同一交易内能关联独立已完成订单且输入到输出连续的路线。

## Cycle 3 候选复核（2026-12-08 17时）

角色：只读推荐调查。仍Refining/未分配/无cycle，未识别专属业务PR。最新release `d5a00deb048a319d2da2d095fda351dcbf14bb86` 的共享history仍由getSubsquidGraphClient查询tradeActions，而client在Solana选中时返回null；前端适配属于本单工作。公开SQD再次读到2条tradeEvents、1条orderRemoveds和1条orderUpdateds，无GraphQL errors，最新tradeEvent时间12月8日08:57:31Z；未验证完整覆盖或生命周期/费用语义。推荐Cycle 3高价值候选，先确认事件矩阵和历史Price/RPNL/fee/impact/VIP样本、跨来源稳定分页与独立position lifecycle，再承接共享UI。与方案更明确的114相比保留前置调查，不默认要求新增API。版本/比较/限制见[Cycle 3报告](../solana-cycle-3-candidates-2026-12-08.md)；未改Linear或业务。

## 团队后续 refining 全局复核（2026-12-01）

优先级上升。当前EVM共享useTradeHistory直接查Subsquid，按后续用户许可可研究Solana SQD适配，不应默认必须新增API。线上tradeEvents/orderRemoveds/orderUpdateds小样本查询成功；完整事件、历史折扣、RPNL/fee/impact及生命周期仍待矩阵和对账，不能称整单ready。 完整排序、版本和证据见[本轮报告](../solana-refining-priorities-2026-12-01.md)。角色为只读调研；未修改Linear、业务、配置或执行钱包操作。

2026-11-24，参与角色：只读 refining 调研，未认领实现。[Linear](https://linear.app/gmx-io/issue/TRD-89)。

已核对 release 共享 tradeActions 字段、旧站 tradeEvents/orderRemoveds 与最新 SQD schema。原始事件丰富但尚未证明有可供 GMX 全历史消费的完整接口。下一步事件覆盖/费用/PnL/折扣/lifecycle/分页矩阵和真实样例；DES-65 市场面板争议与个人历史区别处理，GT rewards 不进入 Trades。

完整固定版本、代码/PR/生产查询证据及排序理由见 [11 月 24 日 refining 调研](../solana-refining-priorities-2026-11-24.md)。本文未完成业务实现或验收；恢复时刷新受影响依赖。

## 全局实施候选复核（2026-11-27）

角色：只读就绪调查。仍 Refining / 未分配；核对正式API与release历史调用路径，未证明有Solana完整历史接口，快照不替代事件索引。 完整证据、优先顺序和验证边界见 [本轮报告](../solana-readiness-2026-11-27.md)。未开发、运行页面/交易或修改 Linear。

## PR #3468 深度自检（2026-12-15）

Draft [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 当前自检为需修改。固定 head 的验收对照、去重问题 R01–R24、真实 SQD 样本及状态反例见[问题记录表](../pr-3468-review-findings.md)。Linear 为 In Review，assignee Kenny。Chloe 的验收正文仍排除 Mint GT、要求 GMX 的 RPNL 定义，DES-65 决议针对公共市场面板。已对账的独立 Swap 保留为阶段性正向样本。先定位费用符号和历史静默缺行，后续复审沿用同一编号。

同一 head 的第三轮复审补充 GMX 最终 Fees 消费端反例、Limit Swap 的生产 1/3/4 跳关联样本，并新增普通增减仓保证金语义 R22、Fees 表头与 Swap 明细 R23。此前担心 EVM 账户页被 Solana session 改写，经核对主路由已排除。继续以[同一问题表](../pr-3468-review-findings.md#第三轮深度复审与反例补证)追踪修复与验收。

同一 head 的第四轮维护性专项只新增 R24。使用相同 SQD 事件对照 Chart 和 Trades 的 flags 及执行价，8 种合法 flags 对齐，非法负价格处理有差异。R07/R18 补充共享 Row 的判别字段与重复资格判断，R01、R16、R19–R21 沿用原编号。5 个定向测试文件共 75 项通过，业务树无差异。见[第四轮维护性专项](../pr-3468-review-findings.md#第四轮维护性专项自检)。

2026-12-15 逐项实施 R01–R24 的取舍见[同一问题表](../pr-3468-review-findings.md#r01r24-逐项实施判断)。原需求分支 `ffb9581728` 的改动进入 #3468 release 交付提交 `e983b3759b`。金额、保证金、部分结果、分页恢复及共享实现均已按表修正。Mint GT 与 Linear 的差异，以及旧市场完整覆盖、跨交易 Swap、独立仓位历史、订单事件、CSV、VIP 和清算金额仍按原编号跟踪。

### Solana Trades 表头本地化（2026-12-15）

PR 初始 Pages 预览 `59a95323` 的中文 Trades 表头显示 `PWR0TM`。这是 `ACTION` 未收录在生产消息目录时暴露的 Lingui 短 ID `pwr0tm`。Solana 表头改为复用 EVM Action Filter 已有的 `Action` 消息，英文大写交由样式处理。生产编译目录验证英文为 `Action`，简体及繁体中文均为「操作」。原需求分支签名提交 `eecce19eee`，交付提交 `77b2478b95`。行内 Market Increase / Market Decrease 在 release 基线的中文目录已使用英文，属于共享订单文案。

### Solana Trades 分页状态收敛（2026-12-15）

按 Kenny 的验收意见移除成交表与页码之间的部分可用提示、重试和继续加载按钮。保留已加载的成交，使用现有下一页箭头继续读取 SQD 游标或重试失败的后续批次。稀疏筛选首次返回空批且有游标时保留箭头。已显示成交时的部分缺失提示撤回，历史覆盖问题继续按 R05/R06/R09 追踪。交付提交为 `e71dbb97c1` 和 `61627e1992`。

## Solana Trades CSV（2026-12-16）

用户确认在本期加入 GMX 详细 CSV。共享 Trades 弹窗导出当前钱包、日期、市场和方向范围内可获取的仓位成交、独立 Swap、订单创建、修改和取消。复用列表的 SQD 游标，每批最多消费 100 条候选记录，保留进度及取消。索引请求失败时显示导出失败。已知存在缺行或交易签名缺失时，文件名带 `-partial`。仓位成交行将尚无法确认的净结算字段留空并标记需复核。第三方税务格式沿用独立核验范围。

开发签名提交 `b71987a249`，交付提交 `78f1f43cae`，QA 集成提交 `5a7a52d1a4`，补丁一致。定向测试覆盖筛选后空批继续、价格与金额精度、签名和 Solscan 链接、取消、部分历史及关联请求失败。模拟 5,000 条仓位记录计 51 批、101 次索引调用、约 4 MB CSV，本机转换用时约 0.11 秒。两个真实钱包对生产 SQD 的首批请求均在 12 秒采样窗口内超时，真实完整导出耗时与数据覆盖仍需 QA 核对。[交付 PR](https://github.com/gmx-io/gmx-interface/pull/3468) · [QA 集成 PR](https://github.com/gmx-io/gmx-interface/pull/3469)

## 单仓生命周期实施条件（2026-12-16）

Divhead 的 [#3468 review](https://github.com/gmx-io/gmx-interface/pull/3468#pullrequestreview-6347664466) 将按生命周期查看仓位历史列为 TRD-89 范围。Solana 图表已通过链上仓位的 trade ID、更新 slot 和 SQD 开仓事件识别当前生命周期。生产 SQD 按 owner、store、position 查询样本 `FnvHUctQ6wqyBT7Ws3dim9zn96vcNCZLrXrFegREQTMe`，返回 3 组开仓和全平事件，证明同仓位地址可复用，前端必须用具体开仓事件分段。

现有 SQD 支持前端独立实施单仓成交筛选及导航。订单更新可按 `paramsPosition` 查，取消可按订单键关联先前快照。包含事件、订单和交易签名的组合查询在 18 秒采样窗口超时，本轮未完成订单归属、历史覆盖及查询耗时验证。实施时按选中成交定位开平边界，验收覆盖平仓后重开、跨边界挂单和缺失开仓记录。

补充生产核验：以样本中间一轮成交为锚点，SQD 同一次查询返回 09:02:21 UTC 开仓和 09:02:33 UTC 全平，成功排除该仓位地址前后两轮。按订单键读取另两笔成交的 OrderRemoved 也成功，分别为已完成的 MarketIncrease 和 MarketDecrease。按 `paramsPosition_eq` 单查订单更新在 12 秒内未返回，因此建改单和撤单的跨轮归属仍待实测。方案沿用 EVM 的持仓及历史行入口、筛选栏与清除动作，Solana 以索引事件 ID 找本轮边界，再把同一筛选交给 Trades 游标查询和 CSV。当前持仓沿用图表的 trade ID 与 slot 对齐校验。

## 单仓成交历史交付（2026-12-16）

持仓菜单和 Trades 成交行复用 EVM 的查看历史入口、筛选栏及清除操作。Solana 以仓位、开仓事件和所选轮次上限查询，Trades 与 CSV 共用范围。当前持仓先对齐 trade ID 和更新 slot，确认后以当时最新索引事件为上限。缺失开仓或跨轮边界矛盾时显示错误并可重试，避免退回钱包全量历史。创建、修改和取消订单仍可在钱包历史中查看，单仓订单归属待生产验证。

生产 SQD 样本验证了同地址三轮中的中间一轮边界。开发分支 190 项定向测试通过，交付和 QA 分支各 95 项通过。交付提交 `41b89d8144`，QA 提交 `0c8ffeba41`，两处补丁一致。浏览器端到端待 QA 验收。[交付 PR](https://github.com/gmx-io/gmx-interface/pull/3468) · [QA 集成 PR](https://github.com/gmx-io/gmx-interface/pull/3469)

### QA 钱包 Trades 首屏超时（2026-12-16）

本地 #3468 `41b89d8144` 使用 QA 钱包 `4zXZfPMdQULZ5YNkLqEGV1F2b82uUYfJ6T4gi9YXZsGa` 显示 Failed to load trade history。按同一 owner/store 重放 All Time 首批 GraphQL，包含四个来源的查询在 35 秒内没有响应。拆查返回 100 条仓位事件、6 条已完成 Swap、20 条取消记录，按相同条件单查 `orderUpdateds` 在 18 秒内没有响应。该版本将四个来源放在首批同一请求，HTTP 客户端于 30 秒中止，所以快的查询也无法单独渲染。此轮仅做读查询复现，SQD 内部慢查询原因待查。

同一 QA 钱包的生产 SQD 优化取样：保留 All Time，把合并查询里的 `orderUpdateds` 上限由 100 调到 20，首批约 1.18 秒。上限 10 约 1.50 秒，单独用 10 条游标的下一批约 0.77 秒。原 100 条在另一钱包约 11 秒。对 QA 钱包单独去掉订单类型过滤或收窄到最近 30 天，均在 12 秒采样窗口超时。候选方案仅缩小订单更新源每批上限，并使合并游标不越过任何已达上限来源的已读取边界，防止跳过较新的建单和改单。尚未改业务代码或测量真实 CSV 全程。长线可请 SQD 核对执行计划和生产复合索引。

已在开发分支 `41acfd9085` 和本地 #3468 交付分支 `e911e44d84` 将订单更新源上限改为 20。合并分页只消费各满批来源均已覆盖的事件 ID 范围，避免跳过后续订单或提前显示旧成交。共享页面仍每页 25 条。开发 58 项、交付 29 项定向测试通过。生产 SQD 同一钱包原始查询的首批约 1.18 秒、沿合并游标的下一批约 2.56 秒，未计字段补全及渲染。localhost:3029 已提供优化模块供 Kenny 验收。

Kenny 在本地优化版本第 2 页看到下一页不可用。用同一钱包及实际适配器重放，首批 35 条且有游标，复现截图条数。第二批主查询约 12 秒，订单详情补全约 30 秒后超时，最终仅追加 12 条，合计 47 条，仍不足以显示第三页。第三批再追加 31 条并保留游标，第四批主查询约 26 秒且订单详情再次超时。160 秒采样窗口内仅推进到 2026-10-09，未到先前已验证存在的 2025 年记录。合并游标可继续，问题为慢查询及补全阻塞可选页，不能用裸 GraphQL 首批耗时推断翻页体验。

### Trades 表格后台查询交易签名（2026-12-16）

按 Kenny 希望沿用 EVM 分页体验的方向，Solana 表格主请求优先返回行与游标，仅为可见页后台批量查询缺失签名。延迟或失败不影响分页和可显示的行。现有 CSV 签名、顺序和失败口径仍适用。Solana 加载后续游标时复用已缓存首批，显式 Retry 仍可重新验证。撤单的历史快照、仓位订单类型和 Swap 路由继续参与行构建。

用原钱包第 2 批的真实数据分别查询，25 条签名约 2 秒返回，6 笔撤单的快照查询单独在 30 秒内未返回。因而拆签名可消除这项补全的等待，但不能消除主查询或撤单快照的生产耗时。开发提交 `26b5359fa7`，本地 #3468 交付提交 `d7bd810759`，localhost:3029 已提供新模块。未完成浏览器端到端翻到 2025 年的验收。

### 仅成交的 Trades 验收版本（2026-12-16）

Kenny 同意先本地验收仅展示已执行仓位成交和独立 Swap 的方案。Trades 与 CSV 共用适配器，移除查询建单、改单、撤单和撤单快照的路径。已索引成交的订单类型和单仓边界仍保留。开发提交 `17f18aa3a3`，本地 #3468 交付提交 `329d940079`。同一个 QA 钱包按游标执行生产 SQD 主查询，前三批约 3.43、1.74、1.52 秒，第三批返回 2025 年事件 11 条，最早 2025-09-03 15:42 UTC。该采样不含行补全和渲染。本地 3029 已服务新模块，验收版本尚未发布到 GitHub 或修改 Linear。

2026-12-17，Kenny 手工复测反馈，当前仅成交版本的 Trades 历史加载速度基本达到预期。复测口径为本地 #3468 验收版本 `329d940079`，覆盖已执行仓位成交和独立 Swap。该反馈未包含新的页面计时、CSV 验收或发布范围决定。

2026-12-17 核对 GMTrade 前端 stable `d771a1725e9f2a43248892d8d8cea7282defe042`。个人 Trades 以 `tradeEvents` 生成行，`orderRemoveds` 只用于关联成交的订单类型。该页面不单列建单、改单或撤单历史。生产 SQD 已有三类事件的样本，完整覆盖仍未验收。[GMTrade Trades 查询与映射](https://github.com/gmsol-labs/gmx-solana-interface/blob/d771a1725e9f2a43248892d8d8cea7282defe042/app/src/hooks/statsHooks/useTradeHistoryData.ts#L83)

### 订单历史查询性能根因定位（2026-12-17）

同一 QA 钱包分别查询 `orderUpdateds` 的建单和改单（`isCreate=true/false`，原 100 条上限），均在 15 秒内未收到响应。单笔撤单前快照（按 owner、store、order 和 id 范围倒序取 1 条）也超时。原撤单事件查询约 1.62 秒返回 20 条。三类活动的慢路径集中于 order_updated，撤单原实现每笔快照一个 GraphQL alias，合并传输仍需进行多次查找。官方 SQD HEAD `360cbc893171b65c1609cbadfaaff011a2a882d6` 的 core migration 仅为 order_updated 定义 id 主键，未见 owner、store 或 order 查询索引。order_removed 有 owner/order 索引，trade_event 有 user/id 复合索引。缺少匹配查询的索引是当前有代码与线上现象支持的主要假设，生产实际索引、扫描与等待情况仍须 SQD 侧确认执行计划。[SQD migration](https://github.com/gmsol-labs/gmtrade-sqd/blob/360cbc893171b65c1609cbadfaaff011a2a882d6/squids/core/db/migrations/1796106599267-Data.js#L164)

### 订单操作历史拆分确认（2026-12-17）

Kenny 转达 Chloe 已同意将建单、改单和撤单历史移出本期，以免 GMTrade SQD 的订单更新和撤单快照查询拖慢 All Time 翻页。已更新 [TRD-89](https://linear.app/gmx-io/issue/TRD-89) 的范围、验收条件和例外说明。本期 Trades 与 GMX 详细 CSV 覆盖已执行交易。三类订单操作与此前延期的历史 GT VIP 折扣统一由 [TRD-397](https://linear.app/gmx-io/issue/TRD-397) 跟进，已在其中补充展示、导出、长历史分页及撤单快照验收条件。本轮仅更新需求和记录。

### 本地与远端版本核对（2026-12-17）

Linear 已确认仅交付已执行交易。GitHub [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 仍为 `41b89d8144`，正文和代码仍包含建单、改单、撤单，Divhead 的 Changes Requested 尚未解除。远端 [QA #3469](https://github.com/gmx-io/gmx-interface/pull/3469) 为 `0c8ffeba41`，同样仍包含订单活动。本地交付分支领先三个已签名提交 `e911e44d84`、`d7bd810759`、`329d940079`，与需求线对应补丁一致。Kenny 的性能反馈仅适用于本地 `329d940079`，两处远端预览均未包含该版本。发布该版本后仍需以相应 head 验证 All Time、详细 CSV 和单仓历史，更新 PR 范围并复审。

### Trades CSV 与 EVM 对照（2026-12-17）

核对 #3468 `41b89d8144` 和本地仅成交版 `329d940079`。Solana 使用相同 GMX detailed CSV 表头及导出弹窗，支持钱包、日期、市场和方向、单仓生命周期及跨游标导出。Solana 不提供 EVM 的 Koinly、CoinTracker、CoinLedger、按 Action 筛选或全账户导出。Solana 只生成 action 行，净结算、资金流拆行及部分费用字段未映射。适配器已计算 Trades 所用历史净 funding USD，但 CSV 未写入 `funding_fee_usd`，需核对导出口径并确认字段缺失。建单、改单、撤单和历史 VIP 的延期有 Linear 记录。其他差异未获同等延期确认。真实钱包的 All Time 导出和逐笔对账仍待验收。

从导出契约看，Solana 没有独立的 CSV 格式或专属列。独立生成器适配 SQD 游标和事件，复用 GMX 表头、版本、弹窗、格式化及序列化。Solana 特有的索引提示与 `-partial.csv` 文件名是可用性反馈。另有共享字段语义待修正：Solana 普通增减仓的 `collateral_delta_amount` 来自仓位抵押余额的前后差额并经过方向转换，EVM 同列使用订单的 `initialCollateralDeltaAmount`。Solana Trades 表格已显式区分净保证金变化，CSV 仍用同一列名。继续沿共享格式实现时先核对原始字段和列契约，不能把净变化当作用户实际转账。

### 整体延期 Solana Trades 导出（2026-12-17）

按 Kenny 决定，将 Solana Trades 的整个导出范围从 [TRD-89](https://linear.app/gmx-io/issue/TRD-89) 移到 [TRD-397](TRD-397.md)，包括已执行活动的 GMX 详细 CSV。已更新并回读两张 Linear 工单。TRD-89 保留已执行活动展示、筛选、分页及单仓历史导航。#3468 的现有实现可供后续承接，当前 GitHub 和 QA 预览仍包含导出入口。

后续按 Kenny 追问，已从 Solana Trades 撤下 CSV 按钮、弹窗及专用导出实现，原实现提交继续由 TRD-397 引用。需求分支签名提交 `bf9fa6b439`，交付 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 签名提交 `abf2331f12`，已推送并更新 PR 范围。交付目录 55 项定向测试、ESLint 和 diff 检查通过。#3469 QA 预览尚未同步该版本。

### 单仓历史浏览器验收（2026-12-17）

在 Kenny Chrome 已打开的 localhost:3029/trade，确认 Vite 运行 #3468 交付目录 `abf2331f12`。使用现有已连接的 Solana QA 钱包，从 Trades 分别打开两组 GMX/USD Long 的单仓历史。第一组仅显示周二 15:32 加仓和 15:33 减仓，第二组仅显示周二 15:30 的加仓和减仓。两次均出现单仓筛选栏，清除筛选后恢复全账户 Trades，首页 25 条且 Next 可用。当前钱包 Positions 为 0，本次仅验证 Trades 成交入口，活仓 Positions 菜单入口未做浏览器验证。

### Solana Action 筛选（2026-12-17）

按 Kenny 要求在本地实现 Solana Trades Action 筛选，复用 EVM 下拉、分组、多选、搜索和清除。选项覆盖已支持的执行类型，沿用 EVM 的零 size 区分普通增减仓与保证金存取。条件进入历史请求和分页缓存键，与日期、市场、方向、单仓范围组合。空批仍保留游标。开发 `09143cb292`，本地交付 `421e73b914`。开发定向 70 项、交付定向 35 项与 ESLint 通过。Kenny Chrome 当前钱包选择 Market Decrease 后首页 25 条均为减仓，清除恢复含加仓的列表。保留菜单打开供 Kenny 查看。此切片为本地验收，尚未进入 GitHub #3468 或 #3469。

### ADL 纳入前的生产 SQD 性能核验（2026-12-17）

按 Kenny 要求先做只读对照。当前 `09143cb292` 的历史主查询已取回 ADL TradeEvent，现有按订单批量查 kind 已返回 AutoDeleveraging，随后才在前端跳过。按现有字段映射该类型时，主查询、订单关联与游标无需新增请求。Solscan 签名沿用当前可见页的已有批量后台查询。

生产 SQD 对照中，含普通成交的 ADL 钱包样本返回 5 条仓位事件（4 条 ADL），主查询 0.66 秒、kind 关联 0.59 秒。固定同一批，签名查询按跳过 ADL、纳入 ADL、重复纳入、重复跳过的顺序分别为 0.63、0.60、0.63、0.61 秒，返回全部 1 或 5 条签名。另一个仅 ADL 样本返回 2 条，新增的后台签名批次两次为 1.64、0.56 秒。此前有慢查询问题的 QA 钱包 All Time 前三批主查询 2.14、1.02、0.92 秒，kind 关联 1.64、0.57、0.66 秒，未见 ADL。样本为 HTTP 查询耗时，未测完整浏览器渲染或高并发。本轮未改业务代码。

### ADL 成交行交付（2026-12-17）

在现有 SQD 查询和游标上接入已执行 ADL 减仓。复用共享减仓行的金额、执行价、RPNL 和费用，单独显示 Auto-Deleveraging 并提供独立 Action 选项。异常 ADL（如仓位大小未减少）及缺市场元数据继续按部分结果处理。定向用例覆盖仅 ADL、普通成交混排、独立筛选和现有查询次数。交付目录 70 项定向测试、ESLint、SDK 声明、App 类型、Lingui 编译与 diff 检查通过。

生产抽查三个当前配置覆盖市场的 ADL，均有仓位减量、成交字段和签名，钱包历史主查询为 0.58、0.66、0.73 秒。此前两笔旧样本所处市场缺前端配置，仍受历史覆盖限制。当前已连接钱包此前的 All Time 前三批未见 ADL，未在浏览器用有 ADL 的钱包逐笔对账。开发签名提交 `55347614ff`，交付 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 签名提交 `f22d1ae16e`，连同已本地验收的 Action 筛选推送并更新 PR 正文。#3469 尚未同步。

### ADL 只读验收地址（2026-12-17）

重新用生产 SQD 核对三个已支持市场样本的 owner、TradeEvent、AutoDeleveraging kind 和交易签名。FARTCOIN/USD 多仓地址 `EpMMbNoporsT9bBsLPNd3uoPgpi2XzEeVy6qRghf8Qar` 有两笔，发生于 2026-09-22 23:21:11 UTC 与 2026-09-23 01:18:59 UTC。[第一笔](https://solscan.io/tx/uAys5N7t7MGnVZRzLV2VrhvdYUgeWzUFtiXeaDAGPzwpS9dXKYEjaPyX8osnmPT35yFPK5fpfVeeViZqapga4LH) · [第二笔](https://solscan.io/tx/Vq2oD6RTFu58nbLq4aouQg41JYZ2BqctE8ZFmhWHbpgdJ2r5jArP5f4CbnSYf5sBr1uKs7w1L9hcmFuQTYmC585)。备用 ZEC/USD 多仓地址 `CFcF3nDUwJeyU6U3XKhZ4VsQkSsihBT2reA6wFBe2sea` 有 2026-09-23 10:56:19 UTC 的[样本](https://solscan.io/tx/4yWyumuy8wZX21jGwXK1zHHrdP2w5n4MWkcJ8TvFm5XyjYQVS2GL9XLC45CN7jr9CeSp9t19zr33HU7C2jvmtRNH)。当前 /trade 以已连接钱包读取个人历史，公开地址不能直接在该页输入；Trader Profile 只接受 EVM 地址。页面复测可在本地给 Trades 历史消费者注入公开查询账户，避免改动钱包会话。

### ADL 真实地址浏览器复测（2026-12-17）

Kenny 已连接 FARTCOIN 样本观察地址 `EpMMbNoporsT9bBsLPNd3uoPgpi2XzEeVy6qRghf8Qar`。在 Kenny Chrome 的 localhost:3029/trade（交付目录 `f22d1ae16e`）核验：All Time 默认列表中 ADL 与普通成交混排；Action 选择 Auto-Deleveraging 后仅显示 4 笔 FARTCOIN/USD Long ADL，已知两笔对应北京时间 9 月 23 日 09:18 和 07:21，减仓额分别为 16.07 与 18.64 美元，两条 Solscan 链接与生产样本一致。清除后改选 Market Decrease，显示 6 条普通减仓且无 ADL。最终恢复 Auto-Deleveraging 筛选并关闭下拉。此账户的结果未触发多页，本轮没有做浏览器跨页性能计时。

### All Time 远端版本复核（2026-12-17）

按 Kenny 要求重新核对 Rainer 在 #3464 的 2025 年 Trades 反馈。#3468 远端 `f22d1ae16e` 包含游标预取和仅成交改动。按该提交的主查询与合并游标重放原 QA 地址，无日期下限，前三批 100、100、77 条，用时 1.11、2.17、0.78 秒，第三批含 11 条 2025 年仓位事件，最早 2025-09-03 15:42:45 UTC，签名匹配此前 Solscan 样本。此轮验证查询层，未在 #3468 浏览器预览重跑连续翻页，也未核对该钱包全历史覆盖。#3469 当前仍为 `0c8ffeba41`。

### 自审增量交接（2026-12-17）

已按初版自审 `bd17867861` 至当前 PR `f22d1ae16e` 的 19 个提交复审，并核对当前 release 的 GitHub 合并树 `44624729fe`。结论需修改。最新发现及既有问题状态已更新至 [同一问题表](../pr-3468-review-findings.md#第五轮目标深度复审2026-12-17)，沿原编号处理稀疏预取、部分结果、活仓重试及图表回归。独立新增首批停更、签名恢复、状态归属、废弃代码和继承 Audit 门禁记录。未改业务或线上 review。

### 维护性专项复审（2026-12-17）

在同一后续增量 `bd17867861..f22d1ae16e` 完成 [第六轮维护性专项复审](../pr-3468-review-findings.md#第六轮维护性专项复审2026-12-17)。新增 R30–R32，覆盖生产空转的批内循环及同步签名路径、可证明冗余的游标前缀裁剪、重复计算的页码范围。R07/R18/R21/R27/R28 沿用原编号并补最小实现。适配器临时候选缩减 33 行，19 项定向用例通过，游标 40,000 组差分一致。业务代码与线上状态未改，恢复时按第五轮正确性缺口和本轮精简候选联合验证。

### 独立增量正确性复审（2026-12-17）

角色为只读 review。按 `bd17867861..f22d1ae16e` 的 19 个后续提交审查，核对实时 release `fad071b383` 和合并提交 `44624729fe`。结论需修改。新 R33 复现签名查询成功刷新却被 SWR 的 Map 比较丢弃，R26 继续跟踪签名查询失败后的恢复。R25 首批停更、R06 部分结果与假空、R07 活仓 revision、R08/R10 后页恢复和稀疏扫描、R24 图表坏行沿用原编号。10 文件 109 项正式定向检查通过，8 项临时探针及生产只读样本已记录。活仓和移动端端到端、切网、真实长历史连续翻页、清算结算及历史 Swap 对账仍待核实。 [本轮发现与验证](../pr-3468-review-findings.md#独立增量正确性复审2026-12-17)
### 独立增量维护性复审（2026-12-17）

同一 19 个后续提交完成[独立维护性复审](../pr-3468-review-findings.md#独立增量维护性复审2026-12-17)。优先 R28 与 R30/R31/R21，固定批次、去同步签名和测试独占生命周期字段、复用普通 kind，保留 Swap 关联和双源失败隔离。页码原型补证 R32，实际接线按 R27 与恢复问题一起推进。定向两组 89 项通过，仅个人记录更新，当前 PR 仍需修改。

### 增量 review 处置（2026-12-17）

以 `bd17867861..f22d1ae16e` 的 19 个提交为范围，对 R01–R33 逐项保留用户影响、工程量、取舍和搁置代价。提交 [a04c17f3db](https://github.com/gmx-io/gmx-interface/commit/a04c17f3db) 补成交首批刷新、定向重试、部分结果告知、签名恢复、固定活仓快照及图表坏行隔离，并简化固定批合并和无消费者代码。稀疏筛选按 Action 跳过无关来源，自动续查总量限额因继续行为回归留待后续验证。交付目录 111 项定向回归通过，类型、lint、Lingui 与生产只读 anchor 校验通过。全量 CI 和浏览器不计入本轮证据。详见[问题记录](../pr-3468-review-findings.md#增量问题实施决策)。

2026-12-17 后续决定：按 Kenny 要求，Solana Trades 移除部分历史提示、加载错误提示和手动 Retry，使用 EVM 的普通空态文案。已有成交继续展示，活仓索引查询失败时允许有限的后台重试。见 [#3468 交付提交](https://github.com/gmx-io/gmx-interface/commit/4717e758b6)。

2026-12-17 分页取舍已写入 [TRD-89 验收条件的 Solana Exceptions](https://linear.app/gmx-io/issue/TRD-89/support-solana-trades-in-gmx)。本地预览尝试显示首尾按钮，点击尾页只跳到当时已加载的第 3 页，仍有更早记录可按游标读取。Kenny 确认撤销该预览改动，Solana Trades 保留上一页、已加载页码和下一页。

2026-12-17 QA 集成同步：将 [#3468](https://github.com/gmx-io/gmx-interface/pull/3468) 从 `41b89d8144` 后到 `4717e758b6` 的 8 个业务提交按原顺序签名转入 [QA #3469](https://github.com/gmx-io/gmx-interface/pull/3469)，远端新 head 为 `e3229eaedd`。逐提交补丁一致，目标目录 111 项定向测试、App 类型检查、改动文件 ESLint 和 Lingui 编译通过。已更新 QA PR 来源版本、Trades 范围和验收清单。浏览器验收以该 QA 版本的预览为准。


## Cycle 2 / Cycle 3 现状复核（2026-12-17）

当前 #3468 已含 ADL、Action 筛选和仓位生命周期查询，仍请求修改，Audit 失败且与 release 冲突。TRD-397 接手订单活动、完整 CSV 与历史 GT VIP 折扣，当前验收重点是已执行记录覆盖及金额对账。 [两周期现状与证据](../solana-cycles-2-3-2026-12-17.md)


## Divhead 要求同步 release 的只读核对（2026-12-22）

Kenny 转述群消息“For #3468 - please sync it with release and then will ready to merge @kenny_7100”。含义是先同步最新release后进入可合并阶段，不等于已执行GitHub Approve或授权Agent合并。实时PR仍Open/Ready，head `2f9d977bc9`，当前head实质CI均成功；GitHub仍保留Divhead 12/15 CHANGES_REQUESTED，12/21后续是COMMENTED，明确只剩有行时Retry且不重开TRD-397延期；当前GitHub评论/review接口未见这句群消息。fetch后release为 `587fcf916e6db280ba6c95071189cc6cc974c451`，相对当前PR有117个独有commit；只读merge-tree发现TradeHistory.tsx与TradeHistoryRow.tsx两处内容冲突，未进入真实merge或改业务现场。需按语义保留后页失败时已有行/页码/Retry和release新增行为，再定向验证；此前旧release无冲突不适用于本次。此轮用户仅要求查看，未擅自同步、推送或合并PR。


## 同步最新 release 与冲突解决（2026-12-22）

按 Kenny 实施指令，目标从只读核对时的release `587fcf916e` 刷新为 `278781bf06ce70d339f9d331b13ed1a21f5f643f`。原开发线签名merge `beccafee745ac701e41b6bf0a5364bfad4f36b6f`，交付线签名merge `ab166c7bc63451deea9ddc47d7bf60f5523ef533`，保留所有原提交拆分/顺序/合并关系；交付在release之外30条commit均验签G。不强推、不重新建PR、不合并上游PR。

冲突背景：release已合入Qwinn的[#3488/TRD-402](https://github.com/gmx-io/gmx-interface/pull/3488)，修正手机及德俄长Action名称与Market列重叠。核对Linear正文、三个实现commit及Tim批准的最终版本，以最终268px（不是需求旧笔记240px）为准。TradeHistory保留Solana executedOnly/effectiveActionFilter/setSolanaActionFilter，套用268px Action和自适应Size；TradeHistoryRow保留异步transactionHash可用后才显示、按networkId生成Solscan链接，合入min-w-0、失败Action省略号与链接shrink-0；自动合并的SCSS保持release的1308px表宽/268px/auto。原有行Retry、当前页/Last已加载边界/提前4页预取、生命周期与TRD-397延期未变。

原开发线有两份未提交文档（FESOL-56/TRD-89），操作前后SHA-256逐字节一致，未暂存/提交。开发线额外10处locale冲突是不同消息的末尾追加，保留两侧消息；编译通过。两份旧测试mock仍指Subsquid，按release的Envio入口更新（delivery早已相同），重跑通过，未把mock失败当产品缺陷。两边immutable install更新现有依赖至Vite6.4.6，包含各自SDK构建；产品改动路径源码一致，locale顺序和个人package/Vite测试范围有既有差异，故delivery独立执行。

验证：development实际23文件289项通过（本地测试project选择产生部分重复执行，按实际报告保留，不称289个独立场景），App/Landing类型、冲突source lint/格式、翻译编译/diff通过；delivery实际14文件180项通过，覆盖真实TradeHistory有行失败Retry、分页/预取、生命周期、行金额、EVM history、共用分页控件与图表trade读取。冲突source lint/格式、翻译编译/diff通过。新build/浏览器/实资及新CI不能复用旧部署验收，发布前留待核对。最终PR head/推送/类型结果见后续收尾。


收尾：delivery App/Landing类型均通过，最新release仍278781bf06；同一#3468更新为ab166c7bc6，PR正文记录同步来源、冲突决定和目标验证，保持原非Draft状态、不请求reviewer或发布评论。CI/Pages随push重启，未称已通过。QA #3469未在本轮授权范围主动再同步此merge，后续QA基线另核对。
