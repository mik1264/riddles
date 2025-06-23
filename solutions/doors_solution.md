Three doors - Solution
======================

## Answer

You should always switch doors. Switching gives you a 2/3 probability of winning
the car, while sticking gives only 1/3.

## Explanation

This is the famous Monty Hall problem, named after the host of "Let's Make a
Deal."

### Initial probabilities:

When you first choose:
- P(car behind your door) = 1/3
- P(car behind other doors) = 2/3

### Key insight:

The host's action doesn't change these probabilities—it only redistributes them.

### Why switching wins 2/3 of the time:

**Method 1: Direct analysis**
- If you initially picked the car (1/3 chance): Switching loses
- If you initially picked a goat (2/3 chance): Switching wins
- Therefore: P(win by switching) = 2/3

**Method 2: Probability redistribution**
- Initially: Each door has 1/3 probability
- You pick door 1: P(door 1) = 1/3, P(doors 2&3 combined) = 2/3
- Host reveals door 3 has a goat
- Now: P(door 1) = 1/3, P(door 2) = 2/3
- The 2/3 probability didn't vanish—it concentrated on door 2!

### Common misconception:

Many think it's 50-50 after the host opens a door. This is wrong because:
- The host's knowledge matters
- The host must open a goat door
- This constraint preserves the original probability distribution

### Verification by enumeration:

Suppose car is behind door 1:
- Pick door 1 → Host opens 2 or 3 → Switch loses
- Pick door 2 → Host opens 3 → Switch wins
- Pick door 3 → Host opens 2 → Switch wins

By symmetry, switching wins in 2 out of 3 equally likely scenarios.

### Extension to n doors:

With n doors (1 car, n-1 goats):
- Initial pick: P(correct) = 1/n
- Host opens n-2 goat doors
- P(win by switching) = (n-1)/n
- As n → ∞, switching probability → 100%

### The paradox:

The result feels wrong because we conflate:
- "Random door from remaining two" (would be 50-50)
- "Door the knowledgeable host didn't open" (is 2/3)

The host's knowledge and constraints break the symmetry, creating the advantage.

[**Back to riddle**](../riddles/doors.md)