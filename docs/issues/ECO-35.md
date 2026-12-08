# ECO-35 — Solana GT 回购与 treasury 统计修复

2026-12-08，角色：只读集成相关工作调查，非统计实现或QA负责人。[需求](https://linear.app/gmx-io/issue/ECO-35) In Test，assignee `timgmxio@gmail.com`，正文Owner Tano；无项目，在Ecosystem自己的cycle。完整正文、关系及全部11条评论已读。

修复公共stats API的Solana GT实际buyback支出和扣除buyback后的treasury，区分各历史时期/Season2/GT与GMX；不是Earn用户级实际buyback收入接口。关联 [gmx-api #303](https://github.com/gmx-io/gmx-api/pull/303) 已于2026-12-03T14:45:34Z合并到release，head `bbeb80527151ee77d8aa54c57f6fe6c0502ffa8a`。本轮未审diff或查生产，12月8日评论仍在讨论AC部署前后观察材料，不凭merged判生产验收完成。

列为已有修复的统计收尾，不当作无人实施的新前端需求。其他相关队列与限制见[范围报告](../solana-cycle-3-scope-audit-2026-12-08.md)，未修改Linear或发送协作消息。
