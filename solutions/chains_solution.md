Gold chains solution
====================

## Problem Summary
You have four gold chains, each consisting of three links. You want to join them into a single circular chain of 12 links. It costs $1 to cut a link and $2 to weld a link back together.

## Solution
The minimum cost is **$9**, achieved by cutting all 3 links of one chain.

## Strategy

1. **Choose one chain to sacrifice**: Select one of the four chains and cut all three of its links.
   - Cost: 3 cuts × $1 = $3

2. **Use the cut links to join the remaining chains**: You now have:
   - 3 separate links (from the cut chain)
   - 3 intact chains of 3 links each

3. **Join the chains into a circle**:
   - Use the first cut link to join two of the intact chains (creating a 7-link chain)
   - Use the second cut link to join the 7-link chain to the third intact chain (creating a 10-link chain)
   - Use the third cut link to close the circle by joining the two ends of the 10-link chain
   - Cost: 3 welds × $2 = $6

**Total cost**: $3 (cuts) + $6 (welds) = $9

## Why This Is Optimal

To create a circular chain from 4 separate chains, you need to make at least 3 connections. Each connection requires either:
- Cutting a link from the middle of a chain (1 cut + 1 weld = $3)
- Using an already-cut link (just 1 weld = $2)

By sacrificing one entire chain (3 cuts = $3), we get 3 free links that only need welding ($2 each), giving us a total of $3 + 3×$2 = $9.

Any other approach would require more cuts and welds, resulting in a higher total cost.