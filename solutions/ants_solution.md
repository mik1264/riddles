Ants on a stick - Solution
==========================

## Answer

The longest possible time is 100 seconds.

## Explanation

The key insight is that when two ants collide and reverse direction, it's
equivalent to them passing through each other.

### Why collisions don't matter:

When two ants collide:
- Ant A going right and Ant B going left collide
- After collision: Ant A goes left and Ant B goes right
- This is indistinguishable from the ants passing through each other

Therefore, we can ignore collisions and imagine each ant walking straight until
it falls off.

### Finding the maximum time:

Since each ant walks at 1 cm/second:
- An ant starting at position x cm from the left takes x seconds to fall off the
  left end
- The same ant takes (100 - x) seconds to fall off the right end

The maximum time for any single ant is achieved when:
- The ant starts at one end (0 or 100 cm)
- The ant walks toward the opposite end
- This takes exactly 100 seconds

### Proof:

For any ant at position x:
- Time to left edge: x seconds
- Time to right edge: (100 - x) seconds
- Maximum time for this ant: max(x, 100 - x)

The global maximum occurs when x = 0 or x = 100, giving 100 seconds.

### Why not longer?

No configuration can take longer than 100 seconds because:
- Every ant must walk off one end or the other
- The farthest any ant can walk is the full length of the stick
- At 1 cm/second, this takes exactly 100 seconds

[**Back to riddle**](../riddles/ants.md)