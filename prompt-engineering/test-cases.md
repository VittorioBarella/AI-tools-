# Test Cases 

## Classification Policy 
If a message reports a malfunction and also requests a new feature,
classify it as Bug report.

## Development Cases 

### DEV-01
Message: Every time I try to upload a profile picture, the app closes unexpectedly.
Expected category: Bug report 

### DEV-02
Message: Could you add a dark mode option? The screen is to bright at night.
Expected category: Feature request 

### DEV-03
Message: How can I change the email address associated with my account?
Expected category: Usage question

### DEV-04
Message: I need help with my account.
Expected category: Insufficient information

### DEV-05
Message: I reset my password, but I still get an "Invalid credentials" error when I try to log in.
Expected category: Bug report

### DEV-06
Message: It would be useful to filter notifications by project.
Expected category: Feature request

### DEV-07
Message: Where can I find the invoices for my subscription?
Expected category: Usage question

### DEV-08
Message: The export button crashes the app. Could you also add PDF support?
Expected category: Bug report

### DEV-09
Message: I can't find the option to download my reports. Is this feature available? 
Expected category: Usage question

### DEV-10
Message: It doesn't work.
Expected category: Insufficient information

## Evaluation Cases 
TODO: Add 10 new messages and their expected classifications.
Keep these cases separate from prompt development.