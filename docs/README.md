# 协作资料索引

后续 Agent 先阅读根目录 [AGENTS.md](../AGENTS.md)，再根据当前任务查阅以下资料。文档是查阅入口，易变状态仍需对照实际代码、配置及上游确认。

日常开发先读[开发、知识回流与 PR 交付](linear-development-workflow.md)：按任务节点主动同步、选择性回流、从最新 release 整理业务 PR。普通需求只记录必要结果；严格证据工具按需使用。

全栈开发与 Solana 专项验收从[Agent 任务启动卡](agent-task-start.md)选择所需命令、目标目录和验证层次，再进入专题文档。

遇到测试或验收失败时，先按[Agent 失败诊断](agent-failure-diagnosis.md)定位参数、依赖、网络、身份、断言、清理或外部资源问题，再进入对应专题排查。

| 文档 | 适用场景 |
| --- | --- |
| [每日会任务进度：Frontend Task Organization](https://linear.app/gmx-io/document/frontend-task-organization-8b65bab92d15) | Solana 前端每日讨论的原始跟踪文档，含 Cycle 2 待办、交付主表、当前 PR、提前讨论及 GMTrade；沿用英文正文，中文核验记录见 [FESOL-109](issues/FESOL-109.md)，不要以历史周期对照或盘点替代 |
| [GMX 前端安全筛选与案例校准](gmx-frontend-security-triage.md) | 安全检查前筛选真实影响、排除低价值告警；区分公开规则、修复与正式接纳证据，保留私下报告边界；已还原 11 个编号关联修复，正式赏金接纳/支付样本尚待补齐 |
| [Agent 本地运行版本矩阵](agent-runtime-matrix.md) | 区分仓库版本声明、Agent 工具前置和本机观察；解释 Node 20/22 及 API patch 差异，记录本机 22.17.0/22.22.0 离线测试、真实 Chrome 页面冒烟实测与产物收据边界，指导独立 checkout 的版本核对 |
| [Agent 本地环境与依赖清单](agent-environment.md) | 支持实际前端/API 目标目录、关键依赖逐项问题、SDK 消费来源、SDK 产物/API 路由和本地数据库前置检查；兼容原本机清单，不将所选前置 ready 当业务就绪 |
| [Agent 基础设施当前阶段与接手结论](agent-acceptance-infrastructure.md#当前阶段与接手结论2026-10-27) | 2026-10-27 能力与验证摘要、真实环境及业务验收边界；开发与局部验收已可用，建议下一阶段用真实需求检验，避免继续无目标扩展工具 |
| [GMTrade 当前线上服务地址](gmtrade-live-services.md) | 当前正式 Web 后端 HTTP/WS、keeper GraphQL、SQD、RPC 与发布配置；线上行为/真实数据验收优先查阅 |
| [GMTrade EUR 长期 pending 调查](gmtrade-eur-pending-investigation.md) | 2026-11-16：关联市价加仓单未收尾、桌面整行禁用与小屏卡片差异；含链上/Keeper 证据与处理边界 |
| [GMTrade Crypto GLV 波动与延迟套利调查](gmtrade-glv-latency-investigation-2026-12-07.md) | 2026-12-07：GLV 估值损失、23 个秒级短线地址、报告时序与价差收窄；全站 60,969 条永续事件约 86.2 万美元结算损耗、六池约 40.7 万补入及销毁 GM，区分资金桥、LP NAV 与最终攻击归因 |
| [GMTrade 四页完整功能与依赖](../gmtrade-pages-dependency-audit.md) | 根目录完整六列表：Stake、GT My/Global/Buyback、Stats、Referrals 共 72 个功能/依赖分组；含当前启用分支、源码证据、线上只读核验和推进条件 |
| [GMX 当前线上服务地址](gmx-live-services.md) | 从真实线上页面请求核实各链 API、价格 keeper/fallback、SQD、Goldsky、RPC 与其他依赖，区分线上调用和发布脚本配置 |
| [Solana gmx-api 进度与联调协调](../solana-api-coordination.md)（[英文版](../solana-api-coordination.en.md)） | 待发送给负责人的沟通草稿：真实交易数据、联调节点、外部依赖及 FESOL-87 独立切片价值确认 |
| [Solana 交易链路依赖审计](solana-trading-dependencies.md) | 交易需求的开发集成、PR 堆叠、API rollout、真实验收依赖及协调顺序；含 #3337 前轮修复及独立重构的逐提交归因、规范遗漏、减少返工的开发判断与测试证据边界（2026-12-01） |
| [#3337 增量维护性审查](pr-3337-maintainability-review.md) | Divhead 基线后的交易增量、批量签名与恢复契约、实现精简方案及隔离验证 |
| [Issue 知识入口](issues/README.md) | 每个经手 issue 的工作、问题、处理与依据；开发、调研和 review 使用同一固定入口，与本机任务状态及通用经验互相链接 |
| [开发、知识回流与 PR 交付](linear-development-workflow.md) | 当前日常路径、主动上游/Linear 更新、基础设施选择性回流、最新 release 的纯业务交付及 PR 后开发验证→交付流程 |
| [Agent 分工与成果接收](agent-collaboration.md) | [近期协作复盘与目标（2026-12-18）](agent-collaboration.md#近期协作复盘与执行目标2026-12-18)； Unification UI 代码交接、正式 PR/Tester 区分、前端接续与 cycle refining；[Telegram 接入方案（已认可、暂不实施）](agent-collaboration.md#telegram-工作协作接入方案)；按需 Agent 分工、公共基础写入、资源隔离和最终整合验证 |
| [可选的严格交付证据](agent-delivery-evidence.md) | 复杂资金/交易或明确需要移交时使用；保留已有身份、结果与来源绑定接口和历史验收 |
| [Linear 需求查阅与复盘](linear-requirements.md) | FESOL 实时查询、全量快照、项目筛选和进度差异工具的配置、命令与验收记录 |
| [需求推荐与就绪核验](solana-next-task.md) | 综合 Linear、GitHub PR、最新上游代码和实际前置，推荐下一条迁移需求 |
| [Unification Cycle 4 排期建议（2026-12-21）](solana-cycle-4-candidates-2026-12-21.md) | 全项目111项扫描；网络费新增首选、Earn条件实施、GT/API配对结转及Claims/Trades前置 |
| [Solana Unification Cycle 2 与 Cycle 3 现状（2026-12-17）](solana-cycles-2-3-2026-12-17.md) | 逐条核对结转、当前排期、前端与 API PR、组合 QA 及 beta 边界 |
| [Cycle 3 调整后的散落需求核查（2026-12-08）](solana-cycle-3-scope-audit-2026-12-08.md) | 11条已入Cycle 3、7条无cycle；核查DES-65、协议延迟撤改、Envio迁移、索引恢复及计划内本地化/发布安排 |
| [Solana Cycle 3 候选建议（2026-12-08）](solana-cycle-3-candidates-2026-12-08.md) | 269已排入；新增实施首选Referrals，GT共享读取/309配套，Trades候选与Earn后置；核对PR、API缺口和当前收尾容量 |
| [Solana 团队后续 refining 建议（2026-12-01）](solana-refining-priorities-2026-12-01.md) | 全项目89项复核；首轮269/89/151、210能力调查，区分数据契约、正式UI承接和当前交付队列；按同EVM路径允许SQD后的新排序 |
| [Solana 实施候选（2026-11-27）](solana-readiness-2026-11-27.md) | 全项目扫描，区分可开工与完整交付；Kenny首选158、既有负责人队列及正式数据缺口，更新Net Rate/Pools状态 |
| [Pools 可实施范围与前置依赖（2026-11-30）](solana-pools-scope-2026-11-30.md) | 两表覆盖列表、GM/GLV详情与存取；钱包＋质押总持仓可推进，正式APY/表现/历史图/GM收益分项等待数据 |
| [Unification 前端 refining 优先级（2026-11-24）](solana-refining-priorities-2026-11-24.md) | 首轮12项排序及证据、排除旧SQD/后端后的修正、四条已深挖需求的阶段结论/下次讨论入口；后续跟踪/重评从[固定入口](solana-next-task.md#unification-持续跟踪与重复评估)接续 |
| [Solana 迁移实际进度评估](solana-progress.md) | 跨仓库取证、去重与工作量估算，输出两个进度口径及中英文简述 |
| [Agent 验收基础设施当前入口](agent-acceptance-infrastructure.md) | 当前能力、限制、执行授权和 A03 资源协调门槛；旧章节保留导航，按日期的调研与验收正文另见历史归档 |
| [Agent 验收基础设施历史调研与实施记录](agent-acceptance-infrastructure-history.md) | 追溯 A01–A17 原调研、候选决策和真实验收证据；旧待授权描述仅属于原时点，不作为当前操作规则 |
| [Solana 集成 Agent 友好度推进路线](solana-agent-friendliness-roadmap.md) | Solana 集成专项的 Agent 开发、测试、验收和交付改进优先级；包含当前实施状态和备注，历史验收按需进入独立记录，不代表整个项目的通用路线 |
| [Solana 集成 Agent 友好度历史实施记录](solana-agent-friendliness-history.md) | 按需追溯路线表的历史验收、命令、结果与本机证据位置；不是日常启动入口或实时环境就绪证明 |
| [Agent 需求验收映射](agent-acceptance-workflow.md) | A07：先映射需求条件，涉及现有行为/真实数据时先核对线上基线，再选择预检与验证；工作表模板、状态汇总规则及 FESOL-55 实例；Markdown 工作表一致性检查及可选逐条件 JSON 映射，拒绝错误汇总与无效证据引用 |
| [真实 SDK/WASM 与基础数值向量](solana-sdk-vectors.md) | A11：离线执行真实固定 WASM，以独立 Python 参考值核对基础定点运算；不证明复杂业务数学或链上兼容 |
| [SDK 构建产物准备与过期检查](sdk-artifacts.md) | 根类型检查前只读 verify；显式隔离 prebuild/编译，成功后替换忽略的产物，保留来源收据与日志；独立交付目录完整测试前归档旧产物，避免误收集编译后的测试 |
| [前端源码离线测试](frontend-offline-tests.md) | 精确运行当前或独立 checkout 的 src/landing 原有单测，支持按真实依赖图从前端/SDK 源码或显式 Git 基线的变更范围选择前端关联测试，可只发现清单后决定执行范围；复用 Vite/happy-dom 初始化，隔离本机环境并阻止意外联网，运行器独立核对网络事件及执行前后工具指纹；单 suite 可进行源码断点调试，不启动应用服务或浏览器 |
| [全栈测试范围规划与执行](agent-test-plan.md) | 前端/SDK/API 各自 Git 基线或显式源码发现，API profile 明确选择离线/隔离数据库；保留混合变更与未分配项，按计划执行并汇总原生失败；兼容原两侧模式，汇总不作为单侧交付证据 |
| [SDK 源码离线回归](sdk-offline-tests.md) | 复用 SDK 原 Vitest 配置与目标目录测试运行器，支持独立交付 checkout 和锁文件身份，默认运行 BigInt、数值及费用原有测试；支持精确选文件、按源码依赖图或目标 Git 基线变更范围自动选择后离线执行，也可只发现清单再选择执行环境；支持环境隔离、阻止意外联网及执行前后工具指纹复核；单 suite 可启用 loopback 源码断点调试，共享进程组工具核实取消与清理，不需要 SDK 构建 |
| [Solana 统计索引只读预检](solana-index-preflight.md) | A16：核实实际 volume 索引的 GraphQL 契约、高度和最新事件年龄；不推断处理延迟或历史完整性 |
| [Solana 本地只读浏览器冒烟](solana-browser-smoke.md) | A09：`solana:browser-check` 一条命令完成预检、独立 Vite、真实 Chrome、独立报告和停服；支持独立功能 checkout 的目标 Vite 与源码/资源身份，复用网络选择/刷新持久化原有用例，保留手动运行和导航排障入口 |
| [Agent 本地 PR 预览定位](agent-preview.md) | A09/A14：复用 CI 解析器，从实时 PR head 定位成功部署的不可变 URL；不打开页面或执行 UI 测试 |
| [Agent 验收证据包](agent-evidence.md) | 按需交付归档、包外摘要、报告/工作表/显式附件；含前端/SDK/API 离线结果与真实浏览器结果的材料选择、诊断附件和接收复核，不替代业务验收或自动上传 |
| [Agent 统一只读预检](agent-preflight.md) | 按任务选择 RPC/keeper/样例 API/可选钱包检查，统一状态、退出码和本地版本证据；不自动启动服务；支持历史报告源码指纹离线比较 |
| [Solana SDK 与程序版本证据预检](solana-runtime-preflight.md) | A14：核对本地 SDK/WASM 完整性，记录 Mainnet 程序部署 slot、权限和完整程序区指纹；不构建或判断业务兼容 |
| [Solana Mainnet 交易回执证据](solana-transaction-evidence.md) | A12：显式签名查询 finalized 状态与完整回执，核对身份/结果并绑定源码与摘要；不推断 keeper 订单执行 |
| [Solana ALT 资源预检](solana-alt-preflight.md) | A05：现有 Mainnet 地址查找表的批量读取、生命周期、authority、完整地址与摘要；不创建或修改表 |
| [本地 Solana RPC 代理](../tools/solana-rpc-proxy/README.md) | 独立 Agent 只读/模拟代理、配置与业务 RPC 分离、key/Origin 转发、方法限制及验证边界 |
| [keeper 只读预检](keeper-preflight.md) | 真实价格、图表与 keeper 前置核验；旧本地开关覆盖仅作历史，当前采用上游实现 |
| [本地 Agent 验收钱包](agent-wallet.md) | 本地 Solana CLI 优先排查链上问题的约定、网络与账户核对、Origin 代理边界；A05 Node 钱包配置、固定 EVM/Solana 地址、Mainnet SOL 及代币账户盘点 |
| [Agent Solana 全栈联调工具](solana-dev-workspace.md) | my-mac 远端副本、工具链与浏览器端口转发；双 checkout 启动前只读 doctor、个人开发专用 API 代理路径、API/Vite/RPC 工作区管理、一条命令运行 Chrome/可选断点验收并停服、显式 API inspector、目标身份诊断、浏览器 trace 关联及未评审样例结构回归；不新增业务消费、不随业务 PR 交付 |
| [本地 Solana API 样例验收服务](solana-api-local.md) | A08 当前操作入口：按任务定位样例 HTTP、持续服务、源码断点、关联测试发现、离线回归、路由准备、API 类型与隔离 PostgreSQL 测试；保留独立 checkout、网络/源码身份及清理要求，历史执行结果另见归档 |
| [本地 Solana API 基础设施历史验收记录](solana-api-local-history.md) | 追溯 API 工具历次实际执行、失败演练及本机产物；保留原日期与证明边界，不作为当前环境就绪证明 |
| [Solana 迁移参考仓库](solana-reference-repositories.md) | 查找仓库用途、协议与 SDK 资料、ADR-0015 分支、版本注意事项和 remote 规则 |
| [旧 Solana 后端参考说明](gmtrade-web-backend-reference.md) | 旧后端源码快照的数据流、接口和缺失依赖；当前线上地址另见独立服务文档 |
| [文档维护约定](documentation-maintenance.md) | 主动沉淀协作知识，把环境排障经验提升为执行前置，维护索引及接手资料；`agent:docs-check` 显式检查本地文档路径/锚点并输出行号诊断 |
| [GMX PR 融合自检](../.agents/skills/gmx-pr-self-review/SKILL.md) | PR 完整自检和修复后复审：融合 gmx-kits、团队规范、项目品味与历史经验，核查消费者、有效证据及人工 review 就绪程度 |
| [编码与自审规范](coding-and-self-review.md) | 执行前核对检查范围、SDK 产物及构建内存；按任务查阅 frontend@gmx-kits，执行编码、自审和跨仓库核验 |
| [TRD-116 持续Review问题清单](trd-116-review-findings.md) | TRD-116/#3407多轮review问题的统一积累、去重与最终修复记录，排除#3337归属部分 |
| [Review 经验与开发判断](review-lessons.md) | 当前持续学习入口：按组件检索七组经验，接入开发/恢复、自审、review 修复与主动增量维护 |
| [Solana review 经验深挖与方案依据](review-learning-investigation-2026-11-15.md) | 2026-11-15 四人 PR 讨论、实际修复与源码观察的历史证据链及 Linear 可见性边界；当前执行流程见 review 经验入口 |
| [自动化工具沉淀约定](automation-tools.md) | `yarn test:agent-tools` 统一离线回归；识别重复任务，复用和实现脚本、检查器等工具，记录验证结果和使用入口 |

## 项目 skill

项目 skill 提供按需执行入口，详细规则、证据和限制仍以主题文档为来源。可直接用名称调用，也可由 Agent 按请求匹配；仅说 `push` 不触发交付流程。

| Skill | 适用场景 | 详细资料 |
| --- | --- | --- |
| [gmx-linear-requirements](../.agents/skills/gmx-linear-requirements/SKILL.md) | 查询 TRD（兼容历史 FESOL）、同步快照、复盘迁移进度，核对 GMTrade 标签 | [工具说明](linear-requirements.md) |
| [gmx-solana-next-task](../.agents/skills/gmx-solana-next-task/SKILL.md) | 核验需求、PR 和代码，比较并推荐下一条迁移需求 | [推荐流程](solana-next-task.md) |
| [gmx-solana-progress](../.agents/skills/gmx-solana-progress/SKILL.md) | 核验跨仓库实际成果，估算需求范围及完整迁移进度，输出中英文简述 | [评估方法](solana-progress.md) |
| [gmx-solana-task-delivery](../.agents/skills/gmx-solana-task-delivery/SKILL.md) | 按授权阶段开发需求、隔离交付改动、创建及审查 Draft PR | [交付流程](linear-development-workflow.md) |

Skill 放在仓库 `.agents/skills/` 中，属于个人开发基础，不进入业务 PR。首次真实交付后补充流程验收经验，不能把 skill 格式校验当成完整交付验收。若当前会话未显示新 skill，可在后续会话检查发现状态，必要时重新启动 Codex；入口文件仍可直接查阅。

新增主题文档时更新本表。优先查找并更新已有主题，避免为同一结论创建多份说明。
