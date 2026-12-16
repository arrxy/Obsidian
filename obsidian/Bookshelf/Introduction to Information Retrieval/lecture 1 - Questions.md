## **A. The web**
1. Name the three views of the web, and say what each one is useful for in search.
2. What are the three main ingredients of the web (naming, communication, rendering)? Name the technology for each.
3. Walk through how DNS resolves www.flux.com. Which servers are involved?
4. A host can have many sites, and a site can be served by many hosts or by CDNs. Why does this make crawling and duplicate detection harder?
5. Give 4 ways HTTP and HTML make a search engine's job harder.

## **B. Search tools**  
6. Why did web directories like Yahoo's in the 1990s fail to scale?  
7. How is e-commerce (product) search different from web search? Give an example query.  
8. How do IR and recommender systems differ in what they assume about users and queries?  
9. Name the 5 main challenges for a large search engine, and what each one requires.

## **C. IR basics**  
10. What is the difference between IR and databases, and between IR and NLP?  
11. There are 200 relevant docs. The system returns 50, and 40 of them are relevant. What are precision and recall? Then, what are P and R if the system returns nothing, or everything?  
12. Why is p@k often used instead of recall in web search? What does MAP add, and what does NDCG add?  
13. Give 4 ways web search differs from a traditional IR system.

## **D. Ranking**  
14. Vocabulary is {a, alice, bob, book, like, reads}. D1 = "Bob reads a book" and D2 = "Alice likes Bob". Using binary vectors, score both documents for the query "alice book".  
15. Name 3 properties a good term weighting should have (think about the cosine and BM25 intuitions). In BM25, what do k1 and b control?  
16. Why can an inverted index be seen as a sparse representation of the document matrix?  
17. What is the vocabulary mismatch problem? Give 2 traditional fixes and 1 modern one.  
18. What is cascading ranking, and why is it used?  
19. Compare dense retrieval with learned sparse retrieval (for example SPLADE). Why do Google and Amazon use both?

## **E. Crawling and indexing**  
20. Write pseudocode for a BFS crawler. Why BFS? Name 3 practical problems, such as robot traps.  
21. What does robots.txt do, and is a crawler required to obey it? How are robot META tags different?  
22. List 3 crawling courtesy rules. Why can a 3-million-page site take years to crawl?  
23. Full-text index vs. keyword index: what is the difference? Give the pros and cons of storing positions and of removing stop words.  
24. Build the sort-based inverted index (word, doc, pos) for doc1 = "Bob reads a book", doc2 = "Alice likes Bob" and doc3 = "book". Why does the naive in-memory hash table approach not scale?  
25. What is BASE, and why do search engines use it instead of ACID?


## **A: The Web**
1. The three views of the Web are:
	1. text view: This is collection of documents. This is useful for information retrieval. 
	2. graph view: This view is how one page is linked to another. This view can tell us about which pages are important.
	3. site and domain structure: This is the Hierarchical view of the internet.  Useful for structuring the content in we. 
2. The three main ingredients of the web:
	1. naming: URL (Uniform resource locator)- Used to identify and locate a resource
	2. communication: HTTP (Hypertext transfer protocol) - how data is transferred from the server to the user
	3. Rendering: HTML (Hypertext Markup Language) - how the data should be displayed
3. The desktop (or web crawler) asks its local DNS server: "where is www.flux.com?"
	The local DNS server asks a root DNS server.
	The root server replies with a referral: "ask the server responsible for flux.com" (in practice through the .com TLD server).
	The local DNS server asks the DNS server for flux.com, which is the authoritative server.
	That server answers with the IP address: 115.238.74.10.
	The local DNS server returns the IP to the desktop and caches it.
4. A host can have many sites, and a site can be served by many hosts or by CDNs. It might be possible that different URLs direct to same pages, in case of CDNs. We need to keep a check of the content as well. names, IPs, hosts and sites don't map one-to-one, a search engine can't simply equate "same URL prefix or IP" with "same site". This complicates duplicate detection, politeness and scheduling during crawling, and classifying links as local or global for link analysis. 
5. The problems:
	1. The web pages are not static, and they might be computed in realtime, it might be possible every-time the crawler comes it is served with a new website, and it is also possible to trap the crawler.
	2. Many websites have just private user data which do not want to be indexed, example social media.
	3. The file types can be non crawl-able, example there might be images, pdfs, or other formats not supported
	4. Some websites might block crawlers.
	5. Automatic redirects

## **B. Search tools**
6. Yahoo! created groups and subgroups, example everything > sports > baseball > bat. And it is not scalable. Yahoo! used human editors to classify these sort of pages. Also designing the topic of hierarchy is hard. 
7. Web search does unstructured keyword search over crawled, publicly available pages. E-commerce (product) search runs over a structured product catalog that the site owns, using keywords combined with product attributes such as price, color and brand, as in "red microwave oven" AND price < $200. The attributes depend on the product type, and some are extracted from text. Results can be filtered by category or sorted by attribute, and ranking can also use the site's own sales and click data.
8. IR assumes user interests are largely shared and focuses on answering an explicit query. RecSys assumes each user has different preferences and recommends items, often with no query at all, based on that user's past behavior and that of similar users. The two are converging: search is becoming personalized, and recommenders are supporting queries.
9. Main challenges for a large Search Engine:
	1. Scale of data available in the open internet, hundreds of trillions of webpages. 
	2. Quality of pages it needs to fetch to keep content fresh. 
	3. Large Search Engines serve a large number of users
	4. Since ranking has actual financial benefits, it needs to protect itself from scamsters creating false websites. 
	5. Needs to decide which ranking is actually good
## **C. IR basics**
6. IR and Databases difference
	1. IR - Unstructured data, Databases - Structured data
	2. IR - User doesn't know what to search (not specialists), Databases - Users are ofter specialists in their field and know exactly what to search
	3. IR - Information retrieval (Similarity and relevance matches), DB - data retrieval (exact matches)
	
	IR and NLP:
	1. IR - Keyword match, NLP - Semantic match (Meaning match)
7. Precision is 40/50, i.e, 0.8, recall is 40/200, i.e, 0.2. If nothing is return P is 100, recall is 0.
8. p@k is often used instead recall, as the top results matter more than bottom. MAP stands for mean average precision. It takes into account the positions as well. NDCG also keeps different levels of relevance. p@k focuses on the top k. MAP also rewards _where_ relevant docs appear. NDCG also rewards _how_ relevant they are.
9. Web search the scale of data is multi-folds of that of traditional IR systems. Web search documents are very mixed types. People try to game the system. Queries are very short and may not be very clear. 
## **D. Ranking**
6.  {a, alice, bob, book, like, reads}
	    D1 = "Bob reads a book" (1,0,1,1,0,1)
		D2 = "Alice likes Bob" (0,1,1,0,1,0)
		Q = (0, 1, 0, 1, 0, 0)
		**D1 · Q** = 1·0 + 0·1 + 1·0 + **1·1** + 0·0 + 1·0 = **1** (it matches "book")
		**D2 · Q** = 0·0 + **1·1** + 1·0 + 0·1 + 1·0 + 0·0 = **1** (it matches "alice")
7. 3 properties good weighting functions should have:
	1. Words that are less frequent should have more weightage over filler words.
	2. Lower score for long documents 
	3. **higher score for more occurrences of a word in the document** (term frequency, TF). A doc that says "kangaroo" 10 times is probably more about kangaroos than one that says it once.
	BM25: $k_1$ controls how quickly repeated query terms hit diminishing results. $b$ controls how length of document normalizes the score.

8. The document matrix (documents × terms) is extremely sparse, because each document contains only a tiny fraction of the vocabulary. An inverted index stores, for each term, only the documents where that term's entry is non-zero (with frequency or weight), so it's a sparse, column-wise representation of the matrix. Scoring a query is then a sparse vector-matrix multiplication: only the inverted lists of the few query terms are traversed, instead of the whole matrix.
9.  Vocabulary mismatch happens when relevant documents use different words than the query (synonyms, different phrasing or background), so term-matching rankers miss them even though they're semantically relevant. Traditional fixes are query expansion, relevance feedback and document expansion. The modern fix is dense or embedding-based retrieval (BERT, word2vec) with nearest-neighbor search.
10. Cascading ranking is a cheap/fast retriever and then pass the result through an expensive reranker, eg.BM25 retriever then ColBERT as reranker
11. Dense retrieval uses a bi-encoder transformer (e.g. DPR) to map queries and documents to dense vectors. Document vectors are precomputed and searched with ANN. Learned sparse retrieval (SPLADE, uniCOIL, DeepImpact) uses a transformer to learn which vocabulary terms to index for each doc (including expansion terms) and their impact weights. The result is still sparse, so it's served from a standard inverted index. Google and Amazon use both: the query goes to both systems, the results are combined and reranked, because dense captures semantics while sparse captures exact term matches, and together they beat either one alone.
## **E. Crawling and Indexing**
8. Pseudocode:
    ```python
    bfsCrawler(seedUrls: [String]):
	    queue = [seedUrls]
	    while (!queue.empty()):
		    url = queue.pop()
		    if url seen before:
			    continue
			content = parse(fetch(url))
			links = fetchlinks(content)
			indexer.add(content)
			for link in links:
				if link seen before:
					continue
				queue.push(link)
				seen.add(link)
			
    ```

3 practical problems:
1. difficult to identify spam, some websites trap the crawler by generating webpages and it can be stuck in the loop forever
2. robot exclusion might not want certain pages to be crawler, or it wants it to be crawler at a certain pace
3. It need to keep fetching some urls for fresh data even though crawled before

These are the problems
21. robots.txt are rules for the crawlers. Certain websites do not want some parts to be indexed by search engines. Or it wants to impose certain rules for the crawl. The crawler is not required to obey it, but they should. Robot meta tags excludes all robots, not widely used. 
22. 3 Crawling courtesy rules:
	1. Follow instructions in robots.txt
	2. Do not attempt to crawl all pages in the same domain at the same time, it might cause unwanted traffic.
	3. Give contact info for very large crawls
	3 million webpage can take time, because crawlers wait a few seconds before crawing same domain again.
23. A full-text index indexes every term in a document, while a keyword index indexes only selected terms (title or abstract words, publisher keywords, NLP-extracted terms). Storing positions makes the index much larger, but it enables phrase and proximity queries and position-based ranking, without rescanning documents. Removing stop words saves space, but it makes queries like "to be or not to be" impossible. Because the main cost of stop words is query processing time rather than space, they're usually kept.
24. doc1 = "Bob reads a book"
	 doc2 = "Alice likes Bob"
	 doc3 = "book"

	 (bob,1,1) (reads,1,2) (a,1,3) (book,1,4) (alice,2,1) (likes,2,2) (bob,2,3) (book,3,1)
	 a:     (1,3)
	alice: (2,1)
	bob:   (1,1), (2,3)
	book:  (1,4), (3,1)
	likes: (2,2)
	reads: (1,2)
	**Why the naive hash-table approach doesn't scale** 
	- The naive approach builds the whole dictionary plus all inverted lists in a hash table in main memory, then dumps it to disk.
	- For billions of documents, **the postings are far larger than RAM** (index size is a similar order of magnitude to the collection).
	- Once it exceeds RAM, the OS starts **swapping, which means random disk accesses**, and it becomes extremely slow.
	- The **dynamic structures** (growing lists, hash entries, pointers) also add a lot of memory overhead
25. BASE = Basically Available, Soft-state, Eventual consistency”