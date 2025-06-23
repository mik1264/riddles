Muddy children - Solution
=========================

## Answer

Three children had mud on their foreheads. They all stepped forward after the
third bell ring.

## Explanation

This puzzle demonstrates the power of common knowledge and logical deduction.

### The key principle:

If exactly k children have mud, they will all step forward after the k-th bell
ring.

### Why this works:

**With 1 muddy child:**
- Muddy child sees 0 muddy children
- Father says "at least one has mud"
- Must be them → steps forward on ring 1

**With 2 muddy children (A and B):**
- A sees 1 muddy child (B)
- A thinks: "If I'm clean, B would see 0 muddy children and step forward on
  ring 1"
- Ring 1 passes, B doesn't move
- A realizes: "B must see a muddy child (me!)"
- Both step forward on ring 2

**With 3 muddy children (A, B, and C):**
- A sees 2 muddy children (B and C)
- A thinks: "If I'm clean, B and C would be in the 2-child scenario"
- A expects: "They would figure it out and step forward on ring 2"
- Ring 2 passes, no one moves
- A realizes: "They must each see 2 muddy children, so I'm muddy too!"
- All three step forward on ring 3

### The general pattern:

Each muddy child's reasoning:
1. "I see k-1 muddy children"
2. "If I were clean, those k-1 would be in the (k-1)-child scenario"
3. "They would step forward on ring k-1"
4. "They didn't, so I must be the k-th muddy child"

### Why common knowledge matters:

The father's announcement creates common knowledge that enables nested
reasoning:
- "I know that you know that I know..."
- Each level of reasoning corresponds to one bell ring
- Without the announcement, even if everyone could see muddy children, they
  couldn't coordinate their deductions

### Mathematical induction:

This solution proves by induction:
- Base case: 1 muddy child steps forward on ring 1 ✓
- Inductive step: If k-1 children would step forward on ring k-1, then k
  children will step forward on ring k ✓
- Therefore: n muddy children step forward on ring n

[**Back to riddle**](../riddles/muddy.md)