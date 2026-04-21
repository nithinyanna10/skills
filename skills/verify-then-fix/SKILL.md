---
name: verify-then-fix
description: Apply minimal fixes with strict verification and bounded retry loops.
argument-hint: "[issue or hypothesis]"
user-invocable: true
---

# Verify Then Fix

## RULES
- DO NOT guess
- DO NOT apply large changes
- MAX 3 attempts

## Step 1: Define success criteria
- what proves the issue is fixed?
- test / command / behavior

## Step 2: Apply minimal fix
- smallest possible code change
- clearly scoped

## Step 3: Verify
- rerun failing case
- confirm issue is gone

## Step 4: Regression check
- check nearby functionality
- ensure no new breakage

## Step 5: Retry (if needed)
- adjust hypothesis
- repeat steps
- stop after 3 attempts

## Step 6: Output
Return:
1. Fix applied
2. Verification result
3. Regression status
4. Confidence level
