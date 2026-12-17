**A. Neural network basics**

1. What does a single neuron compute? What properties do activation functions usually have? What are ReLU and GELU, and which one does BERT use?
2. **Calc.** Inputs x = (1, -2, 3), weights w = (0.5, 1, -0.2), bias 0.1. Find the weighted sum, then the output with (a) ReLU and (b) sigmoid.
3. What is the classic three-layer topology? How do deep nets differ, and why can't a single layer do much?
4. How does a network learn? Name the algorithm for multi-layer training, give the simple training loop, and say what part is "tricky". Why did deep nets only take off in the last ~15 years?

**B. Word embeddings**  
5. What is a word embedding, and what is Word2Vec trying to do? Give the typical vector length and the analogy example, plus the slide's warning about it.  
6. What three steps turn text into network input? Why not ASCII codes or raw term IDs, and why is the real input bigger than the number of tokens?  
7. How is Word2Vec trained (what task, and is it supervised)? What comes after that?  
8. Could Word2Vec be used directly for ranking? Give at least three of the slide's doubts.

**C. Transformers and BERT**  
9. What is the key difference between word embeddings and transformers? List their main properties (training, uses, cost).  
10. What two tasks is BERT pre-trained on? What does BERT stand for, how big is BERT-base, and where does the text embedding come from?  
11. Explain the special tokens [CLS], [MASK] and [SEP].  
12. What is fine-tuning? Name the 3 benchmark tasks from the slides and at least 3 IR uses.  
13. How is BERT used to classify relevance, and how does it fit into cascading? What happens to quality and to speed?  
14. Why doesn't cascading with BERT fully fix vocabulary mismatch? List the 3 limitations of transformers for ranking.

**D. Cross-encoders, bi-encoders, ColBERT**  
15. Compare cross-encoders and bi-encoders. Walk through the cost of reranking the top 500 with each. Which is faster, which is better, and why?  
16. What other advantage do bi-encoders have besides faster reranking? How does it help with vocabulary mismatch, and how can you still use a cross-encoder afterwards?  
17. **Calc.** 8.8M passages, each stored as a 1024-dim vector. How much space with 4-byte floats, and with 1-byte values? Compare with the inverted index size on the slides. What does the slide say about speed?  
18. What is late interaction in ColBERT? How is it different from a bi-encoder, what does it cost, and how can that cost be cut?  
19. **Calc.** Query tokens q1, q2 and doc tokens d1, d2, d3. q1 vs (d1, d2, d3) = (0.2, 0.9, 0.1), and q2 vs (d1, d2, d3) = (0.6, 0.3, 0.7). Compute the MaxSim score. What would a single pooled vector lose here?  
20. Name the follow-up work to ColBERT. What is the main open problem for late interaction, and what are two ways to deal with it?

**E. ANN**  
21. Define the ANN problem. Why not exact NN? How is ANN measured? What are the 3 families of methods, and which graph-based algorithms are named?  
22. Why is MIP (max inner product) not a distance, and why does that matter for HNSW?  
23. How do skip lists assign heights? **Calc:** with p = 0.5 and n = 1,024, how many elements do you expect at layer 1 and at layer 2, and what is the rough max height? How does HNSW borrow this idea?  
24. Define greedy search and beam search in a graph. What do beam widths w = 1 and w = 2 mean?  
25. **Worked.** Points S(0,0), A(2,1), B(-1,3), D(-3,1), F(3,4), E(1,6). Edges S-A, S-B, B-D, A-F, F-E. Query q = (0,6), start at S. (a) Run greedy: where does it stop and what does it return? (b) Run beam search with width 2: what does it return? (c) Is the graph navigable? Show it with a greedy route between two data points.  
26. Define a navigable graph and give the 3 problems with navigability from the slides.  
27. How is an HNSW index built (layers, edges, what happens when a neighbor's degree is too high)? Why is "keep the closest d" a bad rule, and what works better?  
28. How does an HNSW query run, layer by layer? What does a bigger beam width buy you and cost you? Give the full query pipeline with HNSW.  
29. How is Vamana/DiskANN different from HNSW (layers, construction)? Compare their strengths and weaknesses, and say why HNSW is still popular.

**F. HW3 and architectures**  
30. What are HW3's two neural approaches? Which measures and query sets compare them with BM25?  
31. **Past final.** Approach 1: get the top 500 with a simple ranking function, rerank with a cross-encoder, return the top 10. Approach 2: search HNSW on dense embeddings and return the 10 nearest. Give the pros and cons of each. Which gives better quality, or does it depend (how)?  
32. What are the 3 ways to use BERT's output, and the 3 retrieval architectures they lead to?

**G. Learned sparse retrieval**  
33. What does "learned sparse index" mean (the 2 things the index gains)? Name the 5 example systems.  
34. Explain Doc2Query/docTTTTTquery: the idea, the training data, and how the index is built.  
35. Explain DeepImpact: its two parts, and what replaces BM25.  
36. Explain SPLADE: what space does it map into? Why can it still use inverted lists when dense vectors can't?  
37. Compare SPLADE and DeepImpact on space, index and query length, and semantic vs exact matching.  
38. What is BEIR13, and why shouldn't you evaluate only on MS MARCO?  
39. List the ways to improve neural retrieval further: backbones, data, 4 training methods, inference, and rankers.

**H. Future architectures**  
40. What is a Differentiable Search Index (DSI), and what is its main open question?  
41. Describe RAG and the Bing example. What are the "old story" and "new story" about LLMs and retrieval, and what are retrieval backbones?