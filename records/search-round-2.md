# 第二轮检索记录

## 日期、渠道及覆盖范围

- 日期：2026-12-04
- 渠道：WebSearch 聚合检索（命中 HBS Working Paper、SSRN、*Science*、arXiv、NBER 会议论文、机构知识库等多渠道）
- 覆盖范围：2019–2026，英文为主；聚焦"生成式 AI 的收益在**高技能/高资历/高绩效者 vs 低技能/低资历/低绩效者**之间如何分配"，对准第一轮备忘录末尾写明的"会动摇判断的证据"

## 检索式 / 引用路径

第二轮不是"把第一轮再搜一遍"，而是**对准首轮判断最薄弱的环节**——第一轮三篇（客服/写作/编程）都指向"AI 拉平差距"，因此第二轮专门去找相反证据（"高技能/高绩效者从 AI 获益更多、AI 拉大差距"）。两条路径：

**路径一：引文追查（沿 Cui et al. 2026 参考文献）**

1. `Otis generative AI entrepreneurs Kenya randomized experiment productivity high performers 2024` → 命中 Otis et al. (2024)
2. `Toner-Rodgers generative AI materials science R&D productivity top scientists 2024` → 命中 Toner-Rodgers (2024)

**路径二：独立检索式（本轮新发现，非预先点名）**

3. `generative AI widens inequality high-skilled experienced workers benefit more evidence study` → 命中 **Daniotti et al. (2026, *Science*)** 及 Hosseini & Lichtinger (2025)

## 候选条目

| # | 题名 | 作者 | 年份 | 版本 | DOI / 链接 | 全文访问 | 入选 / 排除理由 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Who is using AI to code? Global diffusion and impact of generative AI | Daniotti, Wachs, Feng & Neffke | 2026 | *Science* 391(6787): 831-835 | 10.1126/science.adz9311 | 全文（开放 PDF） | **入选**：编程场景、160,097 名开发者、3,000 万+ commits，结论与首轮 Cui 相反（收益流向资深者、拉大差距），是本轮独立检索发现的稳健反向证据 |
| 2 | The Uneven Impact of Generative AI on Entrepreneurial Performance | Otis, Clarke, Delecourt, Holtz & Koning | 2024 | HBS WP 24-042（SSRN 4671369） | 10.2139/ssrn.4671369 | 全文（HBS PDF） | **入选**：肯尼亚创业者 RCT，高绩效者 +15%、低绩效者 −8%，最直接的"AI 拉大差距"因果证据 |
| 3 | Generative AI as Seniority-Biased Technological Change | Hosseini & Lichtinger | 2025 | 工作稿（Harvard） | 待补 | 摘要级 | **入选（补充）**：就业维度反向证据（初级岗下降、高级岗不受影响），作为生产力维度之外的佐证 |
| 4 | Artificial Intelligence, Scientific Discovery, and Product Innovation | Toner-Rodgers | 2024 | arXiv 2412.17866（已撤回） | arXiv:2412.17866 | — | **排除（已撤回）**：MIT 官方声明数据造假、arXiv 已撤稿，导师 Acemoglu/Autor 声明"不应采信"，不能作为证据 |

## 去重与版本关系

- Daniotti et al. (2026)：*Science* 期刊版与机构知识库（real.mtak.hu、Corvinus、unipub）开放 PDF 为同一研究，算一篇，仅归档期刊版。
- Otis et al. (2024)：HBS WP 24-042、SSRN 4671369、eScholarship 版为同一研究，算一篇。
- Toner-Rodgers (2024)：arXiv 版与 NBER 会议论文版为同一研究，且已被撤回，不归档、仅作证据甄别记录。

## 零结果 / 重复 / 访问受限记录

- **撤回记录（重要）**：Toner-Rodgers (2024) 一度是"AI 拉大差距"最轰动的证据（前 10% 科学家 +81%、底部 1/3 无收益，被 *Nature*/*WSJ* 报道、Acemoglu/Autor 背书），但经核实：MIT 于 2025 年 5 月发布声明称"对数据来源、可靠性、有效性及结论真实性均缺乏信心"，arXiv 已撤稿，作者已离开 MIT。**本系统据此将其排除出证据库，并在备忘录中如实记录这一"证据甄别"过程。**
- 无访问受限导致的证据缺失；Daniotti 与 Otis 均有开放全文，可回查。
- 就业维度的 Hosseini & Lichtinger (2025) 仅获取到二手报道与摘要，标注"摘要级"，如需引用其量化结论需进一步回原文核对。
