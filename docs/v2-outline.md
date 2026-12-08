# Framework v2: Outline

**Status:** Draft outline, not started. Nothing here is released.
**Written:** December 8, 2026

## The rule for v2

A change goes into v2 only if a real skill has already used it and we can say what happened.
The article comes last and describes only what the pilots showed.

## Why update

v1.1 was written in April. Since then:

- The Agent Skills open standard added optional fields (`compatibility`, `metadata`,
  `allowed-tools`), a `scripts/` and `references/` layout, progressive disclosure, a
  500-line `SKILL.md` guideline and a `skills-ref validate` command. The guide predates all
  of it.
- Harnesses can block a tool call before it runs (hooks and deny rules). v1.1 enforces
  everything through prose.
- One skill now loads in several harnesses and several machines. v1.1 has no versioning or
  drift guidance.
- The v1.1 results (30% to 0% corrections, 25% to under 5% step-skipping) come from 5 skills
  over 10 weeks, counted by the author, with no control group.

## Main pilot

A long-form planning-document skill, here called **Pilot A**. It applied v1.1 on its second
version and has shipped four versions since.

| Fact | Value | Checked |
|---|---|---|
| Versions | 0.1.0 to 0.4.2, all within 6 days | Changelog, Dec 8 |
| `SKILL.md` | 294 lines, 12 numbered steps | `wc -l`, Dec 8 |
| Tests | 80 run, 3 skipped, all pass | `unittest`, Dec 8 |
| Recorded mistakes | 20 numbered lessons from real runs | `references/lessons.md` |
| v1.1 parts in use | STRICT, plan display, JSON contract, confidence ledger, gated hand-over, checkpoint and restore, error transparency | Changelog 0.2.0 |
| v1.1 parts not in use | State files, duplicate detection (not applicable) | `SKILL.md` |

Two more skills are optional second pilots. They are not chosen yet.

## Candidate changes

Each row needs evidence from a pilot before it moves into the guide. "Evidence" is where we
have it today. "Test in pilot" is what we would do to confirm it.

| # | Change | Evidence today | Test in pilot | Status |
|---|---|---|---|---|
| 1 | Enforcement ladder: prose for intent, a script for what must not be skipped, a harness hook for what must never happen | Pilot A already has a script gate. Three of its lessons (lost picture, files claimed but not written, alignment rows from memory) were caught by scripts, not by prose | Wire the "never edit the live document" rule as a hook, then try to break it | Not started |
| 2 | Claims ledger as a general tier 2: every figure has a source, a basis and a score, and a figure sourced only from the author's own notes is flagged | Lessons 18, 19 and 20. The validator already warns on missing basis and self-sourced claims | Re-score the worked example with the generalized template | Used, not written up |
| 3 | Quote the source: a statement about another document must contain words found in that document, checked by script | Lesson 19, and the gate's quote check | Count how many rows the check rejected on real runs | Used, not written up |
| 4 | Artifact invariants: after any rewrite, diff what must not change (pictures, hashes, structure) | Lesson 10, `xml_diff.py`, the hash check | Same | Used, not written up |
| 5 | Proof of delegated work: ask a subagent for a listing of what it wrote and check it exists | Lesson 12 | Add the check to the skill's worker steps | Not started |
| 6 | Split the guide: a short core under 500 lines, detail in `references/`, per the open standard | The guide is 660 lines in one file | Measure which sections a run actually loads | Not started |
| 7 | Spec alignment: required frontmatter, `skills-ref validate` in CI | The open standard's page | Run it on the pilot and the reference skill and record what fails | Not started |
| 8 | State rules for more than one machine: one serialization format, locking, and "does anything read this back?" | A state-sync helper and its JSON formatting incident | Check whether the pilot has any state worth locking | Not started |
| 9 | Versioning and drift: a changelog, a single home for the skill, a check that copies in each harness match | The pilot's changelog and kit layout | Edit one copy on purpose and see what catches it | Not started |
| 10 | Minimum profile for small skills: STRICT, a plan, one validator, nothing else required | Pilot A needed all tiers. A small skill does not | Apply the profile to a second, small skill | Not started |
| 11 | Replay tests: every skill ships a worked example and a test that runs it | Pilot A has an example and 80 tests | Use the example as the regression baseline for v2 changes | Used, not written up |

## What to keep, drop or doubt from v1.1

- **Keep:** STRICT mode with the plan display, error transparency, the 3 tiers, gated
  submission, rollback by checkpoint.
- **Doubt:** the headline numbers. Label them as one author's counts, or replace them with
  pilot measurements.
- **Unknown:** whether newer models skip steps less often than in April. No measurement yet.
  Do not claim either way.

## Measuring

1. Freeze the pilot's current version as the baseline.
2. For each change that touches the pilot, run its worked example and test suite before and
   after, and record test results and any new failures.
3. Count real runs and recorded mistakes per version from the changelog and lessons file. Do
   not estimate rates the data does not support.

## Order of work

1. Write up the changes marked "Used, not written up" (2, 3, 4, 11). Lowest risk, already real.
2. Try the changes marked "Not started" on the pilot, starting with 1 and 5.
3. Split the guide and align it with the open standard (6, 7).
4. Add the multi-machine rules (8, 9) once a pilot hits them.
5. Write the article, using only measured results.

## Open questions

- Which harness hooks can a skill rely on across tools? Not verified.
- Which second skill makes the best small-skill pilot?
- Is the v2 guide one document with a minimum profile, or a core guide plus an extended one?
