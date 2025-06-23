Balance scale - Solution
========================

## Answer

You need 4 weights: 1, 3, 9, and 27 pounds.

## Explanation

This solution uses powers of 3, which allows weighing any integer from 1 to 40
pounds by placing weights on either side of the scale.

### Why powers of 3?

In base 3, every integer can be represented using digits 0, 1, and 2. For our
scale:
- 0 means don't use that weight
- 1 means put that weight on the same side as the object
- 2 means put that weight on the opposite side (which we'll write as -1)

This gives us a balanced ternary representation.

### Examples:

**To weigh 2 pounds:**
- 2 = 3 - 1
- Place 3-pound weight opposite the object
- Place 1-pound weight with the object
- Balance: Object + 1 = 3

**To weigh 5 pounds:**
- 5 = 9 - 3 - 1
- Place 9-pound weight opposite the object
- Place 3-pound and 1-pound weights with the object
- Balance: Object + 3 + 1 = 9

**To weigh 23 pounds:**
- 23 = 27 - 3 - 1
- Place 27-pound weight opposite the object
- Place 3-pound and 1-pound weights with the object
- Balance: Object + 3 + 1 = 27

### Why this is optimal:

With n weights, we can distinguish at most 3^n different weighings (each weight
can be left, right, or unused). To weigh 1 through 40 requires:
- 3^n ≥ 40
- n ≥ log₃(40) ≈ 3.36
- Therefore need at least 4 weights

The powers of 3 (1, 3, 9, 27) give us exactly 3^4 = 81 possibilities, enough to
weigh -40 to +40 (though we only need 1 to 40).

### Verification:

Sum of weights: 1 + 3 + 9 + 27 = 40

Any number 1-40 can be expressed as a sum/difference of these weights:
- Each number has a unique balanced ternary representation
- This representation tells us where to place each weight

[**Back to riddle**](../riddles/scales.md)