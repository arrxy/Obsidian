### INCIDENCE MATRIX
binary term-document _incidence matrix_

| Term      | Antony and Cleopatra | Julius Caesar | The Tempest | Hamlet | Othello | Macbeth | …   |
| --------- | :------------------: | :-----------: | :---------: | :----: | :-----: | :-----: | --- |
| Antony    |          1           |       1       |      0      |   0    |    0    |    1    |     |
| Brutus    |          1           |       1       |      0      |   1    |    0    |    0    |     |
| Caesar    |          1           |       1       |      0      |   1    |    1    |    1    |     |
| Calpurnia |          0           |       1       |      0      |   0    |    0    |    0    |     |
| Cleopatra |          1           |       0       |      0      |   0    |    0    |    0    |     |
| mercy     |          1           |       0       |      1      |   1    |    1    |    1    |     |
| worser    |          1           |       0       |      1      |   1    |    1    |    0    |     |
| …         |                      |               |             |        |         |         |     |
*Terms* are indexed units.  
To answer the query Brutus AND Caesar AND NOT Calpurnia
110100 AND 110111 AND 101111 = 100100

### BOOLEAN RETRIEVAL MODEL 
Boolean retrieval model is where our queries is in the form of boolean operators, as in the example above, example AND, OR, and NOT. 

### DOCUMENTS 
By documents we mean whatever units we have decided to build a retrieval system over. Example: N = 1 million documents

### PRECISION
What fraction of the returned results are relevant to the information need ?

### RECALL
What fraction of the relevant documents in the collection were returned by the system ?

### INVERTED INDEX
Index where we store words along with their docIds for quick retrieval.
#### Posting 
Each item in the list – which records that a
term appeared in a document (and, later, often, the positions in the document) – is conventionally called a posting.


### BUILDING AN INVERTED INDEX
1. Collect Documents to be indexed
2. Tokenize the text
3. Do linguistic preprocessing, producing a list of normalized tokens, which are the indexing terms: friend; roman; countryman; so . . .
4.  Index the documents that each term occurs in by creating an inverted index, consisting of a dictionary and postings.

***Example***

Dictionary -> Postings

*Brutus* ->  1; 2; 4; 11; 31; 45; 173; 174; ...
*Caesar* -> 1; 2; 4; 5; 6; 16; 57; ...
*Calpurnia* -> 2; 31; 54; 101; ...

DocId : Document unique identifier

The input to indexing is a set of normalized terms / tokens, for each document, which is in the form of a tuple ==(term, docId)== . 
The next important step is sorting this list, based on term. 
Multiple occurrences of the same term from the same document are then merged.

Example
- **Doc 1** — `caesar brutus`
- **Doc 2** — `caesar caesar capitol`

1. Emit `(term, docID)` pairs: `(caesar, 1)`, `(brutus, 1)`, `(caesar, 2)`, `(caesar, 2)`, `(capitol, 2)`.
2. Sort by term, then by docID.
3. Group by term and keep each docID once.

| Term    | Document frequency | Postings list |
| ------- | -----------------: | ------------- |
| brutus  |                  1 | `[1]`         |
| caesar  |                  2 | `[1, 2]`      |
| capitol |                  1 | `[2]`         |

`caesar` appears three times across two documents, so its document frequency is **2**.

### PROCESSING BOOLEAN QUERIES
#### CONJUNCTIVE / AND QUERY

Brutus AND Caesar
- Retrieve postings for Brutus and Caesar
- Intersect the two postings lists
### Intersect two sorted postings lists

```text
INTERSECT(p1, p2)
    answer ← []
    while p1 ≠ NIL and p2 ≠ NIL
        if docID(p1) = docID(p2)
            ADD(answer, docID(p1))
            p1 ← next(p1)
            p2 ← next(p2)
        else if docID(p1) < docID(p2)
            p1 ← next(p1)
        else
            p2 ← next(p2)
    return answer
```

***QUERY OPTIMIZATION***
Query optimization is the process of selecting how to organize the work of answering a query so that the least total amount of work needs to be done by the system.

### Intersect postings lists for multiple terms

```text
INTERSECT(⟨t₁, …, tₙ⟩)
    terms ← SORTBYINCREASINGFREQUENCY(⟨t₁, …, tₙ⟩)
    result ← postings(first(terms))
    terms ← rest(terms)
    while terms ≠ NIL and result ≠ NIL
        result ← INTERSECT(result, postings(first(terms)))
        terms ← rest(terms)
    return result
```

Start with the term that appears in the fewest documents. Stop early if the intermediate result is empty.

==postings(first(terms))== gets the **document IDs for the first term** in the list.
==rest(terms)== returns the list with its first term removed

change
