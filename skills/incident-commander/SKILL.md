---
name: incident-commander
description: Orchestrate debugging of any issue by gathering evidence, classifying the problem, and routing to the correct resolution strategy.
argument-hint: "[issue description, error, or context]"
user-invocable: true
---

# Incident Commander

If `$ARGUMENTS` is empty, ask for the problem description, error, or failing behavior.

## Step 1: Classify the incident
Determine category:
- build failure
- runtime error
- failing tests
- performance issue
- flaky behavior
- environment/config issue

## Step 2: Gather evidence (DO NOT SKIP)
Request or extract:
- error logs / stack traces
- recent code changes (diffs)
- commands executed
- environment details
- test outputs (if applicable)

## Step 3: Build timeline
- what was attempted
- when failure started
- sequence of events

## Step 4: Route execution
Choose next skill:
- debugging → evidence-first-debugger
- logic issue → trace-execution
- failure pattern → root-cause-lab
- unclear → gather more evidence

## Step 5: Output
Return:
1. Incident classification
2. Evidence summary
3. Timeline
4. Next action plan
