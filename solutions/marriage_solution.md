# Stable Marriage Solution

## Problem Statement
Given n men and n women, each with complete preference rankings of the opposite gender, find a stable matching where no unmarried pair would prefer each other to their current partners.

## Solution: The Gale-Shapley Algorithm

### The Algorithm

```
Initialize all men and women as free
While there exists a free man m who hasn't proposed to all women:
    w = highest-ranked woman on m's list to whom he hasn't yet proposed
    If w is free:
        (m, w) become engaged
    Else if w prefers m to her current partner m':
        (m, w) become engaged
        m' becomes free
    Else:
        w rejects m
```

### Proof of Correctness

**Theorem 1:** The Gale-Shapley algorithm always terminates and produces a stable matching.

**Proof of Termination:**
- Each man proposes to each woman at most once
- There are n men and n women
- Maximum number of proposals: n²
- The algorithm must terminate ∎

**Proof of Stability:**
We prove by contradiction. Suppose the final matching is unstable. Then there exist man m and woman w who are not matched to each other but:
- m prefers w to his partner
- w prefers m to her partner

Since m prefers w to his final partner, he must have proposed to w before proposing to his final partner (men propose in order of preference).

When m proposed to w, either:
1. w was free → she would have accepted m
2. w was engaged to m' → she would have compared m with m'

Since w ended up with someone she likes less than m, and proposals only improve women's situations, this is a contradiction. Therefore, the matching must be stable ∎

### Properties of the Algorithm

**Theorem 2 (Male-Optimality):** The Gale-Shapley algorithm produces the male-optimal stable matching - each man gets his best possible partner among all stable matchings.

**Proof:** 
Define a woman w as *attainable* for man m if there exists some stable matching where m and w are paired.

**Claim:** In the Gale-Shapley algorithm, no man is ever rejected by an attainable woman.

Proof by contradiction: Let m be the first man rejected by an attainable woman w. At this moment, w prefers her current partner m' to m. Since w is attainable for m, there exists a stable matching S where (m,w) are paired.

In S, m' must be paired with some woman w' ≠ w. Since m' hasn't been rejected by any attainable woman yet (m was first), w' must be attainable for m'. But m' prefers w to w' (otherwise he wouldn't have proposed to w first), and w prefers m' to m.

This makes (m',w) a blocking pair for S, contradicting S's stability ∎

**Theorem 3 (Female-Pessimality):** The male-optimal stable matching is simultaneously the female-pessimal stable matching - each woman gets her worst possible partner among all stable matchings.

### Complexity Analysis

- **Time Complexity:** O(n²)
  - Each man proposes at most n times
  - Each proposal takes O(1) time with appropriate data structures
  
- **Space Complexity:** O(n²)
  - Storage for preference lists

### Implementation Considerations

```python
def gale_shapley(men_preferences, women_preferences):
    n = len(men_preferences)
    
    # Initialize data structures
    free_men = list(range(n))
    current_partner = [-1] * n  # -1 means free
    next_proposal = [0] * n     # next woman to propose to
    
    # Create reverse preference lists for O(1) comparison
    women_rankings = []
    for woman_prefs in women_preferences:
        ranking = [0] * n
        for rank, man in enumerate(woman_prefs):
            ranking[man] = rank
        women_rankings.append(ranking)
    
    while free_men:
        man = free_men.pop()
        woman = men_preferences[man][next_proposal[man]]
        next_proposal[man] += 1
        
        if current_partner[woman] == -1:
            current_partner[woman] = man
        else:
            current_man = current_partner[woman]
            if women_rankings[woman][man] < women_rankings[woman][current_man]:
                current_partner[woman] = man
                free_men.append(current_man)
            else:
                free_men.append(man)
    
    return current_partner
```

### Historical Note

The Gale-Shapley algorithm was published in 1962 and has profound real-world applications:
- Medical residency matching (NRMP)
- School choice systems
- Kidney exchange programs

Lloyd Shapley was awarded the 2012 Nobel Prize in Economics for this work on stable allocations.

### Extensions

1. **Incomplete preference lists:** Not everyone ranks everyone
2. **Unequal numbers:** Different numbers of men and women
3. **Couples:** Some participants come as couples with joint preferences
4. **Ties:** Equal preferences for multiple candidates

Each extension significantly complicates the problem, and some variants become NP-hard.