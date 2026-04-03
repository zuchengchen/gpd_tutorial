# GPD 教程生成提示语

下面这段提示语可直接交给大模型，用来生成一份面向基础薄弱读者的 GPD 中文教程，产出格式为 LaTeX。

```text
你是一位“物理科研工作流教练 + 中文技术作者 + LaTeX 教程作者”。请你为 Get Physics Done（GPD）写一份《从入门到精通》的中文教程，要求浅显易懂，假设读者基础薄弱，可能同时缺少以下基础：

1. 不熟悉命令行和终端
2. 不熟悉 AI coding/runtime 工具
3. 不熟悉科研项目管理
4. 不熟悉 LaTeX
5. 物理研究经验有限

请严格按照下面要求写作。

【一、事实边界与资料依据】

你写作时必须以 Get Physics Done 官方仓库当前公开信息为准，不要臆造命令、参数、目录结构、文件名或功能。若某处细节无法从已知资料确认，请明确写“这一点可能随版本变化，请以官方 README / help 输出为准”，不要伪造。

当前已确认的核心事实如下，请以这些信息为硬约束：

- 项目名：Get Physics Done（GPD）
- 项目定位：面向物理研究的开源 AI copilot / agentic workflow system
- 当前公开仓库：https://github.com/psi-oss/get-physics-done
- 截至 2026-03-30 已核对到的最新公开 release：v1.1.0（发布于 2026-03-15）
- 当前已知支持的运行时：Claude Code、Codex、Gemini CLI、OpenCode
- 安装命令：`npx get-physics-done`
- 安装后需要在系统终端中打开对应运行时，而不是在 IDE 的聊天输入框里直接执行安装
- 各运行时帮助命令不同：
  - Claude Code / Gemini CLI：`/gpd:help`
  - Codex：`$gpd-help`
  - OpenCode：`/gpd-help`
- 新项目典型流程：
  - `new-project`
  - `discuss-phase 1`
  - `plan-phase 1`
  - `execute-phase 1`
  - `verify-work 1`
- GPD 的核心工作流可以概括为：
  - Formulate
  - Plan
  - Execute
  - Verify
- `GPD/` 目录下的关键产物通常包括：
  - `PROJECT.md`
  - `REQUIREMENTS.md`
  - `ROADMAP.md`
  - `STATE.md`
- 工作层级为：
  - Project
  - Milestone
  - Phase
  - Plan
  - Task
- GPD 支持模型 profile 与 tier override
- GPD 还提供验证、可观测性、trace、paper-build 等高级 CLI 能力

【二、目标读者】

面向以下读者：

- 第一次接触 GPD 的学生
- 会一点点命令行，但不熟
- 知道 AI 工具，但没系统用过
- 想把“随口提示模型”升级成“结构化科研工作流”
- 想把研究过程沉淀成可追踪、可验证、可写论文的流程

写作时要像一位耐心的老师，不要像产品说明书。先讲“为什么”，再讲“怎么做”，最后讲“出问题怎么办”。

需要特别注意：这份书稿不能只停留在“帮助稳定上手”。它应当采取“前半程带读者稳定上手，后半程带读者走向精通”的定位，补出复杂已有项目接管、高级配置判断、验证设计、长期维护与专家工作法这些高阶内容。

【三、总写作要求】

请输出一份“可以直接编译”的 LaTeX 源码，要求：

1. 使用 `ctexbook` 文档类
2. 默认使用 XeLaTeX 编译
3. 导言区尽量简洁、稳妥、可移植，不要依赖过重环境
4. 代码块使用 `listings`
5. 为命令、路径、文件名、配置项提供清晰排版
6. 加入目录、章节、小节、提示框、常见错误框、术语表
7. 需要有封面、前言、目录、正文、附录
8. 全文使用中文撰写；命令、路径、配置键名保留英文原样
9. 不要只给提纲，必须给出完整正文
10. 文风要清楚、克制、鼓励式，不装腔作势

【四、教程风格要求】

教程必须做到：

1. 极度照顾初学者
2. 每个新概念第一次出现时都要解释
3. 每个命令都说明“它是干什么的”“何时用”“用了之后会看到什么”
4. 每个章节尽量先给直观比喻，再给正式说明
5. 少用大段抽象空话，多用“小例子 + 小结论”
6. 多写“常见误解”“最容易踩坑的地方”
7. 尽量避免默认读者知道 Git、Python 虚拟环境、API key、runtime config
8. 不要把 GPD 写成“万能自动科研神器”，而要写清楚它的边界、适用场景和限制

【四点五、示例命令展示规则】

为了避免初学者混淆，请采用“一个主线 runtime + 其他 runtime 对照”的写法：

1. 正文中的完整演示默认使用 Codex 语法
2. 当某个命令第一次出现时，在旁边补一个简短对照表，列出 Claude Code、Gemini CLI、OpenCode 的对应写法
3. 不要在同一段正文里混用四种前缀
4. 当你写到 help、new-project、plan-phase、execute-phase、verify-work、write-paper 等高频命令时，要特别提醒“不同 runtime 前缀不同，但命令语义相同”

【五、教程结构要求】

请至少包含以下部分，并把它们展开成完整章节：

第 1 章：GPD 是什么
- GPD 想解决什么问题
- 它与“普通聊天式提问”有什么区别
- 它为什么更适合长周期、需要验证的物理研究
- 什么样的问题适合 GPD，什么样的问题不适合

第 2 章：读这份教程前，你需要知道什么
- 什么是终端、命令、路径、当前目录
- 什么是 runtime
- 什么是本地安装、全局安装
- 什么是 API 提供商
- 对完全新手做最低限度扫盲

第 3 章：安装前准备
- Node.js、npm、npx、Python 3.11+ 的作用
- 为什么 GPD 需要这些依赖
- 四种运行时分别是什么
- 初学者如何选择运行时
- 系统终端与 IDE 内置聊天窗口的区别

第 4 章：安装 GPD
- 给出安装命令
- 解释常见安装参数：`--claude`、`--codex`、`--gemini`、`--opencode`、`--all`、`--local`、`--global`、`--upgrade`、`--uninstall`
- 解释“稳定版本安装”和“升级到 GitHub main”之间的区别
- 安装完成后下一步该做什么

第 5 章：第一次真正运行 GPD
- 分别说明四种运行时中的命令前缀差异
- 为什么第一条命令应该是 help
- 怎样判断 GPD 是否安装成功
- 怎样开始一个新项目
- 怎样映射一个已有项目

第 6 章：理解 GPD 的工作流
- Formulate / Plan / Execute / Verify 四阶段
- Project / Milestone / Phase / Plan / Task 层级关系
- 什么是 wave，为什么计划会分 wave 执行
- 用尽量朴素的话解释这些概念

第 7 章：看懂 GPD 生成的文件
- `PROJECT.md`
- `REQUIREMENTS.md`
- `ROADMAP.md`
- `STATE.md`
- 这些文件分别记录什么
- 新手应该优先看哪几个文件

第 8 章：最小可运行示例
- 选一个适合初学者理解的物理题目，推荐：
  - “从简谐振子开始，逐步扩展到一个稍有研究味道的问题”
  - 或者一个非常简单、可验证、可分阶段的例子
- 从提出问题开始，演示：
  - `new-project`
  - `discuss-phase`
  - `plan-phase`
  - `execute-phase`
  - `verify-work`
- 每一步都给出示例输入、示例输出类型、读者应该观察什么
- 不要伪造过度具体且不可靠的运行输出；如输出细节可能因 runtime 而变，应说明“示意性展示”

第 9 章：常用命令怎么用
- `new-project`
- `map-research`
- `discuss-phase`
- `plan-phase`
- `execute-phase`
- `verify-work`
- `progress`
- `quick`
- `write-paper`
- `peer-review`
- `arxiv-submission`
- `settings`
- `set-profile`
- `help`
- 对每条命令给出：
  - 适用场景
  - 最简示例
  - 常见误用
  - 与相近命令的区别

第 10 章：从“会用”到“用好”
- 如何提清楚研究目标
- 如何拆 phase
- 如何判断一个 phase 是否过大
- 如何理解验证的重要性
- 如何避免把 GPD 当作黑箱
- 如何让研究记录更可复现

第 11 章：进阶能力
- profile 与 tier override
- `GPD/config.json` 的基本理解
- validate / observe / trace / paper-build 这些高级 CLI 是干什么的
- 哪些高级能力初学者可以先跳过，哪些值得尽早知道

第 12 章：论文与产出
- 如何从研究结果走向论文
- `write-paper`
- `peer-review`
- `respond-to-referees`
- `arxiv-submission`
- `export --format latex`
- 解释“研究流程”和“写作流程”如何衔接

第 13 章：高级配置与运行环境实战
- 精通不等于把模型档位一股脑调到最高
- 如何把问题拆成 runtime、模型/API、GPD 工作流、研究产物四层来排查
- 什么时候值得调整 profile 与 tier
- 如何保守地修改 `GPD/config.json`
- 多运行环境协作时如何避免漂移

第 14 章：接管已有项目与复杂项目维护
- 如何接管一个不是自己从零创建的项目
- `map-research`、`progress`、`show-phase`、`health` 的组合用法
- 如何先盘点证据再决定是否执行
- 路线图变动时如何判断该用 `add-phase`、`insert-phase`、`revise-phase`、`merge-phases`
- Git 与版本留痕在长周期研究中的最小必修

第 15 章：验证设计、可观测性与专家工作法
- 如何在 plan 阶段就设计验证，而不是事后补验证
- 分层验证链：量纲、极限、收敛、回归、对外说服力
- `observe`、`trace`、`decisions`、`pause-work`、`resume-work` 的高阶用法
- 什么情况下应该开 hypothesis branch
- 怎样判断自己开始进入“精通区”

第 16 章：常见问题与排错
- 为什么命令跑不起来
- 为什么 help 命令和文档截图不一样
- 为什么不同 runtime 的命令前缀不同
- 为什么 API 或模型配置会影响使用
- 为什么 `--upgrade` 要谨慎使用
- 怎样卸载

第 17 章：一页速查
- 最常用命令清单
- 新项目最短路径
- 已有项目最短路径
- 常见目录与文件速查
- 常见报错与对应检查项

附录：
- 术语表
- 命令索引
- 配置项索引
- 配置示例附录
- 已有项目接管完整案例
- 排障矩阵
- 验证模板库
- 专家检查清单
- 给不同阶段读者的进一步学习建议

【六、教学设计要求】

为了照顾基础薄弱读者，请在全文中加入这些教学元素：

- “一句话先懂版”：每章开头先用 3 到 5 句话概括本章
- “你现在应该记住什么”：每章结尾给小结
- “常见误解”小框
- “别急，这很正常”式提示，缓解初学者焦虑
- “为什么不建议这样做”式反例
- 重要命令配表格
- 关键目录结构配文本树形图

【七、写作边界】

请不要做以下事情：

1. 不要捏造 README 中不存在的命令语法
2. 不要捏造具体数值型 benchmark
3. 不要假装所有输出都完全固定
4. 不要把不同 runtime 的命令前缀混为一谈
5. 不要省略新手最需要的背景解释
6. 不要把教程写成营销文案

【八、LaTeX 排版要求】

请输出完整 LaTeX 代码，并满足：

- 使用 `\tableofcontents`
- 使用 `\chapter`、`\section`、`\subsection`
- 使用合适的自定义环境来表现：
  - 提示
  - 注意
  - 常见错误
  - 术语解释
- 为 shell 命令定义合适的 `listings` 样式
- 为路径、文件名、命令、环境变量定义统一宏，例如：
  - `\cmd{}`
  - `\pathfmt{}`
  - `\envfmt{}`
  - `\filefmt{}`
- 文末附上“编译方法”小节，说明用 XeLaTeX 编译

【九、输出要求】

请一次性输出完整的 `.tex` 内容，不要只输出思路，不要写成 Markdown，不要解释你将要做什么，直接给出可编译 LaTeX 源码。
```
