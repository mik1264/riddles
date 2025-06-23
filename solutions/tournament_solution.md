Tournament ranking solution
===========================

## Problem statement

In a round-robin tournament where every player plays every other player exactly once (no ties), prove that we can always arrange all players in a line such that each player beat the player immediately after them.

## Proof by induction

We'll prove this using mathematical induction on the number of players n.

### Base case: n = 2

With 2 players, one beat the other. Place the winner first, the loser second. Done.

### Inductive step: Assume true for n players, prove for n+1 players

Given a tournament with n+1 players:

1. **Remove one player (call them X)** from the tournament. We now have n players.

2. **Apply the inductive hypothesis**: By assumption, these n players can be arranged in a line where each beats the next. Call this arrangement: P₁ → P₂ → P₃ → ... → Pₙ

3. **Insert player X back**: We need to find where X fits in this line. Consider X's results against each player in the current arrangement.

4. **Key observation**: 
   - If X beat P₁, place X at the beginning: X → P₁ → P₂ → ... → Pₙ
   - If X lost to Pₙ, place X at the end: P₁ → P₂ → ... → Pₙ → X
   - Otherwise, there must exist some position i where X lost to Pᵢ but beat Pᵢ₊₁

5. **Why must such a position exist?**
   - X didn't beat P₁ (otherwise we'd place X first)
   - X didn't lose to Pₙ (otherwise we'd place X last)
   - As we go from P₁ to Pₙ in the line, X's results change from "lost" to "won"
   - Since results can only be win or lose, there must be a transition point

6. **Insert X at position i+1**: P₁ → ... → Pᵢ → X → Pᵢ₊₁ → ... → Pₙ
   - Pᵢ beat X ✓
   - X beat Pᵢ₊₁ ✓
   - All other adjacencies remain valid

### Conclusion

By induction, we can arrange any number of players in the required order.

## Alternative proof: The algorithm

Here's a constructive algorithm that builds the ranking:

1. Start with any player
2. For each remaining player:
   - Try to place them at the beginning
   - If they didn't beat the current first player, try the next position
   - Continue until you find a valid position (guaranteed to exist by the argument above)
3. Result is a valid ranking

## Graph theory perspective

This problem is asking for a Hamiltonian path in a tournament graph (complete directed graph). The proof shows that every tournament has a Hamiltonian path, which is a classic result in graph theory.

## Example

Tournament results for 4 players (A,B,C,D):
- A beats B, C
- B beats C, D  
- C beats D
- D beats A

Valid ranking: A → B → C → D
- A beat B ✓
- B beat C ✓
- C beat D ✓