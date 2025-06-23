# Rope Timers Solution

## Problem Statement
You have two ropes that each burn for exactly 60 minutes, but at non-uniform rates. Using only these ropes and a lighter, measure exactly 45 minutes.

## Solution

### Key Insight
The fundamental insight is that if you light a rope from both ends simultaneously, it will burn completely in exactly half the time it would take if lit from one end only. This works regardless of the non-uniform burning rate.

### Algorithm

1. **At time t = 0:**
   - Light Rope 1 from both ends
   - Light Rope 2 from one end only

2. **At time t = 30 minutes:**
   - Rope 1 will be completely burned (since it was lit from both ends)
   - Rope 2 will have 30 minutes of burn time remaining
   - Light the other end of Rope 2

3. **At time t = 45 minutes:**
   - Rope 2 will be completely burned
   - Exactly 45 minutes have elapsed

### Mathematical Proof

Let's denote:
- `B(r, t)` = amount of rope `r` burned after time `t`
- `L(r)` = total length of rope `r`
- `v(r, x)` = burning velocity at position `x` on rope `r`

**Lemma 1:** If a rope is lit from both ends, it burns completely in half the time.

**Proof:** When lit from one end, the rope burns for 60 minutes:
∫₀⁶⁰ v(r, x(t)) dt = L(r)

When lit from both ends, two burning fronts progress simultaneously. At any time t, the total amount burned is:
∫₀ᵗ [v(r, x₁(τ)) + v(r, x₂(τ))] dτ

Where x₁ and x₂ are the positions of the two burning fronts. The rope is completely burned when the fronts meet, which happens when:
∫₀ᵀ [v(r, x₁(τ)) + v(r, x₂(τ))] dτ = L(r)

Due to the additive nature of the burning rates and the fact that the entire rope must be consumed exactly once, this occurs at T = 30 minutes.

**Theorem:** The algorithm correctly measures 45 minutes.

**Proof:**
- Phase 1 (0 to 30 minutes): Rope 1 burns completely in 30 minutes (by Lemma 1)
- Phase 2 (30 to 45 minutes): At t = 30, Rope 2 has burned for 30 minutes from one end, leaving 30 minutes worth of rope. When we light the other end, the remaining rope burns in 15 minutes (by Lemma 1 applied to the remaining portion)
- Total time: 30 + 15 = 45 minutes ∎

### Why This Works

The beauty of this solution is that it doesn't matter how non-uniformly the ropes burn. The key properties we use are:
1. Each rope burns for exactly 60 minutes total
2. Lighting from both ends doubles the burning rate at each instant
3. The burning process is deterministic (same rope burns the same way each time)

### Alternative Approaches

This is the unique solution for measuring 45 minutes with two 60-minute ropes. Other times that can be measured with two such ropes include:
- 30 minutes (light one rope from both ends)
- 90 minutes (light ropes sequentially from one end each)
- 15 minutes (requires three ropes)

The general problem of which times can be measured with n ropes is an interesting area of combinatorial research.