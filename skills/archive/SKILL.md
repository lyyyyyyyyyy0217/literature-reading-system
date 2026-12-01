---
name: literature-archive
description: 维护文献索引、主题笔记与双向链接，检查重复归档
---

# 文献归档 Skill

## 输入
- 读取 `vault/papers/` 下的论文笔记。

## 处理规则
1. 索引：更新 `vault/index.md`，登记每篇论文及访问状态。
2. 分类：为共同主题或方法建立 `vault/topics/` 笔记，用 `[[双向链接]]` 关联论文笔记，链接处写明关系。
3. 查重：用 DOI、库内编号或题名+作者识别版本与重复项；重复论文只归档一篇，记录版本关系。
4. 核查：核对笔记条目数与索引条目数是否一致；在 Obsidian 反向链接面板核对一篇被引用笔记，记下实际的来源笔记与目标笔记。

## 输出
- 更新 `vault/index.md` 与 `vault/topics/`，核查结果写入 `records/run-log.md`。
