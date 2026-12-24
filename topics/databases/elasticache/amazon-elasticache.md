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

*Fig. 1. The application reads from the cache first, and from the database only on a cache miss.*

- An application can read data from the cache first, and go to the database only when the data isn't there (Fig. 1).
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

## Engines

### Which engines does ElastiCache support?

- ElastiCache supports three engines, the cache software that stores the data: Valkey, Redis OSS and Memcached.
- Redis OSS is the open-source version of Redis, a popular in-memory store that holds many kinds of data.
- Valkey is a fork of Redis OSS 7.2, created in 2024 and run by the Linux Foundation, a nonprofit group.
- A fork is a copy of a software project's code that a new group then develops on its own.
- Valkey is designed as a drop-in replacement for Redis OSS 7, so apps written for Redis OSS work with Valkey.
- Memcached is an open-source in-memory cache that stores simple data, such as strings, under a key.
- AWS prices ElastiCache for Valkey 33% lower on serverless and 20% lower on node-based than the other engines.
- An existing Redis OSS cache can be upgraded to Valkey in place, with the same endpoint and minimal downtime.

### How do Valkey and Redis OSS differ from Memcached?

| Feature | Memcached | Valkey and Redis OSS |
| --- | --- | --- |
| Data types | Strings and objects | Many, such as sorted sets |
| Replicas and failover | No | Yes |
| Backup and restore | Serverless caches only | Yes |
| Pub/Sub messaging | No | Yes |

- Memcached stores strings and objects; Valkey and Redis OSS also store lists, hashes, sets, sorted sets and more.
- Valkey and Redis OSS can copy data to replicas, which are copies of a node's data kept on other nodes.
- With replicas, a Valkey or Redis OSS cache can fail over: a replica takes over automatically when the primary fails.
- Valkey and Redis OSS can back up and restore data; Memcached can do so only as a serverless cache.
- Valkey and Redis OSS support Pub/Sub messaging and geospatial indexes, which find items near a location.
- Memcached is multithreaded: one Memcached node can use many processor cores at the same time.

### How do you choose an engine?

- AWS suggests Memcached when you need the simplest model possible and only need to cache objects.
- Memcached also suits large nodes with many cores, and caches that add or remove nodes as demand changes.
- Valkey or Redis OSS suits a cache that needs replicas and automatic failover, or backups of its data.
- Valkey or Redis OSS also suits apps that need richer data types, such as sorted sets for a leaderboard.
- See [What is ElastiCache commonly used for?](#what-is-elasticache-commonly-used-for) for leaderboards and Pub/Sub.
- Between the two, Valkey costs less in ElastiCache and works with the same code and tools as Redis OSS.
- Valkey 8.2 in ElastiCache adds native vector search, which finds stored items similar to a given one.

## Serverless caches and node-based clusters

### What is a serverless cache?

- A serverless cache is an ElastiCache cache that you use without choosing or managing the servers behind it.
- Creating a serverless cache takes only a name, and the cache is ready in under a minute.
- A serverless cache scales automatically, so you don't have to plan how much memory or traffic it will need.
- An application connects to a serverless cache through a single endpoint, the address of the cache (Fig. 2).
- A serverless cache always stores its data across three Availability Zones (AZs), with a 99.99% availability SLA.
- An SLA, or service level agreement, is the level of service that AWS commits to in writing.
- AWS installs minor and patch updates on a serverless cache; you start the upgrade to a new major version.

### What is a node-based cluster?

![A serverless cache has one endpoint and AWS-run servers; a node-based cluster has nodes that you choose](img/elasticache-serverless-vs-node-based.svg)

*Fig. 2. A serverless cache has one endpoint and AWS-run servers; a node-based cluster has nodes you choose.*

- A node-based cluster is an ElastiCache cache made of one or more nodes that you choose yourself (Fig. 2).
- A node is a server with a fixed amount of RAM; its node type sets how much memory and computing power it has.
- You choose the node type, the number of nodes and their AZs; one AZ can hold several nodes, or even all of them (Fig. 3).
- A node-based cluster can run in one AZ or several; its SLA is up to 99.99%, depending on how you set it up.

![Three ways to place a primary and two replicas: all in one AZ, across two AZs, or one in each of three AZs](img/elasticache-node-az-layouts.svg)

*Fig. 3. Three ways to place a primary and two replicas across AZs.*

- You scale a node-based cluster yourself, or set up Auto Scaling, an optional feature that does it for you.
- AWS still sets up the nodes, monitors them, replaces failed ones and installs software patches.
- Each node has its own endpoint, and the cluster can also have shared endpoints that lead the app to the right node (Fig. 4).
- A shared endpoint can be for writes (primary), for reads from replicas (reader) or for finding nodes (configuration) (Fig. 4).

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

- AWS recommends a serverless cache for most workloads, and especially for new ones.
- A serverless cache suits traffic that has sudden spikes or is hard to predict, because it scales by itself.
- A serverless cache also suits teams that don't want to plan capacity or manage servers.
- A node-based cluster suits steady, predictable traffic that keeps most of the memory you pay for in use.
- A node-based cluster is also the choice when you need control over the node type or where the nodes run.
- Global Datastore, which copies a cache to other Regions, works only with node-based clusters.
- Data tiering, which moves less-used data from memory to SSD disks, also works only with node-based clusters.

### How is each one priced?

- A serverless cache is pay-per-use: AWS charges for the data stored and for the requests the cache handles.
- Stored data is billed in GB-hours; one GB-hour is one gigabyte kept in the cache for one hour.
- Requests are billed in ElastiCache Processing Units (ECPUs); a simple read or write uses 1 ECPU per KB transferred.
- A serverless cache is billed for a minimum amount of data: 100 MB for Valkey, 1 GB for the other engines.
- A node-based cluster is billed per hour for each node, whether or not you use all of its capacity.
- Reserved nodes cost up to 55% less than on-demand nodes, in exchange for a one-year or three-year commitment.
- Serverless caches can't use reserved nodes, but Database Savings Plans can lower the price of either option.
- A node-based cluster costs less when its memory stays mostly full; if much of it sits unused, serverless costs less.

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
  - Can one AZ hold several nodes of a cluster?
- [ElastiCache User Guide: Comparing Valkey, Memcached, and Redis OSS](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html)
  - Which engines does ElastiCache support?
  - Which data types, replication, backups and Pub/Sub does each engine support?
  - When should you choose Memcached, and when Valkey or Redis OSS?
- [AWS: What is Valkey?](https://aws.amazon.com/elasticache/what-is-valkey/)
  - Where did Valkey come from, and who runs it?
  - How is ElastiCache for Valkey priced compared with the other engines?
- [ElastiCache User Guide: Upgrading from Redis OSS to Valkey](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VersionManagement.HowTo.cross-engine-upgrade.html)
  - Is Valkey a drop-in replacement for Redis OSS?
  - Can a Redis OSS cache be upgraded to Valkey, and what changes?
- [AWS: Redis OSS vs. Memcached](https://aws.amazon.com/elasticache/redis-vs-memcached/)
  - Why can Memcached use many processor cores?
- [ElastiCache User Guide: Engine versions and upgrading](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/engine-versions.html)
  - Does Valkey include the features of Redis OSS 7.2?
- [ElastiCache User Guide: Choosing between ElastiCache serverless and node-based clusters](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.deployment.html)
  - How do serverless caches and node-based clusters compare?
  - When does AWS recommend each one?
  - When does each one cost less?
- [ElastiCache User Guide: How ElastiCache works](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.corecomponents.html)
  - How do you create a serverless cache, and how does an application connect to it?
  - What do you choose in a node-based cluster, and what does AWS still manage?
- [Amazon ElastiCache pricing](https://aws.amazon.com/elasticache/pricing/)
  - What are GB-hours and ECPUs, and what is the minimum data billed?
  - How are nodes and reserved nodes billed?
- [ElastiCache User Guide: Data tiering in ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/data-tiering.html)
  - Which data does data tiering move from memory to SSD?
- [ElastiCache User Guide: Finding connection endpoints](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Endpoints.html)
  - Which endpoints does a node-based cluster have, and what is each one for?
