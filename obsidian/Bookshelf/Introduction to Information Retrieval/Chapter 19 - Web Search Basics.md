#### The Web Graph
1. ***Anchor Text***: The visible, clickable text of a hyperlink.
2. ***In-Links***: A hyperlink from another page to the current page.
3. ***Out-Links***: A hyperlink from the current page to another page.
4. ***Power Law***: Most web pages have few incoming links, while a small number have very many. The number of pages with exactly $i$ in-links is roughly proportional to $1/i^{2.1}$. For example, there are about **4 times fewer pages with exactly 20 in-links** than with exactly 10.
5. ***Bowtie Structure***: The Web can be grouped by which pages you can reach by following links.
   IN → SCC → OUT
   - **IN** pages can reach the SCC, but the SCC cannot reach them.
   - **SCC** stands for _strongly connected component_. Every page in this central group can reach every other page in the group.
   - **OUT** pages can be reached from the SCC, but they cannot get back to it.
   - **Tubes** are paths from IN to OUT that bypass the SCC. **Tendrils** branch off IN without reaching the SCC or OUT, or lead into OUT from pages outside IN and the SCC.
#### SPAM
**_spam_**, which (in the context of web search) is the manipulation of web page content for the purpose of appearing high up in search results for selected keywords.
**_cloaking_**, the spammer’s web server returns different pages depending on whether the http request comes from a web search engine’s crawler
***doorway** **page***, a web page designed to rank highly for specific search keywords and funnel visitors to another page. In the passage, clicking the search result automatically redirects the visitor to a more commercial page.
#### Advertising
***CPM (Cost per Mil)***: the cost to the company of having its banner advertisement displayed 1000 times.
***CPC (Cost per Click)***: price set by number of clicks
#### User Query Needs
Queries can be:
1. ***Informational***: Informational queries seek general information on a broad topic, such as leukemia or Provence.
2. ***Navigational***: Navigational queries seek the website or home page of a single entity that the user has in mind, say Lufthansa airlines.
3. ***Transactional***: A transactional query is one that is a prelude to the user performing a transaction on the Web – such as purchasing a product, downloading a file or making a reservation. 
### Index size and estimation
**Capture–recapture estimates how many times larger one search engine’s index is than another’s.**
- Randomly sample pages from $E_1$. Let $x$ be the fraction also indexed by $E_2$.
- Randomly sample pages from $E_2$. Let $y$ be the fraction also indexed by $E_1$.
Both samples estimate the same number of shared pages, so $x|E_1| \approx y|E_2|$. That gives $\frac{|E_1|}{|E_2|} \approx \frac{y}{x}$.
If the same overlap makes up 20% of $E_1$ and 40% of $E_2$, then $E_1$ is about twice as large.
**The sampling problem:** Capture–recapture needs random pages from each search engine’s index. That’s easy if you have direct access to the index. From outside, you have to approximate it.

| Method                  | How it samples                                                  | Main bias or limitation                                                                                                                                                                                         |
| ----------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Random searches**     | Pick a query from a search log, then pick one of its results.   | Pages that appear for common queries in the log are more likely to be picked.                                                                                                                                   |
| **Random IP addresses** | Pick an IP address and collect pages from the web server there. | Sites can share an IP address, and sampling IPs gives small sites more weight relative to their page count.                                                                                                     |
| **Random walks**        | Start on a page and repeatedly follow a random outgoing link.   | Some parts of the Web may be unreachable from the starting page. Even if the walk settles into a stable distribution, pages can have different probabilities, and settling can take longer than the experiment. |
**Random queries** approximate random sampling from a search engine’s index.
1. Build a vocabulary from actual web pages so it includes terms a standard dictionary misses.
2. Pick two or more random terms and send an **AND query** to $E_1$. Pick a page $p$ at random from the top 100 results.
3. To check whether $p$ is in $E_2$, run an AND query using 6–8 rare terms from $p$ and see whether $p$ appears. Repeat many times to estimate the overlap.
**Main biases:** Longer pages tend to contain more terms, so they can match more queries. Sampling only the top 100 favors pages that rank highly. The check can also miss indexed pages if the engine handles long AND queries poorly, blocks automated requests, or times out.
**Refinements:** Estimate each page’s sampling probability and give more weight to pages that are harder to sample. Phrase queries can also help when checking whether a specific page is indexed.
**Document random walk:** Pick two words from the current page, search for both, then move to a random result. Each step connects pages through **shared words**. A web-graph random walk moves through **hyperlinks**.
#### Near-duplicates and shingling
**Shingling detects near-duplicate documents by comparing short sequences of consecutive words.** A **$k$-shingle** is a sequence of $k$ consecutive words. To get the shingles of a document, slide a window of $k$ words across it, one word at a time.
##### Example with $k=2$

| Document                      | Set of 2-shingles                                   |
| ----------------------------- | --------------------------------------------------- |
| **A:** the cat sat on the mat | `the cat`, `cat sat`, `sat on`, `on the`, `the mat` |
| **B:** the cat sat on the rug | `the cat`, `cat sat`, `sat on`, `on the`, `the rug` |
Only the last shingle changes. The documents share **4 shingles**, and there are **6 distinct shingles** across both sets. Their **Jaccard similarity** is
$$
J(A,B)=\frac{|\text{intersection}|}{|\text{union}|}=\frac{4}{6}\approx 0.67
$$
A search engine can flag two documents as near duplicates when their similarity exceeds a chosen threshold.
As we can see, this is a O($n^2$) problem. 
The idea is to turn each document into **one number per random ordering**. The more shingles two documents share, the more likely they are to get the same number.
1. **Hash each shingle.** $S(d_j)$ is the set of word sequences in document $d_j$. $H(d_j)$ is the same collection represented by 64-bit numbers. The same shingle gets the same number in both documents.
2. **Randomly reorder the numbers.** The permutation $\pi$ gives each possible hash a new position in a random ordering. Use the **same ordering for both documents**.
3. Keep the first one. $x_j^\pi$ is the smallest permuted number for document $d_j$. Think of it as the first shingle from that document in the random order.

Take one document $d$: **“the small brown dog chased the red ball.”**

1. **Hash each shingle.** Use two consecutive words per shingle. Slide the window one word at a time and give each shingle a hash ID. We’ll use small numbers for the example

| Shingle | Hash ID |
| --- | ---: |
| `the small` | 10 |
| `small brown` | 20 |
| `brown dog` | 30 |
| `dog chased` | 40 |
| `chased the` | 50 |
| `the red` | 60 |
| `red ball` | 70 

   The document’s hash set $H(d)$ is `{10, 20, 30, 40, 50, 60, 70}`.
2. **Apply the random permutation.** In this example, treat the seven IDs as the entire hash space. Suppose the permutation $\pi$ puts them in the following order. The new number is the ID’s position in that order.

   ```text
   New number   1   2   3   4   5   6   7
   Hash ID     40  70  10  50  20  60  30
   ```

   So `40` becomes `1`, `70` becomes `2`, and `10` becomes `3`.

3. **Keep the smallest new number.** The smallest is **1**, which came from `40` (`dog chased`). This document’s MinHash value for this permutation is **$x^\pi = 1$**.
Theorem: 
$$
J\!\left(S(d_1), S(d_2)\right)
= \Pr_{\pi}\!\left[x_1^{\pi} = x_2^{\pi}\right]
$$
**The theorem says that the chance two documents get the same MinHash value equals their Jaccard similarity.**
Take the two pages from earlier:

- **A:** `the small brown dog chased the red ball`
- **B:** `the small brown dog chased the blue ball`

Using two-word shingles, they share **5 shingles** and have **9 distinct shingles** between them. So their Jaccard similarity is $(5/9)$.
Now put the hash IDs in **one shared random order**. Each page picks the earliest ID it contains. Look at the first ID that belongs to either page:
- If it represents `dog chased`, **both pages pick it** because both contain it.
- If it represents `the red`, **only A picks it**. B has to pick a later ID.
Each of the 9 distinct shingles is equally likely to come first. Exactly 5 of them make the two picks match. So the **probability of a match is \(5/9\)**, the same as the Jaccard similarity.
One shuffle gives you a **match or a miss**. With many shuffles, the **fraction of matches** estimates Jaccard similarity.