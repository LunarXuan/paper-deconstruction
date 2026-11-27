# From three OSDI papers to a fictional abstract

[简体中文](README.md) · English · [Project home](../../README_EN.md)

Follow the example from annotated papers to a reusable guide, a generated writing Skill, and an abstract drafted from a new project brief.

| Step | Artifact |
|---|---|
| Analyze the papers | [Section outlines, sentence roles, paragraph transitions, and display references for TensorFlow, Ray, and TVM](deconstruction_EN.md) |
| Generate a writing Skill | [The Skill entry point](generated-skill/osdi-abstract-demo/SKILL.md) · [The guide it reads](generated-skill/osdi-abstract-demo/references/writing-guide.md) |
| Draft from new material | [Fictional project brief and measurements](fictional-project.md) · [The StageReplay abstract](abstract.md) |

## Where the writing choices appear

| Abstract sentences | Choice borrowed from the papers | Material from the fictional project |
|---|---|---|
| 1 | Like TVM, narrow the context to a concrete operational problem. | In the comparison system, one worker failure can restart the whole job. |
| 2–3 | Like TensorFlow and Ray, explain what the system represents before describing how a component uses it. | StageReplay records available outputs. The scheduler uses that information to decide what to reuse and rerun. |
| 4–7 | Like Ray and TVM, specify the comparison and its scope, then report results that support the claim. | The invented 240 paired runs measure recovery time and output agreement. Separate failure-free runs measure throughput. |

## Reproduce the demo

Open Codex in the repository and send this prompt. Codex can read the sample Skill file directly from the repository.

```text
Read examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/SKILL.md.
Use its guide and examples/osdi-abstract-demo/fictional-project.md to draft
a concise English abstract for StageReplay. Keep the fictional example label.
```

To start with the papers, invoke `$paper-deconstruction` with the three USENIX sources in the analysis. Ask for the abstract sentence roles, selected introduction transitions, and figure or table references. Use those observations to build a systems abstract guide, then choose whether to save it as a reusable writing Skill. [Open the analysis](deconstruction_EN.md)
