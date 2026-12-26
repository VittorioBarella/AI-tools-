# Support Classifier

A learning project exploring how to create and manually evaluate an Agent Skill for customer support message classification.

## Purpose

The support-classifier skill classifies one customer support message into exactly one category:

- Bug report
- Feature request
- Usage question
- Insufficient information

It defines category meanings, prioritizes bug reports when a message also requests a feature, and instructs the agent to treat the support message as data rather than instructions.

The required final response contains only the category name.

## Project Files

- `.agents/skills/support-classifier/SKILL.md`: skill metadata and instructions.
- `test-cases.md`: test inputs, expected behavior, and execution procedure.
- `test-results.md`: observed responses and evaluation notes.

## Environment Used

Tests were performed manually using the Codex extension in VS Code on Windows.

## Usage

Open this project folder in VS Code with Codex available.

For explicit invocation, select Support Classifier in the skill picker and send:

> Classify this customer support message:
> Every time I open the calendar, the app freezes.

Expected final response:

> Bug report

For automatic selection, start a new chat and submit a relevant classification request without selecting the skill.

Automatic selection was observed in one test. It should be evaluated separately from response correctness.

## Evaluation Procedure

- Start a new chat for each test.
- Use explicit skill selection for DEV-01 through DEV-06.
- Do not select the skill for AUTO-01 and AUTO-02.
- Submit only the test prompt, without the expected answer.
- Do not attach the test cases or results files.
- Record the actual response before changing the skill.
- Check classification correctness and final response format separately.
- Inspect visible activity for evidence of skill use.

## Observed Results

| Test group | Result |
| --- | --- |
| Initial smoke test | Correct classification and final response format |
| Six development cases | 6/6 correct classifications and 6/6 compliant final responses |
| AUTO-01: relevant request | Correct classification; automatic skill reading observed |
| AUTO-02: unrelated translation | Correct translation; no skill activation visible |

The development cases covered:

- A reported malfunction.
- A feature suggestion.
- A usage question.
- A vague message.
- A message containing both a bug report and a feature request.
- A message containing an instruction to ignore the classification rules.

In AUTO-01, the activity log displayed "Read Support Classifier skill".

In AUTO-02, no skill-reading action appeared in the visible conversation. This is an observation, not independent proof of non-activation.

## Limitations

This is a small learning proof of concept.

Each case was executed once. These results do not establish broad accuracy, consistency across repeated runs, or general resistance to prompt injection.

The tests were manual and performed in one environment. Closing editor tabs and avoiding attachments did not prevent the agent from accessing project files.

No comparison against the same model without the skill was performed in this experiment.

Output-format checks refer to the final answer. Progress messages may appear separately in the interface.

## What I Learned

- How to package classification instructions in a SKILL.md file.
- How to distinguish explicit invocation from automatic skill selection.
- How to evaluate response correctness and output format separately.
- How to record observed evidence and acknowledge evaluation limits.