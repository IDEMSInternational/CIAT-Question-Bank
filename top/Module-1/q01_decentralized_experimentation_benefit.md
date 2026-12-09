# Metadata — Module-1/q01_decentralized_experimentation_benefit.xml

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

## Entry 3 — planner · review (2026-12-09T12:47:21)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=True)
Feedback to Author: Two changes: (1) add the radio input extra option nonotanswered so no "Not answered" choice appears. (2) Remove all feedback from the correct branch of the PRT (node 0 true feedback empty); the Why text stays only in the general feedback (worked solution). Keep everything else as is, including the feedback on options 1 and 3. Add a qtest reaching the last false branch is not needed.
Revised plan:
GOAL (non-negotiable): Recall: the student recognises that the key benefit of decentralized experimentation is that it captures real-world diversity. Question 1 of 20 for Module 1 (Key concepts in agricultural experimentation); it is the template for the other 19, so the structure (single-correct multiple choice, options, correct answer, "Why" feedback) must be reusable.

STRUCTURE (non-negotiable): A single part. Question text: "What is a key benefit of decentralized experimentation?" One radio input with the input option nonotanswered applied (no "Not answered" choice shown). Options are built as a list of the form [[1,false,"Reduces variability"],[2,true,"Captures real-world diversity"],[3,false,"Eliminates farmer involvement"]]. Each id is a fixed key and the label is the display text. Option 2 is correct.

RANDOMIZATION (negotiable): The option list is shuffled on each attempt with each id staying with its label (my choice, not confirmed by the user). The shuffled order goes in the question note. Nothing else varies.

ANSWER TESTS (negotiable): The student's selected id is compared with mcq_correct applied to the option list. The correct id is not hard-coded. Full marks for the correct option, 0 for any other. Show validation is off. Form only: not applicable.

FEEDBACK (negotiable):
- Correct: no feedback in the response tree; the Why text appears only in the general feedback.
- Option 1 ("Reduces variability"), score 0: decentralized trials capture variability rather than reduce it. The branch is chosen through mcq_incorrect, not by a hard-coded id.
- Option 3 ("Eliminates farmer involvement"), score 0: farmers are central to decentralized trials. The branch is chosen through mcq_incorrect.
- General feedback / worked solution (the only place for the Why text): "Decentralized trials run across many farms, environments and farmers. They capture the diversity of real farming conditions instead of reducing it."

PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional):
Authoring/Inputs/Multiple_choice_input.md
Authoring/Inputs/Input_options.md
ADDITIONAL LANGUAGES (optional): (none)
```

## Entry 4 — planner · plan locked (2026-12-09T12:47:25)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Authoring/Inputs/Multiple_choice_input.md
- Authoring/Inputs/Input_options.md

```text
GOAL (non-negotiable): Recall: the student recognises that the key benefit of decentralized experimentation is that it captures real-world diversity. Question 1 of 20 for Module 1 (Key concepts in agricultural experimentation); it is the template for the other 19, so the structure (single-correct multiple choice, options, correct answer, "Why" feedback) must be reusable.

STRUCTURE (non-negotiable): A single part. Question text: "What is a key benefit of decentralized experimentation?" One radio input with the input option nonotanswered applied (no "Not answered" choice shown). Options are built as a list of the form [[1,false,"Reduces variability"],[2,true,"Captures real-world diversity"],[3,false,"Eliminates farmer involvement"]]. Each id is a fixed key and the label is the display text. Option 2 is correct.

RANDOMIZATION (negotiable): The option list is shuffled on each attempt with each id staying with its label (my choice, not confirmed by the user). The shuffled order goes in the question note. Nothing else varies.

ANSWER TESTS (negotiable): The student's selected id is compared with mcq_correct applied to the option list. The correct id is not hard-coded. Full marks for the correct option, 0 for any other. Show validation is off. Form only: not applicable.

FEEDBACK (negotiable):
- Correct: no feedback in the response tree; the Why text appears only in the general feedback.
- Option 1 ("Reduces variability"), score 0: decentralized trials capture variability rather than reduce it. The branch is chosen through mcq_incorrect, not by a hard-coded id.
- Option 3 ("Eliminates farmer involvement"), score 0: farmers are central to decentralized trials. The branch is chosen through mcq_incorrect.
- General feedback / worked solution (the only place for the Why text): "Decentralized trials run across many farms, environments and farmers. They capture the diversity of real farming conditions instead of reducing it."

PRT/QTEST SUGGESTIONS: (none)
```

## Entry 5 — author · build round 2 (2026-12-09T12:47:52)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, Authoring/Potential_response_trees.md, Authoring/Question_blocks/Static_blocks.md, STACK_question_admin/Testing.md, Authoring/Inputs/Input_options.md
```

## Entry 6 — planner · review (2026-12-09T12:50:43)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: The teacher sees an unwanted line break in the general feedback (worked solution). Write the Why text as plain inline text with no <p> wrapper and no newline or <br> before or after it: "Decentralized trials run across many farms, environments and farmers. They capture the diversity of real farming conditions instead of reducing it." Do the same for the wrong-option feedback in the response tree (no <p> wrapper), so it does not add paragraph spacing either. Keep everything else as is.
```

## Entry 7 — author · build round 3 (2026-12-09T12:51:09)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, Authoring/Potential_response_trees.md, Authoring/Question_blocks/Static_blocks.md
```

## Entry 8 — planner · review (2026-12-09T12:52:30)

**Reference files fetched:**
- (none)

```text
Review decision: REJECT (keep_draft=True, plan_changed=False)
Feedback to Author: The teacher still sees a line break in the general feedback (worked solution) in Moodle. The text itself already has no <p> wrapper, so the break likely comes from how it is wrapped or its format. Try: set the general feedback format to moodle_auto_format with the Why text on a single line with no leading or trailing whitespace or newline, or wrap it in an inline <span>. Make sure the CDATA or text element has no whitespace or newline inside it. Keep everything else as is.
```

## Entry 9 — author · build round 4 (2026-12-09T12:53:07)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 2 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, Authoring/Potential_response_trees.md, Authoring/Question_note.md, Authoring/Inputs/Input_options.md, STACK_question_admin/Testing.md
Deviations reported: Section FEEDBACK (negotiable). I can't set the text format or the CDATA wrapping from these fields. Instead I wrapped the general feedback in an inline `<span>` with no whitespace or newline around the text. If the break persists, it comes from the assembler or Moodle format, which I can't change here.
```

## Entry 10 — planner · review (2026-12-09T12:54:42)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 11 — planner (2026-12-09T12:54:44)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

## Entry 12 — concierge (2026-12-09T13:30:32)

**Issue:**
- #1

**Reference files fetched:**
- (none)

```text
Reserved as part of issue #1.
```

## Entry 13 — planner · plan locked (2026-12-09T13:39:21)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Authoring/Inputs/Multiple_choice_input.md
- Authoring/Variables.md
- Authoring/Potential_response_trees.md

```text
GOAL (non-negotiable): Recall: the student recognises that the key benefit of decentralized experimentation is that it captures real-world diversity. Question 1 of 20 for Module 1; it is the template for the other 19. Change: follow the uploaded specification exactly, with nothing extra.

STRUCTURE (non-negotiable): Single part. Text: "What is a key benefit of decentralized experimentation?" One radio input with three options (ids fixed, label shown): [1,false,"Reduces variability"], [2,true,"Captures real-world diversity"], [3,false,"Eliminates farmer involvement"]. Option 2 is correct. Options are shown in shuffled order, labelled A, B, C by their on-screen position (as in the specification). Keep the question note listing the shuffled order. Keep the existing input settings (no "Not answered" choice, validation display off).

RANDOMIZATION (negotiable): The option list is shuffled on each attempt, with each id staying with its label. Nothing else varies. The question variables keep only what the display needs (the option list and its shuffle, and the order for the note). Anything used only by the grading (the correct option id) moves to the feedback variables of the response tree. Remove the unused variables (inc, inc1, inc2). Comments in both variable blocks are minimal, or none.

ANSWER TESTS (negotiable): One check: the selected id equals the correct id taken from the option list (not hard-coded). Score 1 for the correct option, 0 for anything else. A single node only; remove the nodes for wrong options.

FEEDBACK (negotiable): Nothing in the response tree for any answer, right or wrong, because the specification has no per-answer feedback. Silent marks: allowed. The only feedback is the worked solution, which reads: "Correct answer: <letter of the correct option as shown>" followed by "Why: Decentralized trials run across many farms, environments and farmers. They capture the diversity of real farming conditions instead of reducing it." Remove the old wrong-option hints and the fallback text.

PRT/QTEST SUGGESTIONS: Update the existing tests to the single-node tree: the correct option scores 1, each wrong option scores 0 with no feedback. Remove tests that reference removed variables or nodes.
```

## Entry 14 — author · build round 1 (2026-12-09T13:40:08)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, Authoring/Variables.md, Authoring/Potential_response_trees.md, STACK_question_admin/Testing.md, Authoring/Question_note.md
Deviations reported: - STRUCTURE (non-negotiable): the labels A, B, C are shown as prefixes on the option labels (ids unchanged). The worked solution has to name a letter, and the student needs to see the letters for that to mean anything.
- The input's default option lines are dropped as redundant. SHOWVALIDATION, MUSTVERIFY and OPTIONS are kept.
- I did not check the uploaded specification.
```

## Entry 15 — planner · review (2026-12-09T13:41:05)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 16 — planner (2026-12-09T13:41:06)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

## Entry 17 — concierge (2026-12-09T13:45:30)

**Issue:**
- #1

**Reference files fetched:**
- (none)

```text
Reserved as part of issue #1.
```

## Entry 18 — planner · plan locked (2026-12-09T13:47:01)

**Reference files fetched:**
- (none)

**Reference files recommended by Planner:**
- Authoring/Inputs/Multiple_choice_input.md

```text
GOAL (non-negotiable): Recall: the student recognises that the key benefit of decentralized experimentation is that it captures real-world diversity. Edit: simplify the question variables by dropping the A/B/C letters.

STRUCTURE (non-negotiable): Single part. Text: "What is a key benefit of decentralized experimentation?" One radio input with three options (id, correct, label): [1,false,"Reduces variability"], [2,true,"Captures real-world diversity"], [3,false,"Eliminates farmer involvement"]. No A/B/C prefixes: options are shown with their plain text labels, as in the standard multiple-choice input. No "Not answered" choice; validation display off, as now.

RANDOMIZATION (negotiable): The option list is shuffled on each attempt with random_permutation, each id staying with its label. Nothing else varies. Variables are reduced to the option list and its shuffle (ta0, and ta as the shuffled list); remove the letter-building list, the separate order variable and the letter variable. The question note still lists the shuffled order of ids, computed directly from ta.

ANSWER TESTS (negotiable): One check: the selected id equals the correct id taken from the option list. Score 1 for the correct option, 0 otherwise. Keep the existing tests.

FEEDBACK (negotiable): No per-answer feedback (Silent marks: allowed). Worked solution: "Correct answer: Captures real-world diversity" (the text of the correct option, not a letter or position), then "Why: Decentralized trials run across many farms, environments and farmers. They capture the diversity of real farming conditions instead of reducing it."

PRT/QTEST SUGGESTIONS: (none) (keep the three existing test cases: correct option, each wrong option)
```

## Entry 19 — author · build round 1 (2026-12-09T13:47:38)

**Reference files fetched:**
- (none)

```text
STACK API check: PASSED after 1 attempt(s).
Retriever gave the Author: Authoring/Inputs/Multiple_choice_input.md, Authoring/Potential_response_trees.md
```

## Entry 20 — planner · review (2026-12-09T13:48:26)

**Reference files fetched:**
- (none)

```text
Review decision: APPROVE (keep_draft=True, plan_changed=False)
```

## Entry 21 — planner (2026-12-09T13:48:28)

**Reference files fetched:**
- (none)

```text
Wrote the current-state plan description for the approved, merged question.
```

