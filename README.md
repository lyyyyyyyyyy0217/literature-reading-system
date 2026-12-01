# 文献阅读系统（社科院期末作业 · 第二题）

## 研究问题

生成式人工智能（以 ChatGPT / 大语言模型为代表）在多大程度上提高了知识工作者的生产力？这种提升在不同技能水平与经验层次的劳动者之间如何分布——生成式 AI 是缩小还是拉大了劳动者之间的技能差距？

> 研究边际锚点：现有文献大多报告"生成式 AI 平均提升生产力"，但对"收益是否集中在低技能 / 低经验劳动者"这一分布性结论，正反证据并存，这正是第二轮需要补检、最可能动摇首轮判断之处。

## 文献入选标准

**纳入（须满足全部）：**
- 主题：研究生成式 AI / 大语言模型对工作产出、生产力、工资或就业的影响；实证研究优先（随机对照实验、自然实验、准实验），高质量理论与综述可纳入。
- 时间：2019 年至今（生成式 AI 概念兴起之后）。
- 语言：英文为主（该领域核心文献以英文为主且易获取全文），中文文献作为补充。

**排除：**
- 纯技术 / NLP 模型性能研究（不涉及劳动或经济结果）。
- 仅讨论"一般性 AI / 自动化"且无法与生成式 AI 区分的文献。
- 无实证依据的纯观点或评论。

**版本与去重：**
- 同一论文的工作稿与期刊版算一篇，采用最新版本并记录版本关系（如 NBER WP → 期刊版）。
- 用 DOI、库内编号或"题名 + 作者"识别重复，重复论文只归档一篇。

**访问状态：**
- 每篇标注"全文"或"摘要级"；仅能读摘要的，判断限于摘要透露的信息。
- 每轮须保证至少一篇可完成全文精读（优先 NBER WP、SSRN、arXiv、Science 开放获取等渠道）。

## 建议检索词（起步用，实际检索记录以 records/ 为准）

英文：
- `"generative AI" AND productivity`
- `("large language model" OR "ChatGPT") AND (productivity OR performance) AND (experiment OR worker)`
- `"generative AI" AND (employment OR wage) AND (heterogeneous OR inequality OR "skill gap")`
- `("GitHub Copilot" OR "AI assistant") AND "developer productivity"`

中文：
- `生成式人工智能 生产力 劳动`
- `大语言模型 就业 工资`

## 目录结构

```
literature-reading-system/
├── README.md                  # 本文件：入口，写清问题、工具路径、调用方式、产物位置
├── 提交记录.md                 # 本题仓库链接 + 完整 commit history（哈希、日期、说明）
├── skills/
│   ├── search/SKILL.md        # 文献搜索 Skill
│   ├── read/SKILL.md          # 论文精读 Skill
│   └── archive/SKILL.md       # 文献归档 Skill
├── agents/
│   └── research.md            # 研究边际 Agent 定义
├── vault/                     # 文献库（用 Obsidian 打开本目录）
│   ├── index.md               # 文献索引
│   ├── papers/                # 逐篇论文笔记
│   └── topics/                # 主题 / 方法笔记
├── memos/                     # 两份备忘录（分开保存）
│   ├── round-1-memo.md
│   └── round-2-memo.md
└── records/                   # 检索记录 + 运行记录 + 提示词打磨记录
    ├── search-round-1.md
    ├── search-round-2.md
    ├── run-log.md
    └── prompt-log.md
```

## 工具与调用方式

| 工具 | 路径 | 作用 | 产物 |
| --- | --- | --- | --- |
| 文献搜索 Skill | `skills/search/SKILL.md` | 围绕问题检索、筛选、去重并记录候选 | `records/search-round-N.md` + 论文材料 |
| 论文精读 Skill | `skills/read/SKILL.md` | 逐篇概括问题/方法/发现/局限并定位原文 | `vault/papers/*.md` |
| 文献归档 Skill | `skills/archive/SKILL.md` | 维护索引与主题笔记、双向链接、查重 | `vault/index.md`、`vault/topics/*` |
| 研究边际 Agent | `agents/research.md` | 并排比较论文、提出研究边际、记录可证伪判断 | `memos/round-N-memo.md` |

调用方式：【待填写：使用工作台原生调用，或按 README 顺序逐份读取并执行。写明实际采用的方式与所需配置】

## 两轮产物位置

- 第一轮检索记录：`records/search-round-1.md`
- 第一轮备忘录：`memos/round-1-memo.md`
- 第二轮检索记录：`records/search-round-2.md`
- 第二轮备忘录：`memos/round-2-memo.md`
- 实际运行记录：`records/run-log.md`
- 提示词修改记录：`records/prompt-log.md`
- 文献库：`vault/`（在 Obsidian 中打开）

## 启动请求

第一轮（把路径改为自己的实际路径后，在工作台对话中输入）：

> 请读取项目 README 和研究问题，按入口依次读取并执行搜索、精读、归档 Skill 和研究边际 Agent。保存本轮实际检索、论文笔记及第一轮备忘录，标明证据位置和访问限制。列出产物路径，完成第一轮后停止，等待我检查。

第二轮（检查并保存首轮结果后）：

> 请读取 README 与已经保存的第一轮备忘录，围绕其中可能动摇原判断的证据补检。用同一套 Skill 处理材料，读取同一个 Agent 定义形成第二轮备忘录，写入新文件。比较原判断、补检结果和更新理由，列出需要我回查的原文位置，并保留第一轮文件。

## 实际运行记录

【待填写：简要摘要，详见 `records/run-log.md`。至少对应"读取哪份定义、收到什么输入、生成哪个文件"，并标出两轮起止、重复归档核查、反向链接核查、本人回查原文的结果】

## 提交信息

- 仓库链接：【待填写】
- 首轮 commit：【待填写，供教师对照第二轮及后续修改】
- 最终 commit：【待填写】
- 完整 commit history：见根目录 `提交记录.md`（从 GitHub Commits 页面复制，每条保留 commit 哈希、提交日期、提交说明）
- 合作者：无需邀请教师加入仓库（以仓库链接 + 提交记录.md 供教师核查）

## 提交前核对清单

- [ ] 首轮归档 ≥3 篇不同真实论文，≥1 篇来自本轮检索，≥1 篇完成全文精读
- [ ] 第一轮备忘录并排比较两篇最接近论文，并写明什么证据会动摇判断
- [ ] 首轮成果已提交并推送到本题独立 GitHub 仓库，再开始补检
- [ ] 第二轮针对上述证据补检，另存备忘录；本人回查至少一处原文；写出下一步验证
- [ ] README 可找到三份 SKILL.md、一份 Agent 定义、文献库、两轮检索记录、两份备忘录、实际调用记录，以及重复归档、反向链接与本人回查结果
- [ ] 仓库、首轮 commit 和最终 commit 链接已写入 README
- [ ] 根目录已新建「提交记录.md」，含仓库链接与从第一次到最终的完整 commit history（哈希 + 日期 + 说明）
- [ ] 提示词打磨过程已如实记录于 `records/prompt-log.md`
- [ ] 两题项目文件夹打包为一个 ZIP，1 月 10 日前发送至 `liuxb53@mail.sysu.edu.cn`（邮件及压缩包注明姓名 + 学号）
