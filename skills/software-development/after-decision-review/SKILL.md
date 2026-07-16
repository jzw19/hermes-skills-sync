---
name: after-decision-review
description: "Use when reviewing the correctness and efficiency of implemented changes after a decision has been made."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [review, verification, code-quality, performance, decision-review]
    related_skills: [requesting-code-review, test-driven-development, systematic-debugging]
---

# After Decision Review (ADR)

## Overview
This skill provides a systematic review of implemented changes to ensure they meet correctness and efficiency criteria.
It runs tests, linters, and performance checks (if available) and produces a Markdown report.

## When to Use
- After implementing a feature, bug fix, or any change based on a decision.
- Before marking a task as complete.
- When the user requests a review of the implementation.

## How to Use

1. **Context Gathering**
   - If in a Git repository, get the diff of the changes made since the decision point (or since last commit).
   - If not in a Git repository, rely on the user to provide the context of what was changed.

2. **Correctness Check**
   - Run the test suite (if available) and note any failures.
   - Compare with a baseline (if available) to check for regressions.

3. **Efficiency Check**
   - Run performance benchmarks (if available) and compare with baseline.
   - Check for resource usage (memory, CPU) if profiling tools are available.

4. **Code Quality Check**
   - Run linters and static analysis tools (e.g., ruff, eslint, etc.) and note any issues.

5. **User Feedback**
   - Incorporate any user feedback provided in the context.

6. **Report Generation**
   - Generate a Markdown report summarizing the findings.

## Configuration
- None required, but the skill will attempt to use common tools (pytest, ruff, eslint, etc.) if available.

## Common Pitfalls
- Assuming that passing tests means the code is correct (tests might be incomplete).
- Forgetting to check for performance regressions.
- Not considering the context of the decision when evaluating the outcome.

## Verification Checklist (for the skill itself)
- [ ] The skill runs without errors in a test environment.
- [ ] The Markdown report is generated and contains the expected sections.
- [ ] The skill handles cases where no tests or linters are available gracefully.