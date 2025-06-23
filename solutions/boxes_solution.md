Prisoners and boxes - Solution
==============================

## Answer

Each prisoner should:
1. Start by opening the box with their own number
2. Read the number inside and open that numbered box next
3. Continue following this chain until finding their number or reaching 50 boxes

This "cycle-following" strategy gives approximately 31.18% chance of success.

## Explanation

The key insight is that the box contents form permutation cycles.

### Understanding cycles:

When numbers are randomly placed in boxes, they create cycles:
- Box 7 → contains 14
- Box 14 → contains 3  
- Box 3 → contains 7 (cycle complete)

Every prisoner's number appears exactly once, so everyone is part of exactly
one cycle.

### Why the strategy works:

1. **Following cycles:** Each prisoner follows the cycle containing their number
2. **Cycle length matters:** A prisoner succeeds if their cycle has ≤50 elements
3. **Critical constraint:** Only one cycle can exceed 50 (since 100 total)
4. **Success condition:** All succeed when no cycle exceeds 50

### Calculating the probability:

Success requires the longest cycle to be ≤50:

P(success) = 1 - P(cycle > 50)
           = 1 - Σ(k=51 to 100) P(longest cycle = k)
           = 1 - Σ(k=51 to 100) 1/k
           ≈ 1 - ln(2)
           ≈ 0.3118 or 31.18%

### Why random selection fails:

- Random: P(one succeeds) = 1/2
- P(all succeed) = (1/2)^100 ≈ 10^-31 (essentially zero)
- Cycle strategy: 31.18% (about 10^29 times better!)

### The magic:

The strategy creates correlation between prisoners' outcomes:
- If the longest cycle ≤50, everyone succeeds
- If any cycle >50, many fail together
- This "all or nothing" correlation dramatically improves odds

### Variants:

This strategy generalizes: for n prisoners opening k boxes:
- P(success) ≈ 1 - ln(n/k) when k ≥ n/2
- Still gives reasonable chances even with tighter constraints

[**Back to riddle**](../riddles/boxes.md)