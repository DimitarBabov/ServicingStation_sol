# Servicing Stations

My solution (C++, 2018) to the classic ACM contest problem "Servicing Stations" (UVa 10160).

**The problem:** N towns (up to 35) connected by roads. Place the fewest servicing stations so
every town has a station in it or in a directly connected town. In graph terms that's a
**minimum dominating set**, which is NP-hard, so brute force over 2^35 subsets is out and the
work is in pruning the search.

**The approach:**
- Build the graph from the input, dropping duplicate and self-loop edges.
- Split it into connected components and solve each one separately; the answer is the sum.
- Reduce the easy cases first: an isolated town needs its own station, and a town with one road
  is covered best by a station at its neighbor. Tiny components are answered directly.
- A greedy pass (high-degree towns first) gives an upper bound. Brute force then checks whether
  fewer stations can still cover everything, counting down from that bound.
- A random-graph generator for testing the solver beyond the sample input.

**Files:** `servicing_station` has the full problem statement with sample input and output;
`solution` is the C++ source.
