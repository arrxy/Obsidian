## **A. Setup, parsing and Boolean filters**
1. List the four steps a query goes through in a search engine. Why is "the query executed" often not the same as "the query submitted"? Give two concrete rewriting examples from the slides.
2. A Simple Ranking Function (SRF) has a specific structure. What is it, and which two ranking functions are examples? Why does this structure matter for efficient top-k processing?
3. Turn the query "cheap flights paris" into an OR-of-ANDs Boolean filter that requires any two of the three terms. Why would an engine use this instead of a pure AND or a pure OR?

## **B. TAAT, DAAT and SAAT**  
4. Define TAAT, DAAT and SAAT. For each, say how the inverted lists must be sorted.  
5. Describe conjunctive (AND) TAAT using a hash table. Why process lists from shortest to longest?  
6. What changes for disjunctive (OR) TAAT with a hash table? What is "limiting the number of accumulators", and what is its downside?  
7. A collection has 50 million documents and you use a dense accumulator array with 2 bytes per entry. How big is the array? Name the three phases of dense-array TAAT. Why does a dense array suit OR well but AND poorly?  
8. Name the four list-access primitives and what each does (exact semantics of nextGEQ, including the "not found" case).  
9. **Trace:** conjunctive DAAT over  
	A: 3, 8, 15, 22, 40  
	B: 8, 10, 22, 35, 40  
	C: 1, 8, 9, 22, 41  
	List the nextGEQ calls in order and the docIDs that get scored.  
10. Give three advantages and one disadvantage of DAAT compared to TAAT.  
11. How must the DAAT code change for disjunctive queries, and why is that much slower than intersection?

## **C. MaxScore (early termination)**  
12. Term max scores: a = 1.2, b = 2.0, c = 2.9, d = 4.1. (i) With the current top-k threshold at 3.5, which lists are non-essential? (ii) The threshold rises to 6.5. Which now? (iii) At what threshold can the query stop completely? (iv) A doc found in d with a d-score of 3.0: what is its upper bound, and do you need to look it up in the other lists?  
13. Is MaxScore safe or unsafe? Justify. Why do the essential lists tend to be the short ones, and why does that help?

## **D. Compression, chunking, forward seeks**  
14. Delta-encode these postings (docID, freq, positions): (5,2,3,17) (19,1,40) (23,3,2,8,30). Why take gaps before encoding?  
15. Var-byte, using the slide's first scheme (high-order byte first, top bit 1 on all but the last byte): encode 300. Then the docID list 12, 140, 16540, 16600: give the gaps and total bytes.  
16. Using the "simpler" low-bits-first scheme from the pseudocode, decode the bytes 10010110 00000011. Show your steps.  
17. Why do real systems compress in chunks? What auxiliary arrays are needed, and what's the trade-off between fixed-byte-size and fixed-posting-count chunks? Why store docIDs and frequencies separately inside a chunk?  
18. Compare nextGEQ implemented one-by-one, block-by-block, forward binary search and galloping. You're at block 10 of 1000 and the target is in block 75: roughly how many last[] probes does each of block-by-block, binary search and galloping take? Give the big-O cost of binary search and galloping, and say what n and s are.

## **E. Caching**  
19. Why cache inverted lists in fixed-size blocks (e.g. 64KB) rather than whole lists? What goes at the start of each cache block, and why prefetch?  
20. Explain the Excite caching result (16% of the index cached gives what hit rate?). What is MIN and why isn't it used? What is result caching, and what two things make it hard?
## **F. Complex ranking and cascades**  
21. Why not just compute a complex ranking function on every doc in the intersection? Describe a cascade with numbers, and the goal of Wang/Lin/Metzler's optimized cascades.  
22. Cross-encoder vs bi-encoder: what goes through the network, where each is used in the pipeline, and why.

## **G. Distributed search**  
23. What is index tiering? Name its two technical sub-problems, why they are ML problems, and how training data is obtained. What complication comes from replicating tier 1 in local markets?  
24. Local vs global index partitioning: define each, give the alternate names, and say which modern engines use and why. Then explain shards vs machines, and what happens when a machine fails.  
25. Selective search: how does it differ from standard sharding, what are its two sub-problems, and how does it contrast with tiering?

## **H. Dense retrieval and snippets**  

26. Explain ANN for dense retrieval: why approximate instead of exact, typical dimensionality, and the LSH vs graph-based history. Define navigability, and describe how HNSW is structured and searched. Why does using similarity (dot product) instead of distance matter?  
27. Query-independent vs query-dependent snippets: define each, when each fits, and how query-dependent snippets are generated. What changes if an LLM generates the snippet?

# Answers

## A. Setup, parsing, Boolean filters
Q1. The 4 steps for a query:
	1. Query is parsed and analyzed
	2. Query is rewritten, to give better results
	3. Candidate generation and reranking (cascading)
	4. Snippet generation, AD placement
The query that gets submitted almost never gets executed, because the engine rewrites it based on the analysis. Example you search something like Adrian Myers, actually it might get rewritten to Adrian \4 Myers, near me, your geolocation or geo.hash gets embedded, you search for a product, Ad placement, location, price range gets embedded. 

Q2. An SRF scores a document as the sum of independent term-wise impact scores, score(d, q) = Σ impact(t, d). Examples are BM25, cosine, and some language models. Together with a Boolean filter (AND, OR, or OR-of-ANDs), this defines top-k processing: return the k highest-scoring docs that pass the filter. Additivity is what makes it efficient. Impacts can be precomputed into the postings, scores can be accumulated list by list (TAAT) or doc by doc (DAAT), and per-term max scores give upper bounds that make early termination like MaxScore and WAND possible.

Q3. (cheap AND flights) OR (cheap AND paris) OR (flights AND paris). Pure AND drops relevant pages that miss one term (low recall), and pure OR admits every page with any term, giving huge, slow, low-precision candidate sets. OR-of-ANDs keeps good recall while each AND part is a cheap intersection, so the candidate set stays small and relevant.

## B. TAAT, DAAT, SAAT

Q4. 
- **TAAT:** process one list completely (shortest first), adding each posting's impact into accumulators (hash table or dense array), then pick the top k. Lists are docID-sorted.
- **DAAT:** traverse all lists in parallel in increasing docID order, fully scoring one doc before moving on, using nextGEQ to skip and a top-k heap. Requires docID-sorted lists.
- **SAAT:** lists sorted by impact, descending. Postings from all query lists are processed in decreasing impact order, so high contributions come first and processing can stop early. Lists are no longer in docID order.

Q5. Suppose we have a list of terms `dog`, `cat`, `armadillo` . 
dog - 1, 3, 5
cat - 3, 5, 10, 14
armadillo - 5, 15, 20, 25, 40

We first process dog, as we are going term at a time. Our hash table now has (1, 3, 5). Next we go to cat. We find only 3, 5 common, so we add their impact scores and drop the 1. Now hash table looks like (3, 5). Now armadillo, only 5 is common, we keep 5 in the hash table, add it's impact score and drop other. We process list from shortest, because in AND Query the size of the list can never get past the size of the shortest posting. 

Q6. In OR-TAAT, a posting whose docID isn't in the table creates a new entry, so the table grows to the union of all query lists. For common terms that's very large and falls out of cache, which makes lookups slow. Limiting accumulators caps the table (a cap much larger than k) and periodically evicts entries with the lowest partial scores. It's faster but unsafe: an evicted doc loses its accumulated score, so a doc that would have reached the true top k through later lists can be missed or ranked too low.

Q7. The size of the array is 50 million * 2 bytes = 100 MB. The three phases of dense array TAAT. 
We init the array with everything 0, each index correspond to the docId. We iterate term wise, adding array[docId] += impactScore. This addition is cheap. In the last we push all non zero elements to a heap. 
It suits OR because many docs are touched and each posting is a constant-time add with no table growth or cache-missing hash inserts. It's poor for AND because zeroing and scanning cost the whole collection even when the intersection is tiny, and the sums alone don't show which docs contain all terms.

Q8.
```python
daatAnd(termsIds):
	for i, term in iterate(terms):
		lp[i] = openList(term)
	did = 0
	while did < maxDocId:
		did = nextGEQ(lp[0], did)
		if did > MAXDID: 
			break
		i = 1
		while i < numTerms:
			d = did
			d = nextGEQ(lp[i],did)
			if d != did:
				break
			i++
		if d > did:
			did = d
		else:
			score = 0
			for i in range(numTerms):
				score += getImpactScore(lp[i])
			# Add to Heap 
			did++
	for i, term in iterate(terms):
		lp[i] = closeList(term)
```
List access primitives are: 
1. openList(term) -> opens list, closeList(lp) -> closes list, nextGEQ(lp, did) -> gets next docId, getImpactScore(lp) -> gets the impact score
Q9. 
	A: 3, 8, 15, 22, 40  
	B: 8, 10, 22, 35, 40  
	C: 1, 8, 9, 22, 41  
nextGEQ(A, 0), nextGEQ(B, 3), nextGEQ(A, 8), nextGEQ(B, 8), nextGEQ(C, 8), nextGEQ(A, 9), nextGEQ(B, 15), nextGEQ(A, 22), nextGEQ(B, 22), nextGEQ(C, 22), nextGEQ(A, 23), nextGEQ(B, 40), nextGEQ(C, 40), nextGEQ(A, 41)
getScores would be called for 8, 22

Q10.
3 advantages of DAAT:
	1. Forward skipping with nextGEQ, simple to implement
	2. Doesn't require any accumulator space
	3. Fast for AND queries
1 Disadvantage:
	Slow for OR queries

Q11. 
```python
did = min(cur[i] for all i)
while did <= MAXDID:
    score = 0
    for i in lists:
        if cur[i] == did:
            score += getScore(lp[i])
            cur[i] = nextGEQ(lp[i], did + 1)
    heap.push_if_better(did, score)
    did = min(cur[i] for all i)
```

## C. MaxScore

Q12. 
a: 1.2,  |  1.2
b: 2.0, |  3.2
c: 2.9, |  6.1
d: 4.1  |  10.2
With top k threshold at 3.5, a, b are non essential. With 6.5, a, b, c are non essential. At threshold 10.3, the query can be stopped. The doc with d-score of 3.0 has an upper bound of 
3 + 6.1 = 9.1

Q13.
Safe. Docs found only in non-essential lists have score ≤ Σ NE maxes < θ, and essential-list candidates are pruned only when a valid upper bound ≤ θ. Since θ never decreases, nothing that belongs in the true top k is skipped. Essential lists are usually short because high max impact comes from rare, high-IDF terms. So MaxScore turns an OR over long lists into a merge over a few short lists, plus cheap skipping lookups into the long ones.

## D. Compression, chunking, forward seeks

Q14. 
(docID, freq, positions): (5,2,3,17) (19,1,40) (23,3,2,8,30)
delta-encodings 
(5,2,3,14), (14,1,40), (4,3,2,6,22)
To store delta, we need less bytes

Q15.
to encode 300.
1| 0000010 0| 0101100
docIds: 12, 140, 16540, 16600
delta:    12, 128, 16400, 60 => (1, 2, 3, 1) => 7 bytes

Q16.
2048 + 512 + 256 + 3 = 2819

Q17.
Lists are compressed in independently decodable chunks so nextGEQ can jump over whole chunks without decompressing them. Gap encoding would otherwise force decoding from the list start. This needs auxiliary tables last[] (last docID per chunk) and size[] (bytes per chunk, to find where each chunk starts). Fixed posting count per chunk (e.g. 128) is simpler to implement and decode, but chunks vary in bytes. Fixed byte size (e.g. 256 B) aligns with cache lines and pages, but the posting count varies and that's harder to handle. Within a chunk, docIDs are stored separately from freqs or impacts so the freqs are decompressed only when a doc is actually scored.

Q18.

one-by-one
```cpp
int nextGEQ(lp, k) {
	while (lp && lp->did < k) {
		lp->did = decodeNext(lp);
	}
	return lp->did;
}
```

block-by-block
```cpp
int nextGEQ(lp, k) {
	while (last[lp->block] < k) {
		lp->block++;
	}
	uncompress(lp->block, temp);
	while (temp[lp->ind] < k) {
		lp->ind++;
	}
	return temp[lp->ind];
}
```

forward bs
```cpp
int findBlockBS(lp, k) {
	int lo = lp->block, hi = lp->nblock - 1;
	if (last[hi] < k) {
		return END;
	}
	int ans = -1;
	while (lo <= hi) {
		int mid = (lo + hi) >> 1;
		if (last[mid] >= k) {
			ans = mid;
			hi = mid - 1;
		} else {
			lo = mid + 1;
		}
	}
	return ans;
}
```

galloping
```cpp
int findBlockByGallop(lp, k) {
	int b = lp->block;
	if (last[b] >= k) return b;
	int step = 1, last = b;
	while (b + step < lp->nblock && last[b + step] < k) {
		prev = b + step;
		step = step * 2;
	}
	int hi = min(b + step, lp->nblocks - 1);
	if (last[hi] < k) return END;
	// findBS
}
```

## E. Caching
 Q19.
 Cache inverted list in fixed size blocks:
	 1. Different size: One list can be of 50 Bytes, and another 2 GB. Caching one giant list will evict other small important lists.
	 2. Not all the list is required, in case or early termination, some lists may be no longer needed. 
	 3. Many tiny lists packed into one 64 KB block come in with a single disk read.
At the start o the cache block, we keep lastId and size of the block. 

Lists are cached in fixed-size blocks (e.g. 64 KB) rather than as whole lists because list sizes vary enormously. Uniform units make replacement and memory management simple, avoid one huge list evicting many others, pack many short lists into one block, and cache only the parts of long lists that are actually used. Each block starts with the last[] and size[] arrays for its compressed chunks, so it's self-contained and nextGEQ can skip chunks inside it right away. The next blocks (up to about 2 MB) are prefetched because seeks dominate disk cost, and nextGEQ rarely skips a whole 64 KB block, so the following blocks will almost certainly be needed. Reading them in one sequential transfer amortizes the seek.

Q20.
On a 1.8M-query Excite trace, caching just 16% of the inverted index gives about an 88% hit rate (12% miss) with the MQ policy, because query terms are highly skewed. LRU does worse than frequency-aware policies. MIN evicts the item needed furthest in the future and is optimal, but it requires knowing future queries, so it's infeasible and used only as an offline benchmark. Result caching stores the results (top-k docIDs or the whole SERP) of recent queries to answer repeats without processing. Personalization and localization make it hard, because the same query string can need different results for different users or places.

## F. Complex ranking and Cascades

Q21. 
CRFs are very expensive. If you need top - k results and you use all the documents, CRF scans all documents for similarity, which is not feasible at the scale. To do this we use cascading, retrieve top 2000 using BM25, then use bi encoder for top 100, then use cross encoder to rerank.

Q22.
Cross encoder is basically BERT. We use the query and document, separated by a [sep] token, then we pass it through our neural network, and in the end we have the [cls] token, which is used to find the relevance of the query, doc pair. 
Bi-encoder, we pass the documents and query separately through BERT, and we take the dot product of the cls token from both. 

## G. Distributed search

Q23.
The internet consists of trillions of web pages. But a majority chunk of the are not the good ones. So Search Engines companies have tiers. An elite/good tier is tier 1 which contains about 20% of the pages, and the other 80% of the pages in the tier below. 
Whenever a SE is queried, the query goes to the tier 1 index, if the results are not sufficient it then goes to tier 2, then tier 3. Approximately 80% of the queries are server just from the smaller tier 1 index. 

Index tiering partitions documents by quality or importance into tiers with separate indexes, e.g. the top ~20% "good" pages and the remaining ~80%. All queries run on tier 1, and only queries without enough good results (~20%) fall through to lower tiers, saving most of the cost. Two subproblems: (1) deciding which pages go into which tier, and (2) deciding when to fall through, either before execution (from the query) or after (from tier-1 results). Both are ML problems, trained on data from queries that always fall through, which shows which pages and queries needed lower tiers. If tier 1 is replicated in local markets, each market should hold a different set of pages, so assignment has to be done per market.

Q24. 
Horizontal Partition: Each node holds a subset of documents. So a query goes out to all the nodes and the results are merged.
Vertical Partition: Each node gets assigned specific terms and they hold the list of all. SO a query goes to a fewer nodes.
Modern search engine uses Horizontal partitioning because Vertical Partitioning is not scalable. In these cases just a majority of nodes gets hammered time and again. 
Nowadays we have shards, where each shard is responsible for a few set of documents and the nodes in shards are replicated so data is not lost in case of node failure. 

Q25.
Standard sharding is creating shards based on hash functions where documents are assigned randomly. So every query needs to go to all the shards. 
Selective search is we create shards based on topics, so a query needs to hit fewer nodes. 

Problems:
1. Who decided the topics
2. Who decides which shards the query should hit

Both share the same shape: partition the docs smartly so most queries search only part of the index. Each has **two sub-problems**: which docs go where, and where a query goes.
In contrast in tiering, a query goes to all the nodes in tier 1. which is not the case here.

## H. Dense retrieval and snippets

Q26.
For dense retrievals, we store vector embeddings with 500-2000 dimensions, in our vector store. We need to use ANN, because just NN algorithms k-d tree do not scale well after 7-10 dimensions and are same as brute force, where we end up measuring every vector distance to one another. 
LSH is locality Sensitive Hashing, where highly correlated vectors have a high probability of colliding and fall in the same bucket. 
Another approach is graph based search. Where each vector embedding is considered to be a node in the graph, and vectors close to each other are correlated. We use beam search to search the graph where in beach move we greedily move towards the neighbour which is closest to the query. It doesn't give any gurantees but beats benchmarks. One of the algorithms is HNSW, which is inspired by skip lists. Layer 0 has all the nodes, layer 1 hase 50%, layer 2 has 25%, layer 3 has 12.5 %, and so on. SO the upper layers are used for locality searching, and when it cannot get any closer it goes to the below layers, here it gets refined. 
Graph algorithms are based on distances, where lower is better, but dot product is the opposite where larger is better. 

Q27
Query-independent snippets are page summaries, precomputed offline and suited to navigational or homepage-type results. Query-dependent snippets are text around the query terms, computed at query time from the fetched page. They explain relevance, help the user decide to click, or answer directly, and most engines use them. Generate candidate substrings containing query terms, score them, and pick a few of reasonable length to maximize snippet quality (an optimization or ML problem). An LLM can generate the snippet instead, but then it likely isn't text from the page, so it may be unfaithful or hallucinated and is costlier