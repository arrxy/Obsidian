### Document delineation and character sequence decoding

1. **_Obtaining character sequence in a document_** - First the encoding is determined, example UTF - 8. Then we decode the byte sequence into character sequence. Finally, the textual part of the document may need to be extracted out of other material that will not be processed. 
2. **_Choosing a Document Unit_** - A document unit is one item the search engine treats as a document when it builds its index. The choice of how much content belongs in each unit is called indexing granularity. ***precision/recall tradeoff*** If the units get too small, we are likely to miss important passages because terms were distributed over several mini-documents, while if units are too large we tend to get spurious matches and the relevant information is hard for the user to find.

### Determining the vocabulary of terms

1. ***Tokenization*** - tokenization is the task of chopping a ***document unit*** up into pieces, called tokens.
   A **token** is one occurrence of a word. A **type** groups tokens with exactly the same spelling, including capitalization. A **term** is an entry the search engine keeps in its index dictionary, possibly after normalizing the spelling.
   Take **"Cats chase cats"**:
	- **Tokens** are `Cats`, `chase`, and `cats`, one for each word occurrence.
	- **Types** are `Cats`, `chase`, and `cats`. The two spellings of `cats` count as different types because one starts with a capital letter.
	- **Terms**, if the search engine lowercases words, are `cats` and `chase`. Both occurrences of `cats` are indexed under the same term.
   **Tokenization decides what the search engine treats as a searchable unit.** Splitting on spaces and punctuation is a starting point. The choices you make determine which queries match.
	- **Use the same tokenizer for documents and queries.** If you split `O’Neill` into `o` and `neill` when indexing, apply the same rule when someone searches for `O’Neill`.
	- **Punctuation and spaces can be part of a unit.** `C++`, `B-52`, email addresses, and phone numbers may be worth keeping whole. So can multiword names like `San Francisco`. For spelling variants such as `lowercase`, `lower-case`, and `lower case`, the system can normalize or search across all three forms.
	- **Choose what to index based on what users need to find.** Indexing URLs, numbers, and IDs makes the vocabulary larger, but people may need to search for those exact values. Dates can be indexed separately as metadata, and common words like `the` can be omitted with a stop list.
	- **Adapt to the language.** French search may index `l’ensemble` under `ensemble`. German search can split compound words into their components. For Chinese text, where spaces don’t mark word boundaries, a system can infer the words or index short runs of characters called **character k-grams**.
2. ***Dropping common terms : stop words***
   **Stop words** are common words like `the`, `of`, and `to` that a search engine may leave out of its index. A **stop list** is usually built by counting how often each word occurs across the collection, then reviewing the most frequent words for relevance to the subject matter.
	- **Why drop them?** Common words appear in many documents, so omitting them saves index space. They also do little to narrow down most keyword searches.
	- **Why keep them?** They can carry meaning in phrases and titles. Dropping `to` from “flights to London” loses the direction of travel, and dropping every common word from “To be or not to be” can leave nothing to search for.
   This is why search engines moved toward smaller stop lists or dropped them entirely. Compression makes common words cheaper to store, ranking can give them less weight, and query processing can skip low-scoring matches.
3. ***Normalization (equivalence classing of terms)***
   **Token normalization** helps a search engine match different written forms of the same thing. For example, it can turn both `U.S.A.` and `USA` into `usa` when indexing documents and processing queries. A search for either form then finds both. The passage describes two ways to connect variants:
	- **Use one shared form.** Map `cliché` and `cliche` to the same indexed term. This is efficient because both forms share one list of matching documents.
	- **Keep separate forms and expand the search.** A search for `car` can also look up `automobile`. The system can do this when the query runs or index documents under both terms in advance. This gives more control over which forms match, at the cost of extra processing or storage.
   The main tradeoff is **finding more relevant matches without introducing unrelated ones**. Lowercasing helps `ferrari` match `Ferrari`, but removing punctuation and lowercasing can also make `C.A.T.` match `cat`. The right rules depend on the language and how people search. For instance, German `Schütze` and `Schuetze` are spelling variants, while Spanish `peña` and `pena` are different words.
4. ***Stemming and lemmatization***
   ***Stemming*** - *Stemming* usually refers to a crude heuristic process that chops off the ends of words in the hope of achieving this goal correctly most of the time, and often includes the removal of derivational affixes.
   ***Lemmatization*** - Lemmatization usually refers to doing things properly with the use of a vocabulary and morphological analysis of words, normally aiming to remove inflectional endings only and to return the base or dictionary form of a word, which is known as the lemma.


### Faster postings list intersection using skip pointers
A postings list is already sorted list of document ids, example if you search `apple AND bananas`  the search engine intersects both the terms' postings list to retrieve document ids common in both.
```text
Upper list:  8 → [16] → 19 → 23 → 28 → …
                   └───── skip ────↗
Lower list:  8 → [41] → …
```
We already matched 8, and moved both pointers forward. we are now comparing 16 and 41, now the pointer at 16 has 2 options either move to 19 or move to 28. The skip pointer leads directly to 28.
Why is the jump safe ? even after the jump, it is less than the lower pointer value.
What would have been an unafe jump, if the pointer pointed towards 
```python
IntersectWithSkips(p1, p2)
	answer = ()
	while p1 != NULL and p2 != NULL:
		if docId(p1) == docId(p2)
			answer.add(docId(p1))
			p1 = p1.next
			p2 = p2.next
		else if docId(p1) < docId(p2)
			if hasSkip(p1) and docId(skip(p1)) <= docId(p2)
				while hasSkip(p1) and docId(skip(p1)) <= docId(p2)
					p1 = skip(p1)
			else
				p1 = next(p1)
		else if docId(p2) < docId(p1)
			if hasSkip(p2) and docId(skip(p2)) <= docId(p1)
				while hasSkip(p2) and docId(skip(p2)) <= docId(p1)
					p2 = skip(p2)
			else
				p2 = next(p2)
	return answer
```

**More skip pointers** give you more chances to jump, but each jump covers fewer entries. They also cost more space and comparisons. **Fewer pointers** give you longer jumps that you can use less often.
**Rule of thumb:** For a list of $P$ entries, put a skip pointer about every $\sqrt{P}$ entries. For example, a list of 100 entries gets a skip about every 10 entries. Skips are easier to maintain when the index rarely changes. Frequent updates can make their placement less effective.

### Positional postings and phrase queries
A **phrase query** like `"stanford university"` matches documents where the words appear **next to each other, in that order**. A document that says “Stanford Ovshinsky never went to university” contains both words, so it matches `stanford AND university`, but it fails the phrase query.
Ordinary postings lists store document IDs, so they can tell you that both words appear in a document. To verify a phrase, the index needs more information, such as each word’s position within the document.
**Proximity weighting** affects ranking. It can give a document a higher score when the words appear close together, even if other words come between them.
#### Bi-word indexes
**Biword index.** Store each adjacent pair of words as its own index entry. `Friends, Romans, Countrymen` gives you `friends romans` and `romans countrymen`. This makes a two-word phrase easy to look up.
**Longer phrases can give false positives.** For `"stanford university palo alto"`, you look up `stanford university`, `university palo`, and `palo alto`. A document can contain all three pairs in different places while missing the full phrase.
**Extended biwords.** The pattern `NX*N` means two nouns with zero or more function words between them. For example, `renegotiation of the constitution` follows `N X X N`. A **phrase index** can also store longer sequences directly, but indexing every sequence makes the vocabulary much larger.
**Positional index.** Store where each word occurs in each document. If `stanford` is at position 10 and `university` is at position 11, you have an exact match for `"stanford university"`. The same check works for longer phrases by looking for positions `10, 11, 12, …` in order.

#### Positional indexes
A **positional index** stores where each word appears in each document. For example, `stanford → doc 7: [10, 25]` means `stanford` occurs at token positions 10 and 25. The posting may also store its **term frequency**, which is `2`.
To search for `"stanford university library"`:
1. Start with the term that appears in the fewest documents, then intersect the document lists to find candidates containing all three words.
2. Within each candidate, check the **offsets**. If `stanford` is at position `10`, then `university` must be at `11` and `library` at `12`.
Starting with the rarest term speeds up the search. The offsets still come from the original query order.
```python
PositionalIntersect(p1, p2, k):
	answer = []
	while p1 != NULL and p2 != NULL:
		if docId(p1) == docId(p2):
			pp1 = firstPosition(p1)
			pp2 = firstPosition(p2)
			nearby = []
			while pp1 != NULL:
				x = pos(pp1)
				while pp2 != NULL:
					y = pos(pp2)
					if abs(x - y) <= k:
						nearby.append(y)
					else if y > x:
						break
					pp2 = pp2.next
					
				while !nearby.isEmpty() and abs(x - nearby[0]) > k:
					nearby.removeFirst()
				for y in nearby:
					answer.append((docId(p1), x, y))
				pp1 = pp1.next
			p1 = p1.next
			p2 = p2.next
		else if docId(p1) < docId(p2):
			p1 = p1.next
		else:
			p2 = p2.next
	return answer
					
```
A **positional index** stores one token position per occurrence of a term, so a word that appears 100 times in a document needs one document ID and 100 positions. This extra storage enables phrase and proximity searches. For a term that appears once per 1,000 tokens on average, a 1,000-token document adds about 1 position and a 100,000-token document adds about 100. In the worst case, a phrase search can scan up to \(O(T)\) positions, where \(T\) is the total number of tokens, while a plain Boolean `AND` can still merge document IDs in \(O(N)\) time, where \(N\) is the number of documents. As a rule of thumb, a positional index is **2–4×** the size of a non-positional index, and a compressed positional index is about **⅓–½** the size of the original text after markup is removed.