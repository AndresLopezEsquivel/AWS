# Amazon ElastiCache

## What ElastiCache is

### What is an in-memory cache?

- A cache is a fast storage layer that keeps a copy of some data, so later requests for it are answered sooner.
- An in-memory cache keeps its data in RAM, the computer's working memory, which is much faster to read than disk.
- Reading data from an in-memory cache usually takes less than a millisecond.
- A cache holds only part of the data, usually for a short time; the database keeps the complete, lasting copy.
- Cached data can be stale: out of date, because the database changed after the cache made its copy.

### What is Amazon ElastiCache?

- Amazon ElastiCache is a fully managed AWS service that runs an in-memory cache or data store in the cloud.
- "Fully managed" means AWS sets up the hardware, monitors it, replaces failed nodes and installs software patches.
- ElastiCache keeps the data in the RAM of AWS servers called nodes, not on your computer.
- An ElastiCache cache runs in one AWS Region, usually inside your VPC, close to your app servers.
- ElastiCache speeds up the trip from the application to its data, not the trip from the user to the application.
- ElastiCache is compatible with three open-source engines: Valkey, Redis OSS and Memcached.
- An engine is the cache software. Code and tools written for these engines also work with ElastiCache.
- An ElastiCache cache is either serverless, which scales by itself, or node-based, where you choose the servers.
- AWS says ElastiCache answers requests in microseconds and offers up to 99.99% availability.

### Why put a cache in front of a database?

![An application reads from ElastiCache first and reads the database only on a cache miss](img/elasticache-cache-in-front.svg)

- An application can read data from the cache first, and go to the database only when the data isn't there.
- Finding the data in the cache is a cache hit; not finding it there is a cache miss.
- A cache hit is faster than a database query, because memory is much faster to read than disk.
- Each cache hit is one less query, so the database can serve more users without bigger or more instances.
- AWS notes that one cache instance can handle hundreds of thousands of operations per second.
- A cache also absorbs traffic spikes, and "hot" items, such as a popular product that many users read at once.
- Caching suits data that is read often and changes slowly; data that changes fast or is rarely read isn't worth it.

### What is ElastiCache commonly used for?

- Database caching keeps copies of frequent query results in ElastiCache, so the database runs each query less often.
- A session store keeps short-lived user data, such as login state or a shopping cart, in ElastiCache.
- A leaderboard ranks players in real time with sorted sets, a Valkey and Redis OSS data type that keeps items in order.
- Pub/Sub messaging lets publishers send messages to a channel, and every subscriber to that channel receives them.
- Semantic caching for generative AI reuses a stored answer for a similar question, avoiding a costly model call.

## Sources

- [ElastiCache User Guide: What is Amazon ElastiCache?](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
  - What is ElastiCache, and what does AWS manage for you?
  - Which engines does it support?
  - What are serverless caches and node-based clusters?
- [AWS: Caching overview](https://aws.amazon.com/caching/)
  - What is a cache, and why is memory faster than disk?
  - How fast is an in-memory cache?
  - How does a cache lower database load and cost, and handle spikes and hot items?
  - Why can cached data be stale?
- [Amazon ElastiCache product page](https://aws.amazon.com/elasticache/)
  - What latency and availability does AWS claim?
  - What are its main use cases?
- [Amazon ElastiCache FAQs](https://aws.amazon.com/elasticache/faqs/)
  - What does AWS manage, and why is ElastiCache faster than a disk-based database?
- [ElastiCache User Guide: Common ElastiCache use cases](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/elasticache-use-cases.html)
  - What are database caching, leaderboards, Pub/Sub and semantic caching?
  - Which data is worth caching?
- [ElastiCache User Guide: ElastiCache components and features](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.Components.html)
  - What is a node?
  - Do all the nodes of a cluster have to be in one Region?
- [ElastiCache User Guide: Amazon VPCs and ElastiCache security](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VPCs.html)
  - Does a cache run inside a VPC?
  - Which caches can use a public endpoint instead?
- [ElastiCache User Guide: Regions and Availability Zones](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/RegionsAndAZs.html)
  - Does a cache run in one Region or across Regions?
