# PROT-341 — Solana pending 请求撤销与更新延迟

2026-12-08，角色：只读跨团队集成依赖调查，非协议实现负责人。[需求](https://linear.app/gmx-io/issue/PROT-341) In Progress/Orion，未归Unification，在协议团队自己的cycle。完整正文、refinement log、关系和全部评论（空）已读；仅related PROT-340，未见与前端集成需求的关系。编号及delay/pending requests交叉检索未识别明确对应PR，不证明没有未发布实现。

当RequestChangeDelay非零，LimitSwap/LimitIncrease/LimitDecrease/StopLossDecrease撤改需请求→固定生效时间→完成；owner不能撤回/替换pending请求，keeper可执行原单，完成方/时点与费用有明确规则。其他pending市价/存取/Shift/GLV请求到期前不能由owner取消；空position关闭及builder fee checkpoint同受相应保护。delay=0保持旧客户端行为，不能按需求状态认定生产已启用。

可能影响TRD-72/83/84和116的SDK指令、按钮可用性、状态追踪、执行费和未知恢复。需确认SDK/IDL、部署/启用时点和前端承接归属，不直接代改现有PR或新建issue。具体范围与其他散落事项见[核查报告](../solana-cycle-3-scope-audit-2026-12-08.md)。本轮未审协议diff/链上部署、未测试或写入外部系统。
