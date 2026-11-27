# How we analyzed three OSDI papers

[简体中文](deconstruction.md) · English · [Back to the demo](README_EN.md)

We selected three papers formally published at OSDI before 2022. Keeping the venue the same allows us to compare writing choices across different systems. The year is a selection criterion. Page numbers refer to the printed pages of the official USENIX proceedings.

The walkthrough covers the section headings, complete abstracts, selected passages from the introductions, and selected figures and tables. Sentence numbering starts with the first sentence of each abstract and treats abbreviations and decimal numbers as part of a sentence.

## Outline the papers first

Read the top-level headings in column order, then ask what each section contributes to the argument. The outlines below use short descriptions of the original headings.

| Paper | Section outline | How the sections work together |
|---|---|---|
| TensorFlow | §1 Introduction → §2 Background and motivation → §3 Execution model → §4 Extensibility case studies → §5 Implementation → §6 Evaluation → §7 Conclusion | The execution model introduces the abstraction. The case studies show what it can express, and the evaluation tests specific workloads. |
| Ray | §1 Introduction → §2 Motivation and requirements → §3 Programming and computation model → §4 Architecture → §5 Evaluation → §6 Related work → §7 Discussion and experiences → §8 Conclusion | Application needs become system requirements. The programming interface precedes the architecture. The evaluation opens with questions that the measurements can answer. |
| TVM | §1 Introduction → §2 Overview → §3 Computational graph optimization → §4 Tensor operation generation → §5 Automated optimization → §6 Evaluation → §7 Related work → §8 Conclusion | The overview gives readers a map of the compiler before the paper explains its optimization layers. The evaluation returns to the portability goal by grouping results by hardware class. |

## Follow the transitions

### TensorFlow · OSDI 2016

**Abstract, p. 265, sentences 1–7.** Sentence 1 names the system and its operating environment. Sentence 2 explains how the dataflow graph represents computation and state. Sentence 3 places that representation on actual devices and clusters. Sentence 4 contrasts it with parameter-server designs and explains the resulting flexibility. The remaining sentences move from application scope to practical use and summarize the performance evidence. Without sentence 2, the flexibility claim would lose its concrete explanation.

**Introduction, §1, pp. 265–266.** The introduction moves from the importance of research platforms to the work TensorFlow supports: experimentation, training, and deployment. It explains how a unified graph serves those tasks, then introduces training applications that lead into the evaluation.

**Language and displays.** The mechanism is described through what the system represents and maps. Developer flexibility follows as the consequence. Table 1 (§6.1, p. 276) identifies the single-GPU setting, numeric precision, and meaning of bold values. The prose explains the main comparison. [USENIX paper and PDF](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/abadi)

### Ray · OSDI 2018

**Abstract, p. 561, sentences 1–6.** Sentence 1 introduces workloads that interact with their environments. Sentence 2 turns that workload into performance and flexibility requirements. Sentence 3 introduces Ray. Sentence 4 says what users can express through the interface. Sentence 5 explains which scheduling and state components address the performance requirement. Sentence 6 reports throughput and limits application comparisons to the reinforcement learning workloads evaluated in the paper. The split between sentences 4 and 5 makes the interface and implementation easy to distinguish.

**Introduction, §1, pp. 561–562.** The introduction moves from existing batch and supervised learning frameworks to dynamic reinforcement learning workloads. It uses the needs of simulation, training, and serving to show where existing frameworks fall short. The system description then answers why a shared framework would help.

**Language and displays.** A throughput figure with a unit makes the scale claim concrete. The application comparison has its own scope. Table 2 (§3.1, p. 564) puts the trade-offs of tasks and actors side by side and helps explain the roles of the two abstractions. [USENIX paper and PDF](https://www.usenix.org/conference/osdi18/presentation/moritz)

### TVM · OSDI 2018

**Abstract, p. 578, sentences 1–9.** Sentence 1 identifies the need to deploy across hardware types. Sentences 2 and 3 narrow the problem to library coverage and the manual effort of adapting to new platforms. Sentence 4 introduces the compiler and its two optimization levels. Sentences 5 and 6 describe the problems it addresses and how it selects low-level implementations. Sentences 7 and 8 give comparisons on existing back ends and an example of accelerator support. Sentence 9 notes open-source and production use. Without the cost of deployment, device differences would remain clear, but the need for automation would be harder to see.

**Introduction through computational graphs, §§1–3, pp. 578–580.** The introduction turns a broad deployment problem into differences in memory and compute primitives. Section 2 maps the compiler. Section 3 explains one layer of that map, graph optimization.

**Language and displays.** The abstract specifies hardware classes and an accelerator example. Figure 1 (p. 578) makes the hardware differences visible. Figure 2 (p. 580) shows how the compiler is organized. The first figure explains the problem and the second explains the workflow. [USENIX paper and PDF](https://www.usenix.org/conference/osdi18/presentation/chen)

## Turn shared observations into instructions

| Observation | Writing instruction | When to use it |
|---|---|---|
| TensorFlow opens with the system and its representation, Ray with a workload, and TVM with a deployment obstacle. | If the brief provides a concrete operational problem, start with the event and its consequence. If readers first need a new abstraction, introduce what the system represents or handles. | Ground the setting, conditions, and cost in the author's material. |
| All three introduce the system or representation before explaining a specific mechanism. Ray and TVM connect the mechanism to an earlier requirement. | Specify who does what and when. Choose the decision that matters to the result. Carry the relevant object or condition into the next sentence. | Use a mechanism the author can explain. A system-level comparison alone does not establish which component caused the difference. |
| All three end with application or evaluation evidence. TensorFlow summarizes it qualitatively, Ray includes throughput, and TVM specifies hardware classes. | When comparable numbers are available, name the comparison, metric, and unit. Include measured costs or correctness checks that affect interpretation. | Match the ending to the measurements. Generalization, statistical significance, and claims about additional settings each require evidence. |

These observations became the [abstract guide read by the sample Skill](generated-skill/osdi-abstract-demo/references/writing-guide.md). The Skill applies them to a different mechanism and different measurements supplied by the fictional project brief. [See the draft and reproduction steps](README_EN.md)
