---
name: debug-issue
description: Systematically find the root cause of a bug, failing test, crash, or unexpected behavior before changing code. Use when the user reports that something is broken, throws an error, fails intermittently, or behaves differently than expected.
argument-hint: "[error message, failing test, or symptom]"
---

# Debug an issue

Symptom: `$ARGUMENTS`

The rule that matters most: **no fix until you can explain the cause and have seen evidence for it.** A change that makes the symptom disappear without an explanation is not a fix.

## 1. Pin down the symptom

Get, from the user or the environment:

- The exact error text and stack trace, not a paraphrase.
- Expected behavior versus actual behavior.
- Whether it ever worked, and what changed since (`git log --oneline -20`, dependency updates, config, data).
- Whether it happens always, sometimes, or only in one environment.

If any of these are missing and you cannot find them yourself, ask one focused question instead of guessing.

## 2. Reproduce it

Find the shortest command that shows the failure: a single test, a script, a `curl` call. Run it and confirm you see the same symptom.

- If you cannot reproduce it, say so and switch to gathering evidence (logs, the reporter's environment). Do not proceed as if you had.
- For an intermittent failure, run it in a loop to measure how often it fails, so you can later tell whether a fix worked.

## 3. Narrow it down

Read the stack trace from the top frame that is in this project's code. Then pick the cheapest technique that halves the search space:

- **Worked before**: `git bisect` between a known good and bad commit, with the reproduction command as the test.
- **Wrong value**: trace the value backwards from where it is wrong to where it is first wrong. Add temporary logging at the boundaries between components.
- **Works here, fails there**: diff the two environments, starting with versions, config, environment variables (names only), and data.
- **Intermittent**: suspect shared state, ordering, time, concurrency, and caches, in that order.

State each hypothesis as a prediction that can be checked: "if X is the cause, then Y will show Z". Run the check. Keep a short running list of what was ruled out and by which evidence, so the search does not go in circles.

## 4. Confirm the root cause

You have the root cause when you can answer all three:

1. What exact condition triggers it?
2. Why does the code do the wrong thing under that condition?
3. Why did it not show up before (or in the passing cases)?

If you can only answer the first, you have found a trigger, not the cause. Keep going.

## 5. Fix it

- First write a test that reproduces the bug and fails.
- Make the smallest change that addresses the cause, at the place the cause lives, not where the symptom surfaced.
- Run the reproduction and the surrounding tests.
- Search for the same mistake elsewhere (`grep` for the pattern) and report what you find. Fix those only if the user agrees.
- Remove every piece of temporary logging and debugging code you added.

## 6. Report

```
Symptom:      what was observed
Root cause:   the condition and the reason, with file:line
Evidence:     what confirmed it
Fix:          what changed and why there
Verified by:  the command you ran and its result
Not done:     related spots, follow-ups, anything still uncertain
```

If you ran out of leads, say what you ruled out and what you would check next. Do not present a guess as a conclusion.
