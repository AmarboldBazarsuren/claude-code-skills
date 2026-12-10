---
name: bug-hunter
description: Systematically find and fix a bug — reproduce it, isolate the root cause with evidence, write a failing test, fix it minimally, and prove the fix — instead of guessing. Use when the user says "bug", "it's broken", "this error", "why does X happen", "fix this", or "/bug-hunter".
---

# Bug Hunter

Rule: no fix without a reproduction, no "fixed" without proof.

## 1. Capture
Exact symptom, expected vs. actual, error text/stack trace, when it started, environment (local/prod, browser, OS, versions), steps to trigger, and whether it's intermittent. Ask only for what you can't get yourself from logs or code.

## 2. Reproduce
- Make it happen on demand: a failing test, a script, a curl command, or exact UI steps. Shrink to the smallest case.
- If you can't reproduce, gather evidence instead: logs around the timestamp, recent commits (`git log -p --since=…` on suspect files), feature flags, data that differs. State clearly that it's not yet reproduced.

## 3. Isolate the root cause
- Form 2–3 hypotheses ranked by likelihood. For each, name the evidence that would confirm or kill it, then check it (add temporary logging, inspect data, bisect with `git bisect` when "it used to work").
- Keep a short log in your reply: hypothesis → check → result. Stop when one is proven, not when one "looks plausible".
- Find the **cause**, not the symptom: why was the bad value/state possible in the first place?

## 4. Fix
- Write/keep the failing test first (unit or integration close to the cause).
- Make the smallest change that fixes the cause; follow the codebase's existing patterns.
- Search for the same pattern elsewhere (`grep` the faulty idiom) and list other places that may share the bug.

## 5. Prove
Run the new test (fails before, passes after), the related test suite, and the original reproduction. Remove temporary logging.

## 6. Report
- Root cause in 2–3 sentences a teammate understands
- The fix (files changed) and why it's safe
- Evidence it works (test names, command output)
- Other places at risk, and one suggestion to prevent this class of bug (a type, a validation, a lint rule, a test)
