# Servicing Stations

My solution (C++, 2018) to the classic ACM contest problem "Servicing Stations" (UVa 10160).

**The problem:** N towns (up to 35) connected by roads. Place the fewest servicing stations so
every town has a station in it or in a directly connected town. In graph terms that's a
**minimum dominating set**, which is NP-hard, so brute force over 2^35 subsets is out and the
work is in pruning the search.

**The approach:**
- Graph built from the input, duplicate and self-loop edges dropped, nodes sorted by degree so
  high-coverage towns are tried first.
- Backtracking search that tracks which towns are already covered, removes nodes and edges as
  they're decided, and cuts branches that can't beat the best answer found so far.
- A random-graph generator for testing the solver beyond the sample input.

**Files:** `servicing_station` has the full problem statement with sample input and output;
`solution` is the C++ source.
