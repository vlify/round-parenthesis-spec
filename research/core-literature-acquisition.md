# 核心文献全文获取核查记录

日期：2026-12-02。状态：三篇目标外文核心文献已完成两轮公开合法渠道排查，**0/3 篇取得可公开直下的全文或作者接受稿（AAM）**；当前研究空白与创新性判断仍受限于未通读全文。现行规范 v0.3.1-draft 不变。

## 目标文献与核查总览

| 文献 | 期刊与卷期 | DOI | 公开获取状态 | 主要阻塞 |
| --- | --- | --- | --- | --- |
| Li, Jie & Yanling Lin (2023) | *Pragmatics and Society*, 14(3), 442–460（2023-04-03 在线） | `10.1075/ps.20058.li` | 闭源，无公开全文/AAM | John Benjamins PDF 端 HTTP 403；乌普萨拉大学 DiVA（`diva2:1788231`）与 SwePub 仅有元数据与摘要，`FULLTEXT01.pdf` 返回 404，网页存在反机器人验证未绕过 |
| Zhang, Yi, Luoxiangyu Zhang, Wei Ren & Yuanbo Liu (2025) | *Social Semiotics*, 35(2), 294–311（2024-01-30 在线） | `10.1080/10350330.2024.2306548` | 闭源，无公开全文/AAM | Taylor & Francis 付费墙（HTTP 403）；北航 Pure 门户、USF Digital Commons、UCL Discovery、DSU 均无本文开放附件；ResearchGate 标注 `Request PDF` |
| Song, Chuting & Tiancheng Chen (2025) | *Discourse, Context & Media*, 68, 100961（2025-12，PII `S2211695825001102`） | `10.1016/j.dcm.2025.100961` | 闭源，无公开全文/AAM | ScienceDirect 付费墙（HTTP 403）；Elsevier TDM API 无授权返回 429；SSRN、UCL Discovery 及高校库无预印本或 AAM；ResearchGate 标注 `No full-text available` |

本轮核查严格遵守不绕过付费墙、访问控制、登录限制与人机验证的原则，不将摘要页、目录页、不可下载记录或作者其他作品计入全文获取。

## 已排查公开渠道与结果

1. **学术开放获取与元数据接口**：Crossref、OpenAlex、Unpaywall、Semantic Scholar、OpenAIRE、DataCite、CORE、ORCID 公共 API v3.0。三篇在 OpenAlex、Unpaywall、Semantic Scholar 与 OpenAIRE 均返回闭源（`is_oa: false` / `CLOSED`），无任何开放全文 URL；7 位作者的 ORCID 公开资料均未挂个人站点或预印本链接。
2. **机构知识库与作者公开页面**：
   - 乌普萨拉大学 DiVA（`diva2:1788231`）与 SwePub（`oai:DiVA.org:uu-508843`）：仅含书目与摘要，无全文附件；暨南大学华文学院李捷主页仅列论文题录。
   - 北航 Pure 门户（`research.buaa.edu.cn`）：收录 Zhang et al. 记录，但“访问文件”栏仅为标准 Scopus/DOI 外链，无 `portalfiles` 公开 PDF；Delaware State University 公开简历 PDF 仅提及该文 2023 年 10 月 ADDA 4 会议口头报告，未附讲义或稿件。
   - USF Digital Commons 与 UCL Discovery：分别仅检索到 Yi Zhang（2017）与 Tiancheng Chen（2023）的博士学位论文，均与目标 2025 期刊论文不同，不作替代。
3. **预印本、通用存档与中英文检索**：SSRN、OSF、Zenodo、Figshare、HAL、LingBuzz、PhilArchive、Preprints.org、ResearchSquare、ChinaXiv、Internet Archive、IA Scholar、Wayback Machine CDX、BASE、PubScholar、百度学术、AMiner、Academia.edu 及变体标题/摘要唯一短语全网检索，均未发现公开可下载 PDF。
4. **文献互助与学术社交平台**：
   - ResearchGate：三篇页面（`369784538`、`377834164`、`397669997`）均需账号登录发起 `Request PDF`。
   - 科研通（AbleSci）：核实三篇均存在历史求助/应助记录（如 `n5kB7e`、`1raOJD`、`aX5zL6`），因平台在完结 24 小时后自动删除文件且需登录发起新求助，无法免登录下载。

## 仅基于公开页面的补充线索（非全文）

以下信息仅来源于出版商公开页面或开放获取伴随论文，**不替代正文通读，不得据此宣称已验证研究空白**：

- **Li & Lin (2023)**：出版商目录页（`benjamins.com/catalog/ps.20058.li`）公开完整章节目录与 40 条参考文献。目录显示第 4 节分文本特征（状态动词短语为主、简短短语常见、完整句较少）与文本功能（补充信息、隔离话题、括号内外对比），第 5 节分三类语用策略：间接传意、缓解尴尬（自嘲、幽默）、调节预期（提高预期、降低预期）。
- **Song & Chen (2025)**：ScienceDirect 公开引言将括注界定为在宿主句前、中、后以括号添加词/句，并明确提及有时仅用单个括号（`sometimes only one parenthesis is used`）；两个研究问题分别考察朋友圈括注涉及的交际面向（orientations）及其语用功能。
- **相关开放获取伴随论文**：Chen, Xinren & Tiancheng Chen (2023)（*Frontiers in Communication*, 8, 994192，[DOI](https://doi.org/10.3389/fcomm.2023.994192)）为开放获取全文，其例 6 讨论微信聊天中独立发送 `(bushi)` 的“括注监控”现象，并引用 `Song and Chen, in preparation`。该文仅作背景参考，不能替代 Song & Chen (2025)。

## 后续人工获取方案

建议维护者按以下合规路径任选其一取得全文，并在本地独立文献目录完成完整性校验（核对标题、作者、DOI、页数及正文文本提取，不上传受版权保护的原始 PDF 至本仓库）：

1. **科研通（AbleSci）文献互助**：登录后按三条 DOI 重新发布求助，并在应助完结 24 小时内下载（实测三篇均有历史应助记录）。
2. **高校 / 公共图书馆数据库与文献传递**：三篇分别隶属 John Benjamins / EBSCO *Sociology Source Ultimate*（Li & Lin 2023）、Taylor & Francis SSH（Zhang et al. 2025）、Elsevier ScienceDirect（Song & Chen 2025）；无单刊权限时可走 NSTL、CALIS 或读秀/百链馆际文献传递。
3. **向作者索取 AAM / 抽印本**：通过 ResearchGate 登录点击 `Request full-text`，或通过作者所在院系公开渠道礼貌联系通讯作者获取个人学术阅读用 AAM。

全文核验完成后，再统一提取三篇论文的研究对象、语料规模、方法、分类体系与结论，并与 RPS 现有分析（见 [独立括号与语料标注开发](standalone-and-annotation.md) 与 [BCC 调研记录](bcc-corpus-study.md)）对照回填。
