---
name: blog-algo-writing
description: >-
  Collaborative workflow for writing algorithm and LeetCode problem-solving blog
  posts in shannon-blog. Use when the user wants to scaffold a new algorithm
  blog post, dictate problem ideas step by step, incorporate debugging or
  interview pitfalls, review handwritten sections, or publish the post.
---

# 算法刷题博客协作写作规范

本 Skill 固化在 `shannon-blog` 中通过「先建骨架 → 逐步口述 → 润色复盘 → 提交发布」协作编写算法博客的流程与约束。

## 1. 创建文章骨架

1. 遵循根目录 `CLAUDE.md` 与 `docs/CONTENT_AUTHORING.md`：
   - 路径：`src/content/posts/<slug>/index.md`（小写英文 + 连字符）。
   - Frontmatter：`published` 用当天日期，`lang: zh-CN`，初始 `draft: true`。
   - **标签精简**：只放 1 个核心主题标签（如 `["单调栈"]`），不堆砌 `栈`、`LeetCode` 等宽泛或重复标签。
   - **分类**：优先使用项目已有分类（算法/刷题通常为 `XCPC`）；若需新分类须先确认并同步更新 `docs/CONTENT_AUTHORING.md`。
2. 默认骨架结构：`## 引言` → `## 核心思路` → `## 题目总览`（表格）→ `## 题解` → `## 总结`。
3. 建好骨架后，如用户需要同步查看/手写，可用 `code <file>` 在 VS Code 中打开。

## 2. 逐步口述写入（核心写作约束）

- **重思路、少变量名**：禁止堆砌代码变量名和琐碎实现细节（如 `temperatures[i]`、`st.back()`、`ans[j] = i - j`）。用自然直白的中文讲清逻辑，以「**日后重看一遍就能立刻看懂思路**」为第一标准。
- **不主动贴代码**：除非用户明确要求，否则保持纯思路文字讲解。
- **单题固定结构**：
  - `### LC XXX. 题目名称`
  - `**题目链接：**`（去掉 `/description/` 等多余路径后缀）
  - 可选引用块标注背景（如面试真题）
  - `**题意：**` 一句话说清
  - `**思路：**` 分点陈述核心直觉与边界逻辑
  - 可选 `**面试时踩过的坑：**` / `**写代码时踩过的坑：**`
  - `**复杂度：**` 使用 KaTeX 格式（如 `$O(n)$`）
- **同步总览表**：每新增一道题，同步更新顶部 `## 题目总览` 表格。

## 3. 引入外部复盘素材

- 当用户给出历史对话 ID（读取 `~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`）或贴入面试复盘报告时：
  - 只提炼与**本题算法思维、解题顺序和写代码踩坑**强相关的内容；
  - 过滤掉无关技术栈细节，同样遵守「少变量名、重思路」原则。

## 4. 审阅用户手写内容

- 用户手动修改或补写段落后，先读取最新文件再给建议。
- 尊重用户原有的简洁语气与个人风格（如收尾习惯），只针对以下三点提轻量建议：
  1. 格式统一（KaTeX 公式、大小写、空行）；
  2. 消除语病或指代不清；
  3. 补齐关键逻辑闭环。
- 未经确认不擅自重写用户手写段落。

## 5. 提交与发布

- 确认发布状态（`draft: false`）。
- 执行任何 Git 操作前，严格遵循 `AGENTS.md` 中的 Git 学习规则（逐文件检查 `git status --short` / `git diff`，说明工作区、暂存区、提交与可逆性）。
- 用户说「提交」时只做本地 `git add <file>` + `git commit`，不擅自 `git push`；待用户明确要求「推送」后再推。
