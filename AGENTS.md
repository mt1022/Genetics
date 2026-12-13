# AGENTS.md — 《遗传学》在线书撰写约定

本文件给后续写新章节、改现有章节的 AI 代理看。它不在 `book.chapters` 里，**不会被 Quarto 渲染**。

## 目录结构

```
book/
├── _quarto.yml          # 图书配置（章节、附录、part 都在这里登记）
├── index.qmd            # 欢迎页（许可、源码链接）
├── preface.qmd          # 前言
├── chNN_xxx.qmd         # 正文各章（ch01–ch08）
└── appendices/          # 附录，放子目录，不要堆在根目录
```

## 新增章节

1. 新建 `chNN_xxx.qmd`，front matter 只写 `title: "第N章 标题"`（正文不要再写一级标题）。
2. 在 `_quarto.yml` 的 `book.chapters` → `part: "正文"` 的 `chapters` 列表里按顺序加一行。
3. 正文从 `##` 开始，结尾固定三节：`## 本章小结`、`## 思考题`、`## 参考文献`。

## 新增附录

1. 文件放 `appendices/`，front matter 同样只写 `title`。
2. 在 `book.appendices` 下登记（可包在 `part:` 里），路径写 `appendices/xxx.qmd`。
3. 附录标题由 Quarto 自动加"附录 A/B/C - "前缀（见 `crossref`），**不要手写编号**。

## 标题与交叉引用

- **标题不写数字编号**（不写 `## 1.1 …`），只用 `##` / `###` 层级；增删小节不用维护编号。
- 需要被引用的小节加显式 id：`## 标题 {#sec-ch09-xxx}`。
- 引用写 `@sec-ch09-xxx`。**两侧紧贴汉字时不会被解析，必须留空格**；紧贴中文标点（，。；：、——（））可以不留。
- 不要开 `number-sections`（章节标题已是"第一章 …"，自动编号会重复）。

## 文风与内容

- 面向教科书读者：段落为主、少用列表，按"问题链"推进（现象 → 需要什么新概念 → 代价 → 留下什么问题）。
- 术语首次出现给英文原文，如"遗传（heredity，inheritance）"。
- 公式用 LaTeX（`$…$` / `$$…$$`），需联网加载 MathJax。
- 参考文献必须真实可查；出版年不确定就不写年份。
- 课件 PDF 提取的异体字（如"⻰""⻛"）要规范成简体。
- 涉及人物只写"授课教师"，不写姓名、邮箱、办公室等私人信息。

## 渲染与提交

- 改完执行 `quarto render`（应 13/13 或全部文件通过），确认 HTML 里没有 `quarto-unresolved-ref`、没有字面 `@sec-`。
- `_book/`、`_site/`、`.quarto/` 已在 `.gitignore`，不要提交；`LICENSE`（CC BY-NC 4.0，署名 mt1022）不要改动。
- 界面中文靠 `_quarto.yml` 顶层的 `lang: zh`，不要逐处手改 HTML。
