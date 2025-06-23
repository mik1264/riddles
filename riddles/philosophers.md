Dining philosophers
===================

Five philosophers sit around a circular table. Between each pair of adjacent
philosophers is a single chopstick (so there are 5 chopsticks total). Each
philosopher alternates between thinking and eating. To eat, a philosopher needs
both the chopstick to their left and the chopstick to their right.

The philosophers follow these rules:
1. Think until hungry
2. When hungry, pick up the left chopstick (if available)
3. Then pick up the right chopstick (if available)
4. Eat for a while
5. Put down both chopsticks
6. Return to thinking

If all philosophers get hungry at the same time and follow these rules exactly,
what problem might occur? How can you modify the rules to ensure every
philosopher gets to eat regularly?


[**Solution**](../solutions/philosophers_solution.md)