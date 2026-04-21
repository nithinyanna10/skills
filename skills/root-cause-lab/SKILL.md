---
name: root-cause-lab
description: Perform structured root cause analysis using 5-Whys and system-level reasoning.
argument-hint: "[issue context]"
user-invocable: true
---

# Root Cause Lab

## Step 1: Define failure
- what broke?
- what was expected?

## Step 2: 5 Whys analysis
Iteratively ask "why" until reaching:
- system-level cause
- assumption failure
- process gap

## Step 3: Categorize cause
- code bug
- data issue
- config/env
- dependency
- design flaw

## Step 4: Identify contributing factors
- lack of validation
- missing tests
- unclear assumptions
- silent failures

## Step 5: Output
Return:
1. Root cause chain
2. Final root cause
3. Contributing factors
4. Prevention strategy
