# Counterfeit Coin Solution

## Problem Statement
You have 12 coins, where 11 are genuine and identical in weight, and 1 is counterfeit with a different weight (either heavier or lighter). Using a balance scale, find the counterfeit coin in the minimum number of weighings and determine whether it's heavier or lighter.

## Solution: 3 Weighings

The minimum number of weighings required is **3**.

### Strategy Overview
We'll use a divide-and-conquer approach, dividing the coins into groups and using the information from each weighing to narrow down the possibilities.

### Detailed Solution

**Initial Setup:**
- Label the coins 1 through 12
- Divide into three groups of 4: Group A (1,2,3,4), Group B (5,6,7,8), Group C (9,10,11,12)

**First Weighing: A vs B**

Three possible outcomes:

1. **A = B (balanced)**: The counterfeit is in Group C (coins 9-12)
2. **A > B**: The counterfeit is either in A (heavier) or B (lighter)
3. **A < B**: The counterfeit is either in A (lighter) or B (heavier)

**Case 1: A = B (Counterfeit in C)**

*Second Weighing*: Compare 9,10,11 vs 1,2,3 (known good coins)
- If 9,10,11 > 1,2,3: Counterfeit is among 9,10,11 and is heavier
- If 9,10,11 < 1,2,3: Counterfeit is among 9,10,11 and is lighter
- If 9,10,11 = 1,2,3: Counterfeit is coin 12

*Third Weighing*: 
- If counterfeit is among 9,10,11: Weigh 9 vs 10
  - If 9 = 10: Coin 11 is counterfeit
  - If 9 > 10: Coin 9 is heavy (if we know it's heavy) or 10 is light (if we know it's light)
  - If 9 < 10: Coin 10 is heavy (if we know it's heavy) or 9 is light (if we know it's light)
- If coin 12 is counterfeit: Weigh 12 vs any good coin to determine if heavy or light

**Case 2: A > B (Counterfeit in A or B)**

We know: Either A contains a heavy coin OR B contains a light coin

*Second Weighing*: Compare (1,2,5,6) vs (3,7,9,10)
- We're mixing coins from A and B with known good coins from C

Let's track the possibilities:
- If (1,2,5,6) > (3,7,9,10): Either 1 or 2 is heavy, or 7 is light
- If (1,2,5,6) < (3,7,9,10): Either 3 is heavy, or 5 or 6 is light
- If (1,2,5,6) = (3,7,9,10): Either 4 is heavy or 8 is light

*Third Weighing*: Based on second weighing result, compare remaining suspects

**Case 3: A < B (Counterfeit in A or B)**

Similar to Case 2, but with reversed logic for heavy/light.

### Mathematical Proof of Optimality

With n weighings, we can distinguish between at most 3^n possibilities (each weighing has 3 outcomes).

For 12 coins where each could be heavy or light:
- Total possibilities: 12 × 2 = 24
- With 2 weighings: 3^2 = 9 possibilities (insufficient)
- With 3 weighings: 3^3 = 27 possibilities (sufficient)

Therefore, 3 is the theoretical minimum, and our algorithm achieves this.

### Example Walkthrough

Let's say coin 7 is light:

1. First weighing: A vs B → A > B (because B contains light coin 7)
2. Second weighing: (1,2,5,6) vs (3,7,9,10) → (1,2,5,6) > (3,7,9,10)
   - This tells us either 1 or 2 is heavy, or 7 is light
3. Third weighing: 1 vs 2 → 1 = 2
   - Since 1 and 2 are equal, coin 7 must be light

## Key Insights

1. **Information Theory**: Each weighing provides log₂(3) ≈ 1.585 bits of information
2. **Optimal Grouping**: Dividing into three equal groups maximizes information gain
3. **State Tracking**: The algorithm maintains which coins could be heavy vs light
4. **Mixing Strategy**: In the second weighing, mixing coins from different groups helps narrow possibilities faster

This solution demonstrates the power of algorithmic thinking and information theory in solving combinatorial puzzles.