<div align="center">

<img src="assets/hero-banner.jpg" alt="Paper Deconstruction — Reverse-Engineer Target-Venue Papers into Reusable Writing Skills" width="100%" />

# Paper Deconstruction · 论文拆解与写作素材库

**从目标刊会范文中逆向拆解结构、逻辑、语言与版面，沉淀可检索写作素材库与你的专属写作 Skill**

简体中文 · [English](README_EN.md)

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-Codex_%7C_Claude_Code-2ea44f)](#快速开始) [![Zotero](https://img.shields.io/badge/Zotero-Local_Read--Only-cc2936)](#从本地-zotero-论文库直接拆解) [![Python](https://img.shields.io/badge/Python-3.10%2B_Stdlib-3776ab)](#本地统计与语言学量化脚本) [![Tests](https://img.shields.io/badge/Tests-38_Cases-brightgreen)](#验证与测试) [![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

*不做泛泛的 PDF 摘要，不给千篇一律的模板套话——支持直连本地 Zotero 论文库或按目标刊会选范文，拆成可回查、可量化、可迁移的写作方法论。*

[核心差异](#为什么不是又一个论文摘要工具) · [Zotero 本地直连](#从本地-zotero-论文库直接拆解) · [OSDI 实战演示](#三步看完整演示从三篇-osdi-范文到新摘要) · [工作流架构](#端到端工作流) · [核心能力](#核心能力) · [快速开始](#快速开始) · [量化脚本](#本地统计与语言学量化脚本) · [验证与测试](#验证与测试)

</div>

---

## 为什么不是又一个“论文摘要工具”？

写论文真正卡壳的，往往不是“看不懂这篇论文讲了什么”，而是 **“知道目标会议/期刊的范文写得好，却拆不出它为什么好，也迁移不到自己的实验材料上”**。

| 维度 | 普通 PDF 摘要 / 精读工具 | 通用论文写作 Prompt | **Paper Deconstruction** |
| :--- | :--- | :--- | :--- |
| **核心目标** | 帮你快速“读懂”内容 | 用固定套路直接“代写” | **逆向拆解目标刊会范文，用你的真实材料起草** |
| **选文方式** | 被动接收单篇 PDF | 无范文依据 | 按刊会、Track、年份、文章类型与研究设计匹配范文 |
| **拆解粒度** | 章节总结、公式解释 | 宏观 IMRaD 建议 | **结构骨架 + 逐段功能/删除损失 + 句链 + 四类功能句式 + 原图表微操** |
| **风格分析** | 主观感受（“更学术/更地道”） | 静态禁用词表 | **语料库语言学量化（Biber 67 维 + EMNLP 24 句法模板 + Hyland 元话语 + 依存距离）** |
| **长期沉淀** | 一次性对话，用完即散 | 静态 Prompt，难以迭代 | **本地可检索素材库 → 专属写作指南 → 一键编译为独立可复用写作 Skill** |
| **学术诚信边界** | 易混入模型脑补 | 易过度宣称或洗稿 | 严格区分**原文观察 / 分析推断 / 复用建议**，每条模板绑定**证据与统计条件** |

---

## 三步看完整演示：从三篇 OSDI 范文到新摘要

仓库内置完整可复现的端到端案例 [`examples/osdi-abstract-demo/`](examples/osdi-abstract-demo/README.md)：从三篇正式发表的 USENIX OSDI 论文出发，提炼系统论文摘要写法，生成独立写作 Skill，再为虚构系统 **StageReplay** 写出一段英文摘要。

<div align="center">
  <img src="assets/osdi-demo-showcase.svg" alt="OSDI to StageReplay 3-step workflow" width="100%" />
</div>

1. **[拆范文](examples/osdi-abstract-demo/deconstruction.md)**：对照 **TensorFlow（OSDI '16）**、**Ray（OSDI '18）** 和 **TVM（OSDI '18）**，记录章节骨架、逐句功能、段间衔接与图表依据。
2. **[生成独立写作 Skill](examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/SKILL.md)**：把范文观察归纳为「故障代价 → 状态表示与调度机制 → 控制变量对照与吞吐权衡」。[查看分节写作指南](examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/references/writing-guide.md)
3. **[用项目材料写摘要](examples/osdi-abstract-demo/abstract.md)**：只借范文写法，所有事实和数字来自 [项目输入材料](examples/osdi-abstract-demo/fictional-project.md)。

> **以下为虚构教学示例（系统、实验和数字均为虚构）：**
>
> *Median recovery time from failure to completed output was 18.4 s with StageReplay and 31.0 s with whole-job restart. Both runtimes matched the failure-free reference outputs in all 240 pairs. In separate failure-free runs, mean throughput was 78 jobs/min with StageReplay and 80 jobs/min with whole-job restart.*

<details>
<summary><b>展开对照：每句话分别借鉴了哪篇 OSDI 范文的写法？</b></summary>

| 摘要句子 | 采用的范文写法 | 本篇事实信息来源 |
| :--- | :--- | :--- |
| **第 1 句** | 像 **TVM** 一样，把背景直接收窄到一个可见的操作痛点 | 对照系统在单个 worker 故障时重启整个作业 |
| **第 2–3 句** | 像 **TensorFlow / Ray** 一样，先解释系统表示的对象，再说调度器如何使用它 | StageReplay 追踪可用阶段输出，调度器只重跑缺失阶段 |
| **第 4–7 句** | 像 **Ray / TVM** 一样，先交代比较对象与测量范围，再给出支撑结论与代价的数字 | 虚构的 240 对成对运行、恢复时间、输出一致性及无故障吞吐量 |

立即查看：[复现演示步骤](examples/osdi-abstract-demo/README.md#复现示例) · [安装并拆解自己的范文](#快速开始)

</details>

---

## 端到端工作流

```mermaid
flowchart LR
    A["1a. 投稿目标与研究方向\n(刊会 / Track / 年份 / 文体)"] --> B["2. 范文核验与正文确认\n(区分预印本 / 出版版 / 排除补充材料)"]
    Z["1b. 本地 Zotero 论文库\n(单篇 / 分类集合含子集合 / 全库)"] --> B
    B --> C["3. 四层深度拆解\n结构 → 逻辑 → 语言 → 细节"]
    C --> D["4. 本地可检索素材库\n(analysis.md + record.json + 原图表)"]
    C -. "可选英文量化" .-> E["语料库语言学画像\n(Biber 67 维 / POS 模板 / Hyland)"]
    D --> F["5. 按写作任务精准检索\n(结合真实实验材料起草)"]
    D --> G["6. 汇总专属写作指南\n(多篇横向对比 + 出处回查)"]
    E -. "草稿 Z-score 偏差定位" .-> F
    G -. "可选：一键编译" .-> H["独立可复用写作 Skill\n(私有数据留在原项目)"]
```

---

## 从本地 Zotero 论文库直接拆解

现在可以直接读取你电脑上的 **本地 Zotero 论文库**，免去手动翻找、复制和上传 PDF 的麻烦，支持三种拆解粒度：

| 拆解范围 | 直接这样说 | 处理规则与细节 |
| :--- | :--- | :--- |
| **拆指定论文** | `用 $paper-deconstruction 读取我的 Zotero 论文库，拆解《论文题名》。` | 支持完整/部分题名、DOI、8 位条目/附件 key，以及 `zotero://select/…`、`zotero://open-pdf/…` 链接 |
| **拆指定集合** | `用 $paper-deconstruction 读取我的 Zotero 论文库，拆解「多智能体/医疗」集合中的论文。` | 自动递归**包含所有子集合**，跨多个集合的同一条目**自动去重只处理一次**；同名集合可用层级路径或集合链接区分 |
| **拆全库** | `用 $paper-deconstruction 读取并拆解我的 Zotero 论文库。` | 省略范围即默认处理本地全库；批量任务自动跳过缺失/待核对条目并在交付时汇总清单 |

### 本地安全与正文核验机制

- **纯标准库只读访问，不改动 Zotero 原库**：[`scripts/zotero_local.py`](skills/paper-deconstruction/scripts/zotero_local.py) 仅依赖 Python 3.10+ 标准库，以 **SQLite 只读方式**直接查询本地 `~/Zotero/zotero.sqlite`（支持 `--data-dir` 指定自定义数据目录及 `--attachment-base-dir` 定位相对路径链接附件），**无需开启 Zotero 本地 API**，也不修改或覆盖 Zotero 原件。
- **自动过滤补充材料，确保只拆正文 PDF**：自动识别附件标签与文件名中的 Supplement / Supporting Information / 附录，并核对 PDF 前几页与正文结构；同一条目含多版正文时默认优先**正式出版版 → 录用作者稿 → 预印本**。完整说明见 [`references/zotero.md`](skills/paper-deconstruction/references/zotero.md)。

```bash
# 从仓库根目录快速预览本地 Zotero 候选清单（只读，不修改原库）
python skills/paper-deconstruction/scripts/zotero_local.py "论文题名或 DOI"
python skills/paper-deconstruction/scripts/zotero_local.py --collection "多智能体/医疗"
python skills/paper-deconstruction/scripts/zotero_local.py --all
```

---

## 核心能力

### 1. 目标导向选文：先找“对口”范文，再谈借鉴

- **精准对齐发表目标**：期刊稿参考期刊论文，会议稿参考正式会议论文，细化到文章类型、Track 与长短文；未指定年份时优先近 3 年（候选不足可扩展至 5 年），不以影响因子或引用量替代全文可读性判断。
- **版本与规范分离**：区分预印本、录用稿与正式出版版；将“范文出版排版”与“目标刊会现行官方投稿要求”分开记录。已有指定论文时，直接核对来源与版本进入拆解。

### 2. 四层精细拆解：从骨架、论证链到图表微操

| 拆解层面 | 分析对象 | 关键方法与防错机制 | 可回查成果 |
| :--- | :--- | :--- | :--- |
| **① 结构** | 标题树、段落边界、篇幅与图文分布 | **两遍阅读法**：第一遍只识别标题与版面块，不提前混入语义；区分内容占比与版面占用，防止父子节重复统计与跨页断段 | 论文骨架图、段数/篇幅比例表、图文映射 |
| **② 逻辑** | 正文逐段任务、段间关系、关键句链 | 强制记录每段的**主功能、辅助功能与“删除损失”**（删去后会缺什么证据或衔接），关键章节可追踪到逐句信息推进 | 逐段功能台账、段间关系链、全文论证线 |
| **③ 语言** | 功能句式与分节写作风格 | 归档为**引入 / 陈述发现 / 转折让步 / 收尾**四类；只抽象写作动作，禁止换变量洗稿；为“显著/控制/因果/预测”绑定**证据条件** | 原文短依据 + 抽象写作模板 + 适用条件清单 |
| **④ 细节** | 原表、原图、引用嵌入与版面微操 | **保留完整原图表及题注/表注**（含跨页续表），拒绝 AI 重绘假原表；拆解句内/句尾引用承担的具体论证角色 | 原图表资产包、表头/精度/标注观察、引用策略 |

### 3. 语料库语言学与文体量化引擎（可选增强）

内置基于 **4 套同行评审语言学框架** 的本地脚本 [`linguistics.py`](skills/paper-deconstruction/scripts/linguistics.py)，将范文基线与你的英文草稿做客观量化对比，坚持 **「统计发现 → 回看原句 → 判断是否值得改」** 原则：

- **Biber 67 维多维语域分析**（`pybiber` / *PNAS* 2025）：统计每千词的被动语态、名词化、定语形容词、18 类从句与常见合成腔特征（如句尾 `, V-ing` 分词伴随状语），严格按上游规则区分 `MATTR(100)` 与短文本 `TTR(<=200alpha)`。
- **句法模板压缩与重复度**（Shaib et al., *EMNLP* 2024）：计算词性序列压缩比（`pos_zlib_cr`）、POS 4/5-gram 重复率与相邻段落开头骨架同构检测。
- **Hyland 学术元话语与立场配比**：量化谦抑词（Hedges）、断言词（Boosters）、自我指称、逻辑过渡词与释义词密度，识别各节主张强弱切换。
- **句法负荷与局部连贯**：计算平均依存距离（MDD）、句长均值/变异系数（CV）与相邻句实词重叠率。
- **自动降级与口径守卫**：支持 `record.json`、多文件 `.tex`（递归展开根目录内 `\input`/`\include`）、`.md`、`.txt`、`.pdf`；缺少 `spaCy`/`pybiber` 时自动降级为纯 Python 基础模式，跨引擎或缺少 TTR/MATTR 标记时自动跳过不可比 Z-score 并提示。完整指标与依赖见 [`linguistics.md`](skills/paper-deconstruction/references/linguistics.md)。

### 4. 本地可检索素材库（纯 Python 标准库）

每次拆解沉淀为 `analysis.md` + `record.json` + `source/assets/` 原图表目录，由零第三方依赖脚本 [`library.py`](skills/paper-deconstruction/scripts/library.py) 完成篇幅统计、完整性校验、索引构建与多条件交集检索。内置**原件防覆盖守卫**（含硬链接检测），防止命令输出误覆写原始 PDF、拆解记录或图表文件。格式说明见 [`library.md`](skills/paper-deconstruction/references/library.md)。

### 5. Meta-Skill：把专属写作指南一键编译为独立写作 Skill

横向对比多篇范文后，指南明确标注哪些是多篇共识、哪些是单篇特色、哪些来自作者偏好或官方要求。交付后，可按需将其**直接编译为一个可独立复用的本地写作 Skill**（包含精简 `SKILL.md` 与 `references/writing-guide.md`）：私有草稿、数据和原 PDF 留在原项目，新 Skill 只保留抽象写法与可跨项目回查的书目定位。规则详见 [`writing-skill.md`](skills/paper-deconstruction/references/writing-skill.md)。

<details>
<summary><b>展开预览：四层拆解、量化对比与素材库输出形态</b></summary>

#### 1. 结构层骨架图（示例结构）
```text
论文：<Target Paper Title>；比例分母：Main Body（排除摘要、题注、参考文献与附录；混合 token 口径）
├─ 1. Introduction（21.4%，5段）
│  └─ 关联图表：Figure 1（p.1 右栏顶部，第 2 段首次引用，用于直观对照基线瓶颈）
├─ 2. Method（34.8%，8段）
│  ├─ 2.1 Problem Formulation（3段）
│  └─ 2.2 Proposed Mechanism（5段；Algorithm 1 @ p.4）
└─ 3. Experiments（35.2%，6段）
单列：Abstract；References；Appendix（不计入正文分母）
```

#### 2. 逻辑层逐段记录（含删除损失与句链）
```text
1. Introduction
├─ sec-1-p02【主功能：收窄已有方案的失效条件；辅助功能：引入可视化对照】
│  删除损失：若删除，后文提出的新机制将失去“具体失效边界”，沦为泛泛宣称前作不足。
│  与下段关系：条件/依赖 → 为 sec-1-p03 提出核心假设提供可验证的失败案例。
└─ sec-1-p03【主功能：提出本文核心思路与贡献清单】
   关键句链（S1→S3）：承接上段失效条件 → 给出设计直觉 → 预告实验增益（附指标范围）。
```

#### 3. 语言层证据绑定模板
```text
素材编号：lang-08 | 主类：转折让步类 | 细分功能：把结论限定在实际观察范围
表达动作：明确已验证范围 → 指出尚未覆盖的条件 → 说明补齐边界需要的验证设计
抽象模板：在 <实际评估范围> 内，本方法支持 <经实验验证的结论>；
          对 <尚未覆盖的情形>，仍需 <具体实验或设计> 进一步检验。
使用条件：结论强度与实际统计检验一致；后续工作对应真实未覆盖维度。
```

#### 4. 本地素材库典型目录
```text
paper-materials/
├── selection.md                # 候选表、选文理由与全文状态
├── index.json                  # 轻量检索索引（不复制整篇正文）
└── papers/
    └── PAPER_ID/
        ├── analysis.md         # 可对照原文的四层讲解报告
        ├── record.json         # 结构化段落、关系与素材记录
        ├── measurements.json   # 篇幅统计与校验报告
        └── source/
            ├── paper.pdf
            ├── body.md
            ├── publication-page.html
            └── assets/         # 完整原表原图与题注/表注裁剪
```

</details>

---

## 快速开始

### 1. 先试现成演示（零安装）

克隆仓库并在仓库根目录打开 Codex，直接让它读取示例 Skill 与项目材料生成摘要（[查看完整复现说明](examples/osdi-abstract-demo/README.md#复现示例)）：

```bash
git clone https://github.com/LunarXuan/paper-deconstruction.git
cd paper-deconstruction
```

### 2. 安装 Skill（支持 Codex、Claude Code 及兼容 Agent Skills 标准的环境）

**方式 A：在 Codex 中通过 `$skill-installer` 直接安装（推荐）**

```text
使用 $skill-installer，从 GitHub 仓库 LunarXuan/paper-deconstruction 安装
skills/paper-deconstruction。安装后我会在新任务里调用 $paper-deconstruction。
```

**方式 B：手动复制到本地技能目录**（保留 `SKILL.md`、`references/`、`scripts/` 和 `agents/` 的相对路径）

```bash
# OpenAI Codex（macOS / Linux）
mkdir -p ~/.codex/skills
cp -R skills/paper-deconstruction ~/.codex/skills/paper-deconstruction

# OpenAI Codex（Windows PowerShell）
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force skills\paper-deconstruction "$env:USERPROFILE\.codex\skills\paper-deconstruction"

# Claude Code（兼容开放 Agent Skills 目录规范）
mkdir -p ~/.claude/skills
cp -R skills/paper-deconstruction ~/.claude/skills/paper-deconstruction
```

> 若设置了自定义 `CODEX_HOME`，放入 `$CODEX_HOME/skills/paper-deconstruction/`。
> 如需开启完整 67 维英文语料库量化与 PDF 直接读取，按需安装可选依赖：
> ```bash
> python -m pip install spacy pybiber "polars<2" pymupdf
> python -m spacy download en_core_web_sm
> ```

### 3. 30 秒找到你的使用场景

| 你的科研任务 | 建议用法 |
| :--- | :--- |
| **直连本地 Zotero 拆解** | 指定论文题名/DOI、分类集合（含子集合自动去重）或省略范围拆全库 |
| **按目标刊会选范文 + 完整拆解** | 指定方向、拟投会议/期刊与年份，自动筛文、四层拆解并入库 |
| **精拆手里已有的一篇 PDF** | 传入本地 PDF 与重点学习的章节（如 Method / Experiments），保留原图表 |
| **中英文跨语种拆解学习** | 英文论文中文讲解、保留英文模板；或中文论文提炼英文重写动作 |
| **检索已有素材辅助起草** | 按“引言指出缺口 / 讨论局限”检索，结合你的真实实验结果组织段落 |
| **多篇对比 → 专属指南 → 独立 Skill** | 横向对比同刊会范文，生成带原文定位的指南并按需编译为独立 Skill |

<details>
<summary><b>展开 4 套可直接复制的实战调用提示词</b></summary>

#### 场景 1：按刊会选范文并生成指南 / 独立 Skill
```text
使用 $paper-deconstruction。
我准备写一篇英文 NLP 方法论文。请从我指定的会议、赛道与发表年份里选范文，
重点拆解摘要和结果节。说明每段回答什么问题、关键句怎么接，以及数字和图表
怎样支撑结论。整理一份带原文定位的写作指南，完成后问我是否做成独立 Skill。
```

#### 场景 2：拆解指定论文 PDF
```text
使用 $paper-deconstruction 拆解我提供的论文 PDF。
我准备向相关会议投稿，重点学习方法介绍和实验组织。
请展示论文骨架、逐段功能线（含删除损失）和完整原图表，
讲解哪些安排适合我的研究，并保存拆解记录。
```

#### 场景 3：英文论文中文讲解（保留英文句式模板）
```text
使用 $paper-deconstruction 分析这篇英文论文。
请用中文讲解，英文句式模板保留英文并附中文功能说明。
```

#### 场景 4：检索素材库并结合真实结果起草
```text
使用 $paper-deconstruction 检索已有素材库。
根据我提供的真实研究结果，查找“引言中指出研究缺口”的段落安排，
帮助组织这一段，并说明采用了哪些素材以及如何根据我的证据做调整。
```

</details>

---

## 本地统计与语言学量化脚本

以下命令均从**仓库根目录**运行（将 `paper-materials` 和 `PAPER_ID` 替换为你的素材库与记录编号）：

```bash
# 1. 立即试跑：对仓库自带的 StageReplay 示例生成语言学画像（纯 Python 即可运行，统计 7 句正文）
python skills/paper-deconstruction/scripts/linguistics.py profile examples/osdi-abstract-demo/abstract.md

# 2. 为多篇范文建立语料库基线，并将你的草稿与基线做 Z-score 偏差对比
python skills/paper-deconstruction/scripts/linguistics.py profile \
  ./paper-materials/papers/PAPER_1/record.json ./paper-materials/papers/PAPER_2/record.json \
  --output ./work/venue_baseline.json
python skills/paper-deconstruction/scripts/linguistics.py compare \
  ./draft.tex --baseline ./work/venue_baseline.json --top 12

# 3. 对已核对的 record.json 做篇幅计量与结构完整性校验（纯 Python 标准库）
python skills/paper-deconstruction/scripts/library.py measure ./paper-materials/papers/PAPER_ID/record.json \
  --output ./paper-materials/papers/PAPER_ID/measurements.json

# 4. 建立或更新本地素材库索引，并按多条件交集检索
python skills/paper-deconstruction/scripts/library.py index ./paper-materials --output ./paper-materials/index.json
python skills/paper-deconstruction/scripts/library.py search ./paper-materials/index.json --query "研究缺口" --kind logic
python skills/paper-deconstruction/scripts/library.py search ./paper-materials/index.json --kind table --venue "ACL"
```

> **能力分工**：脚本负责可复现的统计、校验、索引、关键词检索与语言学量化；文献发现、全文下载、PDF/OCR 解析与语义拆解由 Agent 配合当前环境中可用的工具完成。检索还支持 `--function`、`--section`、`--venue-type`、`--year-from`、`--year-to`、`--direction` 与 `--limit`。

---

## 中英文与边界说明

| 项目 | 支持方式与边界 |
| :--- | :--- |
| **论文与讲解语言** | 支持中文和英文论文；讲解默认中文，可指定英文或双语 |
| **篇幅计量口径** | 汉字、拉丁字母词与数字 token 混合计量，明确分母与排除项；投稿字数以官方口径为准（详见 [`structure.md`](skills/paper-deconstruction/references/structure.md)） |
| **适用场景** | 投稿范文拆解、课题组/个人写作素材沉淀、草稿语域与句法重复量化排查、生成专属写作 Skill |
| **不单独触发 / 非目标** | 普通 30 秒大意摘要、全文机翻或纯审稿打分；绝不编造实验数据、虚构引用或重绘假原表 |
| **当前局限** | 已完成英文整篇实战与中英文混合计量测试；中文论文尚待更多整篇端到端案例补充；扫描件与复杂多栏 PDF 的完整度取决于解析器，缺失范围显式标为 `partial` |

---

## 验证与测试

- **38 项自动化脚本单元测试**：
  - [`test_library.py`](skills/paper-deconstruction/scripts/test_library.py)（**23 项**）：覆盖中英文混合计量、父子章节去重、非正文排除、异常记录告警、原件与硬链接防覆盖保护、联合筛选与零命中处理。
  - [`test_linguistics.py`](skills/paper-deconstruction/scripts/test_linguistics.py)（**8 项**）：覆盖 StageReplay 7 句复现、`profile`/`compare` 闭环、原件防覆盖、LaTeX 注释剥离与根目录越界防护、`TTR(<=200alpha)` 精确边界、跨引擎守卫及缺失 `spaCy` 模型时的纯 Python 自动降级。
  - [`test_zotero_local.py`](skills/paper-deconstruction/scripts/test_zotero_local.py)（**7 项**）：覆盖按题名/DOI/链接查找、集合与子集合递归去重、同名集合冲突提示、存储/链接附件路径解析及补充材料识别。
- **真实论文与示例验证**：
  - **ACL 2024 英文整篇试用**：[Speculative Contrastive Decoding](https://aclanthology.org/2024.acl-short.5/)（ACL 2024 Short Papers）——完整通读 9 页、逐段标注 20 个正文来源单元、沉淀 45 条素材、核对 5 图 2 表并实测四类检索查询。
  - **OSDI 三篇范文演示**：[`examples/osdi-abstract-demo/`](examples/osdi-abstract-demo/deconstruction.md)——覆盖 TensorFlow、Ray、TVM 三篇论文的章节骨架、完整摘要、关键引言承接段与指定图表。

```bash
# 从仓库根目录运行全部脚本测试
python -B skills/paper-deconstruction/scripts/test_library.py
python -B skills/paper-deconstruction/scripts/test_linguistics.py
python -B skills/paper-deconstruction/scripts/test_zotero_local.py
```

---

## 仓库结构

```text
paper-deconstruction/
├── README.md                              # 简体中文主页
├── README_EN.md                           # English README
├── LICENSE                                # MIT License
├── assets/
│   ├── hero-banner.jpg                    # 项目架构视觉图
│   └── osdi-demo-showcase.svg             # OSDI 三步演示流程图
├── examples/
│   └── osdi-abstract-demo/                # 完整可复现的双语 OSDI → StageReplay 示例
│       ├── README.md / README_EN.md
│       ├── deconstruction.md / deconstruction_EN.md
│       ├── fictional-project.md
│       ├── abstract.md
│       └── generated-skill/osdi-abstract-demo/
└── skills/
    └── paper-deconstruction/              # 可直接安装的 Agent Skill
        ├── SKILL.md                       # Skill 入口：任务路由、原则与工作流
        ├── agents/openai.yaml             # 展示元数据
        ├── references/                    # 10 份按阶段按需读取的规范文档（按需加载）
        │   ├── zotero.md                  # 本地 Zotero 论文库只读定位与正文核验
        │   ├── selection.md               # 选文与版本核验
        │   ├── structure.md               # 结构层：两遍阅读与计量口径
        │   ├── logic.md                   # 逻辑层：逐段功能、删除损失与句链
        │   ├── language.md                # 语言层：四类功能句式与证据绑定
        │   ├── linguistics.md             # 可选：4 套语料库语言学量化指标
        │   ├── details.md                 # 细节层：原图表保留与版面微操
        │   ├── library.md                 # 本地素材库 Schema 与检索规范
        │   ├── writing-guide.md           # 多篇对比与专属写作指南归纳
        │   └── writing-skill.md           # Meta-Skill：指南编译为独立 Skill
        └── scripts/
            ├── zotero_local.py            # 本地 Zotero 只读检索（单篇 / 集合 / 全库）
            ├── library.py                 # 计量、校验、建索引与检索（纯标准库）
            ├── linguistics.py             # 语料库语言学量化引擎（支持自动降级）
            ├── test_zotero_local.py       # 7 项本地 Zotero 解析与去重测试
            ├── test_library.py            # 23 项素材库测试
            └── test_linguistics.py        # 8 项语言学与安全守卫测试
```

---

## 工具生态、致谢与开源许可

可按需配合运行环境中的文献检索与 PDF 解析器（如 Docling、MinerU、GROBID）使用，无需强行安装整套外部依赖。设计思路参考并致谢以下开源工程（均非强制依赖）：

- **文档解析思路**：[Docling](https://github.com/docling-project/docling)、[MinerU](https://github.com/opendatalab/MinerU)、[GROBID](https://github.com/grobidOrg/grobid)
- **来源追踪与论证解释**：[PaperQA2](https://github.com/Future-House/paper-qa)、[PaperForge](https://github.com/FeijiangHan/PaperForge)
- **投稿适配与写作技能架构**：[K-Dense-AI/scientific-agent-skills (venue-templates)](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/venue-templates)、[Yila-AI](https://github.com/Yila-AI/awesome-research-skills)、[SNL-UCSB/paper-writing-skill](https://github.com/SNL-UCSB/paper-writing-skill)、[Best-Paper-Writing-Skill](https://github.com/gulucaptain/Best-Paper-Writing-Skill)、[PaperSpine](https://github.com/WUBING2023/PaperSpine)、[WenyuChiou/academic-writing-skills](https://github.com/WenyuChiou/academic-writing-skills)

欢迎提交 Issue 或 PR 补充中文论文端到端样例、跨学科拆解案例或解析器适配经验。本项目基于 [MIT License](LICENSE) 开源。

---

## 友情链接

欢迎访问 [LINUX DO](https://linux.do/)，交流开源工具、AI 工作流与最新技术主题。
