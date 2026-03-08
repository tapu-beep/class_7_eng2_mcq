# Prompts to Generate MCQ Files from Question PNGs

---

## Q1_MCQ.md — from Q1.png

See `Q1.png`. It contains a "Fill in the blanks" exercise with a dialogue between two people. Do the following:

1. Read the dialogue carefully and identify all the blanks (a), (b), (c)... and the context around each one.
2. For each blank, generate an MCQ question where:
   - The question starts with "Choose the correct word to fill in the blank:" followed by the full dialogue line containing the blank, expanded with enough surrounding context so it feels like part of a natural conversation.
   - 4 options are given — one correct answer and three plausible but incorrect distractors.
   - The question is long enough to feel conversational, not just an isolated sentence.
3. One question per blank.
4. Add an answer key at the end.
5. Format it as a markdown file with the exam header (Class, Subject, Marks) matching the original paper and save it as `Q1_MCQ.md`.

---

## Q2_MCQ.md — from Q2.png

See `Q2.png`. It contains a substitution table exercise. Do the following:

1. Assign a letter to each entry in the table — Column 1 entries get letters A, B, C..., Column 2 entries get F, G, H..., Column 3 entries get K, L, M...
2. Generate MCQ questions where:
   - The question shows only the Column 1 entry (e.g. *"Education ______"*)
   - All 4 options start with that same Column 1 letter
   - Only one option forms a meaningful and correct sentence
   - The wrong options mix plausible but incorrect Column 2 + Column 3 combinations
3. One question per Column 1 entry.
4. Include the labeled table at the top for reference.
5. Add an answer key at the end.
6. Format it as a markdown file with the exam header (Class, Subject, Marks) matching the original paper and save it as `Q2_MCQ.md`.

---

## Q3_MCQ.md — from Q3.png

See `Q3.png`. It contains a "Fill in the gaps with the right forms of verbs" exercise with a passage. Do the following:

1. Read the passage and identify all the blanks with their verbs in brackets — e.g. blank (a) with verb (be).
2. For each blank, generate an MCQ question where:
   - The question starts with "Choose the correct form of the verb given in brackets:" followed by the full sentence containing the blank and the verb in brackets shown at the end — e.g. "Now it ______ (be) a traditional method."
   - 4 options are given — all different grammatical forms of the same verb (e.g. is, was, been, being)
   - Only one option is the correct verb form based on the tense and context of the sentence
3. One question per blank.
4. Add an answer key at the end.
5. Format it as a markdown file with the exam header (Class, Subject, Marks) matching the original paper and save it as `Q3_MCQ.md`.

---

## Q4_MCQ.md — from Q4.png

See `Q4.png`. It contains a "Change the following sentences into indirect speech" exercise. Do the following:

1. Read each direct speech sentence carefully.
2. For each sentence, generate an MCQ question where:
   - The question starts with "Change the following sentence into indirect speech:" followed by the original direct speech sentence in italics.
   - 4 options are given — one correctly converted indirect speech and three incorrect versions that have wrong reporting verbs, wrong pronoun changes, or wrong tense shifts.
   - Only one option is the correct indirect speech conversion.
3. One question per sentence.
4. Add an answer key at the end.
5. Format it as a markdown file with the exam header (Class, Subject, Marks) matching the original paper and save it as `Q4_MCQ.md`.

---

## Q5_MCQ.md — from Q5.png

See `Q5.png`. It contains a "Change the sentences as directed" exercise with different conversion types (negative, affirmative, interrogative, exclamatory, active/passive). Do the following:

1. Read each sentence and its instruction carefully.
2. For each sentence, generate an MCQ question where:
   - The question starts with "Change the following sentence as directed —" followed by the original sentence in italics and the instruction in brackets e.g. (Make it negative.)
   - 4 options are given — one correctly converted sentence and three incorrect versions that have wrong structure, wrong word order, or wrong conversion type.
   - Only one option is the correct conversion.
3. One question per sentence.
4. Add an answer key at the end.
5. Format it as a markdown file with the exam header (Class, Subject, Marks) matching the original paper and save it as `Q5_MCQ.md`.

---

## Q6_MCQ.md — from Q6.png

See `Q6.png`. It contains a "Use appropriate punctuation marks and capital letters where necessary" exercise with an unpunctuated passage. Do the following:

1. Break the passage into small meaningful chunks (one or two clauses each).
2. For each chunk, generate two types of MCQ questions:
   - **Punctuation question:** The question starts with "Choose the correct punctuation for:" followed by the chunk in italics. The 4 options each specify a punctuation mark AND its position (e.g. ", after 'yesterday'", "? after 'assignment'"). Only one option is correct.
   - **Capitalization question:** The question asks "Which word(s) need a capital letter in:" followed by the chunk in italics. The 4 options list word(s) from the chunk. Only one option is correct.
3. Do not specify the punctuation mark type in the question — only in the options.
4. Add an answer key at the end.
5. Format it as a markdown file with the exam header (Class, Subject, Marks) matching the original paper and save it as `Q6_MCQ.md`.
