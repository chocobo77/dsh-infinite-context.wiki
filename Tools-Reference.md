# Tools Reference

12 个工具随插件注册，全部可被模型调用；边界行为是设计的一部分，不是缺陷。

| 工具 | 作用 | 行为边界 |
|---|---|---|
| `memory_search` | 语义检索全部历史记忆（含被逐轮注入排除的） | 结果标注 `(tier, 记录日期, score)`——日期自 0.9.35 起随结果给出，让模型自己权衡陈旧度；坏日期行渲染为 `undated`（0.9.35） |
| `memory_expand` | 读回折叠/存档原文 | 支持分页、关键词定位、附件清单；每页告知总长与下一页起点 |
| `memory_write` | 主动沉淀一条事实 | 单条 ≤2000 字符、每会话 20 条上限（持久计数，重启不可绕过）；到上限返回 STOP 文案。无会话上下文时计数走进程级独立桶（0.9.35，不再共享持久桶），桶随 KV 保留清扫 30 天回收 |
| `memory_status` | 记忆系统状态 + 用量 | JSON 输出含 `total`（仅活体）与 `superseded`（退休行）分列、`locality`、`summarizer`、7 天用量；字段见 [[Troubleshooting]] |
| `memory_forget` | 手动遗忘清扫 | 连续两次零产出即抛熔断（**按会话**计数，0.9.35）；清扫本身每次折叠后自动跑 |
| `memory_consolidate` | 合并近重复记忆 | 只看活体行 |
| `memory_maintain` | 记忆库体检（重复/冲突报告） | 退休行不参与比对（0.9.35） |
| `memory_index` | 浏览记忆索引 | 只列活体，每条带 id；退休行不再出现在索引 |
| `memory_ingest` | 手动把工具结果收进记忆 | 复用折叠通道的 sanitizer 上限 |
| `memory_model_probe` | 探测路由真实上下文窗口 | 结果被折叠规划直接采用 |
| `memory_force_compress` | 立即折叠 | 会话空闲时自动排队到下一步执行（retain-0 手动通道）；不抢正在生成的流 |
| `memory_reset` | 重置插件数据 | 需确认参数 |

## English

All 12 tools are registered with the plugin. Notable enforced boundaries: `memory_write` caps at 20/session with durable counters (process-private bucket for context-less writes since 0.9.35); `memory_forget` throws a per-session circuit breaker after two zero-drop sweeps; search results carry the memory's recorded date so the model weighs staleness itself; `memory_status` separates live `total` from `superseded` residue and surfaces locality/summarizer beliefs; `memory_force_compress` queues onto the next step when the session is idle instead of interrupting generation.
