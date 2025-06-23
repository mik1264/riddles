# Desert Crossing (Camel and Bananas) Solution

## Problem Statement
A merchant has 3000 bananas and a camel. The merchant wants to transport the bananas across a 1000-mile desert to market. The camel can carry a maximum of 1000 bananas at a time and must eat 1 banana for every mile traveled (whether loaded or not). What is the maximum number of bananas that can be transported to the market?

## Solution: 533⅓ Bananas

### Key Insights

1. The camel consumes bananas based on distance, not trips
2. We need multiple trips initially since we have 3000 bananas but can only carry 1000
3. As bananas are consumed, we can reduce the number of trips needed
4. The optimal strategy involves creating intermediate storage points

### Mathematical Analysis

The key is to minimize banana consumption by reducing the number of trips as soon as possible.

**Trip Requirements:**
- With 3000 bananas: Need 3 trips forward (5 total movements per mile)
- With 2000 bananas: Need 2 trips forward (3 total movements per mile)
- With 1000 bananas: Need 1 trip forward (1 movement per mile)

### Optimal Strategy

**Phase 1: Transport from Start to First Depot (3000 → 2000 bananas)**

While we have more than 2000 bananas, we need 3 forward trips:
- Trip 1: Load 1000, go forward X miles, drop some, return
- Trip 2: Load 1000, go forward X miles, drop some, return
- Trip 3: Load 1000, go forward X miles, continue

Total movements per mile: 5 (2 returns + 3 forwards)
Bananas consumed per mile: 5

To reduce from 3000 to 2000 bananas: 1000 ÷ 5 = 200 miles

At 200 miles:
- Started with: 3000 bananas
- Consumed: 200 × 5 = 1000 bananas
- Remaining: 2000 bananas

**Phase 2: Transport from First to Second Depot (2000 → 1000 bananas)**

While we have more than 1000 bananas, we need 2 forward trips:
- Trip 1: Load 1000, go forward Y miles, drop some, return
- Trip 2: Load 1000, go forward Y miles, continue

Total movements per mile: 3 (1 return + 2 forwards)
Bananas consumed per mile: 3

To reduce from 2000 to 1000 bananas: 1000 ÷ 3 = 333.33 miles

At 533.33 miles (200 + 333.33):
- Started phase with: 2000 bananas
- Consumed: 333.33 × 3 = 1000 bananas
- Remaining: 1000 bananas

**Phase 3: Final Transport (1000 bananas to destination)**

With exactly 1000 bananas, we need only 1 trip:
- Load all 1000, go straight to destination

Distance remaining: 1000 - 533.33 = 466.67 miles
Bananas consumed: 466.67
Bananas delivered: 1000 - 466.67 = 533.33

### Verification

Let's verify with exact calculations:

**First segment (0 to 200 miles):**
- Make 3 trips of 1000 each
- Forward trips: 3 × 200 = 600 bananas consumed going forward
- Return trips: 2 × 200 = 400 bananas consumed returning
- Total consumed: 1000 bananas
- Bananas at 200-mile point: 2000

**Second segment (200 to 533⅓ miles):**
- Make 2 trips of 1000 each
- Distance: 333⅓ miles
- Forward trips: 2 × 333⅓ = 666⅔ bananas consumed
- Return trip: 1 × 333⅓ = 333⅓ bananas consumed
- Total consumed: 1000 bananas
- Bananas at 533⅓-mile point: 1000

**Third segment (533⅓ to 1000 miles):**
- Make 1 trip with all 1000 bananas
- Distance: 466⅔ miles
- Bananas consumed: 466⅔
- Bananas delivered: 1000 - 466⅔ = 533⅓

**Final answer: 533⅓ bananas**

However, since we can't have a fraction of a banana in practice, the answer is **533 bananas**.

### Alternative Approach: Working Backwards

We can verify this by working backwards from the destination:

1. If we arrive with B bananas, we must have started the final leg with B + (1000 - X) bananas, where X is the distance from the last depot
2. To have exactly 1000 bananas at the last depot (optimal for single trip), we need X = 1000 - B
3. Working backwards through each phase, we can show that B = 533⅓ is optimal

### Why This is Optimal

1. **Minimize Multi-Trip Segments**: We transition from 3 trips to 2 trips to 1 trip as soon as possible
2. **No Waste**: We never transport more bananas than necessary to a depot
3. **Information Theory**: Each banana's "value" increases as we get closer to the destination, so we should consume high-value bananas (near destination) at a rate of 1 per mile, but low-value bananas (near start) at a rate of 5 per mile

### Common Mistakes

1. **Trying to save bananas by making fewer trips initially**: This actually wastes more bananas on the later, more valuable segments
2. **Not using depots**: Without intermediate storage, you'd have to return to start each time
3. **Equal segment lengths**: The optimal segments have different lengths based on the consumption rate

This classic problem demonstrates the importance of dynamic programming and optimal resource allocation in logistics.