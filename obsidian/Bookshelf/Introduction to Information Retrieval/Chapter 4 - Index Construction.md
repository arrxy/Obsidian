### Hardware Basics
Some common terminologies/concepts
- ***Caching***: Accessing data in main memory is faster than reading it from disk. Caching keeps frequently used disk data in main memory so it can be accessed faster.
- ***Seek Time***: Seek time is the time it takes the disk head to reach the data, typically about 5 ms, during which no data is transferred. Storing related data contiguously reduces seeks. In this example, reading 10 MB takes 0.2 s in one chunk versus up to 0.7 s across 100 scattered chunks.
- ***Transfer Time***: The transfer per byte is the rate of transfer from disk to memory when the head is in the right position.
- Operating systems generally read and write entire blocks. Thus, reading a single byte from disk can take as much time as reading the entire block. Block sizes of 8, 16, 32, and 64 kilobytes (KB) are common. We call the part of main memory where a block being read or written is stored a buffer.
- The system bus transfers data from disk to memory, leaving the processor free to work during disk I/O. With efficient decompression, reading and decompressing a smaller file can be faster than reading it uncompressed.
- Servers used in IR systems typically have several gigabytes (GB) of main memory, sometimes tens of GB. Available disk space is several orders of magnitude larger.
### Blocked  sort-based indexing
Instead of terms, we use *termId* (a unique serial number). We build the mapping of (term, termId) on the go. The (termId, docId) can require several GB of storage for large data files. So the sorting cannot be done in memory. We need to use an _external sorting algorithm_ can can sort in in the disk. 
Main requirement of this kind of algorithm is random disk seeks. One solution is the blocked sort-based indexing algorithm or ***BSBI***. 

```python
BSBIndexConstruction():
	n = 0
	while(all documents have not been processed):
		block = parseNextBlock()
		BSBI-Invert(block)
		WRITEBLOCKTODISK(block, f_n)
	MERGEBLOCKS(f_1, . . . , f_n_; f_merged)
```

1. **Parse the documents into pairs:** If term 7 appears in document 5, the parser produces `(7, 5)`. It collects pairs until the block reaches a fixed size chosen to fit comfortably in RAM.
2. **Invert the block:** Sort the pairs so entries for the same term are next to each other, then group their document IDs. For example, `(7, 5), (2, 4), (7, 1)` becomes `2 → [4]` and `7 → [1, 5]`. Each document ID in a list is a _posting_, and the whole list is a _postings list_.
3. **Save the block to disk:** Each saved block is an inverted index for part of the collection. In the Reuters-RCV1 example, processing up to 10 million pairs per block produces ten separate block indexes.

The merge combines the separate block indexes into one index, one term at a time. Each block is already sorted by term ID, so the algorithm only needs to compare the next unread term from each block.
1. Open all block files and load a small portion of each into a **read buffer**.
2. Use a **priority queue** to find the smallest term ID among the blocks’ next unread entries.
3. Combine the postings lists for that term. If one block has `7 → [d1, d3]` and another has `7 → [d2, d5]`, the merged entry is `7 → [d1, d2, d3, d5]`.
4. Put the merged entry in the **write buffer** and advance the blocks that contributed to it. Refill read buffers as needed and flush the write buffer to disk when it fills.
### Single-pass In-memory indexing
*Blocked sort-based indexing* has excellent scaling properties, but it needs a data structure for mapping terms to termIDs. For very large collections, this data structure does not fit into memory. 

```python
def spimi_invert(token_stream, has_free_memory):
    dictionary = {}
    while has_free_memory():
        try:
            token = next(token_stream)
        except StopIteration:
            break

        term = token[0]
        doc_id = token[1]
        postings_list = dictionary.setdefault(term, [])
        postings_list.append(doc_id)

    if not dictionary:
        return None

    output_file = newFile()
    sorted_terms = sorted(dictionary)
    WRITEBLOCKTODISK(sorted_terms, dictionary, output_file)
    return output_file
```

### Distributed Indexing
**Distributed indexing** spreads the construction work across multiple machines. The finished index can then be split across machines in two ways. 

With ***term partitioning***, all postings for apple go to the machine responsible for apple. During construction, each worker can process a subset of documents, build partial postings lists, and send those lists to the machines responsible for the terms. The apple machine then merges the partial lists into apple → [1, 2]. This is the same kind of per-term merge you saw with SPIMI blocks, with partial lists coming from multiple workers.
With ***document partitioning***, each machine holds an inverted index for its own subset of documents. A search for apple goes to both machines, and their results are combined. In this layout, each machine can use SPIMI to build its own index, including writing and merging its own local blocks.
_MapReduce_ gives the cluster a way to **split index construction into tasks that can run in parallel and be retried independently**. The master node assigns and tracks those tasks. Worker nodes do the indexing work.

A split is a chunk of the input collection, such as a batch of web pages. In this MapReduce example, processing one split is one map task. The master assigns splits to available workers as the job runs. A **split** is input that a mapper reads. A **SPIMI block** is a partial index that an indexer writes. The split determines what work a mapper gets, while the later shuffle determines which reducer gets each term’s postings.
In this version of distributed indexing, the mapper emits **`(termID, docID)`**. The term ID is the **key** MapReduce uses to group occurrences of the same term. The document ID is the **value** that goes into the postings list.

Each parser reads **its own input split** and writes **one segment file for each term partition**. Then each reducer gathers the segment files **for its partition** from all the parsers.
For example, suppose parser 1 emits `(apple, 1)` and `(grape, 1)`, while parser 2 emits `(apple, 2)` and `(zebra, 2)`. Using the textbook’s first-letter partitions, the files look like this:

| Parser   | a–f segment  | g–p segment  | q–z segment  |
| -------- | ------------ | ------------ | ------------ |
| Parser 1 | `(apple, 1)` | `(grape, 1)` | Empty        |
| Parser 2 | `(apple, 2)` | Empty        | `(zebra, 2)` |

The table shows the handoff. **Each parser writes one row. Each reducer reads one column.** The `a–f` reducer reads both `a–f` segments, groups the two `apple` pairs, and writes the postings list `apple → [1, 2]`. If the pairs use term IDs, the same idea applies through a shared rule that maps each ID to a partition.
That’s why the figure shows three `a–f` segment files. There is **one `a–f` partition**, with **one segment contributed by each of the three parsers**. As with SPIMI’s block merge, partial data for a term comes together in the final index. Here, partitioning lets different reducers merge different sets of terms in parallel.
An **inverter** is a reducer. It takes all the segment files for **one term partition** and turns them into finished postings lists.
Suppose the `a–f` inverter reads these entries from three parsers:

| Segment file | Pairs                       |
| ------------ | --------------------------- |
| Parser 1     | `(apple, 7)`, `(apple, 7)`  |
| Parser 2     | `(apple, 2)`, `(banana, 2)` |
| Parser 3     | `(apple, 5)`                |

The inverter groups the entries by term, then sorts the document IDs within each group. If the index stores only document IDs, the result for `apple` is **`apple → [2, 5, 7]`**. If it stores term frequencies, as Figure 4.6 does, the result is **`apple → [(2, 1), (5, 1), (7, 2)]`**. Each pair is `(docID, frequency)`, so `(7, 2)` means `apple` occurs twice in document 7.

Every other inverter does the same work for its own partition. Since all occurrences of a term go to the same partition, **each inverter writes complete postings lists for its terms**. Together, those outputs form the distributed inverted index. This reduce step is where the merge happens.
**Parser and inverter are task roles.** The master can assign a machine to parse a document split, then later assign that same machine to invert a term partition. If an inverter fails or runs too slowly, the master can assign its partition to another worker.