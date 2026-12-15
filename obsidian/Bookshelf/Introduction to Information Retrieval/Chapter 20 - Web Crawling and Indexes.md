Features of *web crawler*:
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
