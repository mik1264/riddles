Three prisoners solution
========================

## Problem recap

Three prisoners (A, B, C) are positioned so that:
- A can see B and C
- B can see only C
- C can see no one

The guard places white hats on all three prisoners. When asked if they know their hat color:
- A says "I don't know"
- B says "I don't know"
- C says "I know my hat is white"

## Solution

C deduces his hat color through logical reasoning based on what A and B said.

### Step 1: What C learns from A's answer

When A says "I don't know," C learns that A didn't see two black hats on B and C. This is because:
- If B and C both had black hats, A would know his own hat must be white
- Since A doesn't know, at least one of B or C must have a white hat

So C knows: Either B has white, or C has white, or both have white.

### Step 2: What C learns from B's answer

When B says "I don't know," C learns that B didn't see a black hat on C. This is because:
- B knows from A's answer that at least one of {B, C} has a white hat
- If C had a black hat, then B would know that B must have the white hat (since at least one of them must have white)
- Since B doesn't know, C must have a white hat

### Step 3: C's deduction

C reasons:
1. From A's answer: At least one of {B, C} has white
2. From B's answer: C has white (because if C had black, B would know B has white)
3. Therefore: C knows his hat is white

## Key insight

The crucial insight is that each prisoner uses not just what they see, but also what they can deduce from the other prisoners' inability to determine their own hat colors. This creates a chain of logical deduction where each "I don't know" eliminates certain possibilities.

## General principle

In problems with perfect logicians:
- "I don't know" is itself information
- Each person assumes all others are also perfect logicians
- Everyone can deduce what others can see based on their statements
- The order of questioning matters - later prisoners have more information

This type of problem demonstrates how negative information (what someone doesn't know) can lead to positive conclusions through logical deduction.