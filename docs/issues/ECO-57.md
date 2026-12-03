# ECO-57 — 新Stats页面与Solana集成范围

2026-12-03，角色：只读跨项目调查，非实现负责人。[需求](https://linear.app/gmx-io/issue/ECO-57)属于Analytics Migration: Frontend，B/In Progress；完整正文与关系已读取。前端[#3396](https://github.com/gmx-io/gmx-interface/pull/3396)已合入release，当前release为`891cc0d0bd`。

PR与release路由表明新Stats替换原`/stats`、使用真实Stats API、总量包括EVM与Solana；Solana模式仍保留EVM-only提示，菜单没有开放Stats，不能把跨链统计等同Solana专属页面已交付。它属于其他项目的新成果，不把已取消FESOL-79标为完成或自行恢复范围。需求正文仍有未更新的早期“未push”说明，以实际PR/代码区分阶段。

PR检查含一项失败，其他多项成功，本轮未查失败日志归因、生产部署/数据及页面验收，也未修改业务或Linear。该合并使release比交易preview报告同步基线`8d7bff4ce8`多24条commit；交易最终组合需重核。范围与证据见[整体报告](../solana-progress-2026-12-03.md)。
