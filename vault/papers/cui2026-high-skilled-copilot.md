---
title: The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers
authors: Kevin Zheyuan Cui, Mert Demirer, Sonia Jaffe, Leon Musolff, Sida Peng, Tobias Salz
year: 2026
doi: 10.1287/mnsc.2025.00535
version: 期刊版
access: 全文（MIT 经济学系 PDF 开放；本轮精读引言与摘要）
tags: [生成式AI, Copilot, 软件开发, 生产力, 高技能工作, 技能差距, 随机对照实验]
---

# The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers

## 来源与阅读范围
- 来源：*Management Science* 72(11): 9408-9420（2026）；工作稿见 MIT 经济学系 `draft_copilot_experiments.pdf`（Feb/Jun 2025）
- 实际阅读范围：全文精读，已核对 §4.2 Table 3（主结果，旧 28 页工作稿编号为 Table 2）与 §5 Figure 6（异质性）；页码为作者主页接近期刊版 PDF（38 页）文件页序

## 研究问题
生成式 AI（GitHub Copilot 编码助手）是否提升了**高技能知识工作者——软件开发者**的生产力？收益在"经验/资历"维度上如何分布：是低经验者获益更多（AI 拉平差距），还是高生产力者获益更多（AI 拉大差距）？

## 材料 / 样本 / 数据
- 在 **Microsoft、Accenture、一家匿名 Fortune 100 电子制造企业**三家公司的真实开发流程中开展**三个大规模随机对照实验**。
- 合计 **4,867 名软件开发者**（"just under five thousand"）。
- 实验由公司作为日常业务的一部分运行，以决定是否/多大程度采用 Copilot；实验持续 **2–8 个月**，结束后所有组均获得 Copilot 权限。
- 工具：Copilot，GitHub 与 OpenAI 联合开发的编码助手，提供智能代码补全。

## 方法
- 实证：随机分配开发者是否获得 Copilot 访问权（处理组 vs 对照组）。
- 首选估计：**工具变量回归（IV）**，以随机分配的访问权作为工具，估计"实际使用 Copilot"的因果效应。
- 结果变量：每周完成的 **Pull Requests（代码合并请求）数**为主（摘要用词 "completed tasks"）；次要结果包括**代码提交数（commits）**与**代码编译次数（builds）**。
- 异质性：按开发者经验（是否新入职 hire）、资历（job title 的 seniority）分层。
- 识别假设：随机分配保证工具变量外生性；使用一阶段/两阶段估计处理"并非所有获权限者都实际使用"的依从问题。

## 主要发现
- **主结果（§4.2，Table 3，第 12 页；旧 28 页工作稿编号为 Table 2）**：使用 Copilot 使每周完成的 Pull Requests 数增加 **26.08%（SE 10.3%），5% 显著**；代码编译次数 +**38.38%（SE 12.55%），1% 显著**。
- **次要结果**：代码提交数 +13.55%（SE 10.0%），**方向为正但不显著（无星号）**。
- **异质性（§5，Figure 6，第 16–17 页；本作业最关键）**：Copilot 的产出增益对**短任期、初级、低生产力**开发者更强——短任期 +27%~39% vs 长任期 +8%~13%，初级 +21%~40% vs 高级 +7%~16%。**但该异质性统计上不显著**：组间差异 p 值 0.13~0.65，作者原文自述 "noisy and not statistically significant at conventional levels"（§5 正文）与 "the difference is typically not statistically significant"（Figure 6 Notes）。
- 与文献对照：作者明确把结论归入"AI 帮助低能力/低经验者更多"的一类（同 [[brynjolfsson2023-generative-ai-at-work]]、[[noy-zhang2023-productivity-genai]]），并**主动点名反向证据**（Otis et al. 2024、Toner-Rodgers 2024 发现高生产力者获益最多），构成第二轮的靶子。

## 局限
- 三个实验各自噪声较大、结果不一，需合并数据才得到显著估计；单看某一实验未必显著。
- 异质性结论（低经验者增益更大）方向一致但**统计不显著**（p=0.13~0.65），证据强度弱于 [[brynjolfsson2023-generative-ai-at-work]] 与 [[noy-zhang2023-productivity-genai]] 的显著异质性。
- 只覆盖软件开发这一高技能职业，且三家公司均为大型科技/制造企业，向其他职业、其他规模企业推广需谨慎。
- 结果变量（完成任务数、commits、编译次数）是产出的代理指标，未必完全对应"工作质量/长期产出"。
- 无工资或就业结果，无法直接回答"AI 是否替代开发者"。

## 贡献
- 作者自述贡献：以**三个企业现场 RCT + 4867 名开发者**的规模，给出生成式 AI 提升高技能工作生产力的因果估计，并明确回答"AI 帮低经验者还是高生产力者更多"这一争论。
- 可用其他论文核实的贡献：主效应（+26.08% 生产力提升，5% 显著）可回原文核实；但「低经验者增益更大」的异质性**方向一致、统计不显著**，与 [[brynjolfsson2023-generative-ai-at-work]]、[[noy-zhang2023-productivity-genai]] 的显著异质性**证据强度不同**，交叉核实时须区分。其"主动引用反向证据（Otis 2024、Toner-Rodgers 2024）"这一点，可直接为第二轮补检提供引文线索。

## 与本研究问题的关系
这是三篇中**识别最干净、场景最"高技能"**的一篇，也最直接回答本研究问题：即便在高级知识工作中，生成式 AI 的收益方向仍偏向**低经验者**，但该异质性**统计不显著**——即"AI 拉平差距"在最高技能场景里的证据是三篇中最弱的，这一点本身构成研究边际的线索。它同时是全文精读对象与第二轮补检的锚点——文中点名的 Otis et al. 2024、Toner-Rodgers 2024 就是"最可能动摇首轮判断"的反向证据来源，归入 [[生成式AI与技能差距]]，并与 [[生成式AI与生产力]] 主题下的 [[brynjolfsson2023-generative-ai-at-work]]、[[noy-zhang2023-productivity-genai]] 构成证据链。
