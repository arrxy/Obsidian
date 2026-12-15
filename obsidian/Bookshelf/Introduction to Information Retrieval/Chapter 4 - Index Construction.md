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

