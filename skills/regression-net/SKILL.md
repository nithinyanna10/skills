---
name: regression-net
description: Generate and run targeted tests to prevent recurrence and detect regressions.
argument-hint: "[code or issue]"
user-invocable: true
---

# Regression Net

## Step 1: Identify failure mode
- what broke?
- edge cases involved

## Step 2: Generate tests
- original failure case
- boundary conditions
- related paths

## Step 3: Run tests
- simulate execution mentally or via tools

## Step 4: Expand coverage
- identify nearby weak areas
- add additional checks

## Step 5: Output
Return:
1. Test cases
2. Coverage explanation
3. Risk areas
