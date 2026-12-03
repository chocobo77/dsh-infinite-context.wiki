# Troubleshooting

## `memory_status` 诊断面

JSON 输出逐项：

- `total` / `byTier` / `byKind`：**活体**记忆计数；`superseded` 单列退休审计行（30 天保留后自动 GC）。`total` 稳定增长而 `superseded` 很大属正常折叠周期残留（0.9.35 起）。
- `locality`：`{provider, treatedAs, baseURL, failureReason, fallbackEvidence}`——摘要路线的"本地/云端"**信念**。`treatedAs: 'cloud'` 而你的模型明明在 127.0.0.1 时，看 `failureReason`：它会点名证据链断在哪一环（目录项 / settings 命名空间 / profile / baseURL 字段）。
- `summarizer`：`{route, locality, emaMs, timeoutMs, retryMs}`——摘要路线的实测延迟 EMA 与据此定的超时/重试窗（4k token 参考尺度）。0.9.34 及以前"90s 钉死"的误诊根源就是这条信念链断裂，0.9.35 起完全自适应且断裂会**一次性显式告警**。
- `usage`：近 7 天折叠/注入用量统计。

## 常见告警与文案（都是设计）

| 现象 | 含义 | 处置 |
|---|---|---|
| `locality` 一次性 warn：某路线按 cloud 处理 | 该路线 settings/目录证据链断裂，本地判定回退 | 按 `failureReason` 修 profile 配置；修好后无需重启即自愈 |
| `memory_forget … circuit breaker` | 本会话连续两次清扫零产出，策略已达标 | 停手即可；清扫每次折叠后自动跑。熔断按会话计数（0.9.35），别的会话不受牵连 |
| `memory_write … STOP` | 该会话 20 条上限已到（持久计数） | 属防滥用设计；确实要更多是宿主侧决策 |
| 网关报 `missing field "budget_tokens"` | OpenAI 兼容 URL 后的 Anthropic 版式网关拒 `thinking` | 该路线后续摘要自动改请求"关思考"，折叠照常；根治在 `cordis.patch.yml` 该路线 `models[].compat.thinkingFormat`（或 `reasoningEfforts: false`），日志已给 |
| 配置启动报错点名某键 | 合法区间即生效区间（如 `fold_chunk_tokens` 2000–16000） | 按报错改回区间内；不存在静默降级 |
| 兜底截断后仍超预算的 warn（"check what is pinning the tail"） | 极限通道的残差预算仍被钉住（多半是钉扎大头：系统头/保留尾） | 检查该会话钉扎段体积；这不是折叠失败 |

## "装了但永不加载"

管理器移除/更新可能把插件从 profile 的 `dsh.profile.bundles` 挂载列表里带掉。判定：`cordis.yml` 里 `dsh.profile.bundles` 有没有它。修复一条命令：`dsh plugin --profile <profile> add <tgz-or-latest-url>`，然后重启 DSH。裸 `pnpm add` 装的不算。

## 复核插件自己的数字

数据都在 DSH 数据目录 `storages` 下：SQLite 账本逐次记录 `fold_cycle`（每次折叠的净节省、缓存 dip）、`folded_ranges`、`expand_restore`（读回事件）等；会话事件流为 `session.v4.jsonl.zstd`。装了插件就能用 `memory_status` 或直接查库复现 README 首屏那组数字的同款口径。折叠可逆性判定：每次折叠应有存档编号一一对齐——`memory_expand` 能按编号读回原文即证。

## English

`memory_status` is the primary diagnostic surface: `locality` names exactly which settings/profile link broke when a loopback model is misread as cloud (the real root behind the mis-diagnosed "90 s cap" of 0.9.34 — fixed and self-healing in 0.9.35), and `summarizer` shows the EMA-derived timeout/retry window. STOP/breaker texts are intentional per-session guards. Config errors are loud because schema range == effective range. If the plugin loads never, check the profile's `dsh.profile.bundles` list and reinstall via `dsh plugin add`. All headline numbers are re-verifiable from the plugin's own SQLite ledger under the DSH data directory's `storages`.
