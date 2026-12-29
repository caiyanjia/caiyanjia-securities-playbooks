# 12 款券商办公机离线开源工具 IT 审批与部署速查

> **为什么需要离线开源工具？** 在中国证券行业严监管环境下，含客户信息、营业部内部流程、未脱敏直播录音、300 页年报 PDF 或 10 万行估值 CSV **严禁上传外部公域网站或在线工具**。本清单汇总 12 款经实测核验的 GitHub 开源本地工具，全部提供官方原仓链接、SPDX 协议与券商 IT 审批关注要点（**绝不提供第三方网盘或二次打包安装包**）。  
> **来源**：[财言家（Caiyanjia）· 学实操「开源工具」](https://www.caiyanjia.com/caiyanjia/practice)（2026-12-29 核验）。

---

## 12 款离线开源工具全览（按业务链路分类）

| # | 开源项目与协议 | 数据边界 | 解决的券商一线核心刚需 | 完整部署脚本与避坑教程 |
| :---: | :--- | :---: | :--- | :--- |
| 1 | [modelscope/FunASR](https://github.com/modelscope/FunASR) (`MIT`) | `local_only` | 投教直播与口述录音 100% 本地离线转文字 + 证券热词表 | [用 FunASR / WhisperX 在自己电脑本地转文字](https://www.caiyanjia.com/caiyanjia/practice/articles/local-asr-funasr-whisperx-securities) |
| 2 | [jsvine/pdfplumber](https://github.com/jsvine/pdfplumber) (`MIT`) | `local_only` | 300 页年报与可转债募集书离线只抽 6 页关键财务/条款表 | [300 页年报与可转债募集书离线切片抽表指南](https://www.caiyanjia.com/caiyanjia/practice/articles/local-pdf-slice-table-extract-pypdf-pdfplumber) |
| 3 | [WEIFENG2333/VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) (`GPL-3.0`) | `local_only` | 口播短视频离线纠专业词、出 OA 逐字稿并压安全区硬字幕 | [用 VideoCaptioner 离线纠词并压竖屏硬字幕](https://www.caiyanjia.com/caiyanjia/practice/articles/local-subtitles-videocaptioner-securities-video) |
| 4 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) (`MIT`) | `local_only` | 90 分钟横屏投教直播回放本机离线粗剪 4 条竖屏切片 | [AutoClip 90 分钟横屏直播回放本机粗剪实操](https://www.caiyanjia.com/caiyanjia/practice/articles/local-livestream-slicing-autoclip-securities) |
| 5 | [marp-team/marp-cli](https://github.com/marp-team/marp-cli) (`MIT`) | `local_only` | 单文件免装环境，离线一次出齐沙龙投屏 PPTX 与带备注送审 PDF | [营业部沙龙讲义免手排：Marp 离线双出实操](https://www.caiyanjia.com/caiyanjia/practice/articles/local-slides-marp-cli-securities-salon) |
| 6 | [jgm/pandoc](https://github.com/jgm/pandoc) (`GPL-2.0`) | `local_only` | 多表投教 Markdown 离线批量套券商 Word 母版并自动合册 | [Pandoc 离线批量套 Word 母版还能自动合册](https://www.caiyanjia.com/caiyanjia/practice/articles/local-docx-pandoc-oa-compliance-template) |
| 7 | [duckdb/duckdb](https://github.com/duckdb/duckdb) (`MIT`) | `local_only` | 10 万行指数估值与复权净值 CSV 单文件离线秒算分位与回撤 | [单文件 DuckDB 离线秒算 10 万行估值分位回撤](https://www.caiyanjia.com/caiyanjia/practice/articles/local-csv-duckdb-valuation-drawdown-offline) |
| 8 | [typst/typst](https://github.com/typst/typst) (`Apache-2.0`) | `local_only` | 母版与数据解耦，单文件离线秒出 A4 打印 PDF 与手机 300 DPI 速查卡 | [Typst 锁死母版离线批量出 PDF 与高清图](https://www.caiyanjia.com/caiyanjia/practice/articles/local-factsheet-typst-offline-pdf-png-cards) |
| 9 | [jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop) (`GPL-3.0`) | `local_only` | 纯 GUI 离线画公募 REITs 穿透架构与内部泳道图，双轨 PNG 防泄密 | [用离线 Draw.io 几分钟画出高清金融机制图](https://www.caiyanjia.com/caiyanjia/practice/articles/local-drawio-desktop-offline-finance-diagrams) |
| 10 | [obsproject/obs-studio](https://github.com/obsproject/obs-studio) (`GPL-2.0`) | `local_only` | 窗口隔离企微弹窗、禁桌面音、安全区执业横幅与混合 MP4 防断电录课 | [OBS Studio 离线双画布与防穿帮录课实操](https://www.caiyanjia.com/caiyanjia/practice/articles/local-obs-studio-offline-dual-canvas-recording) |
| 11 | [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) (`Apache-2.0`) | `local_only` | 几百张存量投教海报离线批量检索正文 + SHA256 图片指纹免跨轮重核（Windows 一键 `.bat`） | [Tesseract 离线批量查投教海报正文实操](https://www.caiyanjia.com/caiyanjia/practice/articles/local-tesseract-fee-image-audit) |
| 12 | [microsoft/markitdown](https://github.com/microsoft/markitdown) (`MIT`) | `local_only` | 仅装 `[pdf,docx,pptx,xlsx,xls]` 离线组件，Windows 域控机一键批处理转 Markdown 并拦截扫描件 PDF | [投研资料怕泄密？微软 MarkItDown 离线转 Markdown](https://www.caiyanjia.com/caiyanjia/practice/articles/local-microsoft-markitdown-offline-docs-to-markdown) |

---

## 券商 IT 白名单审批 3 条共性定心丸
1. **GPL-2.0 / GPL-3.0 协议不传染业务作品版权**：券商作为终端用户将 Pandoc、Draw.io Desktop、OBS Studio、VideoCaptioner 安装于办公机内部制作投教文档、流程图与视频，不修改并对外再分发软件源码，**产出的图文、Word、PDF、PNG 与 MP4 著作权 100% 归所属机构或作者所有**。
2. **中文字体商用零风险**：出图、出 PDF 与录播横幅统一避开未获单独商用授权的微软雅黑，统一由 IT 预装开源免费商用的 **思源黑体（Source Han Sans SC，SIL OFL 1.1）**（Windows 选「为所有用户安装」并重启应用）或机构已购授权品牌字体。
3. **彻底断网与禁自动更新**：便携版部署优先放非 `C:\Program Files` 合规目录，关闭软件启动检查更新（如 OBS 根目录建 `portable_mode.txt` + `disable_updater.txt`、Draw.io 设 `DRAWIO_DISABLE_UPDATE=true`），统一由 IT 核对官方 Release SHA256 校验值后内网分发。
