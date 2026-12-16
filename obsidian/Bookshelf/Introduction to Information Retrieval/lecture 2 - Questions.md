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

Q18. 