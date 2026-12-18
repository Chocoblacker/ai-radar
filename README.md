# 📡 AI 雷达（ai-radar）

每日 AI + 科技经济雷达，由 Muse 自动整理。

每天北京时间 05:00 自动生成一份中文日报，覆盖过去 24 小时（昨天 05:00 至今天 05:00）：

- **AI 主线**（约 65%）：模型与产品、Agent 与工具、AI 与工作、芯片与算力、资本与人事、政策监管
- **科技 · 经济 · 金融**（约 35%）：科技巨头、半导体产业链、央行与宏观、美股及港股/A 股科技板块、加密资产、能源与大宗商品
- **地缘与政策影响**：只收明确影响科技 / 供应链 / 市场 / AI 监管的动态

每条新闻至少 2 个独立来源交叉验证；新闻用自己的话概括，引用原文不超过一句，必附原链接，不转载全文。

日报是地基，在此之上持续沉淀故事线、概念卡和预判，目标是看懂事情怎么演变，并尽量提前判断接下来会发生什么。

## 最新 7 天
- [2026-12-18（周五）](daily/2026/12/2026-12-18.md) —— Lutnick 公开 12.7 万颗 H200 许可、Bessent 划线 H200 上限；美光财报双超指引上限；NDAA 快轨第三次失败，英伟达涨 11.9%、纳指涨约 4.1%
- [2026-12-17（周四）](daily/2026/12/2026-12-17.md) —— 习特晚餐无协议、中方称特朗普愿多卖芯片；NDAA 程序表决 212–216 失败、MATCH 大概率搁置；芯片股领涨美股收红，Anthropic 谈 170 亿美元芯片融资
- [2026-12-16（周三）](daily/2026/12/2026-12-16.md) —— 甲骨文财报超预期但自由现金流 -244 亿美元；Anthropic 解禁日涨约 5%，英伟达暂停四款合规芯片对华发运；核心 PPI 超预期，美股尾盘转跌；G20《多拉尔宣言》谈 AI 护栏
- [2026-12-15（周二）](daily/2026/12/2026-12-15.md) —— Azure 一天两起故障（Storage 恢复、DNS 再倒）；DeepSeek 同名换芯、Gemini agent 免费开放；美股跌超 1% 芯片领跌，Anthropic 今日解禁；荷兰首相游说撤 MATCH Act
- [2026-12-14（周一）](daily/2026/12/2026-12-14.md) —— Azure Storage 多区域故障拖累 VM/SQL/Key Vault；美国拟给 AI 芯片加定位追踪、MATCH Act 进两院 NDAA 文本；甲骨文盘后财报检验 AI 支出；伊朗称 5 艘油轮霍尔木兹触雷未核实
- [2026-12-13（周日）](daily/2026/12/2026-12-13.md) —— OpenAI 企业收入落后 Q4 目标 42%；BIS 把背面供电设计软件纳入全球许可；美股周五收盘口径统一、纳指反弹 1.09%；纳斯达克 100 调整 CoreWeave 被剔除
- [2026-12-12（周六）](daily/2026/12/2026-12-12.md) —— GPT-6.3 Astra 发布、Anthropic 风险评级上调；众议院否决 NDAA 辩论规则；12 月 10 日美股实际大跌 3.13%（昨日日报订正）；油价单日暴跌 6%–8%





## 🔥 活跃故事线

- [AI 融资潮](threads/ai-funding-wave.md) — Higgsfield 传 150 亿美元估值融资延展；OpenAI 招散户 IR 为 2027 年 IPO 铺路；12 月 21 日 Anthropic 加入纳斯达克 100
- [美联储利率路径](threads/fed-rate-path.md) — 欧央行年内第三次加息、英央行 5–4 意外按兵；初请失业金 57 年低位；12 月 18 日日本央行决议
- [中东局势与油价](threads/middle-east-oil.md) — 24 小时至少 8 艘油轮遭袭，布伦特结算涨 4% 至 89.66 美元
- [存储/HBM 短缺](threads/memory-hbm-shortage.md) — 美光营收 636.1 亿美元双超指引上限，下季指引 680 亿美元、毛利率约 87%
- [Agent 安全](threads/agent-security.md) — Azure PIR 确认自家安全扫描触发故障；Cisco 满分漏洞进 KEV；Duet 对 Team 版默认开启
- [AI 出口管制](threads/ai-export-controls.md) — Lutnick 公开 12.7 万颗 H200 许可、Bessent 划线上限；NDAA 快轨第三次失败，远程访问与芯片定位新规预告
- [AI 资本开支"算账"](threads/ai-capex-reckoning.md) — 美光财报给算账交答卷，芯片股两日大涨、纳指年内明显转正（预判上调至 85%）
- [数据中心监管](threads/data-center-regulation.md) — NDAA 规则委员会重审结果待出；FERC 90 天倒计时进行中

[完整故事线总览 →](threads/index.md)

## 目录结构

- `daily/YYYY/MM/YYYY-MM-DD.md` — 每日日报（地基）
- `threads/` — 故事线：跨越多天的事件追踪（[总览](threads/index.md)）
- `glossary/` — 概念卡：反复出现的专业概念解释（[索引](glossary/index.md)）
- `weekly/YYYY-Www.md` — 每周日发布的周报（本周 Top 10、故事线进展、预判复盘）
- `monthly/YYYY-MM.md` — 每月 1 日发布的月报（最重要的 5 条故事线、预判成绩单）
- `config/` — 规则配置：scope.md（日报结构）、knowledge.md（沉淀规则）、foresight.md（预判规则）
- `data/` — 结构化数据：history.json（近 14 天事件索引）、threads.json（故事线）、calls.json（预判）






