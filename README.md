# Digit-sum quotient sequences

Code accompanying the paper

> B. Peet, M. Peña, I. Rivera, S. Rivera and N. Wegeleben, *On termination of digit-sum quotient sequences for varying a₀ and base b*, preprint (2026). [arXiv link]

The paper studies sequences of natural numbers with

a<sub>n</sub> = a<sub>n+1</sub> / σ<sub>b</sub>(a<sub>n+1</sub>),  a<sub>n+1</sub> ≠ a<sub>n</sub>,

where σ<sub>b</sub> is the sum of the base-b digits, and asks whether every such sequence starting at a₀ must terminate. All sequences from a₀ form a rooted tree T<sub>b</sub>(a₀): the children of m are the numbers m·r with r ≥ 2 and σ<sub>b</sub>(m·r) = r.

## Files

| File | What it does |
| --- | --- |
| `harshad_tree.sage` | Computes T<sub>b</sub>(a₀) level by level and reports its height and number of vertices (Tables 1 and 2 of the paper). |
| `monte_carlo.sage` | Tests the heuristic model: the mean number of children of a random d-digit number in the class c modulo b − 1 (Table 3). |

## Requirements

[SageMath](https://www.sagemath.org/). No other packages are needed.

## Usage

Start Sage in the folder containing the files.

### Tree search

```python
load("harshad_tree.sage")
tree(1, 10)                   # T_10(1)
tree(1, 30, max_depth=1000)   # base 30 has height 520
tree(1, 7, max_level=50000)   # an open case: stops at the limit
```

`tree(1, 10)` prints the size of each level, then:

```
T_10(1) is finite with height 440
The total number of vertices is: 15095
The largest number at the deepest level has 1434 base-10 digits
```

This agrees with OEIS [A114440](https://oeis.org/A114440), which lists the same 15,095 numbers.

`tree` also returns its result as a dictionary. The status is either:

- `"finite"`: every level after the last is empty, which proves that every sequence starting at a₀ terminates (each vertex has finitely many children, so by Kőnig's lemma there is no infinite sequence); or
- `"undecided"`: the search reached `max_depth` levels or a level with more than `max_level` vertices. This says nothing either way about whether the tree is finite.

### Monte Carlo test

```python
load("monte_carlo.sage")
monte_carlo(10, 0, 40, 20000)   # base b, class c, digits d, samples T
run_table()                     # every row of Table 3
```

Each line of output gives the predicted mean, gcd(c − 1, b − 1), and the measured mean with one standard error. The seed is fixed (seed 1) so results are reproducible; other seeds agree to within a few standard errors.

## Running time

Both programs are written for clarity rather than speed. Larger finite trees such as T<sub>10</sub>(1) and T<sub>30</sub>(1), and `run_table()` with the paper's sample sizes, can take a long time in Sage.

## Related OEIS sequences

[A-numbers once assigned]

## Citation

```bibtex
@misc{peet2026digitsum,
  author = {Peet, Benjamin and Pe{\~n}a, Melanie and Rivera, Ian and Rivera, Sean and Wegeleben, Nolan},
  title  = {On termination of digit-sum quotient sequences for varying $a_0$ and base $b$},
  year   = {2026},
  note   = {Preprint, [arXiv link]}
}
```

## License

MIT. See `LICENSE`.
