# Configuration

所有配置写在 profile 的 `cordis.yml`（插件配置节），每项在示例文件里都有注释。**合法区间即生效区间**：配错直接启动报错并点名键，不存在"能写但静默无效"的死区（0.9.35 原则）。

## 常用键

| 键 | 作用 | 默认 |
|---|---|---|
| `fold_learning` | 折叠节奏自学习。**写 `compress_trigger_ratio` 或 `compress_target_ratio` 任一行 = 手工钉扎，自学习停用**（`fold_learning: true` 解不开） | `true`；出厂配置自 0.9.35 起不写两个 ratio |
| `fold_seam_floor` | AI 定深线下限：`0` = 深度完全交给 AI（可到结构底）；正值人工压浅 | `0` |
| `fold_seam_min_timing` | 接缝门：intent timing 高于此值即干净接缝（两道节奏让路，turn-end 不丢） | `0.7` |
| `fold_chunk_tokens` | chunked 极限通道的分段目标大小；合法区间 **2000–16000**（1000–1999 死区已取消） | `2000` |
| `rag_token_budget` | 每轮 RAG 注入预算（token） | `2000` |
| `rag_min_score` | 注入相似度地板 | `0.35` |
| `rag_top_k` | 注入条数 | `2` |
| `rag_staleness_half_life_days` | 注入陈旧度半衰期（天）：short 按此衰减、mid 2×、long 不衰减；0 关闭 | `14` |
| `summarization_timeout_ms` | 单次摘要等待上限；`0` = 不限制 | 自动：本地 240s / 云端 90s 基线，随输入伸缩、随实测 EMA 学习；重试窗随路线自适应 |
| `task_state_enabled` | 每轮任务状态提醒 | `true` |
| `speculative_fold` | 后台提前准备折叠摘要 | `true` |
| `fold_evidence_check` | 折叠后锚点核对与补挂 | `true` |
| `fold_implicit_recall` | 折叠摘要语义比对，召回信号自动积累 | `true` |
| `sleep_consolidate` | Agent 空闲时整理记忆库 | `true` |
| `degenerate_retry` | 空产出 turn 自动补一步 | `true` |
| `tool_archive` | 超长工具结果先存档再占位 | `true` |
| `compaction_governance` | **已废弃（0.8.6 起 no-op）**：车道接管无条件；键仅为兼容占位 | `true` |

## 优先级与钉扎

你在配置里显式指定的值优先级最高，学习只在未指定处生效。唯一的全局例外是节奏钉扎：两个 `compress_*_ratio` 键任一存在就停用节奏自学习——要人工接管才写，要交还学习就把这两行删干净（注释掉即可，出厂配置正是注释状态）。

完整键清单与逐项注释见包内 `cordis.yml` 示例。

## English

Config lives in the profile's `cordis.yml`. Since 0.9.35 the schema range equals the effective range — an out-of-bounds value fails loudly at startup naming the key, no silently-ignored dead zones. Explicit values always outrank learning; the one meta-rule is tempo pinning: writing either `compress_*_ratio` stands fold-tempo learning down (deleting/commenting both lines hands it back — that's the shipped default since 0.9.35). `compaction_governance` has been a no-op since 0.8.6.
