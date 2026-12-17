### **A. Index setup and alternatives**

**Q1 (3 pts)** What must an index structure let us do efficiently? Name the dominant structure, three alternatives to it, and the newer high-dimensional alternative. Which production system combines bitmaps/Bloom filters with an inverted index?

**Q2 (3 pts)** Define _inverted list_ and _index posting_. Give three posting formats for full-text indexing, say which one is widely used in production, and say where positions are usually stored.

**Q3 (4 pts)** An index has 3 terms with docIDs only: `ant: 7, 12, 40` · `bee: 3, 9, 15, 22` · `cow: 5, 61`.  
(a) Show the large integer array and the hash-table entries in (term, start, length) form.  
(b) bee's frequencies are 2, 1, 4, 1. Show the two possible layouts for bee's list, and say which one is more common in practice and why.  
(c) What extra structure maps docIDs back to URLs?

**Q4 (3 pts)** What counts as a "term" in full-text indexing, and how is that different from keyword indexing? Why are "New York City" and Chinese text problems? Give three ways to pick keywords for a keyword index.

**Q5 (4 pts)** (a) What is index expansion with other terms? Name three sources of the added terms and its main cost.  
(b) List all 3-grams of "the mouse is in the house".  
(c) What does a term-pair index for (dog, cat) store? Compare its size and list lengths with single-term lists. What's the "within distance five" variant?

**Q6 (2 pts)** How are inverted indexes used for image instance retrieval (e.g. AR)? Explain "visual words", how they're encoded, what they must be robust to, and what the index returns.

**Q7 (3 pts)** We want to know if a term appeared in the title, URL, anchor text, etc. Give four ways to store this context.

**Q8 (4 pts)** What property must a ranking function have for impact scores to work? What gets precomputed at indexing time, how is it quantized, and what does query processing do with it? Give one advantage and one drawback.

### **B. Index structures and layout**

**Q9 (3 pts)** Name the four structures an indexer builds and what each stores. Which one stores f_t and which stores |d|? Which ones should be at least partly in memory during query processing?

**Q10 (2 pts)** Describe the simple page-table layout and the more space-efficient one. What extra lookup does the efficient one allow?

**Q11 (4 pts)** Explain how a production inverted index is laid out: data blocks (size, and what caching works on), chunks/list blocks (size), what metadata is kept, and how lists that aren't a multiple of the chunk size are handled. Why must docIDs and scores **not** be interleaved?

**Q12 (4 pts)** HW-style layout with 64 postings per block, a compressed docID block followed by a compressed frequency block, and slots numbered from 0. The lexicon says "cat" occupies slots 100 through 299.  
(a) How many postings does cat have, and which blocks does its list touch?  
(b) Write cat's start and end as (block number, index in block).  
(c) Name the three metadata arrays and what each holds. How do you get the byte offset of block i? Which array goes away with fixed-size impact scores?

### **C. Disks and SSDs**

**Q13 (3 pts)** Where do disks sit in the memory hierarchy? List the three steps a hard disk takes to read data, and the two parameters used to model disk performance. A disk spins at 7200 RPM: how long is one rotation, and what's the average rotational latency? Name three real-world factors the simple model ignores.

**Q14 (3 pts)** Access time 10 ms, transfer rate 80 MB/s (use 1 MB = 1000 KB).  
(a) Time to read a 400 KB file? A 4 KB file?  
(b) Compare 1,000 random 4 KB reads with one sequential 4 MB read. What's the lesson?

**Q15 (3 pts)** Compare SSDs and HDDs on speed (transfer rate, random access time), cost, and power. Give two SSD caveats.

### **D. I/O-efficient sorting**

**Q16 (3 pts)** Name four IR/DB tasks that need I/O-efficient sorting. Describe the two phases of external merge sort.

**Q17 (4 pts)** Merge the sorted lists L1 = [2, 6, 7, 11], L2 = [3, 8, 9], L3 = [1, 4, 5, 10] with a heap. Show the heap contents and the output after each of the first 4 extract-min steps, and state the general algorithm. How many buffers does a d-way merge need?

**Q18 (6 pts)** You need to sort 6.4 GB with 100 MB of RAM on a disk with 10 ms access time and 100 MB/s transfer rate. Equal-size buffers.  
(a) How many sorted runs does phase 1 produce?  
(b) Compute the total merge-phase time (read + write, all passes) for d = 2, d = 8, d = 64.  
(c) Which d wins? Does that match the lecture's example (25.6 GB, 100 MB, 50 MB/s), where d = 16 won? Explain the tradeoff.

**Q19 (3 pts)** Give the rule of thumb for choosing d. Name two practical buffer tricks. What should you watch out for when using Unix sort? Contrast merge-based and split-based I/O-efficient sorting, and say why B+-trees use high degree.

### **E. Index building**

**Q20 (4 pts)** Documents: d1 = "the cat sat", d2 = "cat and dog", d3 = "the dog". Using the simple approach, (a) generate the (word, doc#, pos) entries, (b) sort them, (c) give the final inverted lists.

**Q21 (3 pts)** What is the DIMDS algorithm? Give three reasons it's a bad idea for large indexes. Where might a DIMDS still be OK?

**Q22 (4 pts)** Describe basic merge-sort index building (3 steps) and the improved version. When the in-RAM buffer is sorted, what two compression tricks can be applied before writing temp files?

**Q23 (3 pts)** What are term IDs and why use them? Give three ways to assign them, and say which ones need two passes (or sampling). What extra requirement does using term IDs add during parsing?

**Q24 (3 pts)** Describe the Merging Subindexes algorithm. What must the merge code handle, and what are its two advantages?

**Q25 (4 pts)** Describe the Lexicon Partitioning algorithm (Google's "barrels"). Evaluate three ways to partition the lexicon. How is it related to quicksort and to merge-sort indexing (top-down vs bottom-up)?

**Q26 (3 pts)** All the optimized methods except DIMDS perform about the same. What data movement do they share? List four design choices that affect the details, and explain why docID assignment matters. What's the recent alternative to inverted indexes for dense retrieval, and which index types are most popular?

### **F. Index maintenance**

**Q27 (6 pts)**  
(a) A new 700-word document with 250 distinct terms arrives. Why is inserting it directly into an on-disk index expensive, and what's the general fix?  
(b) Name the three update operations. Describe Logarithmic Merge (used by Lucene): when indexes merge, how queries run, roughly how many indexes exist (for a 1 GB memory index and 64 GB total index), and why merges run in the background.  
(c) How are deletions and replacements handled? A document changes one "cat" to "dog". Explain negative postings and what must happen during merges and queries. Why is a positional index harder?  
(d) Why is logarithmic merge not always the best policy?


## ANSWERS

### A. Index setup and alternatives
Q1. An index must efficiently find all documents containing a term, test whether a document contains a term, and support multi-term ranked queries. It may also store frequencies, positions, context, or impact scores. The dominant structure is the inverted index. Alternatives are Bloom filters, bitmaps, and signature files (and for positions: n-gram indexes, wavelets, nextword indexes). The newer alternative is approximate nearest-neighbor search over high-dimensional vectors. Bing's BitFunnel uses Bloom filters/bitmaps together with inverted indexes.

Q2. Inverted list and index postings. So for inverted indexes, we store each word, also known as term, and their corresponding documentIds. Either we can keep the term as it is, or we have keep termId, and keep a mapping of (termId, term). 
3 posting formats:
1. (docId, frequency)
2. (docId, impactScore)
3. (docId, freq, pos_1, pos_2, ... pos_freq)
the format (docId, impactScore) is widely used in production

Q3. `ant: 7, 12, 40` · `bee: 3, 9, 15, 22` · `cow: 5, 61`.  
a. The big array entry are (7, 12, 40, 3, 9, 15, 22, 5, 61)
Hash table entry (ant, 0, 3), (bee, 3, 4), (cow, 7, 2)
b. `bee's` frequencies `(2, 1, 4, 1)`
we can have bee: [(3, 2), (9, 1), (15, 4), (22, 1)]. 
We can have interleaved, or non-interleaved. Interleaved: 3, 2, 9, 1, 15, 4, 22, 1. Non-interleaved: 3, 9, 15, 22, 2, 1, 4, 1. The non-interleaved layout is more common, because docIDs and frequencies compress better as separate groups, and the query processor can decode or skip docIDs without decoding frequencies.
c. Document Table

Q4. In full-text indexing, a term is any string between two separators, and every term in the document is indexed. In keyword indexing, only a few important terms are indexed. Multi-word concepts like "New York City" or "roller coaster" get split into separate terms that may match far apart, so you need phrase indexing or positions. Languages like Chinese have no spaces, so you need segmentation, subword tokenization, or radicals. Keywords can come from publishers/humans, a dictionary of important terms (medical, legal), or data mining/ML that picks the most central terms. Stemming and stopword choices also affect what a term is.

Q5. A term-pair index for (dog, cat) stores the intersection: all docs containing both terms. Compared with single-term lists, there are many more lists and a much larger index, but each list is much shorter, so pair queries are fast. The proximity variant keeps only the docs where the two terms occur within, say, 5 positions of each other.

Q6. ---
Q7. Context (title, heading, bold, URL, anchor text, data-mined keyword) can be stored in four ways: (1) add a context field to each posting, (docID, freq, context); (2) encode it in the position field, e.g. positions 1–20 = URL, 21–80 = anchor text; (3) use a fielded index, where each doc is split into subdocuments such as url, title, body; (4) fold it into a precomputed impact score.

Q8. Impact scores work for simple ranking functions where score(q, d) = Σ_{t∈q} s(t, d), e.g. cosine, BM25, simple LM. s(t, d) is precomputed at indexing time, quantized to one byte (256 levels), and stored in the posting as (docID, impact). Query processing just sums the impacts of the query terms. Advantage: very fast, compact, widely used in production. Drawback: the ranking function is fixed at index time (changing it means reindexing), and quantization loses precision.

## B. Index structures and layout
Q9. 4 structures the indexer builds:
- The Inverted Index: It contains the list of docIds and frequencies
- The lexicon: It contains where each term's inverted index starts, it also contains the document frequency of the term (f_t)
- Page table: it contains the docId, URL, size, pageRank/document Quality metrics
- Document store: A **document store** to fetch pages by URL or docID.
The lexicon stores f_t. The page table stores |d|.

Q10. Simple: fixed records ordered by docID, each holding (URL, size, PageRank). Space-efficient: store URLs separately in alphabetical order, compressed, and keep only a pointer/offset to the URL in each record (or assign docIDs in URL order). This saves space and also allows looking up a docID by URL.

Q11. The index file is split into 64 KB data blocks. Caching works at the block level, and lists can cross block boundaries. Each list is split into chunks of about 128 compressed postings, stored as d, d, …, d then s, s, …, s, never interleaved: separate groups compress better and let you decode docIDs without scores. Metadata arrays hold each chunk's last docID and size, for skipping. Lists can start and end mid-chunk, and the lexicon records where. Positions are kept separately.

Q12. a. `cat` has postings 299 - 100 + 1 = 200. start slot is in `[100/64]` = block 1. end slot is in `[299/64]`block 4. 
b. 100 = 64.1 + 36; 299 = 64.4 + 43
(1, 36), (4, 43)
c. Three metadata arrays are `lastdocid[i]`: this contains last doc id in compressed $i^{th}$ block 
`docidsize[i]`: the size in bytes of block i's compressed docID part. `**freqsize[i]**`: the size in bytes of block i's compressed frequency part.
## C. Disks and SSDs
Q13. CPU → cache → RAM (volatile) → disk/SSD → tape (non-volatile). To read, the disk seeks (moves the arm to the track), waits for rotation, then transfers. It's modeled by access time (~10 ms = seek + rotation) and transfer rate (~50–120 MB/s). At 7200 RPM = 120 RPS, one rotation is 8.33 ms, so the average rotational latency is ≈ 4.2 ms. The model ignores non-constant arm speed, cheap moves to neighboring tracks, read-ahead buffering, bus contention, elevator scheduling, fragmentation, and directory lookups.

Q14. (400 KB) 10 ms + 5ms = 15 ms, 4 KB = 10 ms + 0.05 ms = 10.05ms.
1000 random 4 KB = 1000 * 10.05 ms = 10050 ms = 10.050 s. 4 MB seq = 10 ms + 50 ms = 60 ms. We should avoid random reads.

Q15. 

## D. I/O-efficient sorting

Q16. 4 tasks that use IO efficient sorting:
	1. Inverted index creation
	2. B-tree index construction
	3. sort based join
	4. group by queries

2 phases of external sort merge:
	1. Phase 1: Repeat - read 100 mb or any data that fits in main memory, sort in memory, flush to disk
	2. Phase 2: Merge all the blocks created in phase 1

Q17. L1 = [2, 6, 7, 11], L2 = [3, 8, 9], L3 = [1, 4, 5, 10]
Heap (1,2,3) -> 1
	  (2,3,4) -> 2
	  (3,4,6) -> 3
	  (4,6,8) -> 4
	  (5,6,8) -> 5
	  (6,8,10) -> 6
	  (7,8,10) -> 7
	  (8, 10, 11) -> 8
	  (9, 10, 11) -> 9
	  (10, 11) -> 10
	  (11) -> 11
	d + 1 buffers
	We take the min from heap, and increment the pointer of the array

Q18. Phase 1 produces 6400/100 = 64 sorted runs.
Total merge-phase time d = 2
passes required = $log_2(64) = 6$ 
Size of each buffer = 100/ (d + 1) = 100/3 = 33.33 MB
Time to read or write 1 buffer = 10 ms + 33.33 / 100 = 10 + 333.33 ms = 343.33 ms
Number of buffer loads = 6400/33.33 = 193
Time read + write = 193 x 343.33 ms x 2 = 132 s per pass
6 × 131.8 = **≈ 791 s ≈ 13.2 min**.

For d = 4
Phase 1 produces 6400/100 = 64 sorted runs
total passes = $log_464$ = 3
size of each buffer = 100/5 = 20 MB
Time to read or write 1 buffer = 10 + 20/100 * 1000 = 210 ms
number of buffer loads = 6400/20 = 320
Time read + write = 320 x 210 x 2 ms = 134 s
3 x 134 s = 6.7 min

For d = 8
Phase 1 produces 6400/100 = 64 sorted runs
total passes = $log_864$ = 2
size of each buffer = 100/9 = 11.11 MB
time to read 1 buffer = 10 + 11.11/100 * 1000 = 121.1 ms
number of buffer loads = 6400/11.11 = 577
time read + write = 577 * 121 ms * 2 = 140 s
total = 140 x 2 = 4.6 mins

Q19. Choose d not too small (fewer passes) and not too large (bigger buffers, so seeks don't dominate), which typically means 1–2 merge passes. Make the output buffer larger than the input buffers (e.g. 16 × 5 MB inputs, 20 MB output), and use double buffering to overlap I/O with CPU. Unix sort uses this same algorithm and writes temp files to /var/tmp by default, so make sure that directory has enough space (or change it) and set the available memory. Mergesort is bottom-up (sort runs, then d-way merge). Quicksort/postal sort is top-down (d-way split until the pieces fit in memory). Both are d-way rather than binary and have similar cost. B+-trees use high degree because each node fills a disk block, which makes the tree shallow, so a lookup needs only a few disk accesses.

## E. Index Building

Q20. d1 = "the cat sat", d2 = "cat and dog", d3 = "the dog"

Q21. DIMDS inserts each parsed posting into a dynamic in-memory structure (hash table with a linked list per term, or a search tree) and writes the index to disk at the end. It's bad because once the data exceeds RAM, swapping causes many small random I/Os. Even in RAM it's slower than bulk sort-based building (cache misses), and pointer overhead wastes memory. It's OK only when the data fits in RAM, e.g. for the lexicon or small subindexes. 

Q22. Merge Sort Index building: 
1. Parse the documents, generate postings, write postings
2. I/O efficient sort
3. Scan sorted file, convert into compressed index

Improved version:
1. Parse documents, generate postings, and write postings out to a large buffer in RAM. Whenever buffer full, sort and write into temp file
2. Use I/O-efficient merging to merge temp files. During final merge, pipe output buffer into next step. 
3. Scan sorted file, convert into compressed index

2 compression tricks:
1. **Combine duplicates.** When sorting the buffer, postings with the **same term and docID are merged by adding their frequencies**. So you can generate plain (term, docID) per occurrence, and the sort turns them into (term, docID, freq).
2. **Drop repeated terms.** After sorting, all postings for a term are adjacent, so write the term **once with a count**, then just (docID, freq) pairs. E.g. 4 dog postings → write `dog, 4` followed by four (docID, freq) posts. The merge code must then handle this format.  

Q23. Term IDs are integers that replace ASCII terms in the intermediate postings. They're smaller, fixed-size (32-bit), and faster to sort and write. They can be assigned in order of first appearance (one pass), by frequency, or alphabetically. The last two need two passes or sampling. The lexicon holds the term → ID mapping and must be kept in memory during parsing. Term IDs don't appear in the final index.

Q24. Split the collection into subsets whose index fits in memory. Build a full inverted index for each subset in RAM (e.g. hash table plus linked lists) and write it out. Then merge all the subindexes into one, which requires merging inverted lists, the lexicon, and the page table (an extension of d-way merge). Advantages: temp data stays compressed during building, and the index-merge code is reusable for index updates.

Q25. Partition the lexicon into p barrels holding roughly equal numbers of postings. While parsing, send each posting to its barrel's output buffer and append the buffer to that barrel's temp file when full. Then sort each barrel (recursing if it doesn't fit in RAM). Partitioning by first letter is very uneven. Hashing is easy and balanced but scatters related terms and loses alphabetical order. Alphabetic ranges are balanced and ordered but need sampling first. This is an I/O-efficient quicksort, a top-down multi-way split, as opposed to bottom-up merge-sort indexing, with about the same complexity.

Q26. All the optimized methods read the input once, write and re-read intermediate postings, and write the final index, using scans, merges, splits, and sorts. Design choices: binary vs ASCII intermediates, compressed or not, terms vs term IDs, whether lists must be alphabetical, and whether the lexicon and URL table fit in memory. DocID assignment (crawl order, by URL, by quality) strongly affects size and speed: clustering similar docs gives small gaps and better compression, and quality ordering helps early termination. Dense retrieval instead embeds queries and docs as transformer vectors and uses ANN search, most often with graph-based indexes (HNSW, DiskANN/Vamana).

## F. Index maintainance

Q27. a. A 700 word document with 250 unique words arrive. If we insert it directly, we will have a lot of random reads and random writes, and data shuffling. The general fix is to keep a small additional dynamic index in memory. When memory is full we flush it to disk. And every search goes to all the available indexes. In the background whenever 2 indexes of the same size are there we merge it in a background process. 

b. The 3 update operations are (UPDATE, CREATE, DELETE). 
Logarithmic merge goes as follows, we keep indexes on disk, and another small dynamic index in memory. Whenever the in memory index is full, we flush it to disk. Now on the disk, whenever we have 2 indexes of the same size we merge. Let's understand using an example. 
Suppose on disk size is 8 and mem size is 2, next when 2 is full, now on disk are (2, 8), again full, on disk (2,2,8) => (4, 8) => (2,4,8) => (2,2,4,8) => (4,4,8) => (8,8) => 16.
$log_2(64/1)$ 6 indexes. It merges in the background so that search queries are not affected. 

c. Deletion, we do not touch the list. We create a blacklist of deleted items. Put the docID on a **blacklist of deleted docs**. That's one cheap write. **During query processing:** ignore any result whose docID is on the blacklist. **During merging:** drop the postings of blacklisted docs. The garbage gets cleaned up lazily, for free, when indexes merge anyway.
**Replacement, the simple way:** **delete the old version** (blacklist it) and **insert the new version with a new, higher docID**, like any new doc.

d. **Replacement, the smart way: negative postings.** Say doc 42 had one "cat" changed to "dog", in a non-positional (docID, freq) index:
- Add a posting **(42, −1) to "cat"** and **(42, +1) to "dog"**, in the in-memory index.
- **The document keeps its old docID (42).**
- **During merges:** combine the positive and negative postings for the same term and docID. E.g. cat had (42, 3) on disk plus (42, −1) in the new index → merged result (42, 2). If a frequency reaches 0, drop the posting.
- **During query processing:** the postings for doc 42 may be split across several indexes, so the query processor must **also add them up** before scoring.
- Alternative: write new posts for cat and dog with the **correct new frequencies**, letting the newer one override the older one.
Logarithmic merge isn't always best because the right merge policy depends on how often each term is inserted versus queried. Hot query terms should have their lists merged eagerly, because queries otherwise read many fragments. Frequently updated but rarely queried terms are better merged lazily. The best strategy uses different policies for different terms. Also, the other data (PageRank, spam scores, clicks) needs updating too.