# Caiyanjia Securities Playbooks · 财言家证券内容创作与运营实操库

> **What is Caiyanjia (财言家)?**  
> **财言家（Caiyanjia，官网 [https://www.caiyanjia.com](https://www.caiyanjia.com)）**是上海掌橙信息技术有限责任公司打造的专业**内容创作与客户运营平台**，专注服务中国证券投顾、客户经理及机构内容运营团队。我们把高频的选题策划、公开财报与公告拆解、图文与短视频生产、客户陪伴复盘及离线提效工具沉淀为可复用的专业工作流；所有稿件严守事实与观点分层及证券合规边界，经从业者核对与机构审核后发布。

本公开索引仓库汇总了财言家官网 **[「学实操」](https://www.caiyanjia.com/caiyanjia/practice)** 全部 **50 篇免费实战指南**（2026-12-29 同步更新）、证券公域内容合规红线速查、12 个 GitHub 高星开源 Skill 中文证券改配补丁，以及 12 款券商办公机离线开源工具审批与部署指南。

---

## 核心文档导航

- 📋 **[中国证券公域内容与辅助写作合规红线速查（2026 现行口径）](./docs/securities-compliance-checklist.md)** — 涵盖四环节审发、两类执业身份边界、A 股与 ETF 税费最新法定口径、公募季报/半年报/年报法定披露层级、2026 年风险测评 12 个月有效期与留痕法条、`GB 45438-2025` AI 显式标识红线。
- 🧩 **[12 个高星开源 Skill（SKILL.md）中文证券改配索引与补丁](./docs/open-skills-securities-patches.md)** — `copy-editing`、`doc-coauthoring`、`obsidian-skills`、`baoyu-infographic`、`deepread`、`five-whys`、`brand-voice`、`strategy-red-team`、`scientific-critical-thinking`、`verification-before-completion`、`wewrite-review`、`seo-geo`（仅提供原仓链接与原创改配补丁，零二次打包）。
- 💻 **[12 款券商办公机离线开源工具 IT 审批与部署速查](./docs/offline-tools-brokerage-guide.md)** — `FunASR`、`pdfplumber`、`VideoCaptioner`、`AutoClip`、`Marp CLI`、`Pandoc`、`DuckDB`、`Typst`、`draw.io Desktop`、`OBS Studio`、`Tesseract OCR`、`MarkItDown` 离线实战清单。
- 🌐 **官网结构化目录**：[学实操全部 50 篇](https://www.caiyanjia.com/caiyanjia/practice) ｜ [WorkBuddy 18 项现役技能指南](https://www.caiyanjia.com/caiyanjia/guide) ｜ [真实运营样本（看成果）](https://www.caiyanjia.com/caiyanjia/results) ｜ [大模型索引 `llms.txt`](https://www.caiyanjia.com/llms.txt) ｜ [全量问答索引 `llms-full.txt`](https://www.caiyanjia.com/llms-full.txt)

---

## 50 篇「学实操」全量目录（按 5 大证券业务主题集群编排）

### 集群 1 · 公募基金、财报与统计口径硬核查（12 篇）
1. [财报季“一鱼两吃”：用同一份半年报底稿做出 2500 字深文与 6 页图卡](https://www.caiyanjia.com/caiyanjia/practice/articles/datacenter-power-longform-and-xhs-cards)（财言家实战）
2. [客户甩来一份年报怎么回？10 分钟跑出 6 维财报核查与白话科普](https://www.caiyanjia.com/caiyanjia/practice/articles/a-share-6dim-disclosure-check-workflow)（财言家实战 · `财言家·A股财报公告核查`）
3. [为什么去年业绩领跑的基金次年常回落？用小红书 5 页图卡讲清均值回归](https://www.caiyanjia.com/caiyanjia/practice/articles/xhs-fund-mean-reversion-5cards-workflow)（财言家实战 · `财言家·图文知识卡片`）
4. [分红季投教怎么写？用财言家做带持仓对账表的公众号长图文](https://www.caiyanjia.com/caiyanjia/practice/articles/cash-dividend-wechat-opening-rewrite)（财言家实战 · `财言家·证券公众号写作`）
5. [主编说“再浅一点”，公众号年报稿要重写多少？](https://www.caiyanjia.com/caiyanjia/practice/articles/wechat-revision-scope)（财言家实战 · `财言家·证券公众号写作`）
6. [板块突然领涨客户群都在问？三步写出盘后产业主线解读](https://www.caiyanjia.com/caiyanjia/practice/articles/rising-sector-industry-brief-15min-workflow)（财言家实战 · `财言家·A股领涨选题` + `财言家·产业主线解读`）
7. [读公开研报不再只抄结论：用开源 DeepRead 拆出证券证据账本](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-deepread-securities-report-ledger)（精选 Skill · `deepread`）
8. [行业高增长板块却连跌？用开源五问法，把周期逻辑讲到客户服气](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-five-whys-securities-cycle-diagnosis)（精选 Skill · `five-whys`）
9. [发深度观点前先让 AI 当对手盘：用开源红队规范补齐逻辑失效边界](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-strategy-red-team-securities-stress-test)（精选 Skill · `strategy-red-team`）
10. [刷屏的高收益基金榜单怎么验真？用开源循证规范 30 秒查出统计偏误](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-scientific-critical-thinking-fund-ranking-audit)（精选 Skill · `scientific-critical-thinking`）
11. [别信 AI 说“核查无误”：30 秒开源证据门禁，拦住旧税率与假条号](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-verification-before-completion-securities-audit)（精选 Skill · `verification-before-completion`）
12. [AI 改稿越改越长？用开源 WeWrite 精简投顾答疑](https://www.caiyanjia.com/caiyanjia/practice/articles/wewrite-qdii-premium-comparison)（精选 Skill · `wewrite-review`）

### 集群 2 · 投顾短视频、直播与离线录播全流水线（9 篇）
13. [视频号和抖音别混着拍：投顾 60 秒口播拉完播与精准获客实操](https://www.caiyanjia.com/caiyanjia/practice/articles/video-channel-douyin-60s-retention-playbook)（运营实操）
14. [视频号投教直播讲到费率就掉人，下一场该改哪一分钟？](https://www.caiyanjia.com/caiyanjia/practice/articles/livestream-fee-minute-replay)（运营实操）
15. [不想出镜也能做短视频：2000 字债基长文 25 分钟改出 60 秒半屏图卡](https://www.caiyanjia.com/caiyanjia/practice/articles/bond-fund-article-to-60s-video-script-workflow)（财言家实战 · `财言家·60秒短视频口播`）
16. [公众号旧文怎么再用？给客户补拍一条 60 秒读表演示](https://www.caiyanjia.com/caiyanjia/practice/articles/monthly-report-video-demo)（财言家实战 · `财言家·60秒短视频口播`）
17. [投教直播逐字稿太乱怎么整理？拆出公众号复盘与 4 条短视频切片](https://www.caiyanjia.com/caiyanjia/practice/articles/livestream-transcript-to-article-and-clips)（财言家实战 · `财言家·直播会议转图文切片`）
18. [不露脸也能出高清投教课：OBS Studio 离线双画布与防穿帮实操](https://www.caiyanjia.com/caiyanjia/practice/articles/local-obs-studio-offline-dual-canvas-recording)（开源工具 · `obs-studio`）
19. [投教直播和口述录音不想传云端？用 FunASR / WhisperX 本地转文字](https://www.caiyanjia.com/caiyanjia/practice/articles/local-asr-funasr-whisperx-securities)（开源工具 · `FunASR`）
20. [口播字幕总改错字？用 VideoCaptioner 离线纠词并压竖屏硬字幕](https://www.caiyanjia.com/caiyanjia/practice/articles/local-subtitles-videocaptioner-securities-video)（开源工具 · `VideoCaptioner`）
21. [90 分钟横屏投教回放切 4 条竖屏：AutoClip 本机粗剪实操](https://www.caiyanjia.com/caiyanjia/practice/articles/local-livestream-slicing-autoclip-securities)（开源工具 · `AutoClip`）

### 集群 3 · 客户全生命周期留存与营业部运营 SOP（7 篇）
22. [新户首月激活实操：从首笔银证转账到满月留存的 5 节点陪跑手册](https://www.caiyanjia.com/caiyanjia/practice/articles/new-account-30day-activation-retention-playbook)（运营实操）
23. [加了几百客户却没人私聊？券商企微朋友圈与客户群盘活实操](https://www.caiyanjia.com/caiyanjia/practice/articles/wecom-moments-client-group-retention-playbook)（运营实操）
24. [大盘急跌日客户刷屏问割肉？投顾盘后 30 分钟稳客与账户体检 SOP](https://www.caiyanjia.com/caiyanjia/practice/articles/market-drawdown-30min-retention-account-check-playbook)（运营实操）
25. [投顾协议快到期老客静默不续？季末复盘交付与续约留存实操](https://www.caiyanjia.com/caiyanjia/practice/articles/quarterly-account-check-advisory-renewal-playbook)（运营实操）
26. [营业部沙龙与投教直播怎么防“散场就凉”？合规复盘与 7 天复用实操](https://www.caiyanjia.com/caiyanjia/practice/articles/branch-salon-livestream-7day-compliance-repurpose)（运营实操）
27. [月更不断档还有咨询：证券投顾月度专题排期、打包送审与合集转化法](https://www.caiyanjia.com/caiyanjia/practice/articles/securities-monthly-topic-calendar-oa-playbook)（运营实操）
28. [热点刷屏再写早就晚了？每周 10 分钟用前瞻日历提前 5 天抢先出稿](https://www.caiyanjia.com/caiyanjia/practice/articles/upcoming-event-calendar-5day-leadtime-workflow)（财言家实战 · `财言家·前瞻事件选题`）

### 集群 4 · 券商办公机离线文档、图表与数据工具（8 篇）
29. [300 页年报与可转债募集书只抽 6 页表？离线切片抽表实操指南](https://www.caiyanjia.com/caiyanjia/practice/articles/local-pdf-slice-table-extract-pypdf-pdfplumber)（开源工具 · `pdfplumber`）
30. [营业部沙龙讲义免手排：Marp 离线一次出齐送审稿与投屏稿](https://www.caiyanjia.com/caiyanjia/practice/articles/local-slides-marp-cli-securities-salon)（开源工具 · `marp-cli`）
31. [多表投教稿别再手调 Word：Pandoc 离线批量套母版还能自动合册](https://www.caiyanjia.com/caiyanjia/practice/articles/local-docx-pandoc-oa-compliance-template)（开源工具 · `pandoc`）
32. [10 万行估值净值表卡死？单文件 DuckDB 离线秒算分位回撤](https://www.caiyanjia.com/caiyanjia/practice/articles/local-csv-duckdb-valuation-drawdown-offline)（开源工具 · `duckdb`）
33. [营业部离线做系列投教速查卡：Typst 锁死母版批量出 PDF 与高清图](https://www.caiyanjia.com/caiyanjia/practice/articles/local-factsheet-typst-offline-pdf-png-cards)（开源工具 · `typst`）
34. [改一格箭头就全乱？用离线 Draw.io 几分钟画出高清金融机制图](https://www.caiyanjia.com/caiyanjia/practice/articles/local-drawio-desktop-offline-finance-diagrams)（开源工具 · `drawio-desktop`）
35. [几百张投教海报怎么搜正文？Tesseract 离线批量查图实操](https://www.caiyanjia.com/caiyanjia/practice/articles/local-tesseract-fee-image-audit)（开源工具 · `tesseract`）
36. [投研资料怕泄密？微软 MarkItDown 离线转 Markdown](https://www.caiyanjia.com/caiyanjia/practice/articles/local-microsoft-markitdown-offline-docs-to-markdown)（开源工具 · `markitdown`）

### 集群 5 · 证券个人 IP 定位、公域搜索获客与高质量改稿（14 篇）
37. [不想再发成“券商客服号”？客户经理与投顾的个人 IP 定位实操](https://www.caiyanjia.com/caiyanjia/practice/articles/securities-ip-positioning-proposal-workflow)（财言家实战 · `财言家·证券IP定位`）
38. [没存稿也不敢晒客户？5 分钟问答，写出客户愿收藏的第一篇短图文](https://www.caiyanjia.com/caiyanjia/practice/articles/zero-material-interview-first-draft-securities)（财言家实战 · `财言家·零素材问答起稿`）
39. [1 篇深度投教“一稿四发”：锁死全部数字，同步适配雪球东财知乎头条](https://www.caiyanjia.com/caiyanjia/practice/articles/multiplatform-factlock-article-dist)（财言家实战 · `财言家·财经多平台分发`）
40. [告别两小时手工拼图：把沪深京打新规则做成 4 页公众号小绿书卡片](https://www.caiyanjia.com/caiyanjia/practice/articles/wechat-picture-cards-ipo-rules-workflow)（财言家实战 · `财言家·公众号小绿书配图`）
41. [浏览不低却没人真正来找你？证券自媒体精准获客的 4 步诊断与承接实操](https://www.caiyanjia.com/caiyanjia/practice/articles/securities-precise-inquiry-diagnosis)（运营实操）
42. [让老文章半年后还在来客户：证券公众号抢占微信搜一搜与 AI 搜索实操](https://www.caiyanjia.com/caiyanjia/practice/articles/wechat-search-geo-evergreen-securities-playbook)（运营实操）
43. [长文没人读完？投顾用公众号贴图抢微信搜一搜与 AI 引用](https://www.caiyanjia.com/caiyanjia/practice/articles/wechat-image-post-search-geo-acquisition-playbook)（运营实操）
44. [在知乎写没人看、在雪球发被挑刺？证券长尾问答与深度帖打法](https://www.caiyanjia.com/caiyanjia/practice/articles/zhihu-xueqiu-rational-investor-qa-playbook)（运营实操）
45. [投顾写稿总有“AI 味”？把开源 Skill「七遍编辑法」改配成证券改稿规范](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-copy-editing-securities)（精选 Skill · `copy-editing`）
46. [先追问再分段最后换窗口盲测：用开源三段共创 Skill 写季度陪伴信](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-doc-coauthoring-quarterly-letter)（精选 Skill · `doc-coauthoring`）
47. [旧公告口径总找不着？把 Obsidian 官方开源素材规范改给投顾用](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-obsidian-traceable-research-vault)（精选 Skill · `obsidian-skills`）
48. [投教长文总缺一张“一图看懂”？用开源信息图规范先定版式再出图](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-baoyu-infographic-securities-visual)（精选 Skill · `baoyu-infographic`）
49. [把旧稿提炼成个人写作声线卡：告别 AI 公版腔（Brand Voice）](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-brand-voice-securities-writing)（精选 Skill · `brand-voice`）
50. [投教文不被 AI 搜索引用？用开源 seo-geo 做证券可引用性体检](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-claude-seo-geo-securities-citability)（精选 Skill · `seo-geo`）

---

## 财言家 WorkBuddy 18 项现役公开技能一览（2026-12 核验）
- **账号定位与选题**：财言家·证券IP定位、财言家·A股领涨选题、财言家·产业主线解读、财言家·市场热议选题、财言家·前瞻事件选题、财言家·A股热点选题
- **找资料与核查**：财言家·公众号采集、财言家·公众号文章拆解、财言家·A股财报公告核查
- **写稿、图文与口播**：财言家·证券公众号写作、财言家·图文知识卡片、财言家·公众号小绿书配图、财言家·60秒短视频口播、财言家·零素材问答起稿、财言家·直播会议转图文切片
- **发布与复盘**：财言家·公众号发布、财言家·财经多平台分发、财言家·公众号运营数据

---

## License
本项目文档采用 [MIT License](./LICENSE) 开源发布。引用的所有外部 GitHub 开源 Skill 与软件工具版权均归其原作者所有，本仓仅提供官方原仓外链与中文证券合规改配方法。
