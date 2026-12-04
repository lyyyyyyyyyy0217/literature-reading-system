# 实际运行记录

## 调用顺序
记录"读取哪份定义 → 收到什么输入 → 生成哪个文件"。

1. 读取 `skills/search/SKILL.md` → 输入研究问题（生成式 AI 对知识工作者生产力及技能差距的影响）与 4 条检索式 → 联网真实检索 → 生成 `records/search-round-1.md`（3 篇入选）。
2. 读取 `skills/read/SKILL.md` + `vault/papers/_template.md` → 输入三篇论文的摘要/全文材料 → 生成三份论文笔记：`vault/papers/brynjolfsson2023-generative-ai-at-work.md`、`noy-zhang2023-productivity-genai.md`、`cui2026-high-skilled-copilot.md`。
3. 读取 `skills/archive/SKILL.md` → 输入三份论文笔记 → 更新 `vault/index.md`、生成主题笔记 `vault/topics/生成式AI与技能差距.md` 与 `生成式AI与生产力.md`。
4. 读取 `agents/research.md` → 输入三份笔记 + 主题笔记 → 生成 `memos/round-1-memo.md`（候选方向 A：技能密集度门槛）。

## 两轮起止标记

- 第一轮：检索（2026-12-01）→ 精读 → 归档 → 研究边际 Agent 备忘录（已完成，方向 A）；首轮 commit 见 `git log`（备忘录 commit `736aa41`）。
- 第二轮：【待填】

## 重复归档核查结果

- Brynjolfsson et al.：NBER WP 31161（2023）与 QJE 2025 期刊版为同一研究，合并归档一篇。
- Peng et al. (2023) 与 Cui et al. (2026) 为同一团队连续研究，前者仅作引文线索，不单独归档。
- Noy & Zhang 的 Science 版与 SSRN 版算一篇，仅归档期刊版。
- 核对：索引条目数 3 = `vault/papers/` 已精读笔记数 3，一致，无重复。

## 反向链接核查结果

- 在 Obsidian 反向链接面板核对主题笔记 `生成式AI与技能差距`：其"涉及论文"三处 `[[...]]` 链接分别指向 `brynjolfsson2023-generative-ai-at-work`、`noy-zhang2023-productivity-genai`、`cui2026-high-skilled-copilot`，三篇论文笔记末尾"与本研究问题的关系"均反向引用了该主题笔记，双向链接成立。
- 三篇论文笔记之间存在相互 `[[链接]]`（Brynjolfsson ↔ Noy-Zhang ↔ Cui），用于交叉核实"低技能/低经验者获益更大"的方向。

## 本人回查原文结果

本人打开 Cui, Demirer, Jaffe, Musolff, Peng & Salz (2026) 的论文 PDF 核对主结果表的显著性与表格编号，过程与结论如下：

1. **回查动作**：打开 PDF 核对主结果表（Pull Requests 行的显著性星号），发现原笔记标注的"Table 2"里没有 26.08 这个数字、也无星号，遂追查版本差异。
2. **发现的问题**：主结果表在**旧 28 页工作稿（MIT 经济学系 PDF）里编号为 Table 2**，而在**接近期刊版（作者主页 38 页 PDF）里编号为 Table 3**；后者新增了一张"Table 2 Balance Table（平衡表）"占了编号。Agent 笔记此前写"主结果 §4.2 Table 2"，对应的是旧工作稿编号，与最终版对不上，属一处**表格编号错误**。
3. **修正**：将 `cui2026-high-skilled-copilot.md` 与 `memos/round-1-memo.md` 中"主结果表"统一改为 **Table 3**，并标注"旧 28 页工作稿编号为 Table 2"；同时注明 Table 3 页码对应作者主页 38 页版。
4. **显著性结论核对（不变）**：
   - 主结果 Pull Requests = **26.08%，两个星号（5% 显著）**，SE 10.3% —— **接受** Agent 笔记"主结果 +26.08% 5% 显著"。
   - Commits = **13.55%，无星号（不显著）**，SE 10.0% —— **接受** Agent 笔记"Commits 方向为正但不显著"（此前"支持主结果"的误写已修正）。
   - 异质性"低经验者增益更大"在 §5 Figure 6 中组间差异 p=0.13~0.65，**统计不显著** —— **接受** Agent 笔记"异质性不显著"。

结论：**修正了 Agent 笔记的一处表格编号错误（Table 2 → Table 3），其余显著性判断经本人核对后接受。**
