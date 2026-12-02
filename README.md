# RPS — Round Parenthesis Specification

[![AI-assisted](https://img.shields.io/badge/AI-assisted-6f42c1)](#ai-辅助创作声明ai-disclosure)
[![CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](LICENSE)

非正式网络交流中圆括号的语气修饰扩展规范（个人草案）。

> 好（，欢迎阅读这份赛博口癖的规范（（（

当前版本：**v0.3.1-draft**（2026-12-02）。

## 摘要（Abstract）

RPS 以最小化扩展为原则，定义中文非正式网络社交交流中的半括号语气修饰用法，包括语气缓和、非严肃性表达、情绪强化、作用域、阅读时序及与传统括注的兼容。优先推荐左圆括号，同时支持语义等价的右圆括号；兼容全角与半角形式，不推荐混用。v0.3 明确自然句、段落及消息边界，兼容空括号，并规定点号括号与其他标点的推荐顺序；少见的复杂组合暂不定义。v0.3.1 基于第一批 BCC 用例进一步明确空括号的功能判定，并区分个人表达约定与实际接收效果。

**关键词：** 半括号文化、点号括号、圆括号、网络语言、语气修饰、语用功能、情绪表达、标点符号变异、网络语用学、元语用。

**Keywords:** half-parenthesis, round parentheses, internet language, tone modulation, pragmatic markers, emotional expression, punctuation variation, cyberpragmatics, metapragmatics, parenthetical annotation, pragmatic strategies, mitigation.

## 文档

- [当前规范 v0.3.1-draft](specs/v0.3.1-draft.md)
- [历史规范 v0.3-draft](specs/v0.3-draft.md)
- [历史规范 v0.2.1-draft](specs/v0.2.1-draft.md)
- [历史规范 v0.2-draft](specs/v0.2-draft.md)
- [历史规范 v0.1-draft](specs/v0.1-draft.md)
- [参考资料与相关实践](references.md)
- [变更记录](CHANGELOG.md)

本项目描述个人网络表达习惯，默认仅适用于制定者本人；其他使用者可以自愿采纳。它不是国家标准，也不要求其他人遵守。

后续可通过 Issue 记录新用例、边界条件与修订建议；确认后更新规范及变更记录，并为版本建立 Git 标签。

## 研究资料（Research）

研究性材料与规范性条款分开维护。现行规范为 v0.3.1-draft；研究结论不自动改变规范规则。

| 文档 | 当前进度 |
| --- | --- |
| [GB/T 15834—2011 兼容性分析](research/gbt-15834-compatibility.md) | 相关条款功能对照完成，非正式合规认证 |
| [阅读时序](research/reading-order.md) | 相关眼动研究提供间接依据，专项实验未实施 |
| [演化假说与历史文献](research/evolution-hypotheses.md) | 已补充中日历史用例，两条路径尚未历时验证 |
| [BCC 语料库调研](research/bcc-corpus-study.md) | 八组口语查询已导出，查询内去重后 4,131 条；形式统计、重点复核及50条开发样本AI预标注完成；人工复核待开展 |
| [独立括号与语料标注开发](research/standalone-and-annotation.md) | 维护者确认独立括号兼具情绪表达与前文语气补充；作用域解释方案待审 |
| [核心文献获取核查](research/core-literature-acquisition.md) | 三篇核心外文文献两轮公开渠道核查确认闭源（0/3 开放全文），已整理人工获取方案 |

## AI 辅助创作声明（AI Disclosure）

本项目采用人类主导、人工智能辅助的创作方式（Human-led, AI-assisted）。

规范的原始构想、语言使用习惯、核心设计原则及最终修订决策由项目维护者提出或确定。AI 参与了规范讨论、边界条件分析、术语整理、文档起草、相关资料检索及版本管理等工作。

本项目的部分文本由大语言模型（LLM）生成或辅助生成。项目维护者负责最终内容的审阅、取舍、发布及维护。

本项目不代表任何 AI 服务提供者的官方立场，也不暗示其对本项目的认可或背书。

### English

This project follows a human-led, AI-assisted development process.

The original concept, language usage conventions, core design principles, and final specification decisions originate from or are determined by the project maintainer. AI has assisted with specification discussions, edge-case analysis, terminology, drafting, literature discovery, and version management.

Portions of the documentation were generated or assisted by a large language model (LLM). The project maintainer is responsible for reviewing, selecting, publishing, and maintaining the final content.

This project is independent of and is not officially endorsed by any AI service provider.

## 许可与署名

本仓库的原创文档采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)。许可全文见 [LICENSE](LICENSE)。引用的第三方材料适用其各自的权利条款。

建议署名为「RPS Draft，《Round Parenthesis Specification》」，附上[原始仓库](https://github.com/vlify/round-parenthesis-spec)和许可链接，并注明是否作过修改。
