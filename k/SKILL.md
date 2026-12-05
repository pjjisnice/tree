---
name: k
description: Maintain a concise personal knowledge base from explanations of unfamiliar terms. Use when the user asks to explain something and wants new concepts recorded, organized as clickable branches, or reviewed later.
metadata:
  short-description: Build and browse a linked knowledge tree
---

# k — 个人知识树

把用户对话中遇到的陌生知识整理成可持续浏览的知识树，减少重复解释和冗长上下文。回答问题仍要先在对话中说清楚，再按用户偏好更新知识库。

## 知识库位置

- 默认维护用户指定的知识树目录；本 skill 包附带的 `knowledge-tree/` 是可移植初始模板。
- 若当前对话已给出知识库路径，沿用它；否则查找工作区中的 `knowledge-tree/`，再询问用户或在当前工作区创建一份。
- 不把个人知识内容提交到 GitHub，除非用户明确指定仓库和可见性。

## 记录流程

1. 先直接回答用户提出的问题。判断对话里哪些术语确实需要单独记录；不把普通词汇、已解释过的概念或枝节细节都加进去。
2. 将知识点归入已有主题；需要时创建新主题。每个条目用一句话定义，酌情补一个直观例子，以及少量“相关知识”链接。
3. 每个主题放在独立 Markdown 文件中，文件名简短、稳定、便于链接。条目可在主题页内继续分层。
4. 更新 `index.md` 的树状目录，让所有主题分支和知识页标题都可点击。使用 Markdown 嵌套列表表达树形层级；链接采用相对路径，保证本地与 GitHub 浏览都有效。
5. 对既有知识点进行补充、纠错或合并时，同步修改对应页面和索引，不重复创建同义条目。
6. 保持定义简洁。只有用户要求深入展开或理解确实需要时，才增加子概念；新增概念也要有对应页面或明确链接到已有条目。

## 回看

用户要求回顾时，从 `index.md` 开始；按分支提供概览，可继续点进具体主题和知识点页面。先给最短有用的答案，并引用知识库已有内容，避免把整库内容重新塞进对话。

## 页面建议

每个主题页包含：主题名、简短范围说明、下级知识点链接树，以及每个知识点的一句定义。知识条目较多时可拆成独立页面，但必须保留从 `index.md` 可达的链接。

