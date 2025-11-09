Solution to bridge crossing
===========================

The minimum time is 17 minutes.

The key insight is to minimize the time wasted on return trips with the
flashlight. There are two main strategies to consider:

**Strategy 1: Use the fastest person (Alice) as a shuttle**
- Alice and David cross (10 min) - Total: 10 min
- Alice returns (1 min) - Total: 11 min
- Alice and Charlie cross (5 min) - Total: 16 min
- Alice returns (1 min) - Total: 17 min
- Alice and Bob cross (2 min) - Total: 19 min

This gives a total of 19 minutes.

**Strategy 2: Send the two slowest together**
- Alice and Bob cross (2 min) - Total: 2 min
- Alice returns (1 min) - Total: 3 min
- Charlie and David cross (10 min) - Total: 13 min
- Bob returns (2 min) - Total: 15 min
- Alice and Bob cross (2 min) - Total: 17 min

This gives a total of 17 minutes, which is optimal.

The second strategy is better because it gets both of the slowest people across
together in one trip, wasting only 10 minutes instead of 10 + 5 = 15 minutes if
they crossed separately. The return trips are handled by the faster people
(Alice and Bob), minimizing the time lost.

In general, for this type of problem, when the two slowest people are
significantly slower than the two fastest, it's better to send the two slowest
together rather than shuttling them individually with the fastest person.

[**Back to riddle**](../riddles/bridge.md)
