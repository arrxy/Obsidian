determines whether an extracted

link is already in the URL frontier or has recently been fetched.Features of *web crawler*:
_MUST PROVIDE_
1. **Robustness**: Spider traps, whether intentional or accidental, can keep crawlers fetching pages from the same domain indefinitely, so crawlers must detect and avoid them.
2. **Politeness**: Web servers have both implicit and explicit policies regulating the rate at which a crawler can visit them. These politeness policies must be respected.
_SHOULD PROVIDE_
3. **Distributed**: Can execute as a distributed system
4. **Scalable**: Should be scalable; i.e, can add extra machines
5. **Performance and Efficiency**: Should use hardware aptly disposable to it
6. **Quality**: Significant chunk of web is junk, it should prioritize good quality webpages
7. **Freshness**: A continuous crawler keeps its index fresh by revisiting pages about as often as they change.
8. **Extensible**: A modular crawler can be extended to support new data formats and fetching protocols.
A crawler starts with seed URLs in a queue called the **URL frontier**. It takes a URL from the queue, fetches the page, sends its text for indexing, and adds newly discovered links to the queue. A continuous crawler also requeues fetched URLs so it can revisit them later. At web scale, crawlers fetch many pages in parallel while limiting how often they contact each server.
### Crawler Architecture
![[crawler architecture.png]]
1. ***URL Frontier***: contains URLs yet to be fetched in the current crawl
2. ***DNS Resolution Module***: determines the web server from which to fetch the page specified by a URL
3. ***Fetch Module***: uses HTTP Protocol to retrieve web page at a url
4. ***Parsing Module***: extracts the text and set of links from a fetched web page
5. ***Duplicate Elimination Module***: determines whether an extracted link is already in the URL frontier or has recently been fetched.

Understanding the steps/loop of crawling:
_Start at the URL Frontier at the bottom of the diagram_
1. **URL Frontier.** A crawler thread takes the next URL from this priority queue, which initially holds the seed URLs.
2. **Fetch → DNS → WWW.** DNS resolves the hostname to an IP address. The crawler checks the site’s `robots.txt` rules immediately before fetching the page, usually over HTTP.
3. **Parse.** The crawler extracts the page text, outgoing links, and anchor text. It sends the text and link information to the indexer.
4. **Content Seen?** The crawler compares the page’s fingerprint with the stored **Doc FP’s** to detect identical content served at different URLs.
5. **URL Filter.** Extracted links are screened against crawl rules, such as allowed domains. The **robots templates** store cached `robots.txt` rules for the pre-fetch check in step 2.
6. **Dup URL Elim.** Relative links are resolved to absolute URLs before the crawler checks the **URL set**. It skips URLs already queued and, in a one-time crawl, URLs already fetched.
7. **Back to the URL Frontier.** Eligible links enter the queue with a priority. In continuous crawling, fetched URLs are also scheduled for future visits.

**Robots Exclusion Protocol (steps 2 and 5)** - A standard that lets a website specify which URLs crawlers may fetch. The site publishes rules in `/robots.txt`, and the crawler checks the applicable rules just before requesting a page.

**URL normalization (before step 6)** — Converting URLs to a consistent form so the crawler can identify duplicates. For example, it resolves `/wiki/Help` on `https://en.wikipedia.org/wiki/Main_Page` to `https://en.wikipedia.org/wiki/Help` before checking the URL set
### Distributing the crawler
![[distributed-crawler.png]]
The diagram shows **one node** in a distributed crawler. Each node runs the same loop and is responsible for a subset of web hosts.
1. **URL Frontier → Fetch.** A crawler thread takes a URL from its node’s queue, uses **DNS** to resolve the hostname, and fetches the page from the web.
2. **Parse.** The thread extracts the page text and outgoing links. The text goes to the indexer, and the links continue through the crawl pipeline.
3. **Content Seen? → Doc FP’s.** The crawler checks the page’s fingerprint for duplicate content. Since identical pages can appear on different hosts, fingerprints are assigned to nodes by their fingerprint value. A check often goes to another node, and several checks can be sent together. Caching helps little because the same fingerprints rarely recur.
4. **URL Filter.** The crawler applies crawl rules, such as which domains are in scope.
5. **Host splitter.** Each surviving URL is routed by hostname, for example using a hash. URLs owned by this node go directly to its **Dup URL Elim** block. The **To other nodes** arrows show URLs sent to the corresponding block on another node.
6. **Dup URL Elim → URL set.** The receiving node checks its URL set for duplicates. The **From other nodes** arrows show that URLs discovered elsewhere enter at this same step.
7. **Back to the URL Frontier.** Eligible URLs enter the responsible node’s queue. In continuous crawling, the crawler also schedules fetched URLs for revisits and stores their previous fingerprints so it can remove outdated entries when pages change.
### DNS Resolution
**DNS resolution** is how a crawler finds the IP address it needs to connect to a website. Here’s how it works and why it can slow down a crawler.
1. **Extract the hostname.** From `https://en.wikipedia.org/wiki/Domain_Name_System`, the crawler extracts `en.wikipedia.org`. DNS looks up the hostname, and the crawler uses the path later to request the specific page.
2. **Check the DNS cache.** If the crawler has a valid cached address for that hostname, it can reuse it. Otherwise, it asks a DNS resolver, which may need to query several servers. Those network round trips can slow the crawl. Politeness rules space out requests to the same host, so its cached address may expire before the crawler returns.
3. **Let other threads keep working.** In Mercator, the crawler thread that sends the DNS request waits with a timeout. Other crawler threads can keep working. A dedicated DNS thread listens for replies and wakes the thread that made the matching request.
4. **Retry with longer waits.** If no reply arrives before the timeout, the requesting thread retries and waits longer each time. Mercator recommended about five attempts, starting with a one-second wait. This gives slow lookups more time while keeping retries bounded.
### URL Frontier

![[url-frontier.png|534]]

##### The concept of Front Queues and Back Queues
A **back queue** holds URLs from **one host at a time**. Its job is to let the crawler space out requests to that host while other threads fetch from other hosts.
In the diagram, **front queues** hold URLs by priority. The **router** moves selected URLs into back queues by hostname. The **heap** tracks when each assigned host can be contacted again.
###### How it works when all back queues are assigned
Suppose the crawler has **300 back queues**, all assigned, and discovers three URLs from `news.example`, which has no back queue yet.
1. **The three URLs enter the front queues.** They wait there while crawler threads keep fetching from the back queues.
2. **A crawler thread takes a URL from a ready back queue.** The heap tells it which host can be contacted earliest. Suppose the thread takes the last URL from queue 7, assigned to `docs.example`. While the thread fetches that page, the three `news.example` URLs are still waiting in the front queues.
3. **After the fetch, the thread refills queue 7.** The front queue selector pulls URLs, favoring higher-priority queues. If it picks a URL whose host already has a back queue, the router adds it there and the selector keeps looking. If it picks `news.example/live`, the router assigns the now-empty queue 7 to `news.example` and puts that URL in it.
4. **The other two URLs join queue 7 as they’re selected.** The router uses its host-to-queue table to find queue 7. URLs are added at the tail and fetched from the head. After each fetch, the crawler updates when it may contact that host again.
If queue 7 still has URLs after a fetch, it stays assigned to the same host and waits until that host is eligible again. Once it empties, it can be reused. **That reuse is how 300 back queues can serve thousands of hosts over time.**
##### The journey of a URL in the URL Frontier
Follow `news.example/live` from the top of the diagram to the fetch:
1. **Prioritizer.** The crawler gives the URL high priority because the page changes frequently and is useful.
2. **Front queue.** The URL waits in the queue for its priority level. When a back queue needs refilling, the front queue selector pulls URLs, choosing higher-priority queues more often. Eventually it pulls `news.example/live`.
3. **Back queue router.** The router checks the hostname. If `news.example` already has a back queue, the URL joins the end of that queue. Otherwise, it takes the empty back queue being refilled.
4. **Back queue and heap.** The URL waits until it reaches the front of its host’s queue and the heap indicates that the crawler can contact `news.example` again.
5. **Fetch.** The back queue selector picks that queue, and a crawler thread removes `news.example/live` and fetches the page.
6.  If no host is eligible, a crawler thread looking for work waits until the earliest time in the heap. Threads already fetching can finish their requests.

The URL leaves the **front queue to be routed** and leaves the **back queue to be fetched**.
The **URL Frontier** is the crawler's scheduler. It holds urls waiting to be fetched and decides which url to give to the crawler thread next. 
1. ***Prioritizer***: The crawler assigns each incoming url a priority. A frequently changing useful page, eg, NYT, may get high priority
2. ***Front Queues***: The url joins the queue of it's priority level. Each queue is FIFO. The biased front queue selector draws from higher priority queues more often, while lower priority queues still get turns, but with less frequency.
3. ***Back Queue Router***: The router groups selected URLs by hostname. Each back queue holds URLs for one host at a time. If a back queue empties and is reassigned, the router updates its host-to-queue mapping.
4. **Heap and back queue selector.** The heap tracks the earliest time each host can be contacted again. A crawler thread takes the first URL from the back queue whose host is eligible earliest, waiting if necessary. After the fetch, the crawler updates that host’s next allowed time. This keeps requests to the same host spaced apart and avoids overlapping fetches to it.
### Distributing Indexes
A search engine distributes it's indexes among multiple machines called nodes. These nodes can store the indexes and process queries in parallel. There are 2 main ways of splitting the index:
1. **Partition by Terms (Global Index)**: Each node stores some terms and their postings lists. A postings list records which documents contain a term. For the query web crawler, suppose node A stores web and node B stores crawler. The query goes to those two nodes, and their postings lists must be combined to find matching documents. Different queries can use different nodes, but transferring long postings lists can be expensive. Shifts in what people search for can also overload the nodes that own suddenly popular terms.
2. **Partition by Documents (Local Index)**: Each node stores some documents and the index for those documents. This is the more common approach.
	1. The search engine sends web crawler to all the nodes. 
	2. Each node returns it's top-k results
	3. The search engine merges those candidate lists and returns the **overall top (k)**.
##### How document partitioning works in practice:
- **Assign documents by hashing each URL.** This spreads pages from a large website across nodes. Putting all pages from one host on one node could concentrate query work there.
- **Share global scoring statistics.** A term can be rare on one node and common across the whole collection. Background jobs compute collection-wide statistics such as **IDF**, which measures how rare a term is across documents, and periodically send updated values to the nodes.
- **Search higher-quality tiers first.** Some systems put documents likely to rank highly in a separate tier and search the remaining documents when the first tier yields too few results.

### Connectivity Server
A **connectivity server** lets a search engine quickly look up how web pages link to each other. Imagine three pages with these links:
- **A → B**
- **A → C**
- **B → C**
The server keeps two lookup tables. The **out-links** table says A links to B and C. The **in-links** table says C is linked to by A and B. These lookups help the crawler analyze links and help the search engine rank pages.
### How it stores billions of links
1. **Give each URL a numeric ID.** Sort the URLs alphabetically, then number them. Pages on the same host tend to get IDs close together.
2. **Store one row per page.** If page `10` links to pages `12, 15, 16`, its out-links row stores `[12, 15, 16]`. The row number already identifies the source, so the server only needs to store the destinations in the row.
3. **Store gaps between IDs.** The list `[12, 15, 16]` can be stored as `[12, 3, 1]`. To reconstruct it, start at 12, add 3, then add 1. Small gaps usually take fewer bits to store.
4. **Reuse similar rows.** Pages on the same site often share navigation links. If a nearby row has `[12, 15, 16]` and the current row has `[12, 15, 18]`, the server can store a reference to that row plus two changes: remove `16` and add `18`.
When a query comes in, the server looks up the URL’s ID and reconstructs its row. The trade-off is that reusing rows saves memory, but long chains of row references make a lookup slower. The design balances **how much space the graph takes** with **how quickly the server can return a page’s links**.