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
| Encryption | Always on | Optional; Memcached only in transit |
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

## High availability and scaling

### What is a shard?

- A shard is a group of one to six related nodes in a Valkey or Redis OSS cluster; its other name is node group [[6]].
- One node in each shard is the primary, which takes the writes; the other nodes, up to five, are replicas [[6]] [[21]].
- An application can read from any node in a shard, so replicas share the work of answering reads [[6]].
- Replication is asynchronous: replicas get each change after the primary makes it, so they can be a bit behind [[22]].
- Replication lag is how far behind the primary a replica is at a given moment.
- If a shard has no replicas and its primary fails, all of the data in that shard is lost [[21]].
- Memcached has no replicas; a Memcached cluster splits its data across its nodes instead, up to 60 of them [[6]].

### What is cluster mode?

![With cluster mode disabled, one shard holds all the data; with it enabled, each of three shards holds a third](img/elasticache-cluster-mode.svg)

*Fig. 7. With cluster mode enabled, the data is split across several shards.*

- Cluster mode is a Valkey and Redis OSS setting that decides whether a cluster can split its data across shards [[21]].
- With cluster mode disabled, the cluster has exactly one shard, and every node holds all of the data (Fig. 7) [[22]].
- With cluster mode enabled, a cluster can have up to 500 shards, and each one holds part of the data (Fig. 7) [[21]].
- Splitting the data lets a cluster hold more than one node's memory can, and spreads writes over several primaries.
- A cluster has a default quota, or limit, of 90 nodes, counting the primary and replicas of every shard [[22]].
- With 90 nodes, you can have 90 shards with no replicas or 15 with five each; for more, request a quota increase [[22]].
- With cluster mode disabled, an application uses the primary endpoint for writes and the reader endpoint for reads [[18]].
- With cluster mode enabled, an application uses one configuration endpoint for both reads and writes [[18]].

### How does Multi-AZ with automatic failover work?

- Multi-AZ keeps at least one replica in a different AZ from the primary, so losing one AZ doesn't stop the cache [[20]].
- Automatic failover means that ElastiCache replaces a failed primary with a replica, without any action from you [[20]].
- ElastiCache promotes the replica with the least replication lag, so it becomes the new primary (Fig. 8) [[20]].

![Before: the primary in AZ 1 fails. After: the replica in AZ 2 is the primary, and AZ 1 has a new replica](img/elasticache-failover.svg)

*Fig. 8. A replica becomes the primary, and a new replica replaces the failed node.*

- Writes can resume as soon as the replica is promoted, which typically takes just a few seconds [[20]].
- The primary endpoint then leads to the new primary, so an application that uses it needs no changes [[20]].
- ElastiCache also creates a new replica in the AZ of the failed primary, and replicas sync with the new primary (Fig. 8) [[20]].
- A failover can lose a small amount of data: the last writes that hadn't reached the promoted replica yet [[20]].
- Automatic failover is always on with cluster mode enabled; with it disabled, AWS recommends turning on Multi-AZ [[20]].

### How does a node-based cluster scale?

| Way to scale | When to use it | Does it need cluster mode enabled? |
| --- | --- | --- |
| Change to a larger node type | Each node needs more memory or computing power | No |
| Add replicas to a shard | The cluster gets more reads than its nodes can handle | No |
| Add shards to the cluster | The data doesn't fit in one shard, or one primary can't handle all the writes | Yes, because without it a cluster has only one shard |

- Vertical scaling changes the node type, so each node has more or less memory and computing power [[23]].
- Horizontal scaling changes the number of nodes, by adding or removing replicas or whole shards [[21]].
- Adding replicas helps with reads; adding shards helps with writes, because each shard has its own primary [[21]].
- With cluster mode enabled, a cluster can keep serving requests while it scales in either direction [[23]].
- Auto Scaling adds or removes shards or replicas for you, to follow a target, such as CPU use, or a schedule [[24]].
- Auto Scaling works only with Valkey and Redis OSS clusters that have cluster mode enabled [[24]].
- A Memcached cluster scales by adding or removing nodes; changing its node type clears the cached data [[27]].

### What is Global Datastore?

- Global Datastore is an ElastiCache feature that copies a node-based cluster to clusters in other AWS Regions [[25]].
- A global datastore has one primary cluster and secondary clusters in up to two other Regions (Fig. 9) [[26]].
- The primary cluster takes reads and writes; the secondary clusters take only reads (Fig. 9) [[25]].

![A primary cluster in Region 1 copies its changes to read-only secondary clusters in Regions 2 and 3](img/elasticache-global-datastore.svg)

*Fig. 9. A primary cluster copies its changes to secondary clusters in other Regions.*

- Changes are copied asynchronously, so a secondary cluster can be slightly behind the primary cluster [[25]].
- Applications in another Region can read from the secondary cluster there, which is faster than reading from afar [[25]].
- Global Datastore also helps with disaster recovery: a secondary cluster can take over if a whole Region has problems [[25]].
- There is no automatic failover between Regions; you promote a secondary cluster to primary yourself [[26]].

### How do nodes, shards and clusters differ?

| Level | What it is | Which data it holds | Why add another one |
| --- | --- | --- | --- |
| Node | One server with its own RAM | A full copy of its shard's data | To handle more reads, or to take over if the primary fails |
| Shard | A group of one to six nodes: a primary and up to five replicas | All of the cluster's data if it's the only shard; otherwise, a part of it | To hold more data or handle more writes |
| Cluster | The whole cache, made of one or more shards | All of the data in the cache | To have a separate cache, for example for another application |

| Level | Can it be spread across several AZs? | Can it be spread across several Regions? |
| --- | --- | --- |
| Node | No, a node runs in one AZ | No, a node runs in one Region |
| Shard | Yes, each of its nodes can be in a different AZ | No, all of its nodes are in one Region |
| Cluster | Yes, the nodes of all its shards can be in different AZs | No, all of its shards are in one Region |
| Global datastore | Yes, each of its clusters can use several AZs | Yes, it links one primary cluster to secondary clusters in up to two other Regions |

- In Valkey and Redis OSS, a cluster contains one or more shards, and each shard contains one to six nodes (Fig. 7) [[6]].
- Nodes in the same shard hold the same data; different shards in a cluster hold different parts of the data [[22]].
- For example, a cluster with three shards and two replicas per shard has nine nodes: three in each shard (Fig. 7).
- Spreading a shard's nodes across AZs lets a replica in another AZ take over if the primary's AZ fails (Fig. 8) [[20]].
- A cluster can't span several Regions: all of its shards and nodes must be in the same AWS Region [[6]].
- To keep the data in several Regions, Global Datastore links separate clusters, each in its own Region (Fig. 9) [[25]].
- In a Memcached cluster, the data is split directly across the nodes, so each node holds a different part [[6]].

## Backups and security

### How do backups work?

- A backup, or snapshot, is a copy of all the data in a cache, plus metadata: details about the cache itself [[28]].
- ElastiCache stores every backup in Amazon S3, which keeps it safe outside the cache's memory (Fig. 10) [[28]].
- Automatic backups run once a day, and ElastiCache deletes each one after the number of days you choose, up to 35 [[29]].
- Manual backups are ones you take at any time; they stay until you delete them, even if you delete the cache [[30]].
- Restoring a backup creates a new cache that starts with the saved data, instead of starting empty (Fig. 10) [[29]] [[31]].
- Backups work with Valkey, Redis OSS and serverless Memcached, but not with node-based Memcached clusters [[28]].
- Backing up a serverless cache doesn't slow it down, but backing up a node-based cluster can [[28]].
- In a node-based cluster, AWS recommends backing up from a replica, so the primary keeps its full speed [[28]].

![Backing up a cache to Amazon S3 and restoring it into a new cache](img/elasticache-backup-restore.svg)

*Fig. 10. A backup is saved in Amazon S3, and restoring it creates a new cache.*

### How is data encrypted in transit and at rest?

- Encryption scrambles data so that only someone with the right key can read it, even if others get a copy.
- Encryption in transit protects data as it moves between the app and the cache, or between nodes (Fig. 11) [[32]].
- ElastiCache encrypts data in transit with TLS, the same protocol that protects HTTPS websites [[32]].
- Encryption at rest protects data written to disk, including the backups stored in Amazon S3 (Fig. 11) [[33]].
- Encryption at rest uses a key managed by the service, or one you create and control in AWS KMS [[33]].
- Serverless caches always use both kinds of encryption; on most node-based clusters, you choose [[32]] [[33]].
- Encryption at rest can be turned on only when you create a cluster, so decide before you create it [[33]].
- Node-based Memcached clusters can use encryption in transit, but they don't support encryption at rest [[32]] [[33]].

![Encryption in transit between the app and the nodes, and encryption at rest for disks and backups](img/elasticache-encryption.svg)

*Fig. 11. Where each kind of encryption protects the data.*

### How do clients sign in to a cache?

- Signing in, or authenticating, means that a client proves who it is before the cache accepts its commands.
- Valkey and Redis OSS caches have two ways to control access: the AUTH command and role-based access control [[34]] [[35]].
- AUTH uses one password for the whole cluster, and every client that has it gets full access to the data [[35]].
- Role-based access control (RBAC) creates separate users, and sets which commands and keys each can use [[35]].
- RBAC has replaced AUTH, and it's the only way to control access to a serverless cache [[34]] [[35]].
- An RBAC user signs in with a password or with IAM authentication, which uses an AWS identity such as a role [[35]] [[36]].
- IAM authentication replaces the long-lived password with a temporary token that is valid for 15 minutes [[36]].
- AUTH, RBAC and IAM authentication all need encryption in transit to be turned on for the cache [[34]] [[35]] [[36]].

| | AUTH | RBAC with a password | RBAC with IAM |
|---|---|---|---|
| Who signs in | Any client with the shared password | A named user | A named user linked to an AWS identity |
| What the client sends | The cluster's password | The user's own password | A token valid for 15 minutes |
| What it can do | Everything | Only what its user allows | Only what its user allows |
| Where it works | Node-based clusters only | Serverless and node-based | Serverless and node-based |

### How do a VPC and security groups control access?

- A VPC is your own isolated network in AWS, and a subnet is a part of its range of IP addresses [[37]].
- Every node-based cluster runs in a VPC, and each node in a private subnet gets a private IP address [[7]] [[37]].
- A subnet group is the list of subnets, usually private, where ElastiCache can place a cluster's nodes [[38]].
- A security group acts as a firewall: it controls the traffic going in and out of the cache [[37]].
- The usual setup has two security groups: one for the app servers and another for the cache (Fig. 12) [[39]].
- The cache's group has a rule that accepts the app servers' group on the cache's port, such as 6379 for Valkey (Fig. 12) [[39]].
- A new security group has no inbound rules, so it blocks all incoming traffic until you add one [[40]].
- A Valkey serverless cache can instead have a public endpoint, which apps reach over the internet without a VPC [[41]].

![Security groups letting the app server reach the cache and blocking another server](img/elasticache-security-groups.svg)

*Fig. 12. The cache's security group accepts only servers in the app security group.*

## Example architecture

### What does a web app with a cache in front of its database look like?

![A web app in two Availability Zones, with an Application Load Balancer, EC2 instances, ElastiCache and Aurora](img/elasticache-architecture.svg)

*Fig. 13. A web app in two Availability Zones, with ElastiCache in front of Aurora.*

- In this example, a web app runs on EC2 instances, with a Valkey cache in front of an Aurora PostgreSQL database (Fig. 13).
- An internet gateway connects the VPC to the internet; subnets with a route to it are public, and the rest are private [[43]].
- An Application Load Balancer is the single point of contact for clients; it spreads their requests over the servers [[44]].
- The load balancer uses public subnets in two Availability Zones, the minimum it needs (Fig. 13) [[44]].
- The servers, cache and database run in private subnets, so clients on the internet can't connect to them directly (Fig. 13).
- Each layer has a copy in both zones, so the app can keep working if one zone fails (Fig. 13) [[42]].
- The cache's primary copies its data to a replica; Aurora's writer and reader share one storage volume (Fig. 13) [[22]] [[46]].
- The cache and the database accept only the servers, on ports 6379 for Valkey and 5432 for PostgreSQL (Fig. 13) [[39]] [[47]].
- For more on these rules, see [How do a VPC and security groups control access?](#how-do-a-vpc-and-security-groups-control-access)

### How does a read request flow through it?

![Five numbered steps of a read request: client, load balancer, web app, cache, and the database on a cache miss](img/elasticache-read-request.svg)

*Fig. 14. A read request that misses the cache; on a hit, steps 4 and 5 don't happen.*

- Step 1: The client asks for a page, such as a product page, and the request reaches the load balancer over HTTPS (Fig. 14).
- Step 2: The load balancer forwards the request to one of the EC2 instances that run the web app (Fig. 14) [[44]].
- Step 3: The app looks for the product in the cache first; on a cache hit, it doesn't need the database (Fig. 14) [[19]].
- Step 4: On a cache miss, the app reads the product from the Aurora database, which takes longer (Fig. 14) [[19]].
- Step 5: The app then stores a copy in the cache with a TTL, so the next request for that product is a hit (Fig. 14) [[19]].
- With the product data in hand, the app builds the page and returns it to the client through the load balancer.
- The app does this work, not ElastiCache: the cache and the database never connect to each other (Fig. 14).
- This flow uses lazy loading; see [What is lazy loading?](#what-is-lazy-loading)

### How does the app store user sessions in the cache?

![Server 1 saves a session in the cache after sign-in, and server 2 reads it for the next request](img/elasticache-user-sessions.svg)

*Fig. 15. One server saves the session, and another server reads it for the next request.*

- A session is the data an app keeps about a user between requests, such as login details or a shopping cart [[2]].
- By default, the load balancer picks a server for each request, so a user's requests can reach different servers [[45]].
- If each server kept sessions in its own memory, a user could seem signed out when another server gets their request.
- Steps 1 to 3: When a user signs in, the server that gets the request saves the session in the cache under a session ID (Fig. 15).
- The server also sends the session ID to the browser in a cookie, a bit of data that the browser returns each time.
- Steps 4 to 6: The next request brings the cookie, so any server can use its ID to read the session from the cache (Fig. 15).
- A TTL on each session signs out inactive users, if the app restarts the TTL on every request.
- Sessions may exist only in the cache, so a replica matters: it keeps a copy if the primary fails [[2]] [[20]].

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
    - What is session data, and why keep it in a central store?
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
    - What is a shard, and what do its nodes do?
    - How does Memcached split its data?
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
    - Which endpoint do you use with cluster mode disabled or enabled?
19. [ElastiCache User Guide: Caching strategies][19]
    - What are lazy loading and write-through, and what are the pros and cons of each?
    - What is a TTL, and what does it not guarantee?
    - Why combine the strategies?
20. [ElastiCache User Guide: Minimizing downtime by using Multi-AZ][20]
    - What does Multi-AZ require, and when is automatic failover always on?
    - What happens when a primary fails, and how long does it take?
    - Can a failover lose data, and does the application need changes?
21. [ElastiCache User Guide: Cluster mode disabled vs. enabled][21]
    - How many shards and replicas can each kind of cluster have?
    - What can you add or remove in each one?
    - What happens to a shard without replicas when its node fails?
22. [ElastiCache User Guide: Understanding replication][22]
    - How do changes reach the replicas?
    - What does each node hold, and what is the default node limit?
23. [ElastiCache User Guide: Scaling clusters with cluster mode enabled][23]
    - What are horizontal and vertical scaling?
    - Can a cluster serve requests while it scales?
24. [ElastiCache User Guide: Auto Scaling Valkey and Redis OSS clusters][24]
    - What does Auto Scaling add or remove, and what does it follow?
    - Which clusters can use it?
25. [ElastiCache User Guide: Replication across Regions using global datastores][25]
    - What is Global Datastore, and what is it for?
    - What can the primary and secondary clusters do?
26. [ElastiCache User Guide: Global datastore prerequisites and limitations][26]
    - How many secondary Regions can there be?
    - Is there automatic failover between Regions?
27. [ElastiCache User Guide: Manual scaling for Memcached clusters][27]
    - How does a Memcached cluster scale?
    - What happens to the data when you change the node type?
28. [ElastiCache User Guide: Snapshot and restore][28]
    - What does a backup contain, and where is it stored?
    - Which engines support backups?
    - Do backups affect performance?
29. [ElastiCache User Guide: Scheduling automatic backups][29]
    - How often do automatic backups run, and how long are they kept?
30. [ElastiCache User Guide: Taking manual backups][30]
    - How long is a manual backup kept?
31. [ElastiCache User Guide: Restoring from a backup into a new cache][31]
    - What can you restore a backup into?
32. [ElastiCache User Guide: ElastiCache in-transit encryption (TLS)][32]
    - Which connections does encryption in transit protect?
    - Which caches always use it?
33. [ElastiCache User Guide: At-rest encryption in ElastiCache][33]
    - What does encryption at rest protect, and which keys can it use?
    - When can you turn it on?
34. [ElastiCache User Guide: Authenticating with the Valkey and Redis OSS AUTH command][34]
    - What is AUTH, and what has replaced it?
    - Which caches can use it, and what does it need?
35. [ElastiCache User Guide: Role-Based Access Control (RBAC)][35]
    - How does RBAC differ from AUTH?
    - What can you set for each user?
36. [ElastiCache User Guide: Authenticating with IAM in ElastiCache][36]
    - How does IAM authentication work, and how long is a token valid?
37. [ElastiCache User Guide: Understanding ElastiCache and Amazon VPCs][37]
    - What are a VPC, a subnet and a security group?
    - Which IP addresses do nodes get?
38. [ElastiCache User Guide: Subnets and subnet groups][38]
    - What is a subnet group?
39. [ElastiCache User Guide: Access patterns for a cache in an Amazon VPC][39]
    - How do you let app servers reach a cache?
    - Which port does Valkey use by default?
40. [Amazon VPC User Guide: Security group rules][40]
    - What does a new security group allow in?
41. [ElastiCache User Guide: Create a Valkey serverless cache with a public endpoint][41]
    - Can a cache be reached without a VPC?
42. [Amazon VPC User Guide: Example: VPC with servers in private subnets and NAT][42]
    - Why run servers in two Availability Zones and in private subnets?
43. [Amazon VPC User Guide: Enable internet access using an internet gateway][43]
    - What does an internet gateway do?
    - What makes a subnet public or private?
44. [Elastic Load Balancing User Guide: Application Load Balancers][44]
    - What does an Application Load Balancer do with client requests?
    - How many Availability Zones does it need?
45. [Elastic Load Balancing User Guide: Edit target group attributes][45]
    - Does a user's every request go to the same server by default?
46. [Aurora User Guide: Amazon Aurora DB clusters][46]
    - Do the writer and the readers share the same storage?
47. [Aurora User Guide: Creating an Amazon Aurora DB cluster][47]
    - Which port does Aurora PostgreSQL use by default?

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
[20]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoFailover.html
[21]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Replication.Redis-RedisCluster.html
[22]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Replication.Redis.Groups.html
[23]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/scaling-redis-cluster-mode-enabled.html
[24]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoScaling.html
[25]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Redis-Global-Datastore.html
[26]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Redis-Global-Datastores-Getting-Started.html
[27]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Scaling.Memcached.manually.html
[28]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/backups.html
[29]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/backups-automatic.html
[30]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/backups-manual.html
[31]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/backups-restoring.html
[32]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/in-transit-encryption.html
[33]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/at-rest-encryption.html
[34]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/auth.html
[35]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Clusters.RBAC.html
[36]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/auth-iam.html
[37]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/VPCs.EC.html
[38]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SubnetGroups.html
[39]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/elasticache-vpc-accessing.html
[40]: https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html
[41]: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/serverless-public-endpoints-chapter.html
[42]: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html
[43]: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
[44]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html
[45]: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/sticky-sessions.html
[46]: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.html
[47]: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.CreateInstance.html
