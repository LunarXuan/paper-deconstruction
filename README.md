# Paper Deconstruction

简体中文 · [English](README_EN.md)

把目标会议或期刊的范文拆成**带原文出处的写作指南**，再用自己的研究材料写稿。指南可以在当前任务中直接用，也可以保存成一个独立的 Codex 写作 Skill。

## 三步看完整演示

这个案例从三篇正式发表的 OSDI 论文出发，用提炼出的写法为虚构系统 **StageReplay** 写一段英文摘要。

1. **[拆范文](examples/osdi-abstract-demo/deconstruction.md)。** 对照 TensorFlow（2016）、Ray（2018）和 TVM（2018），看章节、句子和图表怎样配合。
2. **[生成写作 Skill](examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/SKILL.md)。** 把观察提炼成「故障代价 → 调度机制 → 对照结果」。[看写作指南](examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/references/writing-guide.md)
3. **[读生成的摘要](examples/osdi-abstract-demo/abstract.md)。** 看恢复时间、输出一致性与吞吐代价怎样写进一段话。[看项目输入](examples/osdi-abstract-demo/fictional-project.md)

**以下是虚构教学示例。系统、实验和数字均为虚构。**

> Median recovery time from failure to completed output was 18.4 s with StageReplay and 31.0 s with whole-job restart. Both runtimes matched the failure-free reference outputs in all 240 pairs. In separate failure-free runs, mean throughput was 78 jobs/min with StageReplay and 80 jobs/min with whole-job restart.

[复现演示](examples/osdi-abstract-demo/README.md) · [安装并分析自己的范文](#快速开始)

## 快速开始

**先试示例。** 在仓库目录打开 Codex。让它读取示例 Skill 和项目材料，直接生成摘要。[复制调用示例](examples/osdi-abstract-demo/README.md#复现示例)

**安装 Skill。** 在 Codex 中发送以下请求。

```text
使用 $skill-installer，从 GitHub 仓库 LunarXuan/paper-deconstruction 安装
skills/paper-deconstruction。安装后我会在新任务里调用 $paper-deconstruction。
```

也可以下载或克隆仓库，把其中的 `skills/paper-deconstruction/` 目录复制到 Codex 技能目录。复制后的默认路径如下。

```text
~/.codex/skills/paper-deconstruction/
```

Windows 使用用户目录下的 `.codex/skills/paper-deconstruction/`。如果设置了 `CODEX_HOME`，则使用它下面的 `skills/paper-deconstruction/`。

```text
使用 $paper-deconstruction。
我准备写一篇英文 NLP 方法论文。请从我指定的会议、赛道与发表年份里选范文，
重点拆解摘要和结果节。说明每段回答什么问题、关键句怎么接，以及数字和图表
怎样支撑结论。整理一份带原文定位的写作指南，完成后问我是否做成独立 Skill。
```

你也可以直接提供论文，或只分析一个章节。选文时可以指定研究方向、会议或期刊、年份、文章类型和方法；未指定年份时优先近三年，资料不足时可扩展到五年。

## 会得到什么

| 分析层面 | 可以回查的成果 |
|---|---|
| 结构 | 标题树、段落数、篇幅比例、图文分布，以及计量口径 |
| 逻辑 | 逐段功能、删去后会缺什么、关键句间衔接和全文论证线 |
| 语言 | 可迁移的写作动作、句式和风格建议，以及出处和使用条件 |
| 细节 | 选中的原图表、题注与表注、文中引用方式和版面观察 |

拆解可以入库，按章节、功能、方向、刊会、年份或素材类型检索。综合几篇范文时，写作指南会标出哪些做法反复出现、哪些只见于个别样本，以及哪些来自官方投稿要求。写稿时，范文提供组织方法，事实和数字来自自己的稿件材料及已核验的文献。[素材库格式和命令](skills/paper-deconstruction/references/library.md) · [写作 Skill 生成规则](skills/paper-deconstruction/references/writing-skill.md)

支持中文和英文论文，讲解可以用中文、英文或双语。篇幅统计对汉字、拉丁字母书写的词和数字使用混合计量，投稿字数以官方口径为准。[结构分析说明](skills/paper-deconstruction/references/structure.md)

## 可选的语言学分析

对英文范文或草稿生成语言画像，观察句长节奏、学术元话语和相邻句的词汇重叠。安装 spaCy 英文模型和 PyBiber 后，还可分析语法与语域特征。下面的命令从仓库根目录运行，StageReplay 示例会统计出 7 句正文。

```bash
python skills/paper-deconstruction/scripts/linguistics.py profile examples/osdi-abstract-demo/abstract.md
```

对照旧画像时，若缺少 TTR/MATTR 方法标记，工具会跳过词汇多样性并提示重建画像。[安装依赖、比较草稿和解读指标](skills/paper-deconstruction/references/linguistics.md)

## 素材库命令

`library.py` 只用 Python 标准库，从核对后的记录统计和检索。检索按关键词与筛选条件取交集。论文发现、全文获取和 PDF 解析由当前环境里的工具提供。以下命令从仓库根目录运行，其中 `paper-materials` 和 `PAPER_ID` 需要换成自己的素材库和记录标识。

```bash
python skills/paper-deconstruction/scripts/library.py measure ./paper-materials/papers/PAPER_ID/record.json
python skills/paper-deconstruction/scripts/library.py index ./paper-materials --output ./paper-materials/index.json
python skills/paper-deconstruction/scripts/library.py search ./paper-materials/index.json --kind table --venue "ACL"
```

已完成一篇 ACL 英文论文的整篇试用，以及中英文混合计量、来源文件保护和筛选等 23 项脚本测试。OSDI 展示覆盖三篇论文的章节骨架、完整摘要、部分引言和指定图表。[ACL 试用论文](https://aclanthology.org/2024.acl-short.5/) · [OSDI 演示范围](examples/osdi-abstract-demo/deconstruction.md)

```bash
python -B skills/paper-deconstruction/scripts/test_library.py
```
