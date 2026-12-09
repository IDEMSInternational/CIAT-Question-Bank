# Metadata — Module-1/q02_external_validity.xml

Running record of every agent (and user) action on this question that
isn't the XML itself: the reasoning, findings, improvement notes, and
reference lookups behind each change. Entries are appended in order,
newest at the bottom. The XML changes themselves are recorded by git —
this file holds the substance and meaning behind them, not the diffs.

## Entry 1 — concierge (2026-12-09T14:11:23)

**Issue:**
- #6

**Closes on merge:**
- yes

**Reference files fetched:**
- (none)

```text
Question reserved as part of issue #6.
```

## Entry 2 — planner · plan locked (2026-12-09T14:16:00)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Authoring/Inputs/Multiple_choice_input.md
- CAS/Random.md

```text
GOAL (non-negotiable): Recall question: the student identifies that external validity means the applicability of results to other contexts (real-world conditions), as opposed to control within the experiment (internal validity).

STRUCTURE (non-negotiable): Single part. Question text: "External validity refers to:". One radio input with three plain-text options: "Control within the experiment", "Applicability of results to other contexts" (correct), "Number of treatments". No A/B/C prefixes, no "Not answered" choice, validation display off. Follow Module-1/q01_decentralized_experimentation_benefit exactly in structure and settings.

RANDOMIZATION (negotiable): Option order shuffled each attempt with random_permutation. Each option keeps its own id, so the correct id follows its label.

ANSWER TESTS (negotiable): One check: the selected id equals the correct id. Score 1 if correct, 0 otherwise. Form only: allowed (a multiple choice id match is the answer itself).

FEEDBACK (negotiable): No per-answer feedback on wrong answers. Only the worked solution explains: "External validity is about whether results still hold outside the experiment, in real-world conditions. Control within the experiment is internal validity." Silent marks: allowed.

PRT/QTEST SUGGESTIONS: (none)
```

## Entry 3 — author · build round 1 (2026-12-09T14:17:04)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, CAS/Random.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, Authoring/Question_note.md
```

## Entry 4 — planner · review (2026-12-09T14:18:13)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 5 — planner (2026-12-09T14:18:14)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

