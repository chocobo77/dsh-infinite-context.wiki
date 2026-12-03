# Memory System

## 存储与分层

- 记忆带 tier（short/mid/long）与 kind（user/feedback/project/reference/checkpoint），向量索引检索，默认内置轻量向量化（零第三方依赖；可自行安装 `@huggingface/transformers` 换更强嵌入）。
- 数据落在 DSH 数据目录 `storages` 下，升级插件不丢。
- 检查点链：每次折叠生成检查点记忆，**取代**上一份（supersede 链）。被取代的行立刻退出所有模型可见面（检索、索引、维护报告、状态计数），保留 30 天作审计后随遗忘清扫自动 GC——退休行不再只增不减（0.9.35）。

## 遗忘策略

按重要度×新鲜度打分选退，tier 分档半衰期。`memory_forget` 手动清扫连续两次零产出即熔断拒绝（0.9.35 起熔断**按会话**计数，不再跨会话误伤）。

## 注入通道（每轮自动带什么）

逐轮注入走 RAG：预算 2000 token、minScore 0.35、topK 2，配套收敛（全部 0.9.27 起）：

- **陈旧度阻尼**：得分按 `0.5^(ageDays/halfLife)` 衰减，short 档半衰期 `rag_staleness_half_life_days`（默认 14 天）、mid 取 2×、long 不衰减；0 关闭。
- **单条占比上限**：单条 ≤ 预算 40%，超长条目截断并附 `memory_expand` 取回指针。
- **检查点类记忆退出逐轮注入**：其内容已由任务状态块承载；跨会话旧检查点曾造成 11.7k 字符的开场注入事故。它们仍可被 `memory_search` 搜到、`memory_expand` 读回。
- **粘滞排除发生在 top-K 截断之前**（0.9.35）：上一轮注入过的记忆本周期不再重选，每 6 轮全量再锚定一次；此前排除项白占候选池，新鲜通道整轮空转。排除集扩池封顶 64。

## 任务状态块（task state）

每次折叠后从检查点提取「总目标 / 待办 / 下一步 / 关键约束」，在**下一次模型请求前**注入；内容未变的轮不重复灌，6 轮再锚定。块双帽：1200 码点 + **400 token**（CJK ≈1 token/码点，只设字符帽会让中文块烧掉约 3 倍预算）。

检查点章节定位是抗劫持的（0.9.35 重写）：摘要可能逐字引用旧检查点，被引文里的 `## Pending Jobs` 之类标题在真标题之前或之后都可能出现——取首个/末个标题都会被两侧劫持。裁决是结构化的：模板标题顺序固定，每个出现点按"穿过它的最长顺序一致 run"计分，围栏代码块内的出现点不参与，平局取较晚者。围栏配对容错：落单的开栏（截断的引文块）视为普通文本，不再吞掉其后全部真实章节；评分为 O(n²) DP，对病态引用堆叠有界。凭据在注入前统一脱敏。

## English

Memories carry tier × kind; fold checkpoints supersede their predecessor — retired rows leave every model-facing surface immediately and are GC'd after 30 days. Per-turn RAG injection: 2000-token budget, minScore 0.35, topK 2, staleness half-life damping (14 d short / 2× mid / never long), one memory ≤40% of budget with a clipped pointer, checkpoints excluded from per-turn injection, and sticky per-turn exclusions applied BEFORE the top-K cut (0.9.35) with a full re-anchor every 6 turns. The task-state block carries goal/pending/next/constraints with a dual cap (1200 code points + 400 tokens); its checkpoint-section locator is hijack-proof by construction: fenced occurrences are excluded, each candidate is scored by the longest order-consistent template run through it (bounded O(n²) DP), ties resolve to the later heading, and an unbalanced trailing fence opener is treated as text.
