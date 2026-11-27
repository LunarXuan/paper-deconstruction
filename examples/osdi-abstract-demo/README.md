# 从三篇 OSDI 范文写出一个虚构摘要

简体中文 · [English](README_EN.md) · [返回项目首页](../../README.md)

这个示例展示 `paper-deconstruction` 的完整交接过程：从论文里标出写法，归纳成指南，生成一份独立的写作 Skill，再用新的项目材料起草。

| 步骤 | 可以查看的成果 |
|---|---|
| 看论文如何拆解 | [TensorFlow、Ray、TVM 的章节骨架、逐句功能、段间逻辑与图表依据](deconstruction.md) |
| 看拆解如何指导写作 | [生成的 Skill 入口](generated-skill/osdi-abstract-demo/SKILL.md) · [对应的章节指南](generated-skill/osdi-abstract-demo/references/writing-guide.md) |
| 看写作拿到了什么输入 | [虚构研究项目和模拟结果](fictional-project.md) |
| 看生成了什么 | [StageReplay 英文摘要](abstract.md) |

## 对照摘要看写法落在哪里

| 摘要句子 | 采用的写法 | 本篇信息来自哪里 |
|---|---|---|
| 第 1 句 | 像 TVM 一样，把背景缩到一个可见的操作问题。 | 虚构对照系统遇到单个 worker 故障时重启整个作业。 |
| 第 2–3 句 | 像 TensorFlow 和 Ray 一样，先解释系统表示的对象，再说组件怎样使用它。 | StageReplay 记录可用输出。调度器据此决定复用和重跑范围。 |
| 第 4–7 句 | 像 Ray 和 TVM 一样，给出比较及测量范围，再报告能支持结论的结果。 | 虚构的 240 对运行、恢复时间、输出一致性和无故障时的吞吐量。 |

## 复现示例

在仓库目录打开 Codex，提供下面的消息。可以直接让 Codex 读取示例 Skill 文件，无需安装样例。

```text
读取 examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/SKILL.md，
按它的写作指南，用 examples/osdi-abstract-demo/fictional-project.md 里的材料
为 StageReplay 写一段简洁的英文摘要。保留虚构教学示例的标识。
```

也可以从第一步重跑。调用 `$paper-deconstruction`，指定本例的三篇 USENIX 论文，要求拆摘要、阅读引言中的承接段落并核对图表，从而生成系统论文摘要的写作指南。指南确认后，可选择做成自己要重复使用的写作 Skill。
