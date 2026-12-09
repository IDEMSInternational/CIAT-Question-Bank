# Metadata — Module 1/q01_decentralized_experimentation_benefit.xml

Running record of every agent (and user) action on this question that
isn't the XML itself: the reasoning, findings, improvement notes, and
reference lookups behind each change. Entries are appended in order,
newest at the bottom. The XML changes themselves are recorded by git —
this file holds the substance and meaning behind them, not the diffs.

## Entry 1 — planner · plan locked (2026-12-09T12:43:28)

**Reference files fetched:**
- Authoring/Inputs/Multiple_choice_input.md

**Reference files recommended by Planner:**
- Authoring/Inputs/Multiple_choice_input.md

```text
GOAL (non-negotiable): Recall: the student recognises that the key benefit of decentralized experimentation is that it captures real-world diversity. Question 1 of 20 for Module 1 (Key concepts in agricultural experimentation); it is the template for the other 19, so the structure (single-correct multiple choice, options, correct answer, "Why" feedback) must be reusable.

STRUCTURE (non-negotiable): A single part. Question text: "What is a key benefit of decentralized experimentation?" One radio input. Options are built as a list of the form [[1,false,"Reduces variability"],[2,true,"Captures real-world diversity"],[3,false,"Eliminates farmer involvement"]]. Each id is a fixed key and the label is the display text. Option 2 is correct.

RANDOMIZATION (negotiable): The option list is shuffled on each attempt with each id staying with its label (my choice, not confirmed by the user). The shuffled order goes in the question note. Nothing else varies.

ANSWER TESTS (negotiable): The student's selected id is compared with mcq_correct applied to the option list. The correct id is not hard-coded. Full marks for the correct option, 0 for any other. An empty submission is asked to be answered, not marked wrong. Show validation is off. Form only: not applicable.

FEEDBACK (negotiable):
- Correct: "Correct." followed by the Why text: "Decentralized trials run across many farms, environments and farmers. They capture the diversity of real farming conditions instead of reducing it."
- Option 1 ("Reduces variability"), score 0: decentralized trials capture variability rather than reduce it. The branch is chosen through mcq_incorrect, not by a hard-coded id.
- Option 3 ("Eliminates farmer involvement"), score 0: farmers are central to decentralized trials. The branch is chosen through mcq_incorrect.
- Worked solution: the Why text above.

PRT/QTEST SUGGESTIONS: (none)
```

## Entry 2 — author · build round 1 (2026-12-09T12:44:58)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, Authoring/Question_note.md, CAS/Random.md
```

