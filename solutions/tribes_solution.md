Two tribes solution
===================

## Problem analysis

We have two tribes:
- Truth tribe: always tell the truth
- Lie tribe: always lie

Three natives are asked, with the first being asked "Which tribe are you from?"
- First native: answers in local language (unknown to explorer)
- Second native: "He said he's from the Truth tribe"
- Third native: "The first native is from the Lie tribe"

## Key insight

No matter which tribe someone is from, when asked "Which tribe are you from?" they will always claim to be from the Truth tribe:

- If from Truth tribe: They tell the truth, so they say "I'm from the Truth tribe"
- If from Lie tribe: They must lie about their tribe, so they also say "I'm from the Truth tribe"

Therefore, the first native must have said "I'm from the Truth tribe" (in the local language).

## Analyzing the second native

The second native said: "He said he's from the Truth tribe"

Since we know the first native did indeed say this, the second native is telling the truth.

**Conclusion: The second native is from the Truth tribe**

## Analyzing the third native

The third native said: "The first native is from the Lie tribe"

We need to determine if this is true or false:
- We don't yet know which tribe the first native is from
- But we know the second native is truthful
- Since the second and third natives contradict each other about the first native, one must be lying

Since the second native is from the Truth tribe (and therefore truthful), and the third native contradicts the implications of the second native's statement, the third native must be lying.

**Conclusion: The third native is from the Lie tribe**

## Determining the first native's tribe

The third native (a liar) said: "The first native is from the Lie tribe"

Since the third native always lies, this statement is false.

**Conclusion: The first native is from the Truth tribe**

## Final answer

- **First native**: From the Truth tribe (said "I'm from the Truth tribe")
- **Second native**: From the Truth tribe
- **Third native**: From the Lie tribe

## Verification

Let's verify our solution:
1. First native (Truth): Would say "I'm from Truth tribe" ✓
2. Second native (Truth): Truthfully reports what first said ✓
3. Third native (Lie): Falsely claims first is from Lie tribe ✓

All statements are consistent with our solution!