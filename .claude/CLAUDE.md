# CLAUDE.md

Last modified: 2026-12-09

This is the entry point. It holds only what every task needs. The detail lives in the
context files indexed below, and you should open those only when a task needs them.

## Project

**QMIR 2026-fall**: Quantitative Methods in International Relations, Bayesian, taught in
R/Quarto by Tristan Muno, University of Mannheim. 12 weekly Wednesday sessions of 90 minutes,
9 Sep to 9 Dec 2026 (28 Oct and 4 Nov cancelled), then a take-home exam. Term constants (org,
dates, thresholds, the week plan) live in `course.yml` and nowhere else.

- **Live site:** <https://qmir-2026-fall.github.io/>, published from `website/`.
- **This repo is PUBLIC** (FOSS course materials): `qmir-2026-fall/qmir-2026-fall.github.io`.
- **`solutions/`** is a **private submodule** holding every sample solution and the whole exam.

## Status (as of 2026-12-09)

- Weeks 1 to 11 are live (`website/slides/week01.qmd` to `week11.qmd`). Week 10 covers
  interactions (dummy coding, a moderation DAG, four models compared with LOO, a
  marginal-effects plot) in x, z, c notation.
- Homework 02 to 11 are released (`homework/`, org repos `hw-02` to `hw-11`). Up to hw-10 the
  sample solutions are in `solutions/`, and the hw-02 to hw-10 solution PDFs are published. From
  hw-10 on, starters give only a heading per workflow step.
- The multilevel session was dropped on 2026-11-11 after 4 Nov was cancelled. Synthesis is now
  week 12, and homework runs from week 2 to week 11 (10 in all).
- The week 11 deck is **live** (`website/slides/week11.qmd`, published 2026-12-02): link
  functions, logit and probit, priors on the log-odds scale with an OJS dashboard
  (`website/apps/logit-priors.qmd`), confusion matrix and ROC at step 6b, and three turnout models (naive, adjusted, probit) reported on the probability scale. Its fits run four
  parallel chains started near zero (`init_near_zero()`), which the deck explains because the
  Brexit homework fails to initialise with random starts on raw-scale predictors.
- Homework 11 is **released** (2026-12-02, org repo `hw-11`, `homework/hw-11/`, Brexit survey,
  two probit models, due 9 Dec). Its fall sample solution is written (`solutions/hw-11/`,
  2026-12-08) but not yet published.
- The week 12 deck is **converted** (`website/slides/week12.qmd`, 2026-12-09, not yet published):
  an evaluation reminder, a recap of weeks 1 to 11, a primer on hierarchical models (simulated EU
  trust by income in ten member states, five cached fits, the OJS pooling dashboard
  `website/apps/pooling.qmd`), frequentist vs Bayesian reading on the week 8 V-Dem model, and the
  exam briefing. The primer is stated as not exam material.
- The exam is **released** (2026-12-09, private template repo `exam`, read access through the
  org team `students`, see `github.md`). Topic: campaign salience and pro-environmental voting
  in the EP (Fauli Molas 2026), H1 association, H2 interaction with EP groups. Data:
  Stefan's `MEPs.dta`, shipped as is. Source in `solutions/exam/template/`, sample solution in
  `solutions/exam/solution.qmd`. Open item: in that file `total_tweets` is 0 for 149 MEPs who
  did tweet, so their salience was zeroed. Tell Stefan, and do not penalise students for it.

## Golden rules

- The **website is the single source of truth**. If it is not linked from the site, it does
  not exist.
- **Never commit solution or exam content into this repository.** Its history is
  world-readable forever. Everything students must not see early lives in `solutions/`. Two
  guards back this up and both must stay (see `workflow.md`).
- Everything is **Quarto and R**. One naming convention. No hand-typed rosters, schedules or
  homework status.
- **Methods voice.** The course is Bayesian by design. Do not add frequentist alternatives,
  p-values or null hypothesis tests unless explicitly asked. Contrast, never substitute. Priors
  are philosophical commitments and are defended on principled grounds (`course-design.md`).

## Rules that break something silently

Repeated here so they are always in context. The full rules, with their checker codes, are in
the style files.

- **Prose:** no em dashes, no en dashes, no semicolons (`E001`, `E002`). Use a comma, a colon,
  parentheses, or `--`. Code, YAML, SCSS and URLs are exempt. (`writing.md`)
- **One sentence per line** in every `.qmd` and every student-facing `README.md`: never
  hard-wrap a sentence, never put two on one line (`E003`, `E004`). The manuals in `.claude/`
  are the exception and stay hard-wrapped at 95 columns. (`writing.md`)
- **Cross-references:** every figure, table, equation and `##`/`###` heading is labelled and
  referenced by label, id first, then classes. (`writing.md`)
- **Callouts:** `note`, `warning`, `important`, `tip`. No `caution`. (`writing.md`)
- **R:** `here()` for every path, `|>` never `%>%`, `theme_classic()` and `colour =`,
  `case_match()`, `set.seed()`, explicit `prior =` on every `brms` call. (`r-code.md`)
- **Slides:** 1050 x 700 canvas. Ladder `{.smaller}`, then `.small`, then `.xsmall`, then split.
  Inline `font-size` is an error. (`slides.md`)
- **Parsed contracts:** a deck title reads `Week NN: <topic>`, filenames are zero-padded, the
  8-step table is included and never pasted. (`slides.md`, `workflow.md`)

## Working rules

- **Run the style gate before committing:** `./automation/check-authoring.ps1`, and
  `-Week NN -Fit` before publishing a deck. `publish-site.ps1` refuses to publish on failure.
- **Staged material is out of scope** until it is converted. Do not edit `_weekNN.qmd` or
  `homework/_import/` except as part of converting that week.
- **The feedback-policy banner** is reproduced verbatim wherever it appears. Its text is in
  `workflow.md`.
- **Submodule order:** commit and push inside `solutions/` first, then commit the bumped pointer
  in this repo. Explain git operations on the submodule before running them.
- **`.claude/context/` is Tristan's own folder** (git-ignored, because this repo is public). It
  holds his notes and to-dos (`notes.md`). Read a file there only when he points to it. Do not
  edit it.

## Stack and commands

- **Quarto**, **R** (plus TinyTeX for PDF), `brms`, `git`, `gh` (authenticated), and the
  `claude` CLI for the opt-in feedback job. The slide-fit check also wants the R package
  `chromote` and Chrome or Edge, and skips cleanly without them.
- All scripts are PowerShell under `automation/`, and each accepts `-DryRun`.

```powershell
./automation/check-authoring.ps1                 # style gate, whole repo
./automation/check-authoring.ps1 -Week 04 -Fit   # one deck, plus slide-fit measurement
./automation/publish-site.ps1                    # gate, render, publish to gh-pages
./automation/release-homework.ps1 -Week 04       # create/refresh the hw-04 template repo
./automation/release-solution.ps1 -Week 04       # after the due date
./automation/ai-feedback/run-feedback.ps1 -Week 04
./automation/tracking.ps1                        # refresh homework status
```

## Context index

| File | Read when… | Last modified |
|------|-----------|---------------|
| `.claude/workflow.md` | adding or converting a week, releasing homework or solutions, publishing, touching the repo layout, `course.yml`, the submodule or the leak guards (topology, term pipeline, feedback banner, naming, staging, automation contracts) | 2026-12-09 |
| `.claude/course-design.md` | planning what a session or homework teaches, the 8-step workflow, the exam, or methods voice (lessons from qmir-2026, scaffolding backward from the exam, deliberate non-goals) | 2026-11-11 |
| `.claude/writing.md` | authoring or editing any `.qmd`, a student-facing `README.md`, a glossary entry, or any math (prose rules, one sentence per line, cross-references, callouts, notation, writing down a model) | 2026-11-11 |
| `.claude/r-code.md` | writing or editing R code in any `.qmd` or script (paths, tidyverse, setup chunk, figures, tables, `brms`) | 2026-11-18 |
| `.claude/slides.md` | anything under `website/slides/`, or acting on a `check-authoring.ps1` finding (canvas, size ladder, columns, deck grammar and YAML, the two check stages) | 2026-12-09 |
| `.claude/github.md` | the org, template repos, the student link, org permissions, rosters, attendance or progress tracking | 2026-12-09 |
| `.claude/week06-notes.md` | editing the week 6 deck or the globe dashboard under `website/apps/` (decisions, dashboard structure, open items) | 2026-10-14 |
| `.claude/feedback.md` | the opt-in AI feedback job or exam grading (trigger, inputs, output, safety) | 2026-12-05 |

## Maintaining this system

- Every context file starts with `last_modified: YYYY-MM-DD` frontmatter. On any content edit,
  update it and the index row above.
- Each fact lives in one file. CLAUDE.md points to it and doesn't repeat it, apart from the
  silent-breakage digest above, which is deliberately duplicated so it is always in context.
- Other repo files cite a context file by name (`.claude/slides.md`), never by section number,
  so a reorganisation inside a file breaks no pointer.
- Split a file when it passes ~300 lines, or when a topic becomes its own work stream.
- Claude proposes new files or splits, and Tristan approves them. New files go directly in
  `.claude/` and are added to the index above. The manuals are hard-wrapped at 95 columns and
  are linted for dashes and semicolons like everything else.
