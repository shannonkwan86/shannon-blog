---
title: "Markdown 语法速查手册"
published: 2026-12-07
description: "涵盖标准 Markdown、GFM 以及本博客（Mizuki / Astro）专属扩展语法的自查手册。"
tags: ["Markdown", "Astro"]
category: ""
draft: true
lang: zh-CN
---

这篇笔记用于日常写博客时快速查阅 Markdown 语法，分为四个部分：**基础语法（CommonMark）**、**GFM 扩展**、**本博客专属扩展**以及 **Frontmatter 常用字段**。

<!-- more -->

## 一、基础语法（CommonMark）

### 1. 标题

使用 1–6 个 `#` 加一个空格表示一到六级标题（文章正文中建议从 `##` 开始，保留 `#` 给文章标题）：

```markdown
# 一级标题
## 二级标题
### 三级标题
#### 四级标题
##### 五级标题
###### 六级标题
```

### 2. 段落与换行

- **分段**：两个段落之间留一个空行。
- **段内强制换行**：在行尾加两个空格，或在行尾加一个反斜杠 `\`。

```markdown
第一段文字。

第二段第一行\
第二段第二行（段内换行）
```

### 3. 文本样式

| 语法 | 渲染效果 | 说明 |
| :--- | :--- | :--- |
| `**粗体**` 或 `__粗体__` | **粗体** | 推荐使用 `**` |
| `*斜体*` 或 `_斜体_` | *斜体* | 推荐使用 `*` |
| `***粗斜体***` | ***粗斜体*** | 粗体 + 斜体 |
| `` `行内代码` `` | `行内代码` | 代码片段或变量名 |
| `~~删除线~~` | ~~删除线~~ | GFM 扩展 |

:::tip
如果行内代码本身包含反引号 `` ` ``，可以用双反引号包裹，例如 `` `` `code` `` ``。
:::

### 4. 列表

#### 无序列表

使用 `-`、`*` 或 `+` 加空格，缩进 2 或 4 个空格表示嵌套：

```markdown
- 第一项
- 第二项
  - 子项 A
  - 子项 B
- 第三项
```

效果：

- 第一项
- 第二项
  - 子项 A
  - 子项 B
- 第三项

#### 有序列表

使用 `数字.` 加空格：

```markdown
1. 第一步
2. 第二步
   1. 子步骤 1
   2. 子步骤 2
3. 第三步
```

### 5. 引用

使用 `>` 开头，支持嵌套与多段内容：

```markdown
> 一级引用
>
> > 嵌套引用
```

效果：

> 一级引用
>
> > 嵌套引用

### 6. 链接与图片

```markdown
<!-- 行内链接 -->
[Astro 官网](https://astro.build)
[带悬停提示的链接](https://astro.build "Astro Framework")

<!-- 自动链接 -->
<https://astro.build>

<!-- 引用式链接（适合多次复用同一个 URL） -->
参考 [Markdown 指南][md-guide]。

[md-guide]: https://www.markdownguide.org

<!-- 图片 -->
![替代文本](./cover.webp "可选图片标题")
```

### 7. 分割线

单独一行输入三个及以上的 `-`、`*` 或 `_`（推荐 `---`，注意与上方文本空一行，避免被解析为二级标题）：

```markdown
---
```

---

### 8. 转义字符

在特殊符号前加反斜杠 `\` 可以原样显示，常见需要转义的字符有：

`\` `` ` `` `*` `_` `{` `}` `[` `]` `(` `)` `#` `+` `-` `.` `!` `|` `$`

例如：`\*不会变成斜体\*` → \*不会变成斜体\*。

---

## 二、GFM 扩展语法

GitHub Flavored Markdown 在标准 Markdown 基础上补充了写作中最常用的扩展：

### 1. 表格

使用 `|` 分隔列，第二行用 `-` 和 `:` 控制对齐方式：

```markdown
| 左对齐 | 居中对齐 | 右对齐 |
| :--- | :---: | ---: |
| 单元格 1 | 单元格 2 | 100 |
| 单元格 3 | 单元格 4 | 200 |
```

效果：

| 左对齐 | 居中对齐 | 右对齐 |
| :--- | :---: | ---: |
| 单元格 1 | 单元格 2 | 100 |
| 单元格 3 | 单元格 4 | 200 |

### 2. 任务列表

```markdown
- [x] 已完成的事项
- [ ] 待完成的事项
```

效果：

- [x] 已完成的事项
- [ ] 待完成的事项

### 3. 围栏代码块

用三个反引号 ```` ``` ```` 包裹，并在开头标明语言（如 `cpp`、`python`、`ts`、`bash`、`json`）：

````markdown
```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello, Markdown!" << '\n';
    return 0;
}
```
````

### 4. 脚注

```markdown
这是一句带脚注的话[^1]。

[^1]: 这里是脚注的具体解释。
```

---

## 三、本博客专属扩展（Mizuki / Astro）

以下是当前博客配置（`astro.config.mjs`）已启用的增强语法：

### 1. Expressive Code 增强代码块

博客使用 `astro-expressive-code`，支持以下常用元信息参数：

- **显示文件名 / 标题**：`title="hello.cpp"`
- **关闭行号**：`showLineNumbers=false`
- **行高亮 / 增删标记**：`{2}`、`ins={3}`、`del={4}`
- **关键字高亮**：`"target"`
- **代码折叠**：`collapse={2-4}`

写法示例：

````markdown
```ts title="demo.ts" {2} ins={4} del={3}
function greet(name: string) {
  const prefix = "Hello";
  console.log(prefix + name);
  console.log(`${prefix}, ${name}!`);
}
```
````

渲染效果：

```ts title="demo.ts" {2} ins={4} del={3}
function greet(name: string) {
  const prefix = "Hello";
  console.log(prefix + name);
  console.log(`${prefix}, ${name}!`);
}
```

### 2. LaTeX 数学公式（KaTeX）

- **行内公式**：用单个 `$...$` 包裹，例如 `$O(n \log n)$` → $O(n \log n)$。
- **块级公式**：用 `$$...$$` 独占一行包裹：

```markdown
$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$
```

渲染效果：

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

### 3. 提示框（Admonitions / Alerts）

支持五种类型：`note`、`tip`、`important`、`warning`、`caution`，提供两种等价写法：

#### 写法 A：指令语法（支持自定义标题）

```markdown
:::note
这是一条普通提示。
:::

:::tip[自定义标题]
可以通过 `[标题]` 覆盖默认标题。
:::
```

#### 写法 B：GitHub Alerts 语法

```markdown
> [!NOTE]
> 补充说明或背景信息。

> [!TIP]
> 实用建议或技巧。

> [!IMPORTANT]
> 必须关注的关键信息。

> [!WARNING]
> 潜在风险或注意事项。

> [!CAUTION]
> 高风险操作警告。
```

渲染效果：

:::note
这是一条 `note` 提示框。
:::

:::tip[自定义标题]
这是一条带自定义标题的 `tip` 提示框。
:::

:::important
这是一条 `important` 提示框。
:::

:::warning
这是一条 `warning` 提示框。
:::

:::caution
这是一条 `caution` 提示框。
:::

### 4. Mermaid 图表

使用 `mermaid` 语言标识的代码块会自动渲染为图表：

````markdown
```mermaid
flowchart LR
    A[写 Markdown] --> B[Astro 构建]
    B --> C[静态站点部署]
```
````

渲染效果：

```mermaid
flowchart LR
    A[写 Markdown] --> B[Astro 构建]
    B --> C[静态站点部署]
```

### 5. GitHub 仓库卡片

使用叶子指令 `::github{repo="owner/repo"}` 渲染动态仓库卡片：

```markdown
::github{repo="withastro/astro"}
```

渲染效果：

::github{repo="withastro/astro"}

### 6. 图片宽度控制与居中图注

在图片 `alt` 文本末尾加上 ` w-百分比%`（注意前面有一个空格），会自动居中显示；如果同时提供了引号内的 `title`，还会渲染为居中图注（`<figcaption>`）：

```markdown
![架构图 w-60%](./diagram.png "系统整体架构示意图")
```

### 7. 手动文章摘要分隔符

在正文任意位置插入 `<!-- more -->`，列表页的摘要会截取该标记之前的内容；不写时默认取第一段非空文字。

### 8. 常用原生 HTML 补充

Markdown 允许直接内嵌部分 HTML 标签，适合以下场景：

```html
<!-- 折叠面板 -->
<details>
<summary>点击展开详细内容</summary>

这里是折叠区域里的内容（注意 `<summary>` 后空一行才能正常解析内部 Markdown）。

</details>

<!-- 快捷键样式 -->
<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>

<!-- 上下标与高亮 -->
H<sub>2</sub>O、2<sup>10</sup> = 1024、<mark>重点文字</mark>
```

效果：

<details>
<summary>点击展开详细内容</summary>

这里是折叠区域里的内容，支持 **加粗** 与 `代码`。

</details>

快捷键：<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>；上下标：H<sub>2</sub>O、2<sup>10</sup> = 1024；高亮：<mark>重点文字</mark>。

---

## 四、文章 Frontmatter 速查

新建文章放在 `src/content/posts/<slug>/index.md`，顶部使用 YAML Frontmatter：

```yaml
---
title: "文章标题"
published: 2026-12-07
updated: 2026-12-07       # 可选，更新日期
description: "一句话简介"  # 可选，用于卡片和 SEO
image: "./cover.webp"     # 可选，封面图
tags: ["标签1", "标签2"]   # 建议 0-3 个具体主题标签
category: "分类名"        # 单个分类
draft: false              # true 时不发布
pinned: false             # true 时置顶
lang: zh-CN               # 可选
---
```
