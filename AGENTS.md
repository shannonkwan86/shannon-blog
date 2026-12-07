# AGENTS.md

## 项目概况

- 这是一个使用 Astro、Svelte、TypeScript 和 pnpm 的 Mizuki 博客项目。
- 页面和组件主要位于 `src/`；项目说明和内容约定位于 `docs/`。
- 内容可能通过独立仓库同步到 `content/`，详见 `docs/CONTENT_REPOSITORY.md` 和 `docs/CONTENT_SEPARATION.md`。

## Git 学习与提交规范

> AGENTS.md: 在做任何 git 操作之前，都逐个文件检查变化，并为我（新手）解释是否符合 best practice，为什么，以及相关的概念。

每次准备执行 Git 操作时，按以下范式执行并给出简短解释：

1. **逐文件检查状态**：
   - 运行 `git status --short`（存在未跟踪目录时加 `-uall`），说明每个新增、修改、删除或未跟踪文件的含义。
   - 对相关文件运行 `git diff -- <file>`；暂存区不为空时同时运行 `git diff --cached -- <file>`。
   - 确认不把生成文件、密钥、`.env`、依赖目录或独立内容仓库的内部变化误加入本项目提交。
2. **精确暂存，保持原子提交**：
   - 使用 `git add <file>` 精确添加目标文件，避免直接使用 `git add .` 或 `git add -A` 误带无关变更。
   - 一次提交只做一件事（原子提交）。
3. **语义化提交信息（Conventional Commits）**：
   - 优先使用 `<type>(<scope>): <subject>` 格式（如 `chore(skills): ...`、`docs(posts): ...`、`feat(ui): ...`），简明说明类型、范围与意图。
4. **提交与推送分离**：
   - 用户说「提交」时只做本地 `git add` + `git commit`，不擅自 `git push`；待用户明确要求「推送」后再推。
   - 执行 `git push` 前，先用 `git log origin/<branch>..HEAD --stat` 核对待推送的提交和文件范围。
5. **概念与可逆性说明**：
   - 说明当前变化位于工作区、暂存区、本地分支还是远程仓库，以及下一步操作的目的。
   - 涉及 `git add`、`git commit`、`git push`、`git reset`、`git checkout`、`git restore`、`git rebase` 或删除操作时，说明影响与可逆性（例如：未推送的本地提交可用 `git restore --staged` / `git commit --amend` / `git reset --soft HEAD~1` 调整；已推送到远程的提交优先用 `git revert` 撤销，不强推改写历史）。
6. 用户明确要求 Git 操作时可以直接执行，但仍须先完成上述检查并附上说明。

## 开发约定

- 使用 `pnpm`，不要混用 npm、Yarn 或 Bun。
- 修改代码后优先运行 `pnpm run check`；TypeScript 类型检查可运行 `pnpm run type-check`。
- `pnpm run lint` 和 `pnpm run format` 带有 `--write`，会修改文件；运行后必须重新检查 diff。
- `pnpm run dev` 和 `pnpm run build` 会触发内容同步。`scripts/sync-content.js` 可能执行 `stash`、`fetch`、分支切换和 `reset --hard`，运行前先确认内容仓库状态及环境变量。
- `pnpm run build` 还会更新动漫数据、生成 Pagefind 索引并压缩字体；除非任务需要，不要用它作为轻量验证命令。
- 内容文章遵循 `docs/CONTENT_AUTHORING.md`；分类使用项目当前定义的分类，标签使用具体主题且通常控制在 0–3 个。

## 修改和验证

- 先阅读相关文件和文档，再修改；保持变更范围最小，不做无关重构或全仓格式化。
- 完成后报告修改的文件、原因、运行过的验证命令及结果。
- 如果命令会联网、写入独立仓库、覆盖本地修改或产生不可逆影响，先明确说明风险。
