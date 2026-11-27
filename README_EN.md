# Paper Deconstruction

[简体中文](README.md) · English

Turn papers from your target conference or journal into a **writing guide you can trace back to the originals**, then draft from your own research materials. Use the guide for the current draft or save it as a separate Codex writing Skill.

## See the workflow in three steps

This example studies three published OSDI papers and uses the resulting guide to draft an English abstract for **StageReplay**, a fictional system.

1. **[Analyze the papers](examples/osdi-abstract-demo/deconstruction_EN.md).** Compare how sections, sentences, and displays work together in TensorFlow (2016), Ray (2018), and TVM (2018).
2. **[Generate a writing Skill](examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/SKILL.md).** Show what a failure costs, how StageReplay recovers, and how it compares with a full restart. [Read the guide](examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/references/writing-guide.md)
3. **[Read the generated abstract](examples/osdi-abstract-demo/abstract.md).** See how one paragraph handles recovery time, output agreement, and the throughput trade-off. [See the project brief](examples/osdi-abstract-demo/fictional-project.md)

**Fictional teaching example. The system, experiment, and measurements are invented.**

> Median recovery time from failure to completed output was 18.4 s with StageReplay and 31.0 s with whole-job restart. Both runtimes matched the failure-free reference outputs in all 240 pairs. In separate failure-free runs, mean throughput was 78 jobs/min with StageReplay and 80 jobs/min with whole-job restart.

[Reproduce the demo](examples/osdi-abstract-demo/README_EN.md) · [Install and analyze your own papers](#quick-start)

## Quick start

**Try the demo.** Open Codex in the repository and ask it to read the sample Skill and project brief, then draft the abstract. [Copy the demo prompt](examples/osdi-abstract-demo/README_EN.md#reproduce-the-demo)

**Install the Skill.** Send this request in Codex.

```text
Use $skill-installer to install skills/paper-deconstruction from the GitHub
repository LunarXuan/paper-deconstruction. I will invoke $paper-deconstruction
in a new task after installation.
```

You can also download or clone the repository and copy its `skills/paper-deconstruction/` directory into your Codex skills directory. The default installed path is shown below.

```text
~/.codex/skills/paper-deconstruction/
```

On Windows, use `.codex/skills/paper-deconstruction/` under your user directory. With a custom `CODEX_HOME`, use `skills/paper-deconstruction/` under that directory.

```text
Use $paper-deconstruction. I am writing an English NLP methods paper.
Select examples from the venues, tracks, and publication years I specify.
Focus on their abstracts and results sections. Explain what each paragraph
does, how key sentences connect, and how numbers and figures support the claims.
Save a writing guide with source locators, then ask whether to create a Skill from it.
```

You can also supply papers directly or focus on just one section. Specify the field, venue, years, article type, or method. When no years are given, selection starts with the past three years and can expand to five if examples are scarce.

## What you get

| Layer | Output you can inspect |
|---|---|
| Structure | Section tree, paragraph counts, relative length, display placement, and counting rules |
| Logic | Paragraph roles, what would be lost if a paragraph were removed, sentence transitions, and the argument across sections |
| Language | Reusable writing moves, sentence patterns, and style choices with source locators and conditions for reuse |
| Presentation | Selected original figures and tables, captions and notes, in-text citation patterns, and layout observations |

Save observations in a searchable library and filter by section, function, field, venue, year, or material type. A guide built from several papers marks which choices recur, which appear in individual examples, and which come from official submission instructions. The examples inform organization and expression. Your own material and verified references support the draft's facts and numbers. [Library format and commands (中文)](skills/paper-deconstruction/references/library.md) · [Skill generation rules (中文)](skills/paper-deconstruction/references/writing-skill.md)

The Skill handles both Chinese and English papers and can explain them in either language or both. Length estimates combine Chinese characters, words written in Latin script, and numeric tokens. Use the venue's official rules for submission counts. [Structure analysis notes (中文)](skills/paper-deconstruction/references/structure.md)

## Optional linguistic analysis

Profile an English sample paper or draft to inspect sentence-length variation, academic metadiscourse, and vocabulary overlap between adjacent sentences. Install the spaCy English model and PyBiber to add grammatical and register analysis. Run the command from the repository root to count the seven body sentences in the StageReplay example.

```bash
python skills/paper-deconstruction/scripts/linguistics.py profile examples/osdi-abstract-demo/abstract.md
```

When a saved reference profile lacks a TTR/MATTR method marker, comparison skips lexical diversity and prompts you to rebuild the profile. [Dependencies, draft comparison, and metric interpretation (中文)](skills/paper-deconstruction/references/linguistics.md)

## Library commands

`library.py` uses the Python standard library to measure and search reviewed records, combining keyword queries with filters. Paper discovery, full-text retrieval, and PDF parsing use the tools available in the current environment. Run the commands from the repository root and replace `paper-materials` and `PAPER_ID` with your library and record ID.

```bash
python skills/paper-deconstruction/scripts/library.py measure ./paper-materials/papers/PAPER_ID/record.json
python skills/paper-deconstruction/scripts/library.py index ./paper-materials --output ./paper-materials/index.json
python skills/paper-deconstruction/scripts/library.py search ./paper-materials/index.json --kind table --venue "ACL"
```

Validation includes a full walkthrough on one English ACL paper and 23 script tests covering mixed-language counting, source-file protection, and filtering. The OSDI demo covers section outlines, full abstracts, selected introduction passages, and selected displays from three papers. [ACL trial paper](https://aclanthology.org/2024.acl-short.5/) · [OSDI demo scope](examples/osdi-abstract-demo/deconstruction_EN.md)

```bash
python -B skills/paper-deconstruction/scripts/test_library.py
```
