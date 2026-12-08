# ECO-63 — GT buyback API

## 与原生 Solana 卖出的边界核验（2026-12-08）

角色：只读依赖调查，非实现/完整 review。[需求](https://linear.app/gmx-io/issue/ECO-63) 当前 In Review，assignee `hubert-de-lalye@proton.me`；正文 Owner 与 assignee 分开看。

[gmx-api #390](https://github.com/gmx-io/gmx-api/pull/390) OPEN、非 Draft、MERGEABLE、REVIEW_REQUIRED，head `edc94c0202ddcf49dedb3ec3be335ffe158e8231`，两项测试成功。它服务 EVM 用户签 EIP-712 后的 Solana 代理 GT 回购，不是 [TRD-310](TRD-310.md) 原生 Solana 钱包 prepare/submit 的已交付实现。

[#405](https://github.com/gmx-io/gmx-api/pull/405) 已合入 ECO-63 开发分支，不能按 merged 字段称已进入 main/部署。未做业务完整 review、运行时签名或回购验收；本轮与 [TRD-113](TRD-113.md#refining-后现状与实施边界2026-12-08) 的依赖调查共用证据。

