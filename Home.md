# dsh-infinite-context

DSH 上下文治理插件：**压缩不等于删除**。旧对话折叠成结构化纪要，原文完整存档、随时取回；当前任务状态由插件主动放到模型眼前。一台本地小模型带插件连续工作 31 小时、吞吐 1.04 亿 token、自动折叠 19 次——19 份存档、19 份检查点，零丢失（数字全部来自插件自己的 SQLite 账本，装上也用同一套复核）。

中文为主，各页附英文摘要。当前发布版见 [Releases](https://github.com/chocobo77/dsh-infinite-context/releases)（安装一行命令见下）。

## 页面索引

| 页面 | 内容 |
|---|---|
| [[Folding & Compaction]] | 折叠节奏、AI 定深、chunked 极限通道、摘要保真核对、思考守卫线 |
| [[Memory System]] | 记忆分层/遗忘/supersede 链、注入通道（陈旧度阻尼、预截断排除）、任务状态块 |
| [[Tools Reference]] | 12 个模型侧工具的参数与行为边界 |
| [[Configuration]] | 常用键、默认值、钉扎规则、合法区间 |
| [[Troubleshooting]] | memory_status 诊断面、常见告警的含义与处置 |

## 安装

```sh
dsh plugin --profile <profile> add https://github.com/chocobo77/dsh-infinite-context/releases/latest/download/dsh-infinite-context.tgz
```

需要 Node.js ≥ 22.19.0、DSH 0.2.x，装后**重启 DSH**。必须用 `dsh plugin add`——它同时登记 profile 的 `dsh.profile.bundles` 挂载列表；裸 `pnpm add` 会"装了但永不加载"。

## English

Context-governance plugin for DeepSeek Harness: folds old turns into audited summaries while archiving every original for readback, and pushes live task state in front of the model every turn. Production evidence: 31 h / 104 M tokens / 19 folds, zero loss, all numbers in the plugin's own SQLite ledger. Browse the pages above (Chinese-first, English summaries at the end of each page); install with the one-liner via `dsh plugin add` (a bare `pnpm add` skips the profile bundle registration and the plugin never loads).
