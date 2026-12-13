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
3. _Product Quantization_ : This works by reducing each vector into a much simpler, lower-dimensional representation by decomposing each vector into multiple subvectors. The distances are then computed using the lower-dimensional representations, which are much faster to work with. Product quantization is a key component of FAISS and is supported by almost all popular vector search libraries.
4. _IVF (Inverted File Index)_ : IVF uses K-means clustering to organize similar vectors into the same cluster. Depending on the number of vectors in the database, it’s typical to set the number of clusters so that, on average, there are 100 to 10,000 vectors in each cluster. During querying, IVF finds the cluster centroids closest to the query embedding, and the vectors in these clusters become candidate neighbors. Together with product quantization, IVF forms the backbone of FAISS.
5. _Annoy (Approximate Nearest Neighbors Oh Yeah)_ : Annoy is a tree-based approach. It builds multiple binary trees, where each tree splits the vectors into clusters using random criteria, such as randomly drawing a line and splitting the vectors into two branches using this line. During a search, it traverses these trees to gather candidate neighbors. Spotify has open sourced its implementation.

The Quality of retrieval is evaluated on 2 metrics:
1. _Context precision_: Out of all the documents retrieved, what percentage is relevant to the query?
2. _Context recall_: Out of all the documents that are relevant to the query, what percentage is retrieved?
### Combining Retrieval Algorithms
Different algorithms can be used in sequence. First, a cheap, less precise retriever, such as a term-based system, fetches candidates. Then, a more precise but more expensive mechanism, such as k-nearest neighbors, finds the best of these candidates. This second step is also called _reranking_.
### Retrieval Optimization
Depending on the task, certain tactics can increase the chance of relevant documents being fetched. Four tactics discussed here are chunking strategy, reranking, query rewriting, and contextual retrieval.
#### Chunking documents for retrieval
Chunking splits documents into pieces for indexing and retrieval. Where you split and how large you make each chunk affect what the system retrieves, how much context it preserves, and how much it costs to search.
- **Fixed-size chunking** splits text by a set number of characters, words, sentences, paragraphs, or tokens.
- **Recursive chunking** starts with larger units and splits oversized chunks into smaller ones, such as sections → paragraphs → sentences. This helps keep related text together.
- **Structure-aware chunking** follows the source format, such as keeping each question and answer together or splitting code at function boundaries.
- **Overlap** repeats a short stretch of text in adjacent chunks so information near a boundary can be retrieved with its context.
- **Token-based chunking** makes it easier to stay within model limits. Check the embedding model’s input limit and budget space in the generative model’s context for the prompt and all retrieved chunks. Switching tokenizers may require rechunking and reindexing.

**Size trade-off.** Smaller chunks let you fit more distinct passages into the model’s context, but they can separate supporting details from the topic that would make them retrievable. They also create more embeddings to generate, store, and search. Larger chunks preserve more surrounding context but leave room for fewer passages.

**Tune chunk size and overlap together** using representative queries. Compare retrieval quality, answer quality, and query speed.

#### Reranking retrieved documents
Reranking reorders the retriever’s initial results so the most useful documents make it into the model’s context. It’s especially helpful when you need to fit within a context limit or reduce input token usage.
- **Two-stage retrieval** uses a fast, inexpensive retriever to find candidates, then a more precise, more expensive reranker to score those candidates and select the best ones.
- **Recency weighting** gives newer documents higher priority when freshness matters, such as in news, email, or market analysis.
- **Context placement** matters because models may use information more effectively at the beginning or end of a long context. In traditional search, exact rank matters more. For model context, the priority is to include the evidence the model needs, then decide where to place it.
#### Query rewriting
Query rewriting, also called **query reformulation**, turns a context-dependent question into a standalone query before retrieval. The rewrite should preserve the user’s intent and make references explicit.
- **Use conversation history.** After “When was the last time John Doe bought something from us?”, rewrite “How about Emily Doe?” as “When was the last time Emily Doe bought something from us?”
- **Use heuristics or an AI model.** Traditional search engines often use rules. Conversational systems can prompt a model to rewrite the latest message using the preceding turns. Both RAG and traditional search can use this technique.
- **Resolve references with verified data.** A follow-up like “How about his wife?” may require a database lookup. If the available data cannot establish her identity, leave the reference unresolved and ask for clarification.

#### Contextual retrieval
Contextual retrieval enriches chunks **before indexing** so they’re easier to find, especially when splitting a document leaves a chunk without enough context to identify its topic.
- **Add searchable metadata.** Use tags, keywords, titles, captions, or extracted entities. For example, indexing `EADDRNOTAVAIL` as metadata supports exact keyword lookup alongside embedding-based retrieval.
- **Add questions the chunk can answer.** A password-reset article can be indexed with likely queries such as “I forgot my password” or “I can’t log in.”
- **Add context from the original document.** Include its title or summary, or generate a short explanation of how the chunk fits into the document. Anthropic’s approach gives a model the full document and the target chunk, generates about **50–100 tokens** of context, then prepends that context to the chunk before indexing.

### RAG beyond text
#### Multimodal retrieval
Multimodal retrieval supplies a generative model with relevant text, images, audio, or video. For example, it can retrieve a picture of the house in Pixar’s _Up_ to help answer a question about its color.
Images can be retrieved by matching a query against metadata such as titles, tags, or captions. A multimodal embedding model like CLIP can also represent text queries and images in the same embedding space, allowing the retriever to find images based on visual details that their captions may omit. The retriever works as follows:
1. Generate CLIP embeddings for all your data, both texts and images, and store them in a vector database.
2. Given a query, generate its CLIP embedding.
3. Query in the vector database for all images and texts whose embeddings are close to the query embedding.

![[multimodal-rag.png|524]]
#### RAG with Tabular Data
When an answer requires filtering or aggregating structured data, a RAG system can query the database and use the result as context. For example, to answer “How many units of Fruity Fedora were sold in the last seven days?”, the system queries the `Sales` table, filters by product and date, and sums the units sold.

The workflow starts with **text-to-SQL**. A model translates the user’s question into SQL using the relevant table schemas. The system executes the query, then the generator uses the result and the original question to write the answer. If the schemas are too large to fit in context, the system can first select the relevant tables. Either the main generator or a specialized text-to-SQL model can write the query.

![[sql_rag.png|550]]

## Agents

An agent is a system that can observe its environment and act within it. Its use case defines the environment, and its tools determine which actions it can take. A chess agent operates on a board and can make legal moves. A coding agent can use a terminal and file system to search, read, and edit files.
The environment and tools constrain each other. The environment determines which actions are possible, while the tools determine which of those actions the agent can actually perform. Under this broad definition, a RAG system is a simple agent whose tools can include text retrievers, image retrievers, and SQL executors.

### Tools
Agents can operate on their own, and external tools expand what they can observe and do. **Read-only actions** gather information from the environment. **Write actions** change it. Tools can supply knowledge for the model’s context, extend its capabilities, or let it act on the environment.
An agent’s **tool inventory** is the set of tools it can access. Adding tools broadens what the agent can do, but also makes choosing and using the right tool harder. Test different tool sets on representative tasks to find what the agent can use reliably.

#### Knowledge augmentation
Knowledge augmentation tools fetch information at runtime and add it to the model’s context. They can draw on internal sources such as documents, databases, Slack, email, and inventory systems, or on public sources through web browsers, search engines, and specialized APIs.

Web access is especially useful for information that changes after the model’s training cutoff, such as news, weather, stock prices, and flight status. Reliable sources can help ground answers and reduce hallucinations, so the quality of the sources an agent can access matters.
#### Capability extension
Capability-extension tools let agents delegate tasks that models handle unreliably or cannot perform directly. A calculator handles arithmetic, while specialized tools handle unit conversions, time zones, or translation. A **code interpreter** lets an agent run code, inspect errors, analyze data, and generate charts. Automated code execution requires safeguards against code injection.
Tools can also give a text-only model **multimodal capabilities**. It can use image generation to create visuals, image captioning to interpret pictures, transcription to process audio, and OCR to extract text from scanned documents.
Tool use can improve performance on tasks that benefit from specialized capabilities. For example, the **Chameleon** study reported gains on science questions and tabular math problems using a GPT-4 agent equipped with external tools.

### Planning
Solving a task typically involves the following processes.
1. _Plan generation_: come up with a plan for accomplishing this task. A plan is a sequence of manageable actions, so this process is also called task decomposition.
2. _Reflection and error correction_: evaluate the generated plan. If it’s a bad plan, generate a new one.
3. _Execution_: take the actions outlined in the generated plan. This often involves calling specific functions.
4. _Reflection and error correction_: upon receiving the action outcomes, evaluate these outcomes and determine whether the goal has been accomplished. Identify and correct mistakes. If the goal is not completed, generate a new plan.
Planning means exploring paths to a goal, predicting what each action will do, and backtracking when a path fails.  
LLMs can propose plausible steps, but reliable planning may require search tools and state tracking to check whether those steps work.  
Reinforcement learning trains agents to choose actions that maximize cumulative reward. Foundation-model agents use prompting or fine-tuning for planning and can also incorporate reinforcement learning.

