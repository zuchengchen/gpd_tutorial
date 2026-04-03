# GPD Tutorial

《Get Physics Done 从入门到精通》中文教程书稿，使用 LaTeX 编写，面向希望从零基础逐步建立物理科研 AI 工作流的读者。

本仓库当前内容是一份可编译的教程项目，默认主线围绕 Codex 展开，同时在关键位置补充 Claude Code、Gemini CLI 和 OpenCode 的对照说明。书稿强调从“能上手”走向“能稳定推进、验证与交付”的完整工作流，而不是把 GPD 当作黑箱式自动科研工具。

## 内容概览

- 介绍 GPD 的定位、适用边界与核心工作流
- 面向初学者解释终端、路径、runtime、安装与第一次运行
- 给出最小可运行示例与常用命令说明
- 覆盖 phase 拆分、验证设计、高级配置、论文产出等进阶主题

## 仓库结构

```text
.
├── main.tex
├── style.tex
├── frontmatter/
├── chapters/
├── appendices/
└── gpd_tutorial_prompt.md
```

- `main.tex`：文档入口，负责串联封面、前言、正文与附录
- `style.tex`：版式、颜色、提示框、代码块等统一样式定义
- `frontmatter/`：封面与前言
- `chapters/`：教程正文各章节
- `appendices/`：附录内容
- `gpd_tutorial_prompt.md`：用于生成和约束教程内容的原始提示语

## 编译方式

本项目使用 `ctexbook`，默认建议使用 XeLaTeX 编译。

如果你安装了 `latexmk`，推荐使用：

```bash
latexmk -xelatex main.tex
```

如果只使用 XeLaTeX，也可以手动运行：

```bash
xelatex main.tex
xelatex main.tex
```

编译完成后会在仓库根目录生成 `main.pdf`。

## 依赖建议

建议本地具备以下 TeX 能力：

- XeLaTeX
- `ctex` 宏包
- `tikz`
- `tcolorbox`
- `listings`

通常使用较完整的 TeX Live 或 MacTeX 安装即可满足需求。

## 写作边界

这份教程以 Get Physics Done 官方公开信息为事实边界整理而成。当前书稿写作约束中明确记录：

- 项目名为 Get Physics Done（GPD）
- 公开仓库为 `psi-oss/get-physics-done`
- 写作核对基准日期为 2026 年 3 月 30 日
- 当某些命令、参数或输出可能随版本变化时，应以官方 README 或帮助输出为准

## 当前状态

仓库已包含完整书稿源码，并可在本地编译生成 PDF。构建过程中产生的常见 LaTeX 中间文件已在 `.gitignore` 中排除。
