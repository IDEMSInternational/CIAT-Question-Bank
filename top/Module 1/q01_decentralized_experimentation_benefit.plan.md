GOAL: Recall: the student recognises that the key benefit of decentralized experimentation is that it captures real-world diversity. Question 1 of 20 for Module 1 (Key concepts in agricultural experimentation); it is the template for the other 19 (single-correct multiple choice, options, correct answer, "Why" feedback).

DESCRIPTION: One part. A radio input with three options (no "Not answered" choice). The student picks one option.

STRUCTURE: Single part. Question text: "What is a key benefit of decentralized experimentation?" Options are a list [[1,false,"Reduces variability"],[2,true,"Captures real-world diversity"],[3,false,"Eliminates farmer involvement"]]. Each id is a fixed key; the label is the display text. Option 2 is correct.

RANDOMIZATION: The option list is shuffled on each attempt, each id staying with its label. The shuffled order is in the question note. Nothing else varies.

ANSWER TESTS: The selected id is compared with the correct id from mcq_correct (not hard-coded). Full marks for the correct option, 0 for any other. Show validation is off.

FEEDBACK:
- Correct: no feedback in the response tree; the Why text appears only in the general feedback (worked solution).
- Option 1 (Reduces variability), score 0: decentralized trials capture variability rather than reduce it.
- Option 3 (Eliminates farmer involvement), score 0: farmers are central to decentralized trials.
- Worked solution: "Decentralized trials run across many farms, environments and farmers. They capture the diversity of real farming conditions instead of reducing it."

IMPLEMENTATION NOTES: The worked solution is wrapped in an inline span to avoid a line break seen in Moodle; whether this removed the break was not confirmed. The last false branch of the response tree (node 2) is unreachable with three options and acts only as a fallback.

KEYWORDS: decentralized experimentation, agricultural experimentation, on-farm trials, multiple choice, recall, agricultural research methods

QUALITY: 4, simple and working, a reusable template; the worked-solution line break in Moodle is unconfirmed.