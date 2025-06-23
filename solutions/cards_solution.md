Card logic - Solution
=====================

## Answer

You must turn over Card 2 (Blue) and Card 4 (8).

## Explanation

This is a variant of the Wason Selection Task, testing logical reasoning about
conditional statements.

### Understanding the rule:

"If a card has an even number on one side, then it has red on the other side."

This is a conditional: Even → Red

### Which cards to check:

**Card 1 (Red):**
- No need to check
- The rule says even → red, not red → even
- Finding any number on the back doesn't violate the rule

**Card 2 (Blue):**
- MUST check
- If the back has an even number, the rule is violated
- Blue is not red, so even → blue would contradict even → red

**Card 3 (3):**
- No need to check
- 3 is odd
- The rule makes no claim about odd numbers
- Any color on the back is fine

**Card 4 (8):**
- MUST check
- 8 is even
- According to the rule, the back must be red
- If the back is blue, the rule is violated

### Why people get this wrong:

Many people incorrectly want to turn over Card 1 (Red). This is confirmation
bias - looking for cases that confirm the rule rather than cases that could
violate it.

### The logical structure:

To test "If P then Q":
1. Check cases where P is true (to ensure Q follows)
2. Check cases where Q is false (to ensure P is also false)

For our rule:
- P = "even number"
- Q = "red color"

So we check:
- Cards showing even numbers (Card 4)
- Cards showing non-red colors (Card 2)

[**Back to riddle**](../riddles/cards.md)