## RAG (retrieval-augmented generation)
RAG is a technique that enhances a model’s generation by retrieving the relevant information from external memory sources. An external memory source can be an internal database, a user’s previous chat sessions, or the internet.
Need of RAG:
1. No matter how long a model’s context length is, there will be applications that require context longer than that
2. A model that can process long context doesn’t necessarily use that context well. The longer the context, the more likely the model is to focus on the wrong part of the context.

### RAG Architecture
A RAG system has two components: a retriever that retrieves information from external memory sources and a generator that generates a response based on the retrieved information.
![[rag-architecture.png|393]]

A retriever has 2 main functions : 
1. Indexing
2. Querying
### Retrieval Algorithms
Retrieval works by ranking documents based on their relevance to a given query. Retrieval algorithms differ based on how relevance scores are computed. Two common retrieval mechanisms:
1. term-based retrieval
2. embedding-based retrieval
Another set of categorization:
3. Sparse retrieval
4. Dense retrieval
Sparse retrievers represent data using sparse vectors. A sparse vector is a vector where the majority of the values are 0. Term-based retrieval is considered sparse, as each term can be represented using a sparse one-hot vector, a vector that is 0 everywhere except one value of 1. The vector size is the length of the vocabulary. The value of 1 is in the index corresponding to the index of the term in the vocabulary.
Dense retrievers represent data using _dense vectors_. A dense vector is a vector where the majority of the values aren’t 0. Embedding-based retrieval is typically considered dense, as embeddings are generally dense vectors. However, there are also sparse embeddings.
### Term Based Retrieval
[[Introduction to IR]]
2 Issues with term based retrieval:
1. A heuristic is to include the documents that contain the term the greatest number of times. The assumption is that the more a term appears in a document, the more relevant this document is to this term. The number of times a term appears in a document is called _term frequency_ (TF).
2. A prompt can be long and contain many terms. Some are more important than others. For example, the prompt “Easy-to-follow recipes for Vietnamese food to cook at home” contains nine terms: _easy-to-follow, recipes, for, vietnamese, food, to, cook, at, home_. You want to focus on more informative terms like _vietnamese_ and _recipes_, not _for_ and _at_. You need a way to identify important terms. A term’s importance is inversely proportional to the number of documents it appears in. This metric is called _inverse document frequency_ (IDF)
***TF-IDF*** is an algorithm that combines these two metrics: term frequency (TF) and inverse document frequency (IDF).
***TF-IDF(D, Q)*** the TF-IDF score of document _D_ for the query _Q_ is computed as follows:
- Let $t_1, t_2, t_3, ..., t_q$ be the terms in the Query Q.
- Given a term _t_, the term frequency of this term in the document _D_ is _f(t, D)_.
- Let _N_ be the total number of documents, and _C(t)_ be the number of documents that contain _t_. The IDF value of the term _t_, IDF(t) = $log(N/C_t)$
- the TF-IDF score of a document _D_ with respect to _Q_ is defined as
  Score(D,Q) = $\sum_{i=1}^{q}IDF(t_i) * f(t_i, D)$

### Embedding-based retrieval
_Embedding-based retrievers_ aim to rank documents based on how closely their meanings align with the query.
Querying consists of two steps:
1. Embedding model: convert the query into an embedding using the same embedding model used during indexing.
2. Retriever: fetch k data chunks whose embeddings are closest to the query embeddings determined by the retriever. 

![[semantic-retriever.png|458]]

### Vector Search Algorithms
1. _LSH (Locality Sensitive Hashing)_ : Hash similar vectors into the same buckets to speed up similarity search, trading some accuracy for efficiency. It’s implemented in FAISS and Annoy. 
2. _HNSW (Hierarchical Navigable Small World)_ : HNSW constructs a multi-layer graph where nodes represent vectors, and edges connect similar vectors, allowing nearest-neighbor searches by traversing graph edges. Its implementation by the authors is open source, and it’s also implemented in FAISS and Milvus.
3. _Product Quantization_ : 