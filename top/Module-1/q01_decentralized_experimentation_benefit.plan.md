GOAL: Recall that the key benefit of decentralized experimentation is that it captures real-world diversity.

DESCRIPTION: One part, a radio multiple-choice input with three plain-text options (no A/B/C prefixes, no "Not answered" choice, validation display off).

STRUCTURE: Single part. Question text: "What is a key benefit of decentralized experimentation?" Options (id, correct, label): [1,false,"Reduces variability"], [2,true,"Captures real-world diversity"], [3,false,"Eliminates farmer involvement"].

RANDOMIZATION: The option list ta0 is shuffled with random_permutation into ta on each attempt, each id staying with its label. Nothing else varies.

ANSWER TESTS: One check: the selected id equals the correct id (first(mcq_correct(ta))). Score 1 if correct, 0 otherwise. Three test cases: the correct option and each wrong option.

FEEDBACK: No per-answer feedback (silent marks). Worked solution gives the text of the correct option and explains that decentralized trials across many farms capture the diversity of real farming conditions.

IMPLEMENTATION NOTES: The question note lists the shuffled order of ids, computed directly from ta.

KEYWORDS: decentralized experimentation, agricultural field trials, multiple choice, recall, introductory course

QUALITY: 4, simple and working; wrong options get no explanation, by design.