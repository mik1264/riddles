Solution to counterfeit coins
=============================

Label the coins 1 through 12. Here is the strategy:

**First weighing:**
Put coins {1, 2, 3, 4} on the left pan and {5, 6, 7, 8} on the right pan.

**Case 1: The scale balances**

This means the counterfeit is among {9, 10, 11, 12}, and coins 1-8 are all
genuine.

- Second weighing: Put {9, 10, 11} on the left and {1, 2, 3} on the right.
  - If left is heavier: counterfeit is among {9, 10, 11} and is heavy.
    Third weighing: Compare 9 vs 10. If they balance, 11 is heavy. If 9 is
    heavier, 9 is the heavy counterfeit. If 10 is heavier, 10 is heavy.
  - If right is heavier: counterfeit is among {9, 10, 11} and is light.
    Third weighing: Compare 9 vs 10. If they balance, 11 is light. If 9 is
    lighter, 9 is the light counterfeit. If 10 is lighter, 10 is light.
  - If they balance: coin 12 is counterfeit.
    Third weighing: Compare 12 vs 1. If 12 is heavier, it's heavy. If 12 is
    lighter, it's light.

**Case 2: Left side is heavier (coins 1-4 heavier than 5-8)**

The counterfeit is either a heavy coin in {1, 2, 3, 4} or a light coin in {5,
6, 7, 8}. Coins {9, 10, 11, 12} are genuine.

- Second weighing: Put {1, 2, 5} on the left and {3, 6, 9} on the right.
  - If left is heavier: counterfeit is either 1 or 2 (heavy) or 6 (light).
    Third weighing: Compare 1 vs 2. If they balance, 6 is light. If 1 is
    heavier, 1 is heavy. If 2 is heavier, 2 is heavy.
  - If right is heavier: counterfeit is either 3 (heavy) or 5 (light).
    Third weighing: Compare 3 vs 9. If 3 is heavier, 3 is heavy. Otherwise, 5
    is light.
  - If they balance: counterfeit is either 4 (heavy) or 7 or 8 (light).
    Third weighing: Compare 7 vs 8. If they balance, 4 is heavy. If 7 is
    lighter, 7 is light. If 8 is lighter, 8 is light.

**Case 3: Right side is heavier (coins 5-8 heavier than 1-4)**

This is symmetric to Case 2. The counterfeit is either a light coin in {1, 2,
3, 4} or a heavy coin in {5, 6, 7, 8}.

- Second weighing: Put {1, 2, 5} on the left and {3, 6, 9} on the right.
  - If right is heavier: counterfeit is either 1 or 2 (light) or 6 (heavy).
    Third weighing: Compare 1 vs 2. If they balance, 6 is heavy. If 1 is
    lighter, 1 is light. If 2 is lighter, 2 is light.
  - If left is heavier: counterfeit is either 3 (light) or 5 (heavy).
    Third weighing: Compare 5 vs 9. If 5 is heavier, 5 is heavy. Otherwise, 3
    is light.
  - If they balance: counterfeit is either 4 (light) or 7 or 8 (heavy).
    Third weighing: Compare 7 vs 8. If they balance, 4 is light. If 7 is
    heavier, 7 is heavy. If 8 is heavier, 8 is heavy.

This strategy guarantees finding the counterfeit coin and determining whether
it is heavier or lighter in exactly 3 weighings.

[**Back to riddle**](../riddles/coins.md)
