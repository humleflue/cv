---
name: tailor-cv
description: Tailors Lasse's LaTeX CV (CV_Lasse_D_Skaalum.tex / CV_English_Lasse_D_Skaalum.tex) to a pasted job description (JD) by reordering and commenting content in and out — rewording only when explicitly asked — on a per-application git branch, with an independent review gate before reporting. Use when the user pastes a job posting / JD or asks to target, tailor, or adapt the CV to a job.
---

# Tailor CV to a Job Description

Produce a targeted version of the CV for one job application. The tailored CV must still read as the same person: an engineer's CV, in the user's own words, in a different order. Every choice is confirmed with the user through the `grilling` skill before any file is edited.

## Ground rules

- **Default is reorder and visibility only.** Reorder bullets, results, technologies and skills; comment content in or out. Do not reword anything unless the user explicitly asks for that rewording in grilling.
- **Never invent.** Never fabricate projects, employers, numbers, titles, results, or skills. New facts come only from the user's answers (recorded in the inventory).
- **Never escalate a claim.** A reworded line may not imply more seniority, ownership, scope, scale, or a different act than the base text.
- **Keep length and layout.** Page count of the built PDF must not grow; nothing may overflow. Keep the skills list roughly the same length.
- **Respect the LaTeX style.** Tabs for indentation, existing `\cv*` macros, escape special chars (`\#`, `\%`, `\&`). Hide content by commenting it out with `%`, never by deleting it.
- **Language of the CV text.** Danish file gets Danish text, English file gets English text.

## Workflow

### 1. Intake

1. The user pastes the JD as text. Ask for it if missing.
2. Detect JD language. Danish JD → `CV_Lasse_D_Skaalum.tex`; otherwise → `CV_English_Lasse_D_Skaalum.tex`. Confirm in the first grilling round.
3. Ensure the repo is on `main` at its current tip with a clean working tree (`git status`). If `main` has moved since the session started, work from the current tip — a branch cut from an older `main` makes the diff misleading. If the tree is dirty or `main` needs pulling, stop and ask.
4. Read the chosen `.tex` file and `references/skills-inventory.md`.
5. Count the base file's visible technical `\cvskill` rows; that count sets the skills floor (see *Skills section*).

### 2. Analyse the JD

- Extract company, role title, and location.
- Classify JD terms (technologies, practices, domains, soft skills) as **must-have** or **nice-to-have**. Note the JD's exact spelling of each.
- Map each term to: present in CV / present in inventory (incl. commented-out skills) / unknown.
- Soft-skill terms in the JD are context for what to surface, never rows to add to the skills section.

### 3. Grill (load the `grilling` skill)

Run grilling rounds, one area per round, each question numbered with a recommended answer. Ask only what the current round's frontier allows; later rounds depend on earlier answers.

1. **Basics + missing skills** — confirm CV language, company/role slug for the branch name, and the must-have/nice-to-have split. For every JD term marked *unknown*, ask whether the user has experience with it (level, where, when). No experience → omit it from the CV entirely. Experience → plan where it goes (skills section, a job's technologies line, or a bullet), respecting the skills-section rules below.
2. **Skills section** — which skills to comment out, which commented-out or inventory skills to restore, and the resulting order. Weights are frozen; do not propose weight changes.
3. **Job entries** — per `\cvevent`: order of task bullets, result bullets, and technologies; bullets to hide; the "also delivered" trace bullet. Ask explicitly whether the user wants any bullet reworded, and default to **none**.
4. **Languages** — propose additions only on a clear signal (see *Languages*).
5. **Header, profile, hobbies** — header subtitle, profile text diff, hobby order.

### 4. Persist new facts on `main`

If grilling produced new durable facts—such as skills the user has or lacks, levels, contexts, languages, or work preferences—update `references/skills-inventory.md` on `main` and commit **only that file**:

```
git add .agents/skills/tailor-cv/references/skills-inventory.md
git commit -m "docs(tailor-cv): update skills inventory"
```

Do this before branching so every future branch inherits the knowledge.

### 5. Branch and edit

1. `git switch -c tailor/<company>-<role>` (lowercase kebab-case, e.g. `tailor/novo-nordisk-senior-backend-engineer`) from the current `main` tip.
2. Save the pasted JD verbatim as `jd.md` at the repo root.
3. Apply exactly the changes confirmed in grilling to the chosen `.tex` file. Do not reword anything that was not explicitly approved.
4. Treat each confirmed change independently: a decision to leave one passage unchanged must not revert another approved addition.
5. Rebuild after each substantial content addition. If the page count grows, shorten generic wording before hiding JD-relevant evidence; use the `question` tool when removal involves a content tradeoff.
6. Do **not** commit, push, or merge. Leave everything uncommitted on the branch.

### 6. Verify

#### 6.1 Build checks

1. Build: `latexmk -pdf <file>.tex`.
2. Check page count is unchanged versus `main` (e.g. `pdfinfo <file>.pdf | grep Pages`; compare to the count before editing).
3. Scan the log for overfull boxes introduced by the edits; fix by trimming wording.
4. Extract and inspect each page separately with `pdftotext -f <n> -l <n> -layout <file>.pdf -` to check that all expected sections and text are present, including the final section. Visually inspect the rendered pages for clipping or overlap; neither page count nor text extraction alone can detect these reliably.

#### 6.2 Independent review gate

Run this on **every** run that edits a `.tex` file — including reorder/hide-only runs, which is exactly where the skills floor can be breached.

1. Spawn a `general` subagent with fresh context. It is **read-only**: it reports, it never edits files.
2. Give it: the base ref (`main`), the diff (`git diff main -- <file>.tex`), `jd.md`, the base count of visible technical `\cvskill` rows, and the checklist below.
3. The reviewer checks:

   **Hard red lines** — must be fixed before you report:
   - A soft skill appears as a visible row in the skills section.
   - Visible technical `\cvskill` rows fall below the floor (`ceil(base/2)`).

   **Warnings** — binding rules; the reviewer reports them, the user judges:
   - Any skill weight changed.
   - A reworded bullet or role description with escalated claim strength (verb, seniority, ownership, scope, scale, or act).
   - A run of **4 or more consecutive words** copied from `jd.md` (case-insensitive; ignore overlap that is only shared technical terms).
   - Subtitle that is not the user's real current role, or that contradicts the `\cvevent` title on the same entry.
   - A number stated without the qualifier the inventory gives it (e.g. `17,000 users` without `(in progress)`).
   - Two or more bullets hidden in one list with no "also delivered" trace bullet.
   - Profile outside ±10% words, or an identity claim or stated preference deleted.
   - Page count grew, overfull boxes, clipping or overlap.

   **Open read** — advisory: would a hiring manager doubt any of this, and does the CV still read as the same person and the same engineer?

4. On a red line: the reviewer reports only. You revert the offending edit, rebuild, and re-run the reviewer. Repeat until the red lines are clean, and tell the user what you reverted.
5. Warnings: fix the ones that are trivially and clearly right; leave the rest and list them in the report.

### 7. Report

Short summary only: branch name, file edited, and a few lines on what changed. Include the review gate result (red lines reverted, warnings left), which must-haves are covered and which are not, and any durable facts confirmed after branching that still need to be persisted to the inventory on `main`.

## Tailoring rules

### Keywords

- Verbatim must-have coverage (JD spelling) is a **nice-to-have, not a rule**. Report coverage; never change wording to achieve it.
- Never list skills the user lacks. No keyword stuffing.

### Skills section (`\cvskill{name}{}{weight}`)

- **Weights are frozen.** No boosts, no reductions. A restored skill uses its base or inventory weight.
- **No soft skills in the skills section, ever.** Soft skills are unmeasurable non-technologies (e.g. Executive Communication, Cross-functional Collaboration, Business Value Realization, Value-based Selling, Workshop Facilitation, Undervisningserfaring, Samarbejde, Kommunikation). The base file's commented-out soft-skill rows stay commented out. Soft skills may only appear where the base CV already evidences them.
- **Floor:** at least `ceil(n/2)` of the base file's `n` visible technical `\cvskill` rows must stay visible (11 visible today → at least 6). The CV must keep reading as an engineer's.
- Comment technical skills in and out by relevance, including borderline ones.
- Order: higher weight first; among equal weights, most JD-relevant first.

### Bullets and technologies (per `\cvevent`)

- Reorder task bullets, result bullets, and the comma-separated technologies line so the most JD-relevant items come first.
- Comment out bullets that are noise for this JD.
- When **2 or more** bullets in a list are hidden, add one final compact bullet in that same list summarising them, to signal breadth and productivity without taking attention, e.g. `\item Also delivered: X for DSB, Y for Banedanmark, and Z.` (Danish: `Leverede desuden: ...`). Keep it to one line where possible.
- Add a technology to a job's technologies line only if the user confirmed using it in that job.

### Rewording (only when the user explicitly asks)

- Same facts, same claim strength. `Pitched` does not become `Advised VP/C-level`; `Built` does not become `Owned technical strategy`; conducting interviews does not become owning recruitment.
- Never copy a run of 4 or more consecutive words from the JD. The user's own voice survives; JD vocabulary is not a goal.
- Numbers keep the qualifier the inventory gives them.
- A role description must not relabel the job title on the same `\cvevent`.

### Languages

The user has these additional languages (see inventory for exact labels). Add them to the Languages section **only on a clear signal**: the JD mentions the language, the company/team/customers are in that country or region, or the JD stresses international/multilingual work.

| English label | Danish label |
| --- | --- |
| Norwegian (Conversational) | Norsk (Samtaleniveau) |
| Swedish (Conversational) | Svensk (Samtaleniveau) |
| German (Basic) | Tysk (Grundlæggende) |
| Chinese (Basic) | Kinesisk (Grundlæggende) |
| Spanish (Basic) | Spansk (Grundlæggende) |
| Arabic (Basic) | Arabisk (Grundlæggende) |

List them after Danish and English, most relevant first.

### Header subtitle

The header subtitle (currently `Senior Software Engineer`) may be adapted to the JD's title (e.g. `Senior Backend Engineer`) only if it truthfully describes the user's **current** role and does not contradict the `\cvevent` title on the same page. Never append past or founder titles.

### Profile text

- Light edits only: trim and reorder within **±10%** of the original word count.
- A JD term may be used where it is truthful and is not a 4+ word copy of the JD.
- Never delete or replace an identity claim (`full-stack`, `complex backend work`) or a stated preference; do not swap the user's motivations for the employer's logistics (location, travel %).
- Never change factual claims (e.g. years of experience).

### Other sections

- Hobbies: may be reordered when it helps culture fit (e.g. Home automation first for IoT roles). Do not add or remove hobbies.
- Education, certification, contact: do not touch.
