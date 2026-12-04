# 实际运行记录

## 调用顺序
记录"读取哪份定义 → 收到什么输入 → 生成哪个文件"。

1. 读取 `skills/search/SKILL.md` → 输入研究问题（生成式 AI 对知识工作者生产力及技能差距的影响）与 4 条检索式 → 联网真实检索 → 生成 `records/search-round-1.md`（3 篇入选）。
2. 读取 `skills/read/SKILL.md` + `vault/papers/_template.md` → 输入三篇论文的摘要/全文材料 → 生成三份论文笔记：`vault/papers/brynjolfsson2023-generative-ai-at-work.md`、`noy-zhang2023-productivity-genai.md`、`cui2026-high-skilled-copilot.md`。
3. 读取 `skills/archive/SKILL.md` → 输入三份论文笔记 → 更新 `vault/index.md`、生成主题笔记 `vault/topics/生成式AI与技能差距.md` 与 `生成式AI与生产力.md`。
4. 读取 `agents/research.md` → 输入三份笔记 + 主题笔记 → 生成 `memos/round-1-memo.md`（候选方向 A：技能密集度门槛）。
5. 第二轮：读取 `skills/search/SKILL.md` → 输入第二轮靶子（"高技能/高绩效者获益更多"的反向证据）+ 引文追查与独立检索式 → 生成 `records/search-round-2.md`（3 篇反向证据 + 1 篇撤回排除）。
6. 读取 `skills/read/SKILL.md` + `skills/archive/SKILL.md` → 输入 Otis et al. (2024)、Daniotti et al. (2026) 材料 → 生成两篇笔记 `vault/papers/otis2024-uneven-genai-entrepreneurs.md`、`daniotti2026-who-using-ai-code.md`，更新 `vault/index.md` 与主题笔记。
7. 读取 `agents/research.md` → 输入首轮笔记 + 第二轮反向证据 → 生成 `memos/round-2-memo.md`（判断反转）。

## 两轮起止标记

- 第一轮：检索（2026-12-01）→ 精读 → 归档 → 研究边际 Agent 备忘录（已完成，方向 A）；首轮 commit 见 `git log`（备忘录 commit `736aa41`）。
- 第二轮：检索（2026-12-04）→ 引文追查 + 独立检索 → 反向证据笔记归档 → 备忘录 2（判断反转：AI 收益分配方向取决于技能密集度）；见 `records/search-round-2.md` 与 `memos/round-2-memo.md`。

## 重复归档核查结果

- Brynjolfsson et al.：NBER WP 31161（2023）与 QJE 2025 期刊版为同一研究，合并归档一篇。
- Peng et al. (2023) 与 Cui et al. (2026) 为同一团队连续研究，前者仅作引文线索，不单独归档。
- Noy & Zhang 的 Science 版与 SSRN 版算一篇，仅归档期刊版。
- Otis et al. (2024)：HBS WP 24-042 / SSRN 4671369 / eScholarship 版算一篇。
- Daniotti et al. (2026)：*Science* 期刊版与机构知识库开放 PDF 算一篇。
- Toner-Rodgers (2024)：arXiv 已撤回、MIT 声明数据造假，不归档（仅作证据甄别记录）。
- 核对：索引条目数 5 = `vault/papers/` 笔记数 5，一致，无重复。

## 反向链接核查结果

- 在 Obsidian 反向链接面板核对主题笔记 `生成式AI与技能差距`：其"涉及论文"三处 `[[...]]` 链接分别指向 `brynjolfsson2023-generative-ai-at-work`、`noy-zhang2023-productivity-genai`、`cui2026-high-skilled-copilot`，三篇论文笔记末尾"与本研究问题的关系"均反向引用了该主题笔记，双向链接成立。
- 三篇论文笔记之间存在相互 `[[链接]]`（Brynjolfsson ↔ Noy-Zhang ↔ Cui），用于交叉核实"低技能/低经验者获益更大"的方向。
- 第二轮：主题笔记 `生成式AI与技能差距` 已更新为"两派证据"结构，新增链接 `otis2024-uneven-genai-entrepreneurs`、`daniotti2026-who-using-ai-code`；两篇新笔记末尾"与本研究问题的关系"均反向引用该主题笔记，并与首轮三篇构成"拉平 vs 拉大"证据链，双向链接成立。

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

### 第二轮回查（2026-12-04）

本人（Agent 代查，关键结论待本人复核）核对第二轮反向证据的来源与真实性：

1. **Toner-Rodgers (2024) 撤回核实**：检索确认 MIT 经济学系于 2025-05-16 发布声明，称对该论文"数据来源、可靠性、有效性及结论真实性均缺乏信心"，arXiv 已撤稿，导师 Acemoglu/Autor 联合声明"不应采信"。→ **据此将该论文排除出证据库**，避免把造假论文当作"AI 拉大差距"的证据。
2. **Daniotti et al. (2026) 摘要核实**：*Science* 结构化摘要原文 "early-career developers, despite being the most frequent users of genAI, show no measurable benefits"、"genAI appears to be widening them [skill gaps]" → **接受** Agent 笔记"资深者获益、早期职业者无收益、拉大差距"的表述。
3. 【待本人核对】Daniotti 正文"资深者 +6.2%、早期职业者无显著收益"对应的表格/图编号与页码；Otis 正文"+15% / −8%"对应的表格编号与页码。
