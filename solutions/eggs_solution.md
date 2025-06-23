# Egg Drop Problem Solution

## Problem Statement
You have 2 eggs and access to a 100-floor building. There exists a critical floor F (0 ≤ F ≤ 100) such that:
- An egg dropped from floor F or higher will break
- An egg dropped from any floor below F will not break

Find the critical floor using the minimum number of drops in the worst-case scenario. You may reuse eggs that don't break, but broken eggs cannot be reused.

## Solution: 14 Drops (Worst Case)

### Key Insights

1. **Two Eggs Constraint**: With only 2 eggs, we must be strategic - if the first egg breaks, we're reduced to linear search with the second egg
2. **Minimize Worst Case**: We need to minimize the maximum number of drops across all possible critical floors
3. **Load Balancing**: The optimal strategy balances the work between the first and second egg

### Mathematical Analysis

Let's say we drop the first egg from floors at intervals: k, k+(k-1), k+(k-2), ..., k+1

**Why Decreasing Intervals?**
- If first egg breaks at step i, we need i drops with first egg plus (interval_size - 1) drops with second egg
- To minimize worst case, we want: i + (interval_size - 1) to be constant
- This leads to decreasing intervals

**Finding Optimal k:**
Sum of intervals must cover 100 floors:
k + (k-1) + (k-2) + ... + 1 ≥ 100

This is the sum of first k natural numbers: k(k+1)/2 ≥ 100

Solving: k² + k - 200 ≥ 0

Using quadratic formula: k ≥ (-1 + √801)/2 ≈ 13.65

Therefore, k = 14

### Optimal Strategy

**First Egg Drop Sequence:**
- 1st drop: Floor 14
- 2nd drop: Floor 27 (14 + 13)
- 3rd drop: Floor 39 (27 + 12)
- 4th drop: Floor 50 (39 + 11)
- 5th drop: Floor 60 (50 + 10)
- 6th drop: Floor 69 (60 + 9)
- 7th drop: Floor 77 (69 + 8)
- 8th drop: Floor 84 (77 + 7)
- 9th drop: Floor 90 (84 + 6)
- 10th drop: Floor 95 (90 + 5)
- 11th drop: Floor 99 (95 + 4)
- 12th drop: Floor 100 (if needed)

**Second Egg Usage:**
When first egg breaks at floor X, use second egg to linear search from:
- Previous test floor + 1
- Up to X - 1

### Example Walkthrough

**Case 1: Critical floor is 51**
1. Drop 1 from floor 14: Survives
2. Drop 2 from floor 27: Survives
3. Drop 3 from floor 39: Survives
4. Drop 4 from floor 50: Survives
5. Drop 5 from floor 60: Breaks!
6. Now linear search with egg 2 from 51-59
7. Drop 6 from floor 51: Breaks!
   
Total drops: 6

**Case 2: Critical floor is 95 (worst case)**
1. First egg survives floors: 14, 27, 39, 50, 60, 69, 77, 84, 90
2. Drop 10 from floor 95: Breaks!
3. Linear search with egg 2: 91, 92, 93, 94
4. All survive, so critical floor is 95

Total drops: 10 + 4 = 14

### Verification of Worst Case

For any critical floor F:
- Drops needed = (drops until first egg breaks) + (linear search range)
- This sum is always ≤ 14 with our strategy

The worst cases occur at:
- Floors 13-14: 1 + 13 = 14 drops
- Floors 26-27: 2 + 12 = 14 drops
- ...continuing this pattern...
- Floors 94-95: 10 + 4 = 14 drops

### Dynamic Programming Solution

We can verify this using dynamic programming:

```
Let dp[n][k] = minimum drops needed for n floors with k eggs

Base cases:
- dp[0][k] = 0 (no floors)
- dp[n][1] = n (one egg requires linear search)

Recurrence:
dp[n][k] = 1 + min(max(dp[x-1][k-1], dp[n-x][k])) for all x from 1 to n

Where:
- dp[x-1][k-1]: If egg breaks (check floors below)
- dp[n-x][k]: If egg survives (check floors above)
```

Computing dp[100][2] gives us 14.

### Generalization

**For N floors and 2 eggs:**
Minimum drops = ⌈(-1 + √(1 + 8N))/2⌉

**For N floors and K eggs:**
Use dynamic programming or binary search approaches

### Alternative Strategies and Why They're Suboptimal

1. **Binary Search**: Would need log₂(100) ≈ 7 drops if we had unlimited eggs, but with only 2 eggs, if first breaks early, we're forced into long linear search

2. **Fixed Intervals**: Dropping at every 10th floor seems intuitive but gives worst case of 19 drops (first egg at 90 + 9 linear searches)

3. **Square Root Strategy**: Dropping at intervals of √100 = 10 gives worst case of 18 drops

### Practical Applications

This problem models:
- Software testing with limited test resources
- Finding failure thresholds in engineering
- Optimization problems with constraint resources
- Algorithm complexity analysis

The egg drop problem beautifully illustrates the trade-off between binary search efficiency and resource constraints, teaching us that optimal strategies must consider worst-case scenarios, not just average cases.