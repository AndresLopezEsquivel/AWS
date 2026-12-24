# Amazon ElastiCache

## What ElastiCache is

### What is an in-memory cache?

- A cache is a fast storage layer that keeps a copy of some data, so later requests for it are answered sooner [[2]].
- An in-memory cache keeps its data in RAM, the computer's working memory, which is much faster to read than disk [[2]].
- Reading data from an in-memory cache usually takes less than a millisecond [[2]].
- A cache holds only part of the data, usually for a short time; the database keeps the complete, lasting copy [[2]].
- Cached data can be stale: out of date, because the database changed after the cache made its copy [[19]].

### What is Amazon ElastiCache?

- Amazon ElastiCache is a fully managed AWS service that runs an in-memory cache or data store in the cloud [[1]].
- "Fully managed" means AWS sets up the hardware, monitors it, replaces failed nodes and installs software patches [[1]].
- ElastiCache keeps the data in the RAM of AWS servers called nodes, not on your computer [[6]].
- An ElastiCache cache runs in one AWS Region, usually inside your VPC, close to your app servers [[6]] [[7]].
- ElastiCache speeds up the trip from the application to its data, not the trip from the user to the application.
- ElastiCache is compatible with three open-source engines: Valkey, Redis OSS and Memcached [[1]].
- An engine is the cache software. Code and tools written for these engines also work with ElastiCache [[4]].
- An ElastiCache cache is either serverless, which scales by itself, or node-based, where you choose the servers [[1]].
- AWS says ElastiCache answers requests in microseconds and offers up to 99.99% availability [[3]].

### Why put a cache in front of a database?

![An application reads from ElastiCache first and reads the database only on a cache miss](img/elasticache-cache-in-front.svg)

*Fig. 1. The application reads from the cache first, and from the database only on a cache miss.*

- An application can read data from the cache first, and go to the database only when the data isn't there (Fig. 1) [[19]].
- Finding the data in the cache is a cache hit; not finding it there is a cache miss [[2]].
- A cache hit is faster than a database query, because memory is much faster to read than disk [[2]] [[5]].
- Each cache hit is one less query, so the database can serve more users without bigger or more instances [[4]] [[5]].
- AWS notes that one cache instance can handle hundreds of thousands of operations per second [[2]].
- A cache also absorbs traffic spikes, and "hot" items, such as a popular product that many users read at once [[2]].
- Caching suits data that is read often and changes slowly; data that changes fast or is rarely read isn't worth it [[5]].

### What is ElastiCache commonly used for?

- Database caching keeps copies of frequent query results in ElastiCache, so the database runs each query less often [[5]].
- A session store keeps short-lived user data, such as login state or a shopping cart, in ElastiCache [[2]] [[5]].
- A leaderboard ranks players in real time with sorted sets, a Valkey and Redis OSS data type that keeps items in order [[5]].
- Pub/Sub messaging lets publishers send messages to a channel, and every subscriber to that channel receives them [[5]].
- Semantic caching for generative AI reuses a stored answer for a similar question, avoiding a costly model call [[3]] [[5]].

## Engines

### Which engines does ElastiCache support?

- ElastiCache supports three engines, the cache software that stores the data: Valkey, Redis OSS and Memcached [[9]].
- Redis OSS is the open-source version of Redis, an in-memory store; 7.2 was the last fully open-source release [[12]].
- Valkey is a fork of Redis OSS 7.2, created in 2024 and run by the Linux Foundation, a nonprofit group [[10]].
- A fork is a copy of a software project's code that a new group then develops on its own.
- Valkey is designed as a drop-in replacement for Redis OSS 7, so apps written for Redis OSS work with Valkey [[11]] [[13]].
- Memcached is an open-source in-memory cache that stores simple data, such as strings, under a key [[9]] [[12]].
- AWS prices ElastiCache for Valkey 33% lower on serverless and 20% lower on node-based than the other engines [[10]].
- A Redis OSS cache can be upgraded to Valkey in place, with the same endpoint and, from version 5.0.6, minimal downtime [[11]].

### How do Valkey and Redis OSS differ from Memcached?

| Feature | Memcached | Valkey and Redis OSS |
| --- | --- | --- |
| Data types | Strings and objects | Many, such as sorted sets |
| Replicas and failover | No | Yes |
| Backup and restore | Serverless caches only | Yes |
| Pub/Sub messaging | No | Yes |

- Memcached stores strings and objects; Valkey and Redis OSS also store lists, hashes, sets, sorted sets and more [[9]].
- Valkey and Redis OSS can copy data to replicas, which are copies of a node's data kept on other nodes [[9]].
- With replicas, a Valkey or Redis OSS cache can fail over: a replica takes over automatically when the primary fails [[9]].
- Valkey and Redis OSS can back up and restore data; Memcached can do so only as a serverless cache [[9]].
- Valkey and Redis OSS support Pub/Sub messaging and geospatial indexes, which find items near a location [[9]] [[12]].
- Memcached is multithreaded: one Memcached node can use many processor cores at the same time [[12]].

### How do you choose an engine?

- AWS suggests Memcached when you need the simplest model possible and want to cache objects, such as query results [[9]].
- Memcached also suits large nodes with many cores, and caches that add or remove nodes as demand changes [[9]].
- Valkey or Redis OSS suits a cache that needs replicas and automatic failover, or backups of its data [[9]].
- Valkey or Redis OSS also suits apps that need richer data types, such as sorted sets for a leaderboard [[12]].
- See [What is ElastiCache commonly used for?](#what-is-elasticache-commonly-used-for) for leaderboards and Pub/Sub.
- Between the two, Valkey costs less in ElastiCache and works with the same code and tools as Redis OSS [[10]] [[11]].
- Valkey 8.2 in ElastiCache adds native vector search, which finds stored items similar to a given one [[13]].

## Serverless caches and node-based clusters

### What is a serverless cache?

- A serverless cache is an ElastiCache cache that you use without choosing or managing the servers behind it [[1]].
- Creating a serverless cache takes only a name, and the cache is ready in under a minute [[1]] [[15]].
- A serverless cache scales automatically, so you don't have to plan how much memory or traffic it will need [[1]].
- An application connects to a serverless cache through a single endpoint, the address of the cache (Fig. 2) [[15]].
- A serverless cache always stores its data across three Availability Zones (AZs), with a 99.99% availability SLA [[14]].
- An SLA, or service level agreement, is the level of service that AWS commits to in writing.
- AWS installs minor and patch updates on a serverless cache; you start the upgrade to a new major version [[14]].

### What is a node-based cluster?

![A serverless cache has one endpoint and AWS-run servers; a node-based cluster has nodes that you choose](img/elasticache-serverless-vs-node-based.svg)

*Fig. 2. A serverless cache has one endpoint and AWS-run servers; a node-based cluster has nodes you choose.*

- A node-based cluster is an ElastiCache cache made of one or more nodes that you choose yourself (Fig. 2) [[6]].
- A node is a server with a fixed amount of RAM; its node type sets how much memory and computing power it has [[6]].
- You choose the node type, the number of nodes and their AZs; one AZ can hold several nodes, or even all of them (Fig. 3) [[8]] [[14]].
- A node-based cluster can run in one AZ or several; its SLA is up to 99.99%, depending on how you set it up [[14]].

![Three ways to place a primary and two replicas: all in one AZ, across two AZs, or one in each of three AZs](img/elasticache-node-az-layouts.svg)

*Fig. 3. Three ways to place a primary and two replicas across AZs.*

- You scale a node-based cluster yourself, or set up Auto Scaling, an optional feature that does it for you [[14]].
- AWS still sets up the nodes, monitors them, replaces failed ones and installs software patches [[1]].
- Each node has its own endpoint, and the cluster can also have shared endpoints that lead the app to the right node (Fig. 4) [[6]] [[18]].
- A shared endpoint can be for writes (primary), for reads from replicas (reader) or for finding nodes (configuration) (Fig. 4) [[18]].

![Primary and reader endpoints lead to the primary and replicas; a configuration endpoint gives the app the list of nodes](img/elasticache-node-endpoints.svg)

*Fig. 4. Shared endpoints lead the application to the nodes of a node-based cluster.*

### How do you choose between them?

| Feature | Serverless cache | Node-based cluster |
| --- | --- | --- |
| Setup | A name | Node type, number of nodes and AZs |
| Scaling | Automatic | Manual, with optional Auto Scaling |
| Availability Zones | Always three | One or several |
| Encryption | Always on | Optional |
| Global Datastore | No | Yes |
| Data tiering | No | Yes, on some node types |

- AWS recommends a serverless cache for most workloads, and especially for new ones [[14]].
- A serverless cache suits traffic that has sudden spikes or is hard to predict, because it scales by itself [[14]].
- A serverless cache also suits teams that don't want to plan capacity or manage servers [[14]].
- A node-based cluster suits steady, predictable traffic that keeps most of the memory you pay for in use [[14]].
- A node-based cluster is also the choice when you need control over the node type or where the nodes run [[14]].
- Global Datastore, which copies a cache to other Regions, works only with node-based clusters [[14]].
- Data tiering, which moves less-used data from memory to SSD disks, also works only with node-based clusters [[14]] [[17]].

### How is each one priced?

- A serverless cache is pay-per-use: AWS charges for the data stored and for the requests the cache handles [[14]].
- Stored data is billed in GB-hours; one GB-hour is one gigabyte kept in the cache for one hour [[15]].
- Requests are billed in ElastiCache Processing Units (ECPUs); a simple read or write uses 1 ECPU per KB transferred [[15]].
- A serverless cache is billed for a minimum amount of data: 100 MB for Valkey, 1 GB for the other engines [[15]].
- A node-based cluster is billed per hour for each node, whether or not you use all of its capacity [[14]].
- Reserved nodes cost up to 55% less than on-demand nodes, in exchange for a one-year or three-year commitment [[16]].
- Serverless caches can't use reserved nodes, but Database Savings Plans can lower the price of either option [[14]] [[16]].
- A node-based cluster costs less when its memory stays mostly full; if much of it sits unused, serverless costs less [[14]].

## Caching strategies

### What is lazy loading?

- A caching strategy is the set of rules an application follows to decide when data goes into the cache.
- Lazy loading is a caching strategy that puts data in the cache only when the application asks for it [[19]].
- On a cache hit, the application gets the data from the cache, and the database isn't involved at all [[19]].
- On a cache miss, the application reads the database, then writes a copy to the cache for next time (Fig. 5) [[19]].

![On a cache miss, the application reads the cache, then the database, and then writes a copy to the cache](img/elasticache-lazy-loading.svg)

*Fig. 5. With lazy loading, a cache miss takes three trips.*

- With lazy loading, the cache holds only data that someone requested, so it doesn't fill up with unused data [[19]].
- If a node fails and an empty one replaces it, the application still works; cache misses fill the new node again [[19]].
- A cache miss is slow, because it takes three trips: read the cache, read the database and write to the cache (Fig. 5) [[19]].
- Lazy loading can serve stale data, because a change in the database doesn't update the copy in the cache [[19]].

### What is write-through?

- Write-through is a caching strategy that updates the cache every time the application writes to the database [[19]].
- The application writes the change to the database first, then writes the same change to the cache (Fig. 6) [[19]].

![The application writes a change to the database, then writes the same change to the cache](img/elasticache-write-through.svg)

*Fig. 6. With write-through, every write goes to both the database and the cache.*

- With write-through, cached data stays up to date, because each database change also reaches the cache [[19]].
- Each write is slower, because it takes two trips, but users usually accept a slow update more than a slow read [[19]].
- A new, empty node is missing data until that data is next written, so AWS suggests adding lazy loading too [[19]].
- Write-through also stores data that nobody ever reads, which takes up memory in the cache for nothing [[19]].

### What is a TTL, and why add one?

- A TTL, or time to live, is how long an item stays valid in the cache, for example 300 seconds (5 minutes) [[19]].
- When the TTL runs out, the item expires, and the next request for it is treated as a cache miss [[19]].
- The application then reads the current data from the database and stores a new copy of it in the cache [[19]].
- With lazy loading, a TTL limits how long stale data can be served, but doesn't guarantee that data is fresh [[19]].
- With write-through, a TTL removes items after a while, so data that nobody reads doesn't take up memory forever [[19]].
- A short TTL keeps data fresher but causes more cache misses; a long TTL does the opposite.
- A good TTL depends on how often the data changes and how much staleness the application can accept [[2]] [[5]].

### How do the strategies compare?

| Feature | Lazy loading | Write-through |
| --- | --- | --- |
| When data is cached | On a cache miss | On every database write |
| Stale data | Possible | Avoided |
| What gets slower | Reads that miss the cache: three trips instead of one | Every write: two trips instead of one |
| Unused data in the cache | Little | Often a lot |
| New, empty node | Fills up as data is requested | Misses data until it's written |

- Lazy loading suits data that is read often, when the application can accept a copy that is a little out of date [[5]].
- Write-through suits data that must be up to date when read, and that is read often after it's written.
- An application can use both: write-through keeps the cache current, and lazy loading fills in what is missing [[19]].
- A TTL isn't a replacement for either strategy; it's a setting you add to the items that either one stores.

### How does a cache lower database cost?

- Without a cache, the database runs the same query again each time; with one, you pay for that query only once [[5]].
- The database then does less work, so it may need fewer or smaller instances to serve the same users.
- AWS says one cache instance can potentially replace several database instances, which lowers the total cost [[2]].
- The savings are larger when the database charges by throughput, meaning by how much traffic it handles [[2]].
- A cache also absorbs traffic spikes, so you don't have to pay for a database sized for the busiest moment [[2]] [[4]].
- AWS gives an example: adding ElastiCache to RDS for MySQL can cut costs by up to 55% [[4]].
- A cache has its own price, so it saves money only when enough reads are cache hits.

## Sources

1. [ElastiCache User Guide: What is Amazon ElastiCache?][1]
    - What is ElastiCache, and what does AWS manage for you?
    - Which engines does it support?
    - What are serverless caches and node-based clusters?
2. [AWS: Caching overview][2]
    - What is a cache, and why is memory faster than disk?
    - How fast is an in-memory cache?
    - How does a cache lower database load and cost, and handle spikes and hot items?
    - Why can cached data be stale?
    - When can a cache replace database instances, and when are the savings larger?
3. [Amazon ElastiCache product page][3]
    - What latency and availability does AWS claim?
    - What are its main use cases?
4. [Amazon ElastiCache FAQs][4]
    - What does AWS manage, and why is ElastiCache faster than a disk-based database?
    - How much can ElastiCache save when paired with RDS for MySQL?
5. [ElastiCache User Guide: Common ElastiCache use cases][5]
    - What are database caching, leaderboards, Pub/Sub and semantic caching?
    - Which data is worth caching?
    - Why do you pay for a cached query only once?
    - How much staleness can an application accept?
6. [ElastiCache User Guide: ElastiCache components and features][6]
    - What is a node?
    - Do all the nodes of a cluster have to be in one Region?
7. [ElastiCache User Guide: Amazon VPCs and ElastiCache security][7]
    - Does a cache run inside a VPC?
    - Which caches can use a public endpoint instead?
8. [ElastiCache User Guide: Regions and Availability Zones][8]
    - Does a cache run in one Region or across Regions?
    - Can one AZ hold several nodes of a cluster?
9. [ElastiCache User Guide: Comparing Valkey, Memcached, and Redis OSS][9]
    - Which engines does ElastiCache support?
    - Which data types, replication, backups and Pub/Sub does each engine support?
    - When should you choose Memcached, and when Valkey or Redis OSS?
10. [AWS: What is Valkey?][10]
    - Where did Valkey come from, and who runs it?
    - How is ElastiCache for Valkey priced compared with the other engines?
11. [ElastiCache User Guide: Upgrading from Redis OSS to Valkey][11]
    - Is Valkey a drop-in replacement for Redis OSS?
    - Can a Redis OSS cache be upgraded to Valkey, and what changes?
12. [AWS: Redis OSS vs. Memcached][12]
    - Why can Memcached use many processor cores?
    - Which Redis version was the last fully open-source one?
13. [ElastiCache User Guide: Engine versions and upgrading][13]
    - Does Valkey include the features of Redis OSS 7.2?
14. [ElastiCache User Guide: Choosing between ElastiCache serverless and node-based clusters][14]
    - How do serverless caches and node-based clusters compare?
    - When does AWS recommend each one?
    - When does each one cost less?
15. [ElastiCache User Guide: How ElastiCache works][15]
    - How do you create a serverless cache, and how does an application connect to it?
    - What do you choose in a node-based cluster, and what does AWS still manage?
16. [Amazon ElastiCache pricing][16]
    - What are GB-hours and ECPUs, and what is the minimum data billed?
    - How are nodes and reserved nodes billed?
17. [ElastiCache User Guide: Data tiering in ElastiCache][17]
    - Which data does data tiering move from memory to SSD?
18. [ElastiCache User Guide: Finding connection endpoints][18]
    - Which endpoints does a node-based cluster have, and what is each one for?
19. [ElastiCache User Guide: Caching strategies][19]
    - What are lazy loading and write-through, and what are the pros and cons of each?
    - What is a TTL, and what does it not guarantee?
    - Why combine the strategies?

[1]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html
[2]: https://aws.amazon.com/caching/
[3]: https://aws.amazon.com/elasticache/
[4]: https://aws.amazon.com/elasticache/faqs/
[5]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/elasticache-use-cases.html
[6]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.Components.html
[7]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VPCs.html
[8]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/RegionsAndAZs.html
[9]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html
[10]: https://aws.amazon.com/elasticache/what-is-valkey/
[11]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VersionManagement.HowTo.cross-engine-upgrade.html
[12]: https://aws.amazon.com/elasticache/redis-vs-memcached/
[13]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/engine-versions.html
[14]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.deployment.html
[15]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.corecomponents.html
[16]: https://aws.amazon.com/elasticache/pricing/
[17]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/data-tiering.html
[18]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Endpoints.html
[19]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html
