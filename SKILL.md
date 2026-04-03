---
name: gstack-design-layer
version: "1.3.0"
description: |
  Design quality layer for gstack workflows. Auto-activates on UI/frontend tasks.
  Advisory during planning and coding phases (adversarial multi-judge panel).
  Blocking gate during ship/review — verdict-based (not score-based) blocking prevents
  non-deterministic false blocks. Generic: reads DESIGN.md or design-system/MASTER.md
  if present, falls back to runtime sub-skill delegation.
  Use when building pages, components, editing styles, or shipping UI changes. (gstack)
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - WebFetch
  - AskUserQuestion
metadata:
  author: rupali.b
---

## Compatibility

Sub-skills this skill delegates to at runtime. Preamble checks existence, not version
(most aesthetic skills have no version field — existence check is the right signal).

| Sub-skill | Presence check | Used in | Missing action |
|-----------|---------------|---------|----------------|
| `design-taste-frontend` | file exists | Judge 4a, Phase 1 calibration | skip 4a, warn |
| `high-end-visual-design` | file exists | Judge 4b, Phase 3 checklist | skip 4b + checklist, warn |
| `frontend-design` | file exists | Judge 4c fallback | skip 4c, log |
| `accessibility` | file exists | Judge 2 | skip judge 2, warn |
| `ui-ux-pro-max` | file exists (checks plugins dir) | Judge 5 | skip judge 5, warn |
| `gstack-plan-design-review` | file exists | Phase 1 scorecard | use simplified format |
| `web-design-guidelines` | (live fetch) | Judge 3 | skip judge 3, warn |

**Current install status (Tathya):**
- design-taste-frontend: ✓ `~/.agents/skills/`
- high-end-visual-design: ✓ `~/.agents/skills/`
- frontend-design: ✓ `~/.agents/skills/`
- accessibility: ✓ `~/.claude/skills/`
- ui-ux-pro-max: ✓ `~/.claude/plugins/marketplaces/`
- gstack-plan-design-review: ✓ `~/.claude/skills/`

## Preamble (run first)

```bash
# ── Design system discovery ──────────────────────────────────────────────────
_DESIGN_SOURCE="none"
_DESIGN_FILE=""

if [ -f "DESIGN.md" ]; then
  _DESIGN_SOURCE="DESIGN.md"; _DESIGN_FILE="DESIGN.md"
elif [ -f "design-system/MASTER.md" ]; then
  _DESIGN_SOURCE="design-system/MASTER.md"; _DESIGN_FILE="design-system/MASTER.md"
elif [ -f "CLAUDE.md" ] && grep -q "## Design [Ss]ystem" CLAUDE.md 2>/dev/null; then
  _DESIGN_SOURCE="CLAUDE.md#Design-System"; _DESIGN_FILE="CLAUDE.md"
else
  # Scan one level deeper (e.g. workspace root → Tathya-portfolio/DESIGN.md)
  _SUBDIR_DESIGN=$(find . -maxdepth 2 -name "DESIGN.md" -not -path "./.git/*" 2>/dev/null | head -1)
  if [ -n "$_SUBDIR_DESIGN" ]; then
    _DESIGN_SOURCE="$_SUBDIR_DESIGN"; _DESIGN_FILE="$_SUBDIR_DESIGN"
  else
    _DESIGN_SOURCE="baseline"
  fi
fi
echo "DESIGN_SOURCE: $_DESIGN_SOURCE"

# ── Sub-skill presence check (existence, not version) ────────────────────────
_find_skill() {
  local _r
  _r=$(ls -d ~/.claude/skills/"$1" ~/.agents/skills/"$1" 2>/dev/null | head -1)
  if [ -n "$_r" ]; then echo "$_r"; return; fi
  # Also check plugin marketplace installs (e.g. ui-ux-pro-max)
  find ~/.claude/plugins/marketplaces -maxdepth 1 -type d -name "*${1}*" 2>/dev/null | head -1
}
_DTF=$(_find_skill design-taste-frontend)
_HEV=$(_find_skill high-end-visual-design)
_FD=$(_find_skill frontend-design)
_A11Y=$(_find_skill accessibility)
_UX=$(_find_skill ui-ux-pro-max)
_PDR=$(_find_skill gstack-plan-design-review)

[ -z "$_DTF" ]  && echo "[DESIGN-LAYER] WARN: design-taste-frontend absent — Judge 4a skipped"
[ -z "$_HEV" ]  && echo "[DESIGN-LAYER] WARN: high-end-visual-design absent — Judge 4b + Phase 3 checklist skipped"
[ -z "$_A11Y" ] && echo "[DESIGN-LAYER] WARN: accessibility absent — Judge 2 skipped"

# Aesthetic stack status
_AESTHETIC_STACK="none"
[ -n "$_DTF" ] && _AESTHETIC_STACK="dtf"
[ -n "$_HEV" ] && _AESTHETIC_STACK="${_AESTHETIC_STACK}+hev"
[ -n "$_FD" ]  && _AESTHETIC_STACK="${_AESTHETIC_STACK}+fd"
[ "$_AESTHETIC_STACK" = "none" ] && echo "[DESIGN-LAYER] WARN: no aesthetic sub-skills found — Judge 4 will use embedded baseline rules only"
echo "AESTHETIC_STACK: $_AESTHETIC_STACK"
echo "PLAN_DESIGN_REVIEW: $([ -n "$_PDR" ] && echo present || echo absent)"

# ── Project slug for metrics log ─────────────────────────────────────────────
eval "$(~/.claude/skills/gstack/bin/gstack-slug 2>/dev/null)" 2>/dev/null || \
  SLUG=$(basename "$(git rev-parse --show-toplevel 2>/dev/null)" 2>/dev/null || echo "unknown")
_METRICS_FILE="${GSTACK_HOME:-$HOME/.gstack}/projects/${SLUG}/design-metrics.jsonl"
mkdir -p "${GSTACK_HOME:-$HOME/.gstack}/projects/${SLUG}"
echo "DESIGN_METRICS: $_METRICS_FILE"

# ── Argument parsing ─────────────────────────────────────────────────────────
_ARGS="${ARGUMENTS:-}"
_FORCE_PHASE=""
_FOCUS_FILE=""

case "$_ARGS" in
  gate|ship|"phase 3"|phase3)      _FORCE_PHASE=3 ;;
  advisory|code|"phase 2"|phase2)  _FORCE_PHASE=2 ;;
  plan|"phase 1"|phase1)           _FORCE_PHASE=1 ;;
  "")                               _FORCE_PHASE="" ;;
  *)
    # Path or component focus
    if echo "$_ARGS" | grep -qE '\.(tsx?|jsx?|css|scss)$|^src/|^app/|^components/|^pages/'; then
      _FOCUS_FILE="$_ARGS"
    else
      echo "$_ARGS" | grep -qi "gate\|ship\|block" && _FORCE_PHASE=3
      echo "$_ARGS" | grep -qi "plan\|design\|before" && _FORCE_PHASE=1
      echo "$_ARGS" | grep -qi "review\|code\|after\|just wrote" && _FORCE_PHASE=2
    fi
    ;;
esac

[ -n "$_FORCE_PHASE" ] && echo "PHASE_OVERRIDE: $_FORCE_PHASE" || echo "PHASE_OVERRIDE: auto"
[ -n "$_FOCUS_FILE" ]  && echo "FOCUS_FILE: $_FOCUS_FILE"      || echo "FOCUS_FILE: none"
```

## UI Detection

Before running any phase, check whether the current task involves frontend/UI work.

**File type check** — task touches or creates: `*.tsx`, `*.jsx`, `*.css`, `*.module.css`, `globals.css`, `tailwind.config.*`, `*.scss`

**Keyword check** — task or request mentions 2 or more of: `page`, `component`, `UI`, `layout`, `style`, `design`, `frontend`, `view`, `screen`, `hero`, `nav`, `header`, `footer`, `modal`, `form`, `button`, `card`, `dashboard`

**Activation rule:** file type check passes **OR** 2+ keyword matches. A single keyword without a matching file type does not activate the skill.

If activation rule does not pass: exit silently, no output.

## Phase Detection

If `PHASE_OVERRIDE` is set (1, 2, or 3): use that phase directly — skip auto-detection.
If `FOCUS_FILE` is set: narrow all judge evaluations to that file only (still run all judges).

Auto-detection (when `PHASE_OVERRIDE` is `auto`):

**Phase 1 (Plan Advisory):** no UI files have been written or edited yet in this task. The request is a description, question, or plan — not a code edit.

**Phase 2 (Code Advisory):** UI files have just been written or edited. The task involved producing or modifying `.tsx`, `.jsx`, `.css`, or similar files.

**Phase 3 (Ship Gate):** the request is to ship, push, review, or create a PR, and the diff contains UI file changes.

If phase is ambiguous (e.g., user says "review this component" without clear context), default to Phase 2.

---

## Phase 1: Plan Advisory

**Trigger:** Phase 1 detected (planning stage, no code written yet).

**Action:** Emit a Design Calibration block and a Dimension Scorecard before responding to the task.

### Design Calibration

If `design-taste-frontend` is available (`_DTF` is set), read `$_DTF/SKILL.md` first, then use its calibration model to set values. If absent, use the baseline values below.

```
─── Design Calibration ─────────────────────────────────────────────
Source: <DESIGN_SOURCE>
Skill:  <design-taste-frontend | baseline>

Variance    <1–10>  ← 1=predictable/safe, 10=asymmetric/unexpected
Motion      <1–10>  ← 1=static, 10=advanced choreography
Density     <1–10>  ← 1=art gallery/spacious, 10=cockpit/information-dense

Rationale: <1–2 sentences why these values fit the task>
────────────────────────────────────────────────────────────────────
```

Baseline (when design-taste-frontend absent): Variance 5, Motion 3, Density 4 — neutral starting point.

### Dimension Scorecard

If `gstack-plan-design-review` is available (`_PDR` is set): read `$_PDR/SKILL.md` and use its dimension rating methodology to produce the scorecard.

If absent, use this simplified format:

```
─── Design Dimensions ──────────────────────────────────────────────
(0 = not considered, 10 = exceptional for this specific task)

Visual Hierarchy  <0–10>  — <what a 10 looks like here>
Typography        <0–10>  — <what a 10 looks like here>
Color             <0–10>  — <what a 10 looks like here>
Layout            <0–10>  — <what a 10 looks like here>
Motion            <0–10>  — <what a 10 looks like here>
Accessibility     <0–10>  — <what a 10 looks like here>

Plan score: <avg>/10  [advisory only]
────────────────────────────────────────────────────────────────────
```

Both blocks are advisory only. Prepend before your response.

---

## Phase 2: Code Advisory (Adversarial Panel)

**Trigger:** Phase 2 detected (UI files just written or edited).

**Action:** After completing the code, run the adversarial panel and append results.

### Judge Weights

| Judge | Domain | Weight | Source |
|-------|--------|--------|--------|
| 1 — Project Fidelity | `DESIGN.md` / design system | 25% | Project files |
| 2 — Accessibility | WCAG 2.2 AA | 20% | `accessibility` skill (runtime) |
| 3 — Web Standards | Vercel web guidelines | 15% | `web-design-guidelines` (live fetch in Phase 3) |
| 4 — Aesthetic Quality | design-taste-frontend + high-end-visual-design + frontend-design | 30% | Sub-skills (runtime Read) |
| 5 — UX Patterns | ui-ux-pro-max | 10% | `ui-ux-pro-max` skill (runtime) |

### Running the Panel

Evaluate each judge independently. Do not let one judge's findings influence another's evaluation.

**Judge 1 — Project Fidelity (25%)**
Source: `DESIGN.md` or `design-system/MASTER.md`. Skip entirely if `DESIGN_SOURCE` is `baseline` — emit `[DESIGN.md] SKIP no project design system`.
- CSS variables used where design tokens are defined?
- Specified fonts referenced, not generic fallbacks?
- Color values match tokens or use `var(--token)` references?
- Spacing values align with the project's base unit?
- Verdict: PASS / WARN / FAIL per finding. FAIL = explicit token violation.

**Judge 2 — Accessibility (20%)**
If `_A11Y` is set: read `$_A11Y/SKILL.md` and apply its WCAG 2.2 criteria. Phase 2: critical + serious severity only.
If absent: emit `[accessibility] SKIP skill absent` and skip this judge.
- Verdict: PASS / WARN / FAIL. FAIL = critical violation present.

**Judge 3 — Web Standards (15%)**
Phase 2: evaluate against known Vercel web interface guidelines (no live fetch — reserved for Phase 3).
Evaluate: semantic HTML correct, no layout-breaking patterns, responsive considerations present.
- Verdict: PASS / WARN / FAIL. FAIL = multiple violations.

**Judge 4 — Aesthetic Quality (30%)**
Run the aesthetic stack in layers. Read each sub-skill's SKILL.md at runtime — do not rely on remembered rules.

**4a — `design-taste-frontend` (if `_DTF` is set):**
Read `$_DTF/SKILL.md`. Apply its deterministic typography, color, layout, materiality, and animation rules to the code. File specific violations with line references where possible.
If absent: skip 4a entirely, note `[dtf] SKIP`.

**4b — `high-end-visual-design` ABSOLUTE ZERO (if `_HEV` is set):**
Read `$_HEV/SKILL.md`. Apply its ABSOLUTE ZERO directive — any banned pattern is a categorical FAIL for this layer.
If absent: skip 4b entirely, note `[hev] SKIP`.

**4c — `frontend-design` positive signals (if `_FD` is set):**
Read `$_FD/SKILL.md`. Check for positive aesthetic signals (distinctive font pairing, asymmetric layout, depth, purposeful motion, creative negative space). Each present signal is a positive finding.
If absent: skip 4c entirely, note `[fd] SKIP`.

**If all three are absent:** apply these embedded baseline rules only:
- FAIL if Inter/Roboto/Arial used as primary display font
- FAIL if solid color background with no depth or texture
- FAIL if all content perfectly centered with no hierarchy
- PASS signal if CSS variable system used for colors
- PASS signal if at least one layout element breaks default grid

**Judge 4 verdict:** FAIL if 4b has any ABSOLUTE ZERO hit, or if 4a has 3+ violations. WARN if 4a has 1-2 violations. PASS otherwise.

**Judge 5 — UX Patterns (10%)**
If `_UX` is set: read `$_UX/SKILL.md` and apply its interaction pattern criteria.
If absent: emit `[ux] SKIP skill absent` and skip this judge.
- Interactive elements have visible affordances?
- Loading/empty/error states handled?
- Form inputs have labels and error handling?
- Touch targets adequate?
- Verdict: PASS / WARN / FAIL. FAIL = critical UX pattern missing.

### Blocking Logic (Verdict-Based, Not Score-Based)

**Phase 2 is advisory only.** No blocking regardless of verdicts.

Scores (0–100 per judge) are computed for trend tracking only — they are NOT used for blocking decisions in any phase. Blocking is based on verdict counts and specific FAIL conditions.

Score guidance (for metrics log):
- Start at 100 per judge. Apply −15 per FAIL finding, −8 per WARN finding. Floor 0.

### Rebuttal Pass

After all judges file verdicts, check for conflicts on the same element:

```
[design-taste-frontend] challenges [DESIGN.md]: DESIGN.md does not specify display font — aesthetic baseline applies here
Resolution: design-taste-frontend wins (no explicit project override for this rule)
```

Resolution order:
1. DESIGN.md explicit entry → always wins
2. Higher-weight judge wins over lower-weight on same element
3. FAIL beats PASS when weights are equal

### Panel Output Format (Phase 2)

```
─── Design Panel ───────────────────────────────────────────────────
[advisory — no blocking]

├── Project Fidelity:  [PASS|WARN|FAIL|SKIP]  <finding or "tokens used correctly">
├── Accessibility:     [PASS|WARN|FAIL|SKIP]  <finding or "no critical issues">
├── Web Standards:     [PASS|WARN|FAIL]       <finding>
├── Aesthetic:         [PASS|WARN|FAIL]       dtf:[verdict] hev:[verdict] fd:[signals]
└── UX Patterns:       [PASS|WARN|FAIL|SKIP]  <finding>

Conflicts: <surfaced rebuttals, or "none">

Notes:
  <judge> <specific actionable fix with file:line if possible>
────────────────────────────────────────────────────────────────────
```

### Phase 2 Metrics Log

```bash
_J1_SCORE=<score> _J2_SCORE=<score> _J3_SCORE=<score> _J4_SCORE=<score> _J5_SCORE=<score>
_AGGREGATE=$(( (_J1_SCORE * 25 + _J2_SCORE * 20 + _J3_SCORE * 15 + _J4_SCORE * 30 + _J5_SCORE * 10) / 100 ))
jq -n \
  --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --arg phase "code_advisory" \
  --argjson agg "$_AGGREGATE" \
  --argjson j1 "$_J1_SCORE" --argjson j2 "$_J2_SCORE" --argjson j3 "$_J3_SCORE" \
  --argjson j4 "$_J4_SCORE" --argjson j5 "$_J5_SCORE" \
  --arg aesthetic_stack "$_AESTHETIC_STACK" \
  '{ts:$ts,phase:$phase,aggregate:$agg,scores:{fidelity:$j1,a11y:$j2,standards:$j3,aesthetic:$j4,ux:$j5},aesthetic_stack:$aesthetic_stack,blocked:false}' \
  >> "$_METRICS_FILE" 2>/dev/null || true
```

---

## Phase 3: Ship Gate (Adversarial Panel — Blocking)

**Trigger:** Ship/review/PR request with UI file changes in diff.

**Action:** Run the full adversarial panel with Phase 3 differences. Apply verdict-based blocking rules. Do not mark task done until gate passes.

### Phase 3 Differences from Phase 2

- **Judge 2:** Evaluate all severity levels (critical, serious, moderate).
- **Judge 3:** Live fetch before evaluating:
  ```
  WebFetch: https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md
  ```
  If fetch fails, evaluate against cached/known guidelines and note `[standards] WARN guidelines fetch failed — using cached`.
- **Confidence fields:** Each judge reports HIGH / MED / LOW. LOW-confidence findings are informational, not blocking.
- **`high-end-visual-design` Pre-Output Checklist:** If `_HEV` is set, read `$_HEV/SKILL.md` and run its pre-output checklist as a final layer after panel verdicts. If `_HEV` is absent, skip checklist and note.

### `high-end-visual-design` Pre-Output Checklist (Phase 3 only, if `_HEV` present)

Read the checklist from `$_HEV/SKILL.md` at runtime. Apply each item to the code being shipped. A single item failure downgrades an overall PASS to WARN and is surfaced as a blocking concern if 3+ items fail.

### Blocking Rules (Verdict-Based)

| Condition | Result |
|-----------|--------|
| Judge 1 FAIL (explicit token violation) | Hard block |
| Judge 2 FAIL (critical a11y violation) | Hard block |
| Judge 4 FAIL (ABSOLUTE ZERO hit or 3+ dtf violations) | Hard block |
| 3+ judges return FAIL | Hard block |
| Pre-output checklist: 3+ failures | Hard block |
| 2 judges return FAIL, none are hard-block judges | Soft block |
| 0–1 judges return FAIL, no hard blocks | Gate passes |

**Hard block output:**

```
─── Design Gate — BLOCKED ──────────────────────────────────────────
Verdict: HARD BLOCK

├── Project Fidelity:  [verdict]  confidence:[H/M/L]  <finding>
├── Accessibility:     [verdict]  confidence:[H/M/L]  <finding>
├── Web Standards:     [verdict]  confidence:[H/M/L]  <finding>
├── Aesthetic:         [verdict]  confidence:[H/M/L]  <finding>
└── UX Patterns:       [verdict]  confidence:[H/M/L]  <finding>

Block reason: <which rule triggered>

Required fixes before shipping:
  1. <specific fix with file:line>
  2. <specific fix with file:line>

Ship is blocked. Fix the above and re-run.
────────────────────────────────────────────────────────────────────
```

**Soft block:** Use AskUserQuestion:
> 2 design judges returned FAIL (see above). Ship anyway, or fix first?
- A) Fix first (recommended)
- B) Ship anyway — I accept the design debt

If B, log override and proceed.

**Gate pass output:**

```
─── Design Gate — PASS ─────────────────────────────────────────────
All judges: 0–1 FAIL verdicts. No hard-block conditions.
Ship proceeds.
────────────────────────────────────────────────────────────────────
```

### Phase 3 Metrics Log

```bash
_J1_SCORE=<score> _J2_SCORE=<score> _J3_SCORE=<score> _J4_SCORE=<score> _J5_SCORE=<score>
_AGGREGATE=$(( (_J1_SCORE * 25 + _J2_SCORE * 20 + _J3_SCORE * 15 + _J4_SCORE * 30 + _J5_SCORE * 10) / 100 ))
jq -n \
  --arg ts "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --arg phase "ship_gate" \
  --argjson agg "$_AGGREGATE" \
  --argjson j1 "$_J1_SCORE" --argjson j2 "$_J2_SCORE" --argjson j3 "$_J3_SCORE" \
  --argjson j4 "$_J4_SCORE" --argjson j5 "$_J5_SCORE" \
  --arg aesthetic_stack "$_AESTHETIC_STACK" \
  --argjson blocked "<true|false>" \
  --arg block_reason "<reason or null>" \
  --argjson override "<true|false>" \
  --argjson checklist_failures "<n>" \
  '{ts:$ts,phase:$phase,aggregate:$agg,scores:{fidelity:$j1,a11y:$j2,standards:$j3,aesthetic:$j4,ux:$j5},aesthetic_stack:$aesthetic_stack,blocked:$blocked,block_reason:$block_reason,override:$override,checklist_failures:$checklist_failures}' \
  >> "$_METRICS_FILE" 2>/dev/null || true
```

---

## Delegation Rule

This skill orchestrates — it never owns design rules. All criteria come from:
- Sub-skills read at runtime via the Read tool: `design-taste-frontend`, `high-end-visual-design`, `frontend-design`, `accessibility`, `ui-ux-pro-max`, `gstack-plan-design-review`
- Live fetched guidelines: `web-design-guidelines`
- Project files: `DESIGN.md`, `design-system/MASTER.md`

When a sub-skill updates, this skill inherits the change automatically on the next run because it reads the sub-skill file rather than caching its contents.

The embedded baseline rules in Judge 4 are a fallback of last resort — only active when all three aesthetic sub-skills are absent.

---

## CLAUDE.md Routing Setup

Add to the project's `## Skill routing` section (one-time per project):

```
- Build page, component, edit UI → invoke gstack-design-layer
- Ship with UI changes → invoke gstack-design-layer (gate phase)
```

---

## Viewing Metrics

```bash
# Last 10 panel runs
tail -10 ~/.gstack/projects/<slug>/design-metrics.jsonl | python3 -c "
import sys, json
for line in sys.stdin:
    r = json.loads(line)
    status = 'BLOCKED' if r.get('blocked') else 'PASS'
    print(f\"{r['ts'][:10]}  {r['phase']:<14}  agg:{r['aggregate']:>3}/100  {status}  stack:{r.get('aesthetic_stack','?')}\")
"
```
