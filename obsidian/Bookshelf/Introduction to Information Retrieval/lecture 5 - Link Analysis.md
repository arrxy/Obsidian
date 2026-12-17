**A. Link-based ranking basics**
1. The slides give four ideas behind using hyperlinks for ranking. State all four. Which one do PageRank and HITS use? Name an application of Idea 4 ("linking to bad stuff reflects badly on you").
2. Compare PageRank and HITS on: query-dependent or not, when each is computed, how scores move along edges (split or not), how many scores each node gets, and whether the result is unique. Why does it matter in practice that one runs at query time?

**B. PageRank**

Use graph **G1**: 4 nodes, edges 1→2, 1→3, 2→3, 3→1, 4→1, 4→3.

3. Write the "significance" system of equations for G1 _without_ random jump, as on the slides. Why is each in-link weighted by 1/out-degree of the linking page rather than counted as 1?
4. With random jump (damping d = 0.85, start at 1/n), compute every node's PageRank after iterations 1 and 2.
5. Write the full 4×4 transition matrix A′ for G1 with the random jump. What do all its rows add up to, and why is that important?
6. Without random jump, G1 converges to (0.4, 0.2, 0.4, 0). With random jump, node 4 ends at exactly 0.0375 in every iteration. Explain both facts.
7. Name the "three views" of PageRank. Why do the slides say to "be skeptical about intuitive stories" like the random surfer, and what's the real test?
8. Graph **G2**: 6 nodes, edges 1→2, 1→3, 2→3, 2→6, 3→1, 3→4, 4→5, 5→4.  
    (a) Identify every leak and every sink.  
    (b) With random jump (d = 0.85, start 1/6), what is the total PageRank across all nodes after one iteration? Why isn't it 1?  
    (c) Without random jump, where does all the PageRank end up in the long run, and why?
9. List the three ways to handle leaks and the way to handle sinks. Can pruning a leak create a new leak? Does it in G2?
10. Prune the leak from G2 (5 nodes remain, keep their labels). With random jump (d = 0.85, start 0.2), compute every node's PageRank after iterations 1 and 2.
11. Graph **G3**: a→b, a→c, b→a, c→a.  
    (a) Start with all PageRank on a, no random jump. Show 3 steps.  
    (b) Start uniform (1/3 each), no random jump. Show 2 steps. Does it converge?  
    (c) Is G3 irreducible? Primitive? What fixes it?
12. Define _irreducible_ and _primitive_ in terms of Aᵐ, and say what each means about the graph. Why does the random jump make the matrix primitive with m = 1?
13. Define eigenvector and eigenvalue (x·M = v·x). Then use Perron's theorem and the row-sum bound to argue why PageRank with random jump has a _unique_ solution, and why that solution has eigenvalue exactly 1. Which iterative methods do the slides name for computing it?

**C. HITS**

14. Walk through how HITS builds its graph for a query: which pages go in, why the neighbors are added, and how it becomes bipartite (when is there an edge from left i to right j?).
15. Define hub and authority. Which side of the bipartite graph models which, and why is every node on both sides?
16. Graph **G4**: 1→2, 1→3, 2→3, 3→4, 4→2, 4→3. Start every hub at 0.25. Do 2 full iterations (push to authorities, push back to hubs, normalize the hub scores to sum to 1). Show authority scores and raw and normalized hub scores each time.
17. The slides ask "something from nothing?" after a HITS step. What's going on, why does HITS need normalization, and why doesn't PageRank?
18. HITS convergence: hubs converge to the principal eigenvector of which matrix, authorities of which? Compute A·Aᵀ for G4. HITS always converges, so why can the answer depend on the initial assignment, and why is that sometimes useful?

**D. Computing with large web graphs**

19. Give four applications of understanding the web graph, and the three main research directions. What questions did the early "explore the web" studies ask, and what caution comes with them?
20. Adjacency matrix vs adjacency list: define each and give the trade-off. For a web graph with 1 trillion nodes and 20 trillion edges, roughly how big is each? What extra cost does the list have if you also need in-links?
21. Graph **G5** on nodes 0–4: 0→{2,3}, 1→{0,2,4}, 2→{4}, 3→{0,1,2}, 4→{}.  
    (a) Write off[] and out[] as on the slides.  
    (b) Write the reverse (in-link) structure the same way.  
    (c) Gap-encode node 3's out-list.
22. List the five main ideas in web graph compression and say what each exploits. How is this similar to inverted index compression, and what's different? About how many bits per edge are achievable?
23. What was the DEC Connectivity Server, what queries did it answer, and what is the 4-function graph interface that "is enough for most graph algorithms"?
24. Describe Google Pregel: how the graph is distributed, supersteps, node/edge state, messaging, and the model it's based on. Name its open-source version and one alternative. How would one PageRank iteration map onto a superstep?
25. Run one iteration of the slides' pseudocode on G5 with beta = 0.85 and pr = 0.2 everywhere. (a) What is newpr[2]? (b) What is the sum of newpr[], and why isn't it 1? (c) Which array is accessed randomly, and why does that matter for I/O?
26. I/O-efficient PageRank: explain Case 1 and Case 2. In Case 2, what record is written and why does sorting it work? Why is sorting said to let us "communicate over edges" or simulate PRAM? Finally, for the SQL version: is it efficient, and can you spot a correctness problem with it (hint: think about nodes with no in-links)?