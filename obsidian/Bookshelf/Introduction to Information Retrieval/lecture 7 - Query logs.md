**Log data and history**
1. List the kinds of log data a search engine can collect (at least 6 from the slides), plus 2 "other" data sources. For each, say what it tells the engine about the user.
2. Give the four eras of web search ranking in the slides, with rough dates and what each one adds. What does "kitchen-sink ranking" mean, and why does log-based ranking have "no one simple idea that works"?
3. Compare explicit and implicit feedback. Give 2 examples of each, and explain why the engine relies mainly on implicit feedback.
4. What was the AOL query log release (year, size, users, duration)? Why was it a scandal even though it was "anonymized"?
5. What extra information does user browsing data (toolbars, ad trackers, staying logged in) give beyond search query logs? Name two uses, including context-aware search.
6. What do eye-tracking heatmaps, site visit stats, and within-site navigation tools show? What questions can a site owner answer with them?
7. Name the main problem log data creates for each of: academics, users, and a startup. Why is the startup problem a competitive moat for big engines?

**Query types, sessions, tasks**  
8. Define informational, navigational, and transactional queries (Broder 2002) with one example of each. How can navigational queries be detected from click-through data? Name 3 other ways queries are categorized.  
9. Define a query, a query reformulation, and a session. How is a session typically cut, and why might queries in one session be unrelated?  
10. Define a search task. How does it differ from a session? Give an example of a task that spans multiple sessions, and explain what "refinding" means and why long-duration tasks are poorly supported.

**Query graph, doc hits, post hits**  
11. Describe the query graph (nodes, edges). What two kinds of "relatedness" can you infer from it? Why is it very sparse, and what two changes make it less sparse?  
12. Explain how the query graph can be used to add postings to the inverted index. What is the posting, and which list does it go into?  
13. Define doc hits. How are they computed and normalized, and over what time window? Compare them to PageRank as a global ordering, and give two index optimizations that use a global ordering.  
14. Define post hits, including doc-term-hits. Give two ways to use them in the index. Why are they so sparse (give the slide's estimate), and what is the proposed fix?  
15. Rank doc hits, post hits, and per-query clicks from least to most sparse and from least to most precise. How does query clustering (and with what tools) reduce sparsity, and why is this called predictive indexing?

**Click models and user behavior**  
16. What is position bias? If 100 people click #1 and 100 click #5, what does that suggest about the relative quality of #1 and #5? Discuss the three cases from the slides (more on #5, equal, more on #1).  
17. Answer the slide's interpretation questions: a click on #6, does it mean #5 was rejected? Clicks on #3 then #6, was #3 wrong? No clicks at all, was the result list bad? Then describe the position-switching bucket test, and say why it might depend on query type.  
18. Why do measures like MAP and NDCG go "beyond P@10"? Explain how they connect to user behavior: what does the user gain from looking at more results?  
19. Describe the "find one good result" model and the "find k results" model. What does each imply about the cost of a bad result at a high rank? What do economic models of search (Azzopardi) add?  
20. When does a user abandon a query and reformulate? Compare Model 1 (Jiang/Allen) and Model 2 (Moffat et al.), including why "irrelevant but plausible" results matter. What is the overall point about user models, click models, and metrics?

**Trails, exploration, privacy, neural**  
21. Define browsing sessions and post-click trails. Name three things a trail can reveal, and say which outcome is "bad" for the engine and why. How can trails be used (see the applications slide)?  
22. (a) Why can a new page never reach the top 10 under click-based ranking, and why don't position bias models fix it? What is the solution, and what is the soccer analogy? (b) Compare the privacy approaches: anonymous IDs, removing IDs, aggregating into groups, and k-anonymity. What is the core trade-off? (c) What is multi-task learning in the transformer/LLM work on logs, and what do Q…Q → D, Q…Q → Q, and D → Q mean? (d) List the 8 applications of log analysis from the summary slide.