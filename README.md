# Global Intelligence

全球 AI、科技与金融情报知识库，由 ChatGPT 定时任务生产，由小满 Agent 通过 GitHub MCP 只读消费。

## 目标

- 保存每日全球 AI、科技与金融情报晚报。
- 保留新闻事件日期、发布时间、事实、数据、分析和原始来源。
- 支持按日期、主题和关键词检索历史新闻。
- 为小满 QQ Bot、Dashboard 和后续 RAG 提供统一知识源。

## Repository layout

```text
global-intelligence/
├── README.md
├── daily/YYYY/MM/YYYY-MM-DD.md
├── weekly/YYYY-Www.md
├── monthly/YYYY-MM.md
├── templates/daily.md
├── schemas/daily-news.schema.json
└── indexes/
    ├── latest.json
    ├── archive.json
    └── topics.json
```

## Daily report contract

- 时区：Asia/Shanghai
- 目标生成时间：每日 18:00
- 检索窗口：生成时点之前最近 24 小时
- 主题：人工智能、全球科技、金融与宏观经济
- 不包含独立的创业机会栏目
- 新闻数量：约 12–15 条；质量优先，不足时不凑数
- 每条新闻必须区分事实、报道、市场预期与分析
- 每条新闻尽可能提供事件日期、来源名称和可访问原文 URL
- 市场数据必须注明数据时间、交易状态和口径

## File naming

每日文件：

`daily/YYYY/MM/YYYY-MM-DD.md`

日期使用北京时间的报告日期。每个日期原则上只保留一份正式日报；修订时更新原文件并保留 Git 历史。

## Index contract

- `indexes/latest.json`：指向最新一份已完成并核验的日报。
- `indexes/archive.json`：按日期倒序列出已归档日报。
- `indexes/topics.json`：主题到日报及新闻条目的映射；没有可靠数据时保持空数组，不猜测。

索引只能在日报成功提交后更新。不得把生成成功当成上传成功。

## Xiaoman MCP access

小满初期只需要读取能力：

- 获取最新日报
- 按日期读取日报
- 搜索历史新闻
- 获取归档列表
- 按主题查询历史记录

建议 GitHub 访问凭证仅授予本仓库 Contents: Read-only。不要把 Token 放进仓库、日报或模型可见文本。

## Data quality

- 不编造新闻、数据、来源、链接或发布时间。
- 对未能核实的信息明确标注。
- 区分事件发生时间与媒体发布时间。
- 同一事件多来源报道合并，保留多个来源链接。
- 市场休市时使用最近交易日数据并明确标注。
- 无可靠内容时如实说明，不用旧新闻冒充新消息。
