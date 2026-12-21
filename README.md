# University Study Skills

一套面向大学生课程复习与期末备考的 AI Agent Skills（兼容 **Antigravity / Claude Code / Cursor / Codex / Gemini CLI** 等支持 `SKILL.md` 标准的工具）。

> Structured university study workflows for AI agents: slide-by-slide course PPT review (`ppt`) and question-by-question past exam paper study with PPT source tracing (`exam`).

---

## 包含的 Skills

| Skill | 定位 | 核心产出 |
| :--- | :--- | :--- |
| **`ppt`** | **PPT 逐页复习助手** — 严格按老师课件从前到后逐页精讲 | 工作区根目录自动维护 `plan.md`（缺页/选学核查 + 排期 + 勘误表）与 `example.md`（全课件例题精确页码索引） |
| **`exam`** | **期末真题逐题精讲与溯源助手** — 一道大题一轮精讲真题并回溯原课件 | 工作区根目录自动维护 `<试卷标识>_真题知识点溯源.md`（仅记知识点、PPT/习题精确页码、原题/改编标注与勘误） |

### 为什么好用？

- **`ppt`（课件逐页精讲）**
  - **自动排雷与跳过选学**：先扫描目录核查是否漏发必学 PPT，并自动跳过标注为 `optional` / `选学` 的章节。
  - **严格忠实原课件**：完全沿用老师 PPT 的符号体系与推导逻辑，**不额外布置课后作业题**，仅在发现原则性/本质性错误时纠偏登记。
  - **节奏可控 + 可断点续学**：每轮讲解 $\ge 10$ 页，随时打断追问，跨会话自动从 `plan.md` 接续。
- **`exam`（真题逐题精讲与溯源）**
  - **一道大题一轮**：杜绝一口气吐完全卷，讲完一题停下来等你消化或追问。
  - **独立验算抓答案勘误**：支持有答案 / 部分答案 / 无答案三种模式；即使有官方答案也会重新验算，抓出笔误立刻纠偏。
  - **全英文 / 中文卷自适应**：英文卷中文讲透原理，并直接给出源自老师 PPT 的英文标准踩分句。
  - **极简考前地图**：溯源 MD 绝不堆砌冗长解题过程，只保留知识点、精确 PPT/习题页码和原题/改编/超纲标签，考前 3 分钟速查。

---

## 安装方式

### 方式一：使用 Skills CLI 一键安装（推荐，跨工具通用）

适用于 Antigravity、Claude Code、Cursor、Codex、Gemini CLI 等主流 Agent：

```bash
# 安装全部 skills（ppt + exam）
npx skills add dangruiyuan/university-study-skills

# 或只安装其中一个
npx skills add dangruiyuan/university-study-skills@ppt
npx skills add dangruiyuan/university-study-skills@exam
```

### 方式二：作为 Antigravity 原生插件安装

将本仓库克隆到 Antigravity 的全局插件目录：

```bash
git clone https://github.com/dangruiyuan/university-study-skills.git ~/.gemini/config/plugins/university-study-skills
```

或在 `~/.gemini/config/plugins.json` 中指向本仓库所在父目录，即可在 Antigravity 中作为一个完整插件统一启用或关闭。

### 方式三：手动复制到项目或全局 Skills 目录

直接下载本仓库，将 `skills/ppt` 和 `skills/exam` 复制到：
- 项目级：`<你的项目>/.agents/skills/`
- 全局级：`~/.gemini/config/skills/` 或 `~/.agents/skills/`

---

## 使用示例

打开你的课程资料文件夹（包含课件 PDF/PPTX、课后习题、往年真题等）作为工作区，直接用自然语言调用：

### 1. 先用 `ppt` 过一遍课件

```text
用 ppt 技能复习 课件ppt/，范围是第 6 章到最后
```

```text
按 ppt 规则帮我核查 slides/ 里第 1–4 章是否缺页，生成 plan.md 和 example.md 后开始 Round 1
```

### 2. 再用 `exam` 刷往年真题

```text
用 exam 技能开始学习 2023-2024 试卷
```

```text
用 exam 刷一下 2425_期末A卷.pdf（没有答案），对照课件一道大题一道大题讲
```

```text
用 exam 继续刷昨天没刷完的那套真题
```

---

## 目录结构

```text
university-study-skills/
├── README.md
├── LICENSE
├── plugin.json
└── skills/
    ├── exam/
    │   └── SKILL.md
    └── ppt/
        └── SKILL.md
```

## License

[MIT](./LICENSE) © [dangruiyuan](https://github.com/dangruiyuan)
