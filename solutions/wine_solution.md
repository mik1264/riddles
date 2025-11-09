Solution to poisoned wine
=========================

The optimal strategy uses binary representation and requires at most 1 prisoner
to die.

First, number the bottles from 0 to 999. Then, convert each bottle number to
binary representation. Since 2^10 = 1024 > 1000, we can represent any bottle
number using at most 10 binary digits.

Now, number the prisoners from 0 to 9. For each bottle, have prisoner _i_ drink
from that bottle if and only if the _i_-th bit (from the right, starting at 0)
in the bottle's binary representation is 1.

For example:
- Bottle 0 (binary: 0000000000) - no prisoners drink
- Bottle 1 (binary: 0000000001) - only prisoner 0 drinks
- Bottle 5 (binary: 0000000101) - prisoners 0 and 2 drink
- Bottle 999 (binary: 1111100111) - prisoners 0, 1, 2, 5, 6, 7, 8, 9 drink

After 24 hours, observe which prisoners died. The binary number formed by
marking a 1 in position _i_ if prisoner _i_ died (and 0 otherwise) gives the
exact bottle number of the poisoned bottle.

For instance, if prisoners 0, 2, and 5 die, the binary number is 0000100101 =
37 in decimal, meaning bottle 37 was poisoned.

Since exactly one bottle is poisoned, exactly one prisoner will die (unless
bottle 0 is poisoned, in which case no prisoners die). This is optimal because:
- We need to distinguish between 1000 possibilities
- With _n_ prisoners, we can distinguish at most 2^n possibilities
- Since 2^9 = 512 < 1000 < 1024 = 2^10, we need at least 10 prisoners

Thus, 10 prisoners are necessary and sufficient, and at most 1 will die.

[**Back to riddle**](../riddles/wine.md)
