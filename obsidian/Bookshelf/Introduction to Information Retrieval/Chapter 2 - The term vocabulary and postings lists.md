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