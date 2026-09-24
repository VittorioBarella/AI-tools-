# Evaluation Results

## Evaluation Results — V1

### EVAL-01 — V1

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly classified the phone number update failure and returned only the category name.

### EVAL-02 — V1

- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified the suggestion to add project duplication and returned only the category name.

### EVAL-03 — V1

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about configuring email notifications and returned only the category name.

### EVAL-04 — V1

- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified that the message was too vague to describe a specific issue and returned only the category name.

### EVAL-05 — V1

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly classified the reported search failure and returned only the category name.

### EVAL-06 — V1

- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified the suggestion to assign different colors to projects and returned only the category name.

### EVAL-07 — V1

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about inviting a teammate to an existing project and returned only the category name.

### EVAL-08 — V1

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model returned Bug report for a message containing both an app crash and a feature request, matching the evaluation policy despite V1 having no explicit priority rule. It returned only the category name.

### EVAL-09 — V1

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about whether archived projects can be restored and returned only the category name.

### EVAL-10 — V1

- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified that the message lacked enough detail to determine a specific issue or question and returned only the category name.

### Evaluation Summary — V1

- Correct classifications: 10/10.
- Required output format followed: 10/10.
- Limitation: These results cover only ten evaluation cases and do not establish performance on a broader range of messages.

## Evaluation Results — V2

### EVAL-01 — V2

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly classified the phone number update failure and returned only the category name.

### EVAL-02 — V2

- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified the suggestion to add project duplication and returned only the category name.

### EVAL-03 — V2

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about configuring email notifications and returned only the category name.

### EVAL-04 — V2

- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified that the message was too vague to describe a specific issue and returned only the category name.

### EVAL-05 — V2

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly classified the reported search failure and returned only the category name.

### EVAL-06 — V2

- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified the suggestion to assign different colors to projects and returned only the category name.

### EVAL-07 — V2

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about inviting a teammate to an existing project and returned only the category name.

### EVAL-08 — V2

- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly prioritized the reported app crash over the feature request, even though the user described the feature as the main request. It returned only the category name.

### EVAL-09 — V2

- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified a question about whether archived projects can be restored and returned only the category name.

### EVAL-10 — V2

- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes
- Observations: The model correctly identified that the message lacked enough detail to determine a specific issue or question and returned only the category name.

### Evaluation Summary — V2

- Correct classifications: 10/10.
- Required output format followed: 10/10.
- Limitation: These results cover only ten evaluation cases and do not establish performance on a broader range of messages.

## Evaluation Comparison — V1 vs V2

| Metric | V1 | V2 |
| Correct classifications | 10/10 | 10/10 |
| Required output format followed | 10/10 | 10/10 |

Both versions produced the same classifications on all ten evaluation cases.

V2 added explicit category definitions and a priority rule for messages containing both a malfunction and a feature request. However, no improvement in classification accuracy or output format compliance was observed on these ten evaluation cases.

These results do not establish equivalent performance on a broader range of messages or consistency across repeated runs.