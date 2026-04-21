---
name: evidence-first-debugger
description: Perform deep debugging using logs, traces, and context to identify root cause before proposing fixes.
argument-hint: "[logs, error, or failing code]"
user-invocable: true
---

# Evidence-First Debugger

## Step 1: Parse inputs
- extract key errors
- identify files/functions involved

## Step 2: Correlate signals
Combine:
- stack traces
- logs
- recent changes
- failing tests

Identify FIRST failure, not downstream errors.

## Step 3: Root cause hypotheses
Generate:
- primary hypothesis
- 2 alternate hypotheses

## Step 4: Verification plan
Define how to confirm each hypothesis:
- logs to check
- code path to inspect
- test to run

## Step 5: Output
Return:
1. Root cause (most likely)
2. Supporting evidence
3. Alternative causes
4. Verification steps (before fix)
