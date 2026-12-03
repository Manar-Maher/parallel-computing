# CSCI465 / ECEN433 — Research Project: Automatic Parallelization

Term-paper project for **Introduction to Parallel Computing** (Fall 2026).
This repository holds the source material, draft, and final deliverables for the paper.

## 1. Project summary

Automatic parallelization transforms sequential code into parallel code **without programmer
intervention** — analyzing the code, detecting parallelizable regions, and coordinating execution
for speedup. The goal of this project is to study the area, apply/analyze an automatic
parallelization technique on a real (sequential) codebase, measure the performance gains, and
report findings in an IEEE-format paper.

- **Main deliverable:** a **4–6 page term paper in 10 pt IEEE style (PDF)** on a topic relevant to
  automatic parallelization.
- **Group size:** 4–6 students (this group: **6**).
- **Reference text:** Samuel P. Midkiff, *Automatic Parallelization: An Overview of Fundamental
  Compiler Techniques*, Morgan & Claypool, 2012 (`morgancalypool-automatic-parallelization.pdf`).
- **Project spec:** `CSCI465ECEN433 Project Specification.pdf`.

## 2. Deliverables and dates

| Item | Weight | Due |
|------|--------|-----|
| Phase I — Final Term Paper (4–6 pages, IEEE 10 pt, PDF) | 15 marks | TBA |
| Phase II — Presentation & Discussion | 5 marks | TBA |
| Research **proposal** submission | — | **Friday, Dec 25, 2026** |

Phase II is graded on: time management, presentation clarity, and Q&A.

## 3. Required paper structure

1. **Title & Abstract** — catchy, summarizes the main insight.
2. **Introduction** — motivation, problem definition, main contributions.
3. **Related Work** — how others addressed the problem; cite from IEEE Xplore, ACM DL,
   SpringerLink, ScienceDirect, Google Scholar.
4. **Proposed Solution** — the technique/approach (analysis + transformation, and/or the tool built).
5. **Evaluation and Results** — codebase, identified parallelization opportunities, implemented
   techniques, performance gains, comparison original vs. parallel, discussion.
6. **Conclusion and Future Work.**

### Suggested page budget (target ~5–6 pages)

| Section | Target length |
|---------|---------------|
| Title + Abstract | ~0.3 page |
| Introduction | ~0.8 page |
| Related Work | ~0.7 page |
| Proposed Solution | ~1.5 pages |
| Evaluation & Results | ~1.3 pages |
| Conclusion & Future Work | ~0.5 page |
| References | ~0.5–0.9 page |

## 4. Team assignment — 6 people

Each owner is responsible for the **content, citations, and figures** of their section, and for
reviewing two other sections before the final integration.

| # | Member | Primary ownership | Secondary role |
|---|--------|-------------------|----------------|
| 1 | _TBD_ | Title, Abstract, Introduction | **Lead editor** — integration, IEEE formatting, deadline tracking, submission |
| 2 | _TBD_ | Related Work | **Bibliography manager** — reference collection, citation consistency (Mendeley/EndNote) |
| 3 | _TBD_ | Proposed Solution — Analysis | Compiler fundamentals, data-flow/alias/dependence analysis (book Ch. 1, 2, 7) |
| 4 | _TBD_ | Proposed Solution — Techniques | Parallelization + loop transformations, tiling (book Ch. 3, 4, 5) |
| 5 | _TBD_ | Evaluation & Results | **Implementation lead** — codebase, OpenMP/MPI/ISPC, profiling (Gprof/Perf/VTune), tables & figures |
| 6 | _TBD_ | Conclusion & Future Work | **Presentation lead** — slides, Q&A prep, rehearsal; distributed-memory & future directions (book Ch. 6, 8.9) |

### Detailed tasks

**Member 1 — Lead editor, Title/Abstract/Introduction**
- Draft a catchy title and a self-contained abstract (problem, approach, key result, ~150–200 words).
- Write the Introduction: motivation, problem definition, and an explicit bullet list of contributions.
- Own the IEEE 10 pt template (Overleaf or Word), page budget, and final PDF assembly.
- Run the integration pass and resolve overlaps/duplications across sections.

**Member 2 — Related Work + References**
- Search IEEE Xplore, ACM DL, SpringerLink, ScienceDirect, Google Scholar for prior work.
- Group related work into themes (dependence analysis, loop transformations, speculative/TLS,
  distributed-memory compilation, modern compiler/ML-driven auto-parallelization).
- Maintain the shared bibliography; enforce one citation style; verify all DOIs/URLs.
- Write Related Work and position this project's approach against prior work.

**Member 3 — Proposed Solution: Analysis**
- Explain the analysis pipeline: data-flow analysis, alias analysis, abstract interpretation,
  dependence testing (book Ch. 2), plus Diophantine/Omega-style dependence tests (Ch. 7).
- Define the specific technique the paper proposes/analyzes and its assumptions (regular vs.
  irregular code, shared vs. distributed memory).
- Produce 1–2 conceptual figures (use draw.io / Gliffy) and the relevant equations/algorithms.

**Member 4 — Proposed Solution: Techniques**
- Cover loop parallelization strategies, producer/consumer synchronization, recursion/while-loop
  parallelization, and software pipelining (book Ch. 3).
- Cover dependence-removing transformations (privatization, reduction recognition, node splitting)
  and performance transformations (blocking, unrolling, fusion/fission, interchange, tiling) —
  book Ch. 4–5.
- Describe how these are mapped onto OpenMP/MPI/ISPC in the evaluated codebase.

**Member 5 — Evaluation & Results + Implementation**
- Select a sequential codebase (C/C++/Python/Java) and identify hotspots with Gprof/Perf/VTune.
- Implement the parallelization (OpenMP/MPI/ISPC), record speedup, scalability, and overhead.
- Build the results table(s) and figures (original vs. parallel, strong/weak scaling).
- Write up the methodology, experimental setup (hardware, thread/core counts, compiler flags),
  results, and a critical discussion of what limited the gains.

**Member 6 — Conclusion, Future Work, Presentation**
- Summarize findings, limitations, and future directions (book Ch. 6 distributed memory; Ch. 8.9
  current/future directions in parallelizing compilers).
- Lead Phase II: build slides, assign speaking parts, prepare anticipated Q&A, and rehearse timing.
- Proofread the full paper for spelling/grammar (Grammarly) before submission.

## 5. Timeline / milestones

| Date | Milestone | Owner(s) |
|------|-----------|----------|
| Week 1 (by Dec 8) | Finalize topic + outline; choose codebase; open shared draft/bibliography | All (M1 leads) |
| Week 2 (by Dec 15) | First drafts: Analysis, Related Work, technique outline; hotspots profiled | M2, M3, M4, M5 |
| Week 3 (by Dec 22) | Full draft assembled; experiments complete; **proposal ready** | All (M1 integrates) |
| **Dec 25, 2026** | **Submit research proposal** | M1 |
| Post-proposal | Revisions, polish, final PDF; presentation build + rehearsal | All (M6 leads) |

## 6. Working conventions

- **Format:** IEEE conference template, 10 pt, two columns, 4–6 pages (references included).
- **Writing tools:** Overleaf (shared LaTeX) or Word; Grammarly for grammar.
- **Figures:** draw.io or Gliffy; export vector/PDF where possible.
- **Citations:** Mendeley or EndNote; keep a single `references.bib` (if LaTeX).
- **Repo layout (target):**
  ```
  paper/            # draft (main.tex / .docx), figures, references.bib
  code/             # sequential codebase + parallelized version
  results/          # profiling output, timings, generated tables/figures
  slides/           # Phase II presentation
  ```
- **Workflow:** one branch per member/role; open a PR into `main`; at least one reviewer.
  Do not merge without M1's formatting check.

## 7. Open decisions (resolve in Week 1)

1. Is the "proposed solution" a **survey/synthesis** of auto-parallelization techniques, or an
   **implemented tool/pass**? (Spec allows "any relevant topic"; pick one and scope accordingly.)
2. Which **language/tooling**: C/C++ with OpenMP, MPI, or ISPC?
3. Which **codebase** to profile and parallelize.
4. Which **paper venue/style references** anchor the Related Work.

## 8. Final submission checklist

- [ ] IEEE 10 pt format, 4–6 pages, PDF compiles cleanly
- [ ] All six required sections present and in order
- [ ] Abstract is self-contained and catchy
- [ ] Every claim/figure backed by a citation or measurement
- [ ] Original vs. parallel results table + speedup/scaling figures included
- [ ] Consistent citation style; all links verified
- [ ] Spelling/grammar pass done
- [ ] Proposal submitted by Dec 25, 2026
- [ ] Slides + Q&A prep ready for Phase II
