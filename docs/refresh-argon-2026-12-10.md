# 2026-12-10 · Gemini 4 Argon：OpenCode Go 额度与直连 API 切换

本轮仅更新证据，不改变 2026-11-14 的发布快照、adopted 数值或图表。旧快照中的 Argon 行是历史促销口径，不应当作当前额度。

## OpenCode Go：月度共享额度

核对日期：2026-12-10。以下美元是**只用该模型时的月度用量上限**，不是应付费用，也不是每个模型可相加的独立额度。

| 套餐 | 月费（未计税） | 11 月历史用量 | 当前 Argon 月度用量 | 证据 |
| --- | ---: | ---: | ---: | --- |
| Go | $10 | $30 | $15 | OpenCode Console 直接列示 |
| Go Plus | $40 | $120 | $60 | OpenCode Console 直接列示 |
| Go Teams | $20/人 | $35/人 | $20/人（推导） | 官方规则：每模型的 Teams 月度用量比 Go 多 $5；不是从 Teams 仪表板读取 |

- [旧版 Go 文档](https://opencode.ai/v2/docs/console/go/)记录 11 月 30 日促销结束；旧快照中的折后缓存读/新输入/输出价是 $0.10/$2/$10 每百万 token。保留原始 11 月证据，不覆盖。
- [当前额度表](https://opencode.ai/console/go)仍将模型列为 Gemini 4 Argon。按 [Go 额度规则](https://opencode.ai/docs/console/go/#usage-limits)，付费模型共享额度，Teams 每人独立；5 小时、每周和每月限额分别为该月额度的 20%、50%、100%。切换模型会按各自的用量上限折算为同一额度所消耗的比例。
- [OpenCode 的 Go 模型元数据](https://models.opencode.ai/providers/opencode-go/)列出 Argon 的新输入/输出价 $4/$20。[按量目录](https://opencode.ai/docs/console/models/)列出缓存读/新输入/输出 $0.20/$4/$20。按量目录价不能单独证明 Go 的实际扣量；没有发送付费请求，也没有实测 Go 的缓存扣量。验证时应比较 [响应里的 `opencode.allowance`](https://opencode.ai/docs/console/api/inference#cost) 与各类 token 数，而不是直接把 `opencode.list_cost` 当成扣量。

### 条件估算（未采用）

沿用 11 月 OpenCode 行的标准负载：97% 缓存读、2.5% 新输入、0.5% 输出。**若 Go 按 $0.20/$4/$20 扣量**，混合价为 $0.394/百万 token；Go、Go Plus、Teams 分别约 38.1M、152.3M、50.8M token/月（Teams 按人）。前两档约为该快照促销期估值的四分之一；不是账户承诺、实测吞吐或多模型用量的总和。

## 直连 Gemini API：12 月 15 日由 Argon 路由至 Carbon

[Google 迁移指南](https://aistudio.google.com/docs/whats-new-gemini-4-carbon#migrate-from-gemini-4-argon)确认，自 2026-12-15 起，直连 Gemini API 的 `gemini-4-argon` 请求自动路由到 `gemini-4-carbon`，不需要改请求结构。标准、Batch、Flex 和 Priority 单价相同；复杂任务可能消耗更多思考 token，实际单任务成本和用时仍可能增加。

这份公告不证明 OpenCode Go、Google AI Pro 或 Antigravity 同步换模。不要据此重命名订阅行、迁移榜单分数或改写历史实测。同步采用值须另按 [BUILD.md](../BUILD.md) 再生数据及图表并通过 CI。
