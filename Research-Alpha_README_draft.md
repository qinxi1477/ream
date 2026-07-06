<p align="center">
  <img src="docs/assets/research-alpha-hero.png" alt="Research Alpha" width="100%">
</p>

<h1 align="center">Research Alpha</h1>

<p align="center">
  <b>Evidence-grounded research idea engine for AI/ML papers.</b><br>
  Mine elite-paper logic → migrate it into your research domain → stress-test ideas with reviewer-style feedback.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/python-%E2%89%A53.9-blue">
  <img alt="Local first" src="https://img.shields.io/badge/local--first-SQLite-green">
  <img alt="CLI + GUI" src="https://img.shields.io/badge/interface-CLI%20%2B%20GUI-purple">
  <img alt="Evidence grounded" src="https://img.shields.io/badge/ideas-evidence--grounded-pink">
</p>

---

## Why Research Alpha?

Most paper tools summarize papers. Research Alpha tries to do something more ambitious:

> **Turn strong papers into reusable research logic, then use that logic to generate defendable new ideas.**

Instead of asking only “what does this paper say?”, Research Alpha asks:

- What old belief did a strong paper overturn?
- What bottleneck made the old route fail?
- What reframing made the work publishable?
- Why was the timing right?
- What evidence design made the claim believable?
- Where does the idea stop working?

That extracted structure becomes an **Idea Genome Card**. Multiple genome cards become **Pattern Cards**. New ideas are then generated inside this evidence boundary, not from generic LLM brainstorming fog.

---

## What it does

Research Alpha is a local CLI + browser GUI for building a personal research-idea engine.

| Stage | What happens |
|---|---|
| **Harvest** | Collect papers from local seeds, OpenAlex, Semantic Scholar, OpenReview, and venue/award sources. |
| **Score** | Weight papers using venue, award, citation, oral/spotlight, and other quality signals. |
| **Genome** | Extract the causal storyline of strong papers into Idea Genome Cards. |
| **Pattern** | Aggregate reusable research moves from multiple genome cards. |
| **Ideate** | Generate candidate ideas with `storyline_trace` and `evidence_basis`. |
| **Rank** | Rank ideas by novelty, value, frontier fit, feasibility, and defensibility. |
| **Review loop** | Run 3 to 5 reviewer/refinement rounds before finalizing an idea. |
| **Session memory** | Continue multi-turn idea sessions with compressed memory and persistent local state. |

---

## System picture

<p align="center">
  <img src="docs/assets/research-alpha-workflow.png" alt="Research Alpha workflow" width="100%">
</p>

```text
Research direction / intent query
        ↓
Frontier paper harvest + Gold evidence library
        ↓
Full-text / metadata / limitation extraction
        ↓
Idea Genome Cards: old belief → bottleneck → reframing → why now → evidence design → failure boundary
        ↓
Pattern Cards: reusable top-paper logic moves
        ↓
Evidence-grounded candidate ideas
        ↓
Prior-art gate + ranking gate + reviewer loop
        ↓
Final idea dossier + persistent research session
```

---

## Quick start

```bash
git clone https://github.com/qinxi1477/Research-Alpha.git
cd Research-Alpha

python3 -m venv .venv
source .venv/bin/activate
pip install -e .

cp .env.example .env
```

Configure one LLM provider:

```bash
# DeepSeek
./ra llm ds sk-...

# or OpenAI
./ra llm openai sk-...
```

Initialize the local workspace:

```bash
./ra init
./ra status
./ra ask
```

Start the local GUI:

```bash
./ra gui --host 127.0.0.1 --port 8767
```

Open:

```text
http://127.0.0.1:8767
```

---

## Fast demo without relying on remote APIs

Use bundled sample papers to smoke-test the local evidence pipeline:

```bash
./ra harvest --file seeds/demo_papers.jsonl
./ra score
./ra genome-build --limit 5 --extractive
./ra pattern-build --limit 5 --extractive
./ra evidence
```

Then generate ideas:

```bash
./ra ideate "research agents for reliable scientific discovery" \
  --remote openalex \
  --limit 20 \
  --ideas 3 \
  --session \
  --lang zh
```

Refine the latest session:

```bash
./ra step --latest "make the novelty boundary sharper and the first experiment more falsifiable"
./ra reviewer --latest
./ra review-loop --latest --rounds 4
./ra session-dossier --latest
```

---

## Build a stricter Gold evidence base

For a small local Gold-paper seed set:

```bash
./ra gold-seed --file seeds/gold_papers.jsonl --fulltext --extractive-genomes
./ra evidence --papers 20
```

For a stricter LLM-backed evidence base:

```bash
./ra gold-build \
  --remote openalex \
  --venues ICLR,NeurIPS,ICML,CVPR,ICCV \
  --from-year 2024 \
  --to-year 2026 \
  --per-venue-year 20

./ra quality-enrich --limit 40 --apply
./ra score
./ra genome-build --limit 8 --provider ds
./ra pattern-build --limit 8 --provider ds
./ra evidence
```

---

## Core concepts

### Gold Evidence

High-quality papers used as idea standards, such as best-paper, outstanding-paper, oral, or other verified high-signal works. Gold evidence is kept separate from ordinary frontier context.

### Idea Genome Card

A compact card that extracts the hidden research logic of one strong paper:

```text
old belief → bottleneck → reframing → why now → evidence design → failure boundary
```

This is not a paper summary. It is a reusable map of why the paper became a publishable idea.

### Pattern Card

A reusable research move aggregated from several Idea Genome Cards. Pattern Cards help Research Alpha avoid surface-level copying and instead transfer deeper logic.

### Evidence Basis

Every generated idea should explain which evidence supports its innovation, logic, feasibility, value, and defensibility.

### Storyline Trace

A provenance trail showing how a historical paper logic was migrated into the current research direction.

### Reviewer Loop

A 3 to 5 round loop that critiques and revises the idea before final output. The critic is intentionally allowed to reject user instructions if they weaken novelty, value, or defensibility.

---

## GUI features

The browser GUI supports:

- creating a new research-idea search;
- continuing an existing idea session;
- viewing and deleting conversation history;
- checking evidence readiness;
- changing retrieval and model settings;
- opening the evidence library;
- adding user papers by arXiv, DOI, or OpenReview links;
- running manual review or the automatic review loop.

<p align="center">
  <img src="docs/assets/gui-preview.png" alt="Research Alpha GUI preview" width="100%">
</p>

---

## Common commands

```bash
./ra gui                         # local Web UI
./ra status                      # project, database, and provider status
./ra llm                         # inspect or configure provider
./ra ask                         # quick provider smoke test
./ra harvest --file ...           # import local paper metadata
./ra gold-build                   # expand strict excellent-paper evidence
./ra quality-enrich --apply       # annotate quality metadata
./ra score                        # compute paper weights
./ra top                          # show top papers
./ra trends                       # build frontier trend report
./ra limitations                  # extract recent limitation signals
./ra fulltext                     # fetch/extract full-text evidence snippets
./ra genome-build                 # build Idea Genome Cards
./ra pattern-build                # build Pattern Cards
./ra evidence                     # evidence readiness audit
./ra audit                        # provenance and grounding audit
./ra cleanup                      # dry-run or apply evidence cleanup
./ra ideate "..."                 # generate ideas
./ra idea-rank                    # rank candidate ideas
./ra sessions                     # list idea sessions
./ra step --latest "..."          # refine session
./ra reviewer --latest            # reviewer gate
./ra review-loop --latest         # automatic reviewer/refinement loop
./ra session-dossier --latest     # final idea dossier
```

Full command list:

```bash
./ra --help
```

---

## Repository layout

```text
research_alpha/        Core package: CLI, GUI, DB, evidence logic, LLM adapter
configs/               Venue and award-signal configuration
seeds/                 Tiny demo paper corpus
tests/                 Unit and integration tests
scripts/               Local and live verification helpers
docs/                  Implementation notes
data/                  Local SQLite runtime state, ignored except .gitkeep
outputs/               Generated reports/dossiers, ignored except .gitkeep
```

---

## Local-first design

Research Alpha stores runtime state locally in SQLite. Generated dossiers, local databases, environment variables, virtual environments, and caches should not be committed.

```text
.env
.venv/
data/*
outputs/*
work/
```

Keep API keys and generated private dossiers out of commits.

---

## Tests

```bash
python3 -m unittest -b tests.test_app tests.test_llm tests.test_full_text
scripts/verify_local.sh
```

---

## Roadmap

- Daily paper reader mode: scheduled arXiv/OpenReview ingestion.
- GitHub Actions workflow for automatic paper harvesting and report generation.
- GitHub Pages publishing for public daily/weekly research reports.
- Better retrieval stack: BM25 + embedding retrieval + reciprocal rank fusion.
- Richer GUI screenshots, idea dossier examples, and one-click demo dataset.
- Import/export of personal paper libraries and generated research sessions.

---

## Chinese summary / 中文简介

Research Alpha 是一个本地运行的科研 idea agent。它不是普通论文摘要工具，而是把优秀论文拆成可迁移的“研究逻辑”：旧共识、瓶颈、重新定义问题、为什么现在能做、如何设计证据、失败边界在哪里。随后系统把这些逻辑迁移到你的研究方向，并通过证据门、prior-art 检查、排序和审稿式反馈循环，生成更能被顶会审稿人检验的候选 idea。

推荐使用方式：

```bash
./ra gui --host 127.0.0.1 --port 8767
```

或者直接生成一个中文 idea session：

```bash
./ra ideate "长视频理解中的记忆遗忘机制" --remote openalex --limit 20 --ideas 3 --session --lang zh
```

---

## Citation

If Research Alpha helps your research workflow, please star the repository and cite/link this project in your notes or public writeups.
