GOAL (non-negotiable): Recall: the student recognises that the key benefit of decentralized experimentation is that it captures real-world diversity. Edit: simplify the question variables by dropping the A/B/C letters.

STRUCTURE (non-negotiable): Single part. Text: "What is a key benefit of decentralized experimentation?" One radio input with three options (id, correct, label): [1,false,"Reduces variability"], [2,true,"Captures real-world diversity"], [3,false,"Eliminates farmer involvement"]. No A/B/C prefixes: options are shown with their plain text labels, as in the standard multiple-choice input. No "Not answered" choice; validation display off, as now.

RANDOMIZATION (negotiable): The option list is shuffled on each attempt with random_permutation, each id staying with its label. Nothing else varies. Variables are reduced to the option list and its shuffle (ta0, and ta as the shuffled list); remove the letter-building list, the separate order variable and the letter variable. The question note still lists the shuffled order of ids, computed directly from ta.

ANSWER TESTS (negotiable): One check: the selected id equals the correct id taken from the option list. Score 1 for the correct option, 0 otherwise. Keep the existing tests.

FEEDBACK (negotiable): No per-answer feedback (Silent marks: allowed). Worked solution: "Correct answer: Captures real-world diversity" (the text of the correct option, not a letter or position), then "Why: Decentralized trials run across many farms, environments and farmers. They capture the diversity of real farming conditions instead of reducing it."

PRT/QTEST SUGGESTIONS: (none) (keep the three existing test cases: correct option, each wrong option)

REFERENCE POINTERS (optional):
Authoring/Inputs/Multiple_choice_input.md

ADDITIONAL LANGUAGES (optional): (none)
