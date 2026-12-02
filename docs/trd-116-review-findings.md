# TRD-116 持续 Review 问题清单

本文件是 TRD-116 / [PR #3407](https://github.com/gmx-io/gmx-interface/pull/3407) 后续多轮 review 的统一问题落点。用户于2026-12-02要求先积累问题，最终统一解决；当前阶段继续review、补证和去重，暂不实施这四项修复。完整任务历史与验证记录见[TRD-116](issues/TRD-116.md)。

## 范围与维护方式

- 当前范围为TRD-116增量，排除属于#3337的实现；范围外依赖只记录影响及来源，不混入本任务缺陷。
- 后续发现继续追加到本文件，使用递增的稳定编号`R005`、`R006`等；同一根因补充原条目及新版本证据，不重复编号。编号在修复、撤回或重建分支后保留。
- 区分已证实缺陷、明确规范问题、证据缺口及可选建议。状态可用待统一处理、待补证、已修复待复审、已闭合、已撤回；改变判断时保留原因与对应版本。
- 统一修复时按条记录开发/交付commit、实际验证与复审结论；不能仅凭代码已改或其他测试通过标记闭合。每轮review在轮次记录追加实际head/base和新增/更新编号。
- 本文件维护问题正文及后续处理状态；issue记录保留阶段结论与验证历史，通过链接接续，避免两处同步维护同一问题。

## 问题总览

| 编号 | 问题 | 级别 | 类别 | 状态 |
| --- | --- | --- | --- | --- |
| [R001](#r001) | GLV账户源失败后已知持仓消失 | P2 | 已证实业务缺陷 | 待统一处理 |
| [R002](#r002) | Solana零cap被composition解释为零容量 | P2 | 已证实的合法配置边界错误 | 待统一处理 |
| [R003](#r003) | GLV与Market解码仍有内联ABI布局数字 | P3 | 明确规范不符合 | 待统一处理 |
| [R004](#r004) | slot tracker使用private methods | P3 | 明确规范不符合 | 待统一处理 |

## 首轮来源与证据边界

发现日期：2026-12-02。审查PR head `b55e15ba108161e1a31ca815e5c66ea77a7e0305`，排除的前置#3337 head `58669046a411351e06c2c25af3d25a6490408553`。开发v3 head `53a1fab593af8db7b1c59e4eb5c9875186677d42`，与PR完整tree均为`65de68e0e7d588373d25667cee197e888d2a9fd2`。以下行号属于该版本，后续定位以模块/行为为准。

首轮既有定向测试20文件218项通过，但两项新反例在目标业务断言失败。完整经验应用账本、实际运行范围、日志及集成限制见[首轮复审](issues/TRD-116.md#当前-head-深度复审2026-12-02排除-3337)。临时探针已从业务目录移除；本机`/tmp`副本和日志可能被清理，不能作为唯一长期证据，下面保留可重建的失败序列及独立预期。

<a id="r001"></a>

## R001 — GLV账户源失败后已知持仓消失

**状态：待统一处理。级别：P2。类别：已证实业务缺陷。**

**P2，已证实：GLV账户源失败会移除已知持仓身份。** `useGmsolPoolData.ts:188`将GLV失败转为`glvs: []`；54/94行又以成功解码的glvs作为余额mint列表及progressive身份全集。健康GM保留，但两个GLV的正常行和UnavailablePoolHoldings后备行都失去输入。真实hook探针先加载wallet123/staked456 GLV，再仅令GLV账户源失败：GM wallet100保留、glvError明确，但GLV progressive项变undefined；经真实GmsolPoolsDataProvider/UnavailablePoolHoldings渲染，mint身份也不存在。页面仍有警告，不是静默显示零，但警告不能替代资产身份。最小修正：将已配置且已核验的mint身份/余额读取与估值账户可用性解耦；估值失败仍保留不可估值持仓，身份/余额未知时明确unknown、禁止交易，保留owner/floor隔离，不使用旧估值冒充新鲜。单个GLV账户解码失败当前还会使整个fetchGlvAccounts拒绝，两个GLV一起受影响。

失败序列：同一owner成功加载wallet123/staked456 GLV→仅GLV账户来源reject→GM余额仍为100且GLV error存在→GLV progressive项为undefined，真实GmsolPoolsDataProvider/UnavailablePoolHoldings渲染中没有该mint。来源读取被mock，hook、WASM及后备展示组件为真实实现；未向线上注入故障。

**关闭所需证据：** 覆盖同一owner健康加载→仅GLV账户源失败→恢复，断言GLV身份与可用的wallet/staked数量仍在降级展示；未知数量明确unknown，不能使用陈旧估值或放开交易。健康GM不被阻断；owner切换和slot floor保护继续有效。

<a id="r002"></a>

## R002 — Solana零cap被composition解释为零容量

**状态：待统一处理。级别：P2。类别：已证实的合法配置边界错误。**

**P2，合法配置边界已证实：composition误读Solana零cap。** `composeGlvs.ts:69`将原始maxValue/maxAmount直接放入共享GlvMarket；`useCompositionData.ts:94`调用EVM `getMaxUsdCapUsdInGmGlvMarket`取两cap的min，任一零即显示`TVL/$0`。固定协议`7fe4008292ff:programs/store/src/states/glv.rs`的validate_balance仅在对应cap>0时校验；零是该项不限制，getGlvMintable已正确实现这一点，composition未接续。探针修改真实fixture的首个constituent value-cap字节为0，经真实decoder和WASM compose，再走共享cap helper；amount cap为2,000,000 GM、独立$1价格时应为$2,000,000，实际0。两份原始fixture当前所有cap均正，未证实线上已出现零cap；这是合法协议配置下的显示错误，未证明错误签名或资金损失。最小修正是在Solana适配/容量owner统一此语义供composition消费，EVM保留原默认；两cap均零时明确表达不限制/协议上界，不伪造零容量。

失败序列：真实GLV fixture首个成员的value-cap字节置零，保留正amount cap→真实decoder/WASM compose→composition所用共享helper。amount cap为2,000,000 GM、独立$1价格，应得$2,000,000上限，实际0。固定协议依据：[GlvMarketConfig::validate_balance](https://github.com/gmsol-labs/gmx-solana/blob/7fe4008292ffc09061f3a733ad9b5cd2e6235fa8/programs/store/src/states/glv.rs#L629)。当前两份原始fixture所有cap均正，因此只确认合法配置边界，未确认当前线上触发。

**关闭所需证据：** 对amount cap/value cap分别为零、均为零及均为正的合法配置验证composition最终TVL/CAP；与固定协议的零值语义一致，并与容量headline口径协调。保留EVM默认行为，不把当前未观察到的线上配置写成已触发故障。

<a id="r003"></a>

## R003 — GLV与Market解码仍有内联ABI布局数字

**状态：待统一处理。级别：P3。类别：明确规范不符合。**

**P3，明确规范尾项：ABI具名化尚未覆盖整条116增量。** 前轮stakingAccounts与report两文件修复有效，但`decodeGlv.ts:20–48`的store/mint/count、成员字段、rebalance offsets仍内联，`fetchPoolAccounts.ts:35`仍内联Market store的216/248边界。按当前ABI规范在所属decoder具名并关联固定版本即可，不要求通用框架，未发现这些offset当前计算错误。不能把两个文件完成扩大为整PR结构规范全部闭合。

**关闭所需证据：** 在所属decoder内具名实际使用的字段offset/长度，关联固定协议定义；核对字段顺序、宽度和版本。保持既有合法解码、身份校验及异常拒绝语义，复用独立字节布局测试，不用生产常量反向生成测试预期。

<a id="r004"></a>

## R004 — slot tracker使用private methods

**状态：待统一处理。级别：P3。类别：明确规范不符合。**

**P3，明确规范尾项：新slot owner使用private methods。** `PoolHoldingsSlotTracker.ts:22–46`的key/notify/getState/load/persist与现行code-guidelines的“No Private Methods”冲突；字段私有不属于此问题。最小调整方法可见性，保留订阅绑定和floor行为。此项没有证明余额保护失效，优先级低于前两条业务问题。

**关闭所需证据：** 按现行规范调整方法可见性，保留私有字段、订阅绑定及floor语义；定向复验旧结果迟到、持久化失败、owner/RPC隔离与重挂载，不能因结构调整削弱数据保护。

## 独立保留的既有事项

[多步prepare部分成功后的失败与重载恢复验证](issues/TRD-116.md#第三项验证缺口延期接续2026-12-02用户决定)仍按此前用户决定延期，是尚未确认实现缺陷的证据缺口。本次只迁入上述四个问题，不将它改称第五个已证实缺陷。#3337前置与release冲突/实际组合验证继续在issue交付记录维护。

## Review 轮次

| 轮次 | 日期 | 审查版本与范围 | 新增/更新 | 结果 |
| --- | --- | --- | --- | --- |
| 1 | 2026-12-02 | #3407 `b55e15ba10`，相对#3337 `58669046a4`的116增量 | 新增R001–R004 | 需修改；四项尚未修复 |

2026-12-02：按用户要求将四项问题迁入本持续清单，后续多轮review继续在此累积，最终统一处理。此次只整理文档，未重新review源码、执行新业务测试或实施修复。
