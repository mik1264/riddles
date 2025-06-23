# The Secretary Problem Solution

## Problem Statement
From n candidates interviewed sequentially in random order, select the best one. You must decide immediately after each interview whether to hire or reject forever. You can rank the current candidate against all previously seen, but know nothing about unseen candidates.

## Optimal Solution: The 37% Rule

### The Strategy

1. **Exploration Phase:** Reject the first k candidates, but remember the best among them
2. **Selection Phase:** Hire the first candidate better than all candidates in the exploration phase

The optimal value is k ≈ n/e, where e ≈ 2.718 is Euler's number.

### Mathematical Analysis

Let's find the optimal k to maximize the probability of selecting the best candidate.

**Setup:**
- Let the best candidate be in position j (1 ≤ j ≤ n)
- We win if and only if:
  1. The best candidate is in position j > k (not in exploration phase)
  2. No candidate in positions k+1 through j-1 is better than all in positions 1 through k

**Probability Calculation:**

P(win | best at position j) = 
- 0, if j ≤ k
- k/(j-1), if j > k

This is because we need the best of the first j-1 candidates to be in the first k positions.

**Total Probability:**

P(win) = Σ(j=k+1 to n) P(best at position j) × P(win | best at position j)
      = Σ(j=k+1 to n) (1/n) × (k/(j-1))
      = (k/n) × Σ(j=k+1 to n) 1/(j-1)
      = (k/n) × Σ(i=k to n-1) 1/i

### Finding the Optimal k

For large n, we can approximate the sum with an integral:

Σ(i=k to n-1) 1/i ≈ ∫(k to n) 1/x dx = ln(n) - ln(k) = ln(n/k)

So P(win) ≈ (k/n) × ln(n/k)

To maximize, we take the derivative with respect to k and set it to zero:

d/dk[(k/n) × ln(n/k)] = (1/n) × [ln(n/k) - 1] = 0

This gives us ln(n/k) = 1, so k = n/e.

### The Success Probability

Substituting k = n/e back:

P(win) = (1/e) × ln(e) = 1/e ≈ 0.368

Remarkably, this probability is independent of n for large n!

### Exact Formula

For finite n, the exact optimal k is:

k* = max{k : Σ(i=k to n-1) 1/i ≥ 1}

### Implementation

```python
def optimal_k(n):
    """Find optimal k for the secretary problem with n candidates"""
    sum_reciprocals = 0
    for k in range(n, 0, -1):
        sum_reciprocals += 1.0 / k
        if sum_reciprocals >= 1:
            return k
    return 1

def secretary_strategy(n, candidate_ranks):
    """
    Implements the optimal secretary strategy.
    candidate_ranks: list where candidate_ranks[i] is the true rank of candidate i
    Returns: index of selected candidate (or -1 if none selected)
    """
    k = optimal_k(n)
    
    # Exploration phase
    best_so_far = float('inf')
    for i in range(k):
        best_so_far = min(best_so_far, candidate_ranks[i])
    
    # Selection phase
    for i in range(k, n):
        if candidate_ranks[i] < best_so_far:
            return i
    
    return -1  # No one selected

def calculate_success_probability(n):
    """Calculate exact probability of success for given n"""
    k = optimal_k(n)
    probability = 0
    
    for j in range(k + 1, n + 1):
        probability += (1.0 / n) * (k / (j - 1))
    
    return probability
```

### Properties and Extensions

**1. Small n Values:**
- n = 2: k = 1, P(win) = 0.5
- n = 3: k = 1, P(win) = 0.5
- n = 4: k = 1, P(win) = 11/24 ≈ 0.458
- n = 5: k = 2, P(win) = 13/30 ≈ 0.433

**2. The 1/e Law:**
For large n:
- Explore proportion: 1/e ≈ 0.368
- Success probability: 1/e ≈ 0.368

**3. Variations:**
- **Multiple choices:** Select the best m candidates
- **Unknown n:** The candidate pool size is unknown
- **Cardinal payoffs:** Candidates have absolute values, not just ranks
- **Time discounting:** Later selections are worth less

### Historical Note

This problem was first studied by Martin Gardner in Scientific American (1960) and has since become a classic in probability theory, with applications in:
- Economics (optimal stopping)
- Computer science (online algorithms)
- Finance (American options)
- Dating and marriage decisions

The elegance lies in the universal constant e appearing in both the optimal strategy and success probability, connecting this discrete problem to the fundamental constant of continuous mathematics.