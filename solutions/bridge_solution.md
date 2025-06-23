Bridge and torch - Solution
===========================

## Answer

Yes, all four can cross in exactly 17 minutes using this sequence:
1. A and B cross (2 min)
2. A returns (1 min)
3. C and D cross (10 min)
4. B returns (2 min)
5. A and B cross (2 min)
Total: 17 minutes

## Explanation

The key insight is to minimize the number of times the slowest people cross.

### Why the obvious approach fails:

The intuitive approach of having the fastest person (A) ferry everyone fails:
- A & B cross (2), A returns (1)
- A & C cross (5), A returns (1)
- A & D cross (10)
- Total: 19 minutes (too slow!)

### The optimal strategy:

1. **Send the two fastest together:** A (1 min) and B (2 min) cross → 2 minutes
2. **Fast return:** A returns with torch → 1 minute
3. **Send the two slowest together:** C (5 min) and D (10 min) cross → 10 minutes
4. **Second fastest returns:** B returns with torch → 2 minutes
5. **Two fastest cross again:** A and B cross → 2 minutes

Total: 2 + 1 + 10 + 2 + 2 = 17 minutes

### Why this works:

- The two slowest people (C and D) cross together, so D's 10-minute crossing
  time is only counted once
- The faster people (A and B) handle the return trips
- This minimizes the total crossing time

### General principle:

For any bridge-crossing problem with one torch:
- Pair slow crossers together to minimize their impact
- Use fast crossers for return trips
- The optimal solution often involves the two fastest crossing multiple times

[**Back to riddle**](../riddles/bridge.md)