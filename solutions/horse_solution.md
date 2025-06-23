Horse race solution
===================

## Problem Summary
You have 25 horses and a racetrack that can race 5 horses at a time. You can observe the order of finish but not the actual times. You need to identify the 3 fastest horses in order.

## Solution
The minimum number of races needed is **7 races**.

## Strategy

### Races 1-5: Initial Heats
Divide the 25 horses into 5 groups of 5 horses each. Run 5 races.

Let's label the horses by their group (A-E) and finishing position (1-5):
- Race 1: A1, A2, A3, A4, A5 (A1 fastest)
- Race 2: B1, B2, B3, B4, B5 (B1 fastest)
- Race 3: C1, C2, C3, C4, C5 (C1 fastest)
- Race 4: D1, D2, D3, D4, D5 (D1 fastest)
- Race 5: E1, E2, E3, E4, E5 (E1 fastest)

### Race 6: Winners' Race
Race the 5 group winners: A1, B1, C1, D1, E1

Assume the order is: A1 > B1 > C1 > D1 > E1

### Analysis After Race 6
Now we can eliminate many horses:
- **D1, D2, D3, D4, D5** and **E1, E2, E3, E4, E5** are all eliminated (none can be in top 3)
- From group C: **C4, C5** are eliminated (at best 4th overall)
- From group B: **B4, B5** are eliminated
- From group A: **A4, A5** are eliminated

### Remaining Candidates for Top 3
- **A1**: Definitely 1st overall (won the winners' race)
- **A2, A3**: Could be 2nd or 3rd overall
- **B1**: Could be 2nd overall
- **B2**: Could be 3rd overall (if B1 is 2nd)
- **C1**: Could be 3rd overall (if A2 and B1 are 2nd and 3rd)

### Race 7: Final Race
Race the 5 remaining candidates (excluding A1, who we know is 1st): A2, A3, B1, B2, C1

The top 2 finishers in this race are the 2nd and 3rd fastest horses overall.

## Why This Is Optimal

- We need at least 5 races to see all 25 horses run
- We need at least 1 more race to compare winners across groups
- We need at least 1 final race to determine the exact order of the top 3
- Total: 5 + 1 + 1 = 7 races minimum

This strategy achieves the theoretical minimum by efficiently eliminating horses that cannot possibly be in the top 3 after each race.