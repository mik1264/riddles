Poisoned wine solution
======================

## Problem Summary
A king has 1000 bottles of wine, exactly one is poisoned. The poison takes exactly 24 hours to kill. The king needs to identify the poisoned bottle within 24 hours using prisoners as testers.

## Solution
The minimum number of prisoners needed is **10 prisoners**.

## Strategy: Binary Encoding

### The Key Insight
We can use binary numbers to encode which bottles each prisoner drinks from. Since 2^10 = 1024 > 1000, we need exactly 10 prisoners.

### Setup
1. Number all bottles from 1 to 1000
2. Number all prisoners from 1 to 10
3. Convert each bottle number to binary (10 digits or less)

### Testing Protocol
For each bottle:
- Convert its number to binary
- If the nth digit (from right) is 1, prisoner n drinks from that bottle
- If the nth digit is 0, prisoner n does NOT drink from that bottle

### Examples:
- **Bottle 1** (binary: 0000000001): Only prisoner 1 drinks
- **Bottle 2** (binary: 0000000010): Only prisoner 2 drinks
- **Bottle 3** (binary: 0000000011): Prisoners 1 and 2 drink
- **Bottle 7** (binary: 0000000111): Prisoners 1, 2, and 3 drink
- **Bottle 1000** (binary: 1111101000): Prisoners 4, 6, 7, 8, 9, and 10 drink

### Reading the Result
After 24 hours, check which prisoners died:
- If prisoners 1, 3, and 7 died: The binary number is 0001000101 = 69
- If only prisoner 5 died: The binary number is 0000010000 = 16
- If no prisoners died: This scenario cannot occur since bottles are numbered 1-1000, and each has at least one bit set in its binary representation

The pattern of dead prisoners gives us the exact binary representation of the poisoned bottle's number.

## Why This Is Optimal

### Information Theory
- We have 1000 possible outcomes (which bottle is poisoned)
- Each prisoner provides 1 bit of information (dead or alive)
- We need at least log₂(1000) ≈ 9.97 bits of information
- Therefore, we need at least 10 prisoners

### Proof of Sufficiency
- With 10 prisoners, we can distinguish 2^10 = 1024 different states
- Since 1024 > 1000, this is sufficient
- Each bottle gets a unique binary signature, guaranteeing identification

This binary encoding strategy achieves the theoretical minimum, making it the optimal solution.