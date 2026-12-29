# 12 个高星开源 Skill（SKILL.md）中文证券改配索引与补丁

> **版权与合规声明**：开源 Skill 是给大模型读的纯文本操作规范（`SKILL.md`），不是需要本地安装的软件工具。本页**不二次打包或镜像原仓库文件**，仅提供经核验的官方 GitHub 原仓链接、SPDX 开源协议、面向中国持牌证券投顾场景的原创改配要点与完整教程地址。  
> **来源**：[财言家（Caiyanjia）· 学实操「精选 Skill」](https://www.caiyanjia.com/caiyanjia/practice)（2026-12-29 核验）。

---

## 总览索引表（12 个独立高星开源仓库，零重复搬运）

| # | 开源原仓与协议（2026-12-29 核验） | 对应原 Skill | 中文证券落地痛点 | 完整中文教程与 30 秒指令 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`MIT`) | `copy-editing` | 去 AI 味公版腔、保留事实与合规边界 | [投顾写稿总有“AI 味”？把七遍编辑法改配成证券改稿规范](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-copy-editing-securities) |
| 2 | [anthropics/skills](https://github.com/anthropics/skills) (`Apache-2.0`) | `doc-coauthoring` | 稳健客群季度陪伴信三段共创与空白窗口双盲测 | [先追问再分段最后换窗口盲测：写季度陪伴信](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-doc-coauthoring-quarterly-letter) |
| 3 | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) (`MIT`) | `obsidian-skills` | 跨期公告口径 11 项可追溯字段与 90 天复核 | [旧公告口径总找不着？把 Obsidian 素材规范改给投顾用](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-obsidian-traceable-research-vault) |
| 4 | [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) (`MIT`) | `baoyu-infographic` | 投教信息图 5 种版式、80 字锁字与 `GB 45438` 标识 | [投教长文总缺“一图看懂”？先定版式再出图](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-baoyu-infographic-securities-visual) |
| 5 | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) (`MIT`) | `deepread` | 公开宏观与研报四栏证据账本与失效条件 | [读公开研报不再只抄结论：拆出证券证据账本](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-deepread-securities-report-ledger) |
| 6 | [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates) (`MIT`) | `five-whys` | 行业高增长板块却连跌的盈利/估值双叉因果链 | [行业高增长板块却连跌？用开源五问法讲清周期逻辑](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-five-whys-securities-cycle-diagnosis) |
| 7 | [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) (`MIT`) | `brand-voice` | 从脱敏旧作萃取 15 行个人写作声线卡防洗稿 | [把旧稿提炼成个人写作声线卡：告别 AI 公版腔](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-brand-voice-securities-writing) |
| 8 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) (`MIT`) | `strategy-red-team` | 发深度行业观点前让 AI 当对手盘压测承重假设 | [发深度观点前先让 AI 当对手盘：补齐逻辑失效边界](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-strategy-red-team-securities-stress-test) |
| 9 | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) (`MIT`) | `scientific-critical-thinking` | 30 秒排查高收益基金榜单与回测神文的 6 类统计偏误 | [刷屏的高收益基金榜单怎么验真？30 秒查出统计偏误](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-scientific-critical-thinking-fund-ranking-audit) |
| 10 | [obra/superpowers](https://github.com/obra/superpowers) (`MIT`) | `verification-before-completion` | 5 道发前证据门禁，30 秒拦住旧税率、假条号与委婉放行 | [别信 AI 说“核查无误”：30 秒开源证据门禁](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-verification-before-completion-securities-audit) |
| 11 | [imraywang/wewrite](https://github.com/imraywang/wewrite) (`MIT`) | `wewrite-review` | 按读者任务精简跨境基金（QDII）溢价率答疑、删无依据归因并核限定词 | [AI 改稿越改越长？用开源 WeWrite 精简投顾答疑](https://www.caiyanjia.com/caiyanjia/practice/articles/wewrite-qdii-premium-comparison) |
| 12 | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`MIT`) | `seo-geo` | 证券投教文前 30% 可引用结论块、结构化表格与出处核验改配 | [投教文不被 AI 搜索引用？用开源 seo-geo 做证券可引用性体检](https://www.caiyanjia.com/caiyanjia/practice/articles/open-skill-claude-seo-geo-securities-citability) |

---

## 通用中文证券改配覆盖补丁（适用于上述所有开源 Skill）

在合规允许的 AI 办公环境中导入上述任意官方原版 `SKILL.md` 时，建议在规则末尾附加以下通用中文证券合规覆盖层：

```text
【中文证券合规与事实覆盖层（财言家·学实操开源改配基准）】
1. 全程简体中文，彻底剥离原规范中面向互联网促单的制造焦虑、收益承诺或编程/医学黑话。
2. 严禁荐股、严禁推荐单只基金、严禁承诺或暗示收益（禁用“稳赚/翻倍/抄底/必涨/免5”等表述）。
3. 事实与观点严格分层：凡引税率、费率、施行日期、法规条号或财报数字，未在本轮一手官方原文
   中逐字印证者，一律标 [NEED: 待补官方原文]，禁止凭模型训练记忆补数或委婉放行。
4. 仅用于公开资料与彻底脱敏文本；严禁向外部公域模型输入公司内部晨会、未公开研报或客户信息。
5. 输出定位为“可复核初稿”，提醒从业者走完人眼核源、机构合规 OA 审核与执业公示后再发布。
```
