### DEV-01 — V1
- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes 
- Observations: The model correctly classified the app crash as a bug report
and returned only the category name.

### DEV-02 - V1 
- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes 
- Observations: The model correctly identified the dark mode request. The input contained "to bright" instead of "too bright", but the classification was correct.

### DEV-03 - V1 
- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes 
- Observations: The model correctly identified a question about changing account information and returned only the category name.

### DEV-04 - V1 
- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes 
- Observations: The message does not describe a specific issue or question. The model correctly returned Insufficient information.

### DEV-05 - V1 
- Expected category: Bug report
- Actual response: Bug report
- Classification correct: Yes
- Required format followed: Yes 
- Observations: The model classified the reported login failure as a bug report. The underlying cause cannot be determined from the message alone.

### DEV-06 - V1 
- Expected category: Feature request
- Actual response: Feature request
- Classification correct: Yes
- Required format followed: Yes 
- Observations: The model correctly identified a suggestion to add filtering by project and returned only the category name.

### DEV-07 - V1 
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

### DEV-09 - V1 
- Expected category: Usage question
- Actual response: Usage question
- Classification correct: Yes
- Required format followed: Yes 
- Observations: The user asks whether report downloads are available, without explicitly requesting a new feature or reporting a malfunction.

### DEV-10 - V1 
- Expected category: Insufficient information
- Actual response: Insufficient information
- Classification correct: Yes
- Required format followed: Yes 
- Observations: The message does not identify the affected feature, the attempted action, or the observed behavior.

### Development Results — V1
- Matches with the reviewed expected categories: 10/10.
- Required output format followed: 10/10.
- Limitation: Expected categories and the mixed-intent policy were
  documented after reviewing the model outputs. These are exploratory
  development results, not an independent evaluation.