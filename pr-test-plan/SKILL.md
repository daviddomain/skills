---
name: pr-test-plan
description: Use this skill to turn a Git diff, branch comparison, or pull request into a short, risk-based test checklist. Use it when the user asks what to test, how to verify a fix, or what to check before merging. Do not use it to run tests or replace a requested code review.
---

# PR Test Plan

Build the smallest checklist that meaningfully verifies the change.

## Workflow

1. Read the diff and the relevant acceptance criteria. Use the PR's actual base and head. For local work, use the staged or working-tree diff the user means; do not silently substitute one for the other. If the comparison is ambiguous and changes the plan, ask.
2. Identify the behavior that changes and the most likely regression. Check nearby tests or documented scripts only as needed. Do not invent commands, test data, or behavior the diff does not establish.
3. Put the highest-risk check first. Give each check an action and an observable expected result. Include the main changed path and, when warranted, one boundary or regression case. Name realistic prerequisites such as a fixture, account role, or device only when they matter.
4. Distinguish an automated check from a manual one. For docs-only changes, check the changed instructions, examples, or links; do not add unrelated runtime tests. If the evidence is incomplete, say what cannot be inferred. Do not run tests, modify files, or post the plan unless asked.

## Output

Start with one sentence naming the behavior under test. Follow with up to five checkbox items in priority order, each tagged **Manual** or **Automated**. Put the expected result on the same line. Add one short **Not verified** line when needed. A proposed check is not a passing result.

Example for a search input whose clear button now resets the query:

- [ ] **Manual:** Search for a known matching record, then clear the field. The field is empty and the unfiltered results return.
- [ ] **Manual:** Repeat using only the keyboard. The clear control is reachable and the input keeps a usable focus position.
