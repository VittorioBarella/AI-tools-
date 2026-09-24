## Support Message Classification 

## Goal 
Compare two prompt versions for classifying customer support messages.

## Categories 
- Bug report 
- Feature request 
- Usage question 
- Insufficient information 

## Files 
- prompt-v1.md: Initial prompt.
- prompt-v2.md: Revised prompt.
- test-cases.md: Input messages and expected classifications.
- results.md: Actual responses and evaluation.
- study-notes.md: Learning notes and references.
- evaluation-cases.md: Evaluation messages and expected classifications, kept separate from prompt development.

## Method 
1. Define the expected classification before testing.
2. Test the initial prompt on the development cases.
3. Review the errors and revise the prompt.
4. Compare both versions on separte evaluation cases.
5. Document improvements, regressions, and limitations.

## Status 
Work in progress.

- V1: completed an initial round of 10 development tests.
- Results: matched all reviewed expected categories and followed the required output format.
- Limitation: expected categories and the classification policy were documented after reviewing the outputs.
- Next steps: develop V2 and compare both versions using separate evaluation cases.
