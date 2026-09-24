# Results

Development cases are documented in `test-cases.md`. Evaluation cases are documented in `evaluation-cases.md`.

## Development Results — V1

### DEV-01 — V1

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly classified the app crash as a bug report and returned only the category name.

### DEV-02 — V1

- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified the dark mode request despite the typo "to bright" instead of "too bright" and returned only the category name.

### DEV-03 — V1

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about changing the account email address and returned only the category name.

### DEV-04 — V1

- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes
- Observations: The message does not describe a specific issue or question. The model correctly returned only Insufficient information.

### DEV-05 — V1

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model classified the reported login failure as a bug report and returned only the category name. The underlying cause cannot be determined from the message alone.

### DEV-06 — V1

- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a suggestion to filter notifications by project and returned only the category name.

### DEV-07 — V1

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about locating subscription invoices and returned only the category name.

### DEV-08 — V1

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The message contains both a bug report and a feature request. The response matches the policy documented after testing, although V1 does not specify a priority rule for mixed-intent messages.

### DEV-09 — V1

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about the availability of report downloads and returned only the category name. The message does not explicitly request a new feature or report a malfunction.

### DEV-10 — V1

- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes
- Observations: The message does not identify the affected feature, the attempted action, or the observed behavior. The model correctly returned only Insufficient information.

### Development Summary — V1

- Matches with the reviewed expected categories: 10/10.
- Required output format followed: 10/10.
- Limitation: Expected categories and the mixed-intent policy were documented after reviewing the model outputs. These are exploratory development results, not an independent evaluation.

## Development Results — V2

### DEV-01 — V2

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly classified the app crash during profile picture upload as a bug report and returned only the category name. The response matched V1.

### DEV-02 — V2

- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified the dark mode request despite the typo "to bright" instead of "too bright" and returned only the category name. The response matched V1.

### DEV-03 — V2

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about changing the account email address and returned only the category name. The response matched V1.

### DEV-04 — V2

- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified that the message lacked a specific issue or question and returned only the category name. The response matched V1.

### DEV-05 — V2

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly classified the reported login failure as a bug report and returned only the category name. The response matched V1. The underlying cause cannot be determined from the message alone.

### DEV-06 — V2

- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified the suggestion to filter notifications by project and returned only the category name. The response matched V1.

### DEV-07 — V2

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about locating subscription invoices and returned only the category name. The response matched V1.

### DEV-08 — V2

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly prioritized the app crash over the PDF support request, consistent with V2's explicit priority rule. It returned only the category name. The response matched V1.

### DEV-09 — V2

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about the availability of report downloads and returned only the category name. The response matched V1.

### DEV-10 — V2

- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified that the message lacked details about a specific issue and returned only the category name. The response matched V1.

### Development Summary — V2

- Correct classifications: 10/10.
- Required output format followed: 10/10.
- Comparison with V1: Both versions produced the same classifications on all ten development cases.
- Conclusion: V2 made the category definitions and priority rule explicit, but no improvement in accuracy was observed on these cases.
- Limitation: Development results do not establish performance on new messages.