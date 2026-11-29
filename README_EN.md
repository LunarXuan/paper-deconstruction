<div align="center">

<img src="assets/hero-banner.jpg" alt="Paper Deconstruction — Reverse-Engineer Target-Venue Papers into Reusable Writing Skills" width="100%" />

# Paper Deconstruction

**Reverse-engineer target-venue papers across structure, logic, language, and presentation into a searchable writing asset library and your own reusable writing Skill**

[简体中文](README.md) · English

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-Codex_%7C_Claude_Code-2ea44f)](#quick-start) [![Zotero](https://img.shields.io/badge/Zotero-Local_Read--Only-cc2936)](#deconstruct-directly-from-your-local-zotero-library) [![Python](https://img.shields.io/badge/Python-3.10%2B_Stdlib-3776ab)](#local-measurement--stylometry-scripts) [![Tests](https://img.shields.io/badge/Tests-38_Cases-brightgreen)](#validation--tests) [![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

*Not another generic PDF summarizer or boilerplate prompt pack — read papers directly from your local Zotero library or discover target-venue exemplars, turning them into traceable, quantified, reusable writing workflows grounded in your own evidence.*

[Why This Tool](#why-not-another-pdf-summarizer) · [Local Zotero](#deconstruct-directly-from-your-local-zotero-library) · [OSDI Live Demo](#see-the-workflow-in-three-steps-from-3-osdi-papers-to-a-new-abstract) · [Pipeline](#end-to-end-workflow) · [Core Capabilities](#core-capabilities) · [Quick Start](#quick-start) · [CLI Scripts](#local-measurement--stylometry-scripts) · [Validation](#validation--tests)

</div>

---

## Why Not Another PDF Summarizer?

When drafting for a top conference or journal, the bottleneck is rarely understanding what a paper says — it is **breaking down why strong target-venue papers work and transferring those structural, logical, and stylistic moves to your own experimental results without copying or overclaiming**.

| Dimension | Ordinary PDF Summarizer | Generic Writing Prompts | **Paper Deconstruction** |
| :--- | :--- | :--- | :--- |
| **Primary Goal** | Summarize paper content quickly | Generate prose from generic templates | **Reverse-engineer target-venue exemplars and draft from your own data** |
| **Paper Selection** | Passive single-PDF upload | No exemplar grounding | Matches venue, track, article type, recency (3–5 yrs), and study design |
| **Analysis Depth** | High-level summaries & formula notes | Broad IMRaD advice | **Structure skeleton + paragraph role & omission loss + sentence chains + 4-type moves + original displays** |
| **Style Analysis** | Subjective ("sound more academic") | Static banned-word lists | **Peer-reviewed corpus stylometry (Biber 67D + EMNLP '24 POS templates + Hyland metadiscourse + MDD)** |
| **Long-Term Reuse** | One-off chat lost after closing | Static prompt hard to evolve | **Local searchable asset library → custom writing guide → standalone reusable writing Skill** |
| **Academic Integrity** | Prone to unverified extrapolation | Risk of overclaiming or near-copying | Strictly separates **observed / inferred / reusable** and binds templates to **evidence conditions** |

---

## See the Workflow in Three Steps: From 3 OSDI Papers to a New Abstract

This repository ships with a complete, inspectable end-to-end demo in [`examples/osdi-abstract-demo/`](examples/osdi-abstract-demo/README_EN.md): starting from three published USENIX OSDI papers, compiling a standalone writing Skill, and drafting an English abstract for a fictional system (**StageReplay**).

<div align="center">
  <img src="assets/osdi-demo-showcase.svg" alt="OSDI to StageReplay 3-step workflow" width="100%" />
</div>

1. **[Analyze the papers](examples/osdi-abstract-demo/deconstruction_EN.md)** — Compare **TensorFlow (OSDI '16)**, **Ray (OSDI '18)**, and **TVM (OSDI '18)** across section outlines, sentence roles, paragraph transitions, and display references.
2. **[Generate a standalone writing Skill](examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/SKILL.md)** — Distill recurring moves into *operational failure cost → representation & scheduler mechanism → controlled comparison & trade-off*. [Read the section guide](examples/osdi-abstract-demo/generated-skill/osdi-abstract-demo/references/writing-guide.md)
3. **[Draft from new project material](examples/osdi-abstract-demo/abstract.md)** — Borrow organization from the exemplars while sourcing every fact, scope, and number strictly from the [project brief](examples/osdi-abstract-demo/fictional-project.md).

> **Fictional teaching example. The system, experiment, and measurements are invented:**
>
> *Median recovery time from failure to completed output was 18.4 s with StageReplay and 31.0 s with whole-job restart. Both runtimes matched the failure-free reference outputs in all 240 pairs. In separate failure-free runs, mean throughput was 78 jobs/min with StageReplay and 80 jobs/min with whole-job restart.*

<details>
<summary><b>Inspect the sentence-by-sentence mapping from OSDI exemplars to the draft</b></summary>

| Abstract Sentences | Choice Borrowed from Exemplars | Facts Sourced from Fictional Project |
| :--- | :--- | :--- |
| **Sentence 1** | Like **TVM**, narrow background directly to a concrete operational bottleneck | Whole-job restart repeats already-completed stages after one worker fails |
| **Sentences 2–3** | Like **TensorFlow & Ray**, define what state the system tracks before explaining how a component uses it | StageReplay tracks available stage outputs; the scheduler reruns only missing stages |
| **Sentences 4–7** | Like **Ray & TVM**, state comparison scope first, then report headline gains alongside trade-offs | Invented 240 paired runs (recovery time & output agreement) and failure-free throughput |

Next: [Reproduce the demo](examples/osdi-abstract-demo/README_EN.md#reproduce-the-demo) · [Install and analyze your own papers](#quick-start)

</details>

---

## End-to-End Workflow

```mermaid
flowchart LR
    A["1a. Target Venue & Topic\n(Venue / Track / Years / Type)"] --> B["2. Exemplar Audit & Main PDF Check\n(Preprint vs Published / Exclude Supplements)"]
    Z["1b. Local Zotero Library\n(Single Item / Collection Tree / Full Library)"] --> B
    B --> C["3. Four-Layer Deconstruction\nStructure → Logic → Language → Details"]
    C --> D["4. Searchable Local Asset Library\n(analysis.md + record.json + Original Displays)"]
    C -. "Optional English NLP" .-> E["Corpus Stylometry Baseline\n(Biber 67D / POS Templates / Hyland)"]
    D --> F["5. Task-Scoped Asset Retrieval\n(Draft from Your Own Evidence)"]
    D --> G["6. Cross-Paper Writing Guide\n(Traceable Locators & Conditions)"]
    E -. "Draft Z-score Audit" .-> F
    G -. "Optional Compilation" .-> H["Standalone Custom Writing Skill\n(Private Data Stays in Project)"]
```

---

## Deconstruct Directly from Your Local Zotero Library

You can now point the Skill directly at your **local Zotero library** — no manual PDF hunting, copying, or uploading required — with three scope options:

| Scope | Example Prompt | Behavior & Safeguards |
| :--- | :--- | :--- |
| **Single Paper** | `Use $paper-deconstruction to read my Zotero library and deconstruct "<Paper Title>".` | Matches full/partial title, DOI, 8-char item/attachment key, or `zotero://select/…` / `zotero://open-pdf/…` links |
| **Collection (+ Subcollections)** | `Use $paper-deconstruction to read my Zotero library and deconstruct the papers in collection "Multi-Agent/Medical".` | Recursively includes **all subcollections** and **deduplicates items** appearing in multiple collections so each paper is processed once |
| **Entire Library** | `Use $paper-deconstruction to read and deconstruct my Zotero library.` | Omitting a scope processes your entire local library; batch runs skip missing/unverified PDFs and report a clear summary at delivery |

### Read-Only Local Access & Main-PDF Verification

- **Pure Python standard library, read-only SQLite**: [`scripts/zotero_local.py`](skills/paper-deconstruction/scripts/zotero_local.py) queries local `~/Zotero/zotero.sqlite` in **read-only mode** (Python 3.10+, supports custom `--data-dir` and linked-attachment `--attachment-base-dir`). **No Zotero local API needs to be enabled**, and your Zotero originals are never modified.
- **Automatic supplement filtering & version preference**: Flags Supplement / Supporting Information / Appendix attachments by Zotero tags and filenames, checks opening pages to verify main-body structure, and prefers **published edition → accepted manuscript → preprint** when multiple PDFs exist. See [`references/zotero.md` (中文)](skills/paper-deconstruction/references/zotero.md).

```bash
# Inspect local Zotero candidates from the repository root (strictly read-only)
python skills/paper-deconstruction/scripts/zotero_local.py "Paper Title or DOI"
python skills/paper-deconstruction/scripts/zotero_local.py --collection "Multi-Agent/Medical"
python skills/paper-deconstruction/scripts/zotero_local.py --all
```

---

## Core Capabilities

### 1. Target-Driven Exemplar Selection

- **Match your actual submission target**: Journal manuscripts study journal articles; conference papers study formal conference proceedings matched by track, length, and study type. Defaults to the past 3 years (expanding to 5 when scarce) and judges quality by full-text clarity rather than citation count alone.
- **Keep versions & submission rules distinct**: Separates preprints, accepted manuscripts, and publisher-typeset versions, and records official submission guidelines independently from published layout observations. Already have specific papers? Verify sources and jump straight to deconstruction.

### 2. Four-Layer Deconstruction

| Layer | What Is Analyzed | Anti-Hallucination & Rigor Safeguards | Traceable Outputs |
| :--- | :--- | :--- | :--- |
| **1. Structure** | Heading hierarchy, paragraph boundaries, length ratios, display placement | **Two-pass reading**: Pass 1 maps headings and layout blocks only (no premature semantic grouping); separates content ratio from visual page occupancy; avoids parent/child double counting | Copyable section tree, length/count tables, figure-text mapping |
| **2. Logic** | Paragraph roles, inter-paragraph relations, key sentence chains | Requires each body paragraph's **primary role, supporting roles, and omission loss** (what breaks if removed), plus explicit sentence-to-sentence cohesion on priority sections | Paragraph ledger, relation graph, end-to-end argument line |
| **3. Language** | Functional phrasing moves & section-level style | Organized into **Opening / Reporting Findings / Hedging & Concession / Closing**; abstracts rhetorical moves rather than swapping nouns; binds statistical/causal wording to **evidence conditions** | Short source locators + abstract templates + reuse conditions |
| **4. Presentation** | Tables, figures, citation embedding, layout micro-choices | **Preserves full original cropped displays, captions, and footnotes** (including multi-page tables) — never substitutes AI-redrawn fakes; tags exact rhetorical function of in-text vs parenthetical citations | Original display assets, precision/header notes, citation strategies |

### 3. Optional Corpus-Linguistics & Stylometry Engine

Grounded in **four peer-reviewed frameworks**, [`linguistics.py`](skills/paper-deconstruction/scripts/linguistics.py) builds objective linguistic baselines from your target-venue exemplars and compares your English draft against them following **Stat Signal → Inspect Original Sentences → Decide Whether to Edit**:

- **Biber 67-Feature Multidimensional Register Profile** (`pybiber` / *PNAS* 2025): Measures per-1k-word rates of passives, nominalizations, attributive adjectives, 18 clause families, and synthetic-prose hotspots (such as trailing `, V-ing` participial clauses), strictly distinguishing `MATTR(100)` from short-text `TTR(<=200alpha)`.
- **Syntactic Templates & Repetition** (Shaib et al., *EMNLP* 2024): Computes POS compression ratio (`pos_zlib_cr`), POS 4/5-gram repetition rates, and adjacent-paragraph opening skeleton collisions.
- **Hyland Academic Metadiscourse**: Quantifies hedges, boosters, hedge/booster balance, self-mentions, transitions, and code glosses across sections.
- **Syntactic Load & Local Cohesion**: Tracks Mean Dependency Distance (MDD), sentence-length mean/CV, and adjacent-sentence content-word overlap.
- **Graceful Fallback & Comparison Guards**: Reads `record.json`, multi-file `.tex` (recursive `\input`/`\include` jailed to manuscript root), `.md`, `.txt`, and `.pdf`; falls back to pure-Python mode when `spaCy`/`pybiber` are absent, and skips incomparable Z-scores when engines or TTR/MATTR markers differ. Details in [`linguistics.md` (中文)](skills/paper-deconstruction/references/linguistics.md).

### 4. Zero-Dependency Local Asset Library

Saves every analyzed paper as `analysis.md`, `record.json`, and `source/assets/` original displays. [`library.py`](skills/paper-deconstruction/scripts/library.py) uses only the **Python standard library** for length measurement, structural validation, index generation, and multi-filter intersection search — with built-in **source-overwrite protection** (including hard-link checks) so CLI runs never clobber original PDFs, records, or figures. Schema details in [`library.md` (中文)](skills/paper-deconstruction/references/library.md).

### 5. Meta-Skill: Compile a Writing Guide into a Standalone Writing Skill

When synthesizing multiple exemplars, the resulting writing guide distinguishes recurring patterns, single-paper observations, author preferences, and official venue instructions. After delivery, you can optionally **compile that guide into a standalone personal Writing Skill** (`SKILL.md` + `references/writing-guide.md`): your unpublished drafts, raw data, and PDFs stay inside the original project while the new Skill stores only abstract moves, traceable bibliographic locators, and your chosen style preferences. See [`writing-skill.md` (中文)](skills/paper-deconstruction/references/writing-skill.md).

<details>
<summary><b>Preview: Sample outputs for Structure, Logic, Language, and Library Layout</b></summary>

#### 1. Structure Skeleton (format illustration)
```text
Paper: <Target Paper Title> | Denominator: Main Body (excludes abstract, captions, refs, appendix)
├─ 1. Introduction (21.4%, 5 paragraphs)
│  └─ Displays: Figure 1 (p.1 top-right, first cited in p02 to contrast baseline failure mode)
├─ 2. Method (34.8%, 8 paragraphs)
│  ├─ 2.1 Problem Formulation (3 paragraphs)
│  └─ 2.2 Proposed Mechanism (5 paragraphs; Algorithm 1 @ p.4)
└─ 3. Experiments (35.2%, 6 paragraphs)
Reported separately: Abstract; References; Appendix
```

#### 2. Logic Entry with Omission Loss
```text
1. Introduction
├─ sec-1-p02 [Primary: Narrow prior work to a concrete failure boundary | Supporting: Anchor Fig. 1]
│  Omission loss: Removing this leaves the proposed mechanism without a verifiable failure condition.
│  Relation to next: Condition/Dependency → sets up the design hypothesis in sec-1-p03.
└─ sec-1-p03 [Primary: State core approach and headline contributions]
   Sentence chain (S1→S3): failure boundary → design intuition → scoped experimental gains.
```

#### 3. Evidence-Bound Language Move
```text
ID: lang-08 | Category: Hedging & Concession | Sub-function: Scope conclusions to observed regime
Move: State verified regime → name uncovered conditions → specify validation needed
Abstract template: Within <verified evaluation regime>, our results support <evidenced claim>;
                   assessing <uncovered condition> remains for <specific experimental design>.
Reuse conditions: Claim strength matches actual test; future work reflects real uncovered factors.
```

#### 4. Local Library Layout
```text
paper-materials/
├── selection.md                # Candidate table, selection rationale, full-text status
├── index.json                  # Lightweight search index (never duplicates full body text)
└── papers/
    └── PAPER_ID/
        ├── analysis.md         # Traceable four-layer walkthrough report
        ├── record.json         # Structured sections, paragraphs, relations, and assets
        ├── measurements.json   # Length ratios and structural integrity checks
        └── source/
            ├── paper.pdf
            ├── body.md
            ├── publication-page.html
            └── assets/         # Cropped original tables/figures with full captions & notes
```

</details>

---

## Quick Start

### 1. Try the Built-In Demo First (Zero Setup)

Clone the repository and open Codex in the repo root to run the sample OSDI Skill against the StageReplay brief ([full walkthrough](examples/osdi-abstract-demo/README_EN.md#reproduce-the-demo)):

```bash
git clone https://github.com/LunarXuan/paper-deconstruction.git
cd paper-deconstruction
```

### 2. Install the Skill (Codex, Claude Code & Agent Skills Compatible)

**Option A: Install directly in Codex via `$skill-installer` (recommended)**

```text
Use $skill-installer to install skills/paper-deconstruction from the GitHub
repository LunarXuan/paper-deconstruction. I will invoke $paper-deconstruction
in a new task after installation.
```

**Option B: Copy manually into your local skills directory** (keep `SKILL.md`, `references/`, `scripts/`, and `agents/` intact)

```bash
# OpenAI Codex (macOS / Linux)
mkdir -p ~/.codex/skills
cp -R skills/paper-deconstruction ~/.codex/skills/paper-deconstruction

# OpenAI Codex (Windows PowerShell)
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force skills\paper-deconstruction "$env:USERPROFILE\.codex\skills\paper-deconstruction"

# Claude Code (Open Agent Skills layout)
mkdir -p ~/.claude/skills
cp -R skills/paper-deconstruction ~/.claude/skills/paper-deconstruction
```

> With a custom `CODEX_HOME`, install into `$CODEX_HOME/skills/paper-deconstruction/`.
> To enable full 67-feature Biber profiling and direct PDF reading in `linguistics.py`, optionally install:
> ```bash
> python -m pip install spacy pybiber "polars<2" pymupdf
> python -m spacy download en_core_web_sm
> ```

### 3. Pick Your Workflow in 30 Seconds

| What You Want to Do | Recommended Invocation |
| :--- | :--- |
| **Read directly from local Zotero** | Specify a paper title/DOI, a collection (recursively deduplicated), or omit scope to process the full library |
| **Select exemplars + full 4-layer analysis** | Give your topic, target venue, and years; get vetted exemplars + searchable library |
| **Deconstruct a local PDF** | Point to your PDF and focus sections (e.g., Method / Experiments) with original displays |
| **Cross-lingual study (CN ↔ EN)** | Explain an English paper in Chinese while preserving English abstract templates (or vice versa) |
| **Retrieve library assets to draft** | Query saved moves (e.g., "research gap" or "limitations") and draft from your own results |
| **Build a venue guide → standalone Skill** | Compare multiple target-venue papers and compile an independent reusable writing Skill |

<details>
<summary><b>Copy-paste prompt templates for 4 common tasks</b></summary>

#### 1. Target-Venue Exemplar Selection → Guide & Optional Skill
```text
Use $paper-deconstruction. I am writing an English NLP methods paper.
Select examples from the venues, tracks, and publication years I specify.
Focus on their abstracts and results sections. Explain what each paragraph
does, how key sentences connect, and how numbers and figures support the claims.
Save a writing guide with source locators, then ask whether to create a Skill from it.
```

#### 2. Deconstruct a Specific Local PDF
```text
Use $paper-deconstruction to analyze the PDF I attached.
I am preparing a conference submission and want to study its Method and Experiments.
Output the section skeleton, paragraph-by-paragraph roles with omission loss,
and cropped original displays, then explain what transfers to my study.
```

#### 3. Bilingual Study (English Paper, Chinese Walkthrough, English Templates)
```text
Use $paper-deconstruction to analyze this English paper.
Explain in Chinese, keep the abstract sentence templates in English,
and attach Chinese functional notes and reuse conditions.
```

#### 4. Retrieve Assets & Draft from Your Real Findings
```text
Use $paper-deconstruction to search my existing material library for
"introducing a research gap" moves in the Introduction.
Using my real results below, organize this paragraph and explain which
library items you used and how they were adapted to my evidence.
```

</details>

---

## Local Measurement & Stylometry Scripts

Run from the **repository root** (replace `paper-materials` and `PAPER_ID` with your own paths):

```bash
# 1. Try immediately on the bundled StageReplay example (runs in pure Python; counts 7 body sentences)
python skills/paper-deconstruction/scripts/linguistics.py profile examples/osdi-abstract-demo/abstract.md

# 2. Build a multi-paper venue stylometry baseline and audit your draft for Z-score deviations
python skills/paper-deconstruction/scripts/linguistics.py profile \
  ./paper-materials/papers/PAPER_1/record.json ./paper-materials/papers/PAPER_2/record.json \
  --output ./work/venue_baseline.json
python skills/paper-deconstruction/scripts/linguistics.py compare \
  ./draft.tex --baseline ./work/venue_baseline.json --top 12

# 3. Measure & validate a reviewed record.json (Python stdlib only)
python skills/paper-deconstruction/scripts/library.py measure ./paper-materials/papers/PAPER_ID/record.json \
  --output ./paper-materials/papers/PAPER_ID/measurements.json

# 4. Build/update the local index and run intersection search
python skills/paper-deconstruction/scripts/library.py index ./paper-materials --output ./paper-materials/index.json
python skills/paper-deconstruction/scripts/library.py search ./paper-materials/index.json --query "gap" --kind logic
python skills/paper-deconstruction/scripts/library.py search ./paper-materials/index.json --kind table --venue "ACL"
```

> **Tool boundary**: Local scripts handle deterministic counting, validation, indexing, keyword search, and corpus stylometry; paper discovery, full-text retrieval, PDF/OCR parsing, and semantic deconstruction use the tools available in your agent environment. `search` also supports `--function`, `--section`, `--venue-type`, `--year-from`, `--year-to`, `--direction`, and `--limit`.

---

## Languages & Scope Boundaries

| Aspect | Behavior & Honest Limits |
| :--- | :--- |
| **Paper & Walkthrough Languages** | Supports both Chinese and English papers; explanations default to Chinese and can be requested in English or bilingual format |
| **Length Counting** | Combines Chinese characters, Latin-script words, and numeric tokens with explicit denominators and exclusions; always check official venue word-count rules ([`structure.md` (中文)](skills/paper-deconstruction/references/structure.md)) |
| **Best Fit** | Learning target-venue writing craft, building a personal or lab writing-asset library, auditing draft register/syntactic repetition, and compiling custom writing Skills |
| **Non-Goals** | Does not trigger standalone for quick 30-second summaries, full-text translation, or generic peer review; never invents experimental results, citations, or redrawn "original" tables |
| **Known Boundaries** | End-to-end full-paper trial completed on English papers plus mixed CN/EN counting tests; full-paper Chinese walkthroughs are still being expanded; scanned/complex PDFs depend on available parsers and explicitly mark missing ranges as `partial` |

---

## Validation & Tests

- **38 Automated Script Unit Tests**:
  - [`test_library.py`](skills/paper-deconstruction/scripts/test_library.py) (**23 tests**): Mixed CN/EN token counting, non-double-counted nested sections, non-body exclusions, malformed-record & broken-link diagnostics, source/hard-link overwrite protection, multi-filter search, and zero-hit handling.
  - [`test_linguistics.py`](skills/paper-deconstruction/scripts/test_linguistics.py) (**8 tests**): StageReplay 7-sentence verification, `profile`/`compare` round-trip, overwrite protection, LaTeX comment stripping & root-directory jail, exact `TTR(<=200alpha)` vs `MATTR(100)` boundary, cross-engine mismatch guard, and pure-Python fallback without `spaCy`.
  - [`test_zotero_local.py`](skills/paper-deconstruction/scripts/test_zotero_local.py) (**7 tests**): Title/DOI/Zotero-URL lookup, recursive collection + subcollection deduplication, duplicate collection disambiguation, stored/linked attachment resolution, and supplement detection.
- **Real-Paper Walkthroughs**:
  - **Full English ACL 2024 Trial**: [Speculative Contrastive Decoding](https://aclanthology.org/2024.acl-short.5/) (ACL 2024 Short Papers) — 9 full pages read, 20 body source units annotated paragraph-by-paragraph, 45 library materials indexed, 5 figures & 2 tables verified, and 4 search queries exercised.
  - **Three-Paper OSDI Demo**: [`examples/osdi-abstract-demo/`](examples/osdi-abstract-demo/deconstruction_EN.md) — section outlines, full abstracts, selected introduction passages, and display references across TensorFlow, Ray, and TVM.

```bash
# Run all script unit tests from the repository root
python -B skills/paper-deconstruction/scripts/test_library.py
python -B skills/paper-deconstruction/scripts/test_linguistics.py
python -B skills/paper-deconstruction/scripts/test_zotero_local.py
```

---

## Repository Structure

```text
paper-deconstruction/
├── README.md                              # Simplified Chinese README
├── README_EN.md                           # English README
├── LICENSE                                # MIT License
├── assets/
│   ├── hero-banner.jpg                    # Hero architecture overview banner
│   └── osdi-demo-showcase.svg             # 3-step OSDI-to-StageReplay visual diagram
├── examples/
│   └── osdi-abstract-demo/                # Reproducible bilingual OSDI → StageReplay walkthrough
│       ├── README.md / README_EN.md
│       ├── deconstruction.md / deconstruction_EN.md
│       ├── fictional-project.md
│       ├── abstract.md
│       └── generated-skill/osdi-abstract-demo/
└── skills/
    └── paper-deconstruction/              # Installable Agent Skill package
        ├── SKILL.md                       # Main entry point: routing, rules, and workflow
        ├── agents/openai.yaml             # Display metadata
        ├── references/                    # 10 staged reference guides (progressive disclosure)
        │   ├── zotero.md                  # Local Zotero read-only lookup & main-PDF verification
        │   ├── selection.md               # Target-venue selection & version auditing
        │   ├── structure.md               # Layer 1: two-pass reading & counting rules
        │   ├── logic.md                   # Layer 2: paragraph roles, omission loss & sentence chains
        │   ├── language.md                # Layer 3: 4 functional move classes & evidence conditions
        │   ├── linguistics.md             # Optional: 4 corpus-linguistics frameworks
        │   ├── details.md                 # Layer 4: original displays, citations & layout
        │   ├── library.md                 # Local asset schema & retrieval protocol
        │   ├── writing-guide.md           # Multi-paper synthesis into writing guides
        │   └── writing-skill.md           # Meta-Skill compilation guidelines
        └── scripts/
            ├── zotero_local.py            # Local Zotero read-only reader (item / collection / full library)
            ├── library.py                 # Measurement, validation, indexing & search (stdlib)
            ├── linguistics.py             # Corpus-linguistics stylometry engine (with fallback)
            ├── test_zotero_local.py       # 7 local Zotero lookup & deduplication unit tests
            ├── test_library.py            # 23 library unit tests
            └── test_linguistics.py        # 8 stylometry & safety-guard unit tests
```

---

## Ecosystem, Acknowledgements & License

Works alongside whatever literature search and PDF parsers are already available in your environment (such as Docling, MinerU, or GROBID) without forcing heavy upfront installs. Design inspiration is gratefully acknowledged from the following open-source projects (none are mandatory dependencies):

- **Document parsing concepts**: [Docling](https://github.com/docling-project/docling), [MinerU](https://github.com/opendatalab/MinerU), [GROBID](https://github.com/grobidOrg/grobid)
- **Source grounding & argument analysis**: [PaperQA2](https://github.com/Future-House/paper-qa), [PaperForge](https://github.com/FeijiangHan/PaperForge)
- **Venue adaptation & academic writing skills**: [K-Dense-AI/scientific-agent-skills (venue-templates)](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/venue-templates), [Yila-AI](https://github.com/Yila-AI/awesome-research-skills), [SNL-UCSB/paper-writing-skill](https://github.com/SNL-UCSB/paper-writing-skill), [Best-Paper-Writing-Skill](https://github.com/gulucaptain/Best-Paper-Writing-Skill), [PaperSpine](https://github.com/WUBING2023/PaperSpine), [WenyuChiou/academic-writing-skills](https://github.com/WenyuChiou/academic-writing-skills)

Issues and PRs are welcome — especially full-paper Chinese walkthroughs, cross-discipline examples, and parser integrations. Released under the [MIT License](LICENSE).

---

## Community

Visit [LINUX DO](https://linux.do/) to explore open-source tools, AI workflows, and community discussions.
