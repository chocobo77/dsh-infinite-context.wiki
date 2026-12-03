# Folding & Compaction

## 触发与节奏（自学习）

- 折叠时机与幅度由对实际周期的观察驱动：两次折叠间余量、缓存命中起伏、摘要回读频率都参与。生产中触发系数从 1.05 学到 2.50（增长快就拉开间隔），节奏本身在 16 分钟–3.4 小时间自适应。
- **钉扎规则**：配置里写了 `compress_trigger_ratio` 或 `compress_target_ratio` 任意一行即视为人工接管节奏，自学习停用（单独 `fold_learning: true` 解不开钉扎，钉扎优先）。自 0.9.35 起出厂配置两行都不写——默认安装的节奏就是自学习的；此前 0.9.34 说明里"90s 超时钉值"归因有误，真实链路见 [[Troubleshooting]]。
- k-servo（节奏回中）：无缓存效用证据时恢复分支向中性值回中，不得越过 1.0 硬推触发锚点。
- 模型连续调工具时推迟折叠，回合边界才动手；模型正在生成时**绝不**打断。

## 折叠深度：AI 拥有

深度完全由两个判断取强者连续选线：接缝质量（回合结束/里程碑，intent timing ≥ `fold_seam_min_timing` 默认 0.7 即干净接缝）× 内容可弃度。选线从保守 55% 锚点一路到结构底（保留尾 + 摘要 + 钉扎头），中间没有人工地板（`fold_seam_floor: 0` 默认）。每次折叠记录落点偏差、下次补偿；被频繁回读的摘要会自动收窄下一轮深度。

## 折叠管线（保真不靠模型自觉）

1. 原文先完整存档，摘要头部带取回编号（`fl_…`/`tr_…`），`memory_expand` 分页/关键词读回；用户贴的截图、文件同样登记引用。
2. 摘要落地后机械核对：折叠区内的文件路径、存档编号、报错原文，摘要漏掉的原样补挂为"折叠证据"。对照回放：带核对缺失 1.1%，不带核对的降级摘要缺失 71.2%。
3. 空摘要不算成功（0.9.35 起）：模型返回空/无内容时拒绝记账，走 extractive 兜底（含工具信号通道），绝不静默吞区。
4. 投机预折叠：按增长速度和摘要耗时提前在后台写好摘要，真折叠时零等待；与对话抢同一台本地服务器时自动让路。

## chunked 极限通道（0.9.35 起全面加界）

区域大到一次摘要调用装不下（超出摘要路线自身窗口）才分段摘要、按章节机械合并——合并绝不发明内容。该通道的边界：分段预算受路由窗口约束（80% 窗口 − 重放包络）、超大非文本块降级为占位符、整段受 wall-clock 预算、每次 merge 调用带 deadline 重试、段预算与全局帽用同一计算源（不再二次盲收缩）。兜底截断后仍超预算会显式告警（残差不再蒸发）。

## 思考守卫线（thinking guard）

守卫线是**物理适配线**：窗口 − 完成预留 − 边距，完成预留取该会话实际路由请求的 `maxTokens`（解析不到才退回全局值）。输入本身已越线时直接接管并强制折叠；流内输出累计越线时中止并带因重试。溢出的" Strikes" 记录带 48h TTL，且该路线出现一次干净完成的流即自动清除（自愈）。

## English

Fold tempo is self-learned (writing either `compress_*_ratio` pins it by hand; the shipped config stopped pinning in 0.9.35). Depth is AI-owned — seam quality × disposability pick the line continuously down to the structural floor. The pipeline archives first, mechanically re-attaches dropped anchors ("Folded Evidence"), and rejects empty summaries outright. The chunked extreme lane is fully bounded: route-window segment budgets, wall-clock budget, deadline-retried merges, one shared budget source. The thinking guard line is the physical fit line (window − completion reserve − margin) using the session's routed `maxTokens`; overflow strikes self-clear on one clean stream (48 h TTL).
