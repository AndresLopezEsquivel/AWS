# Amazon Aurora

## What Aurora is

### What is Amazon Aurora?

- Aurora is a fully managed relational database engine: it stores data in tables, and applications use SQL to read and change it.
- "Fully managed" means AWS runs the hardware, installs the software and takes care of backups for you.
- Aurora is part of Amazon RDS. You create and manage it with the same RDS console, commands and API.
- AWS says Aurora gives up to 6 times the throughput of standard MySQL and PostgreSQL on similar hardware. Throughput is how much work a database finishes per second.

### Which database engines is it compatible with?

- An engine is the database software. Aurora has two editions: Aurora MySQL and Aurora PostgreSQL.
- Each one works like its open-source namesake, so the code, tools and drivers you use with MySQL or PostgreSQL also work with Aurora, with little or no change.
- You pick the edition when you create the database.

### How is Aurora different from Amazon RDS?

- In RDS, each DB instance has its own storage. In Aurora, all the instances share one storage layer: the cluster volume.
- Adding an instance to Aurora copies no data. The new instance connects to the cluster volume, which already holds all the data.
- You don't choose a storage size. The cluster volume grows by itself as data grows, up to 128 or 256 TiB, depending on the engine version.
- When you delete data, the volume shrinks, and you pay only for the space you use.
- Aurora replicas read from the same cluster volume as the main instance, so they are only milliseconds behind it.

### What is a DB cluster?

![Aurora DB cluster: a writer and two replicas in three Availability Zones, sharing one cluster volume with six copies of the data](img/aurora-cluster.svg)

- An Aurora DB cluster is one or more DB instances plus the cluster volume that holds their data.
- A DB instance is a server that runs the database engine. It does the work: it runs queries but stores no data itself.
- Each cluster has exactly one primary instance, also called the writer. It's the only instance that changes data.
- A cluster can also have up to 15 Aurora Replicas: instances that only read data.
- An Aurora database with just one instance is still a cluster.

### What is the cluster volume, and how is it stored across Availability Zones?

- The cluster volume is a single virtual disk, built on SSDs, that every instance in the cluster shares.
- It keeps copies of the data in three Availability Zones (AZs) of one AWS Region. An AZ is one or more separate data centers in a Region.
- Aurora splits the data into 10 GB pieces and stores 6 copies of each piece across the three AZs.
- Aurora keeps scanning the copies for errors and repairs them automatically.
- The volume keeps all these copies however many instances the cluster has, even with only one instance.

## Replicas, endpoints and failover

### What are the writer instance and Aurora Replicas?

- The writer (primary instance) runs every statement that changes data or the database's structure, such as `INSERT`, `UPDATE` or `CREATE TABLE`.
- Aurora Replicas only read. Use them to spread read work, such as reports or searches, away from the writer.
- All instances read the same cluster volume (see [What is the cluster volume, and how is it stored across Availability Zones?](#what-is-the-cluster-volume-and-how-is-it-stored-across-availability-zones)), so replicas don't keep their own copy of the data.
- Replica lag is how far a replica is behind the writer. It's usually well under 100 milliseconds, and grows when data changes fast.
- Replicas are also the standby instances: if the writer fails, one of them takes its place.

### How many Aurora Replicas can a cluster have?

- A cluster can have up to 15 Aurora Replicas, plus the one writer (see [What is a DB cluster?](#what-is-a-db-cluster)).
- You can spread the replicas across the Availability Zones that the cluster uses.
- AWS recommends placing the writer and at least one replica in different AZs, so the database survives the loss of one AZ.
- For a replica that will take over from the writer, AWS recommends the same instance class (size) as the writer.

### What are the cluster, reader, custom and instance endpoints?

![Aurora endpoints: the cluster endpoint points to the writer, the instance endpoint to one replica, the reader endpoint to all replicas, and a custom endpoint to a chosen group](img/aurora-endpoints.svg)

- An endpoint is a hostname that applications use to connect to the database. Aurora gives you several, each pointing to different instances.
- The cluster endpoint (or writer endpoint) always points to the current writer. Use it for anything that changes data.
- The reader endpoint spreads connections across the Aurora Replicas. It balances connections, not single queries: every query on one connection goes to the same replica.
- If the cluster has no replicas, the reader endpoint connects to the writer.
- A custom endpoint points to a group of instances you choose, such as larger replicas for reports. A cluster can have up to 5.
- An instance endpoint points to one specific instance. It's mainly for finding problems on that instance; for special jobs, AWS recommends custom endpoints instead.
- Every instance has one instance endpoint, the writer included. Unlike the cluster and reader endpoints, it doesn't switch to another instance if its instance becomes unavailable.

### What happens when the writer fails?

![Aurora failover: the writer fails, Aurora promotes the tier-0 replica to writer, and the cluster endpoint follows it](img/aurora-failover.svg)

- Failover is how Aurora replaces a failed writer. It happens automatically.
- With replicas: Aurora promotes one replica to be the new writer (see [What are failover priority tiers?](#what-are-failover-priority-tiers)). Service is usually back in under 60 seconds, often under 30.
- The cluster endpoint then points to the new writer, so applications reconnect to the same hostname.
- During failover, reads and writes sent to the writer fail for a short time, so applications should retry.
- Without replicas: Aurora recovers the writer in the same AZ, which usually takes under 10 minutes. Promoting a replica is much faster.
- If the whole AZ fails and no instance runs in another AZ, you must create new instances in another AZ yourself.

### What are failover priority tiers?

- Each replica has a priority tier, from 0 (highest) to 15 (lowest). It decides which replica Aurora promotes first.
- Aurora promotes the replica with the highest priority, that is, the lowest tier number.
- If several replicas share that tier, Aurora picks the largest one. If they're also the same size, it picks any of them.
- After five failed promotion attempts, Aurora stops using the tiers.
- Give tier 0 to a replica in another AZ, the same size as the writer, so the best replacement goes first.

## Aurora Serverless v2

### What is Aurora Serverless v2?

![Vertical and horizontal scaling: Serverless v2 grows one writer from 2 to 16 ACUs, while horizontal scaling adds readers and keeps one writer](img/aurora-vertical-horizontal.svg)

- Aurora Serverless v2 is an on-demand, autoscaling way to run Aurora instances.
- Each instance's capacity grows and shrinks with the workload by itself.
- With a provisioned instance, you pick a fixed instance class (size).
- With Serverless v2, you pick the `db.serverless` instance class and a capacity range instead.
- Scaling happens while connections and transactions are open, usually with no pause in processing.
- This is vertical scaling: each instance gets bigger or smaller, and the number of instances doesn't change.
- Adding readers is horizontal scaling, which you do yourself or with Aurora Auto Scaling.
- You pay only for the capacity you use. Usage is measured per second and charged in ACU-hours.
- Storage works as in any Aurora cluster: the instances share the cluster volume (see [What is the cluster volume, and how is it stored across Availability Zones?](#what-is-the-cluster-volume-and-how-is-it-stored-across-availability-zones)).

### What is an Aurora capacity unit (ACU)?

![Aurora Serverless v2 scaling: capacity rises and falls in steps with the workload, stays under the maximum, and pauses at 0 ACUs after a quiet period](img/aurora-serverless-scaling.svg)

- An ACU is the unit of Serverless v2 capacity: about 2 GiB of memory, with matching CPU and networking.
- You set a minimum and a maximum number of ACUs for the cluster. Each Serverless v2 instance stays within that range.
- The range goes from 0 to 384 ACUs. Older engine versions have a lower maximum: 128 or 256.
- Capacity changes in steps as small as 0.5 ACU. The larger the current capacity, the larger the steps.

### Can it scale down to zero?

![A paused Serverless v2 cluster: the instances at 0 ACUs cost nothing, while the cluster volume that keeps the data is still charged](img/aurora-serverless-paused.svg)

- Setting the minimum capacity to 0 ACUs lets an instance pause when it's idle. This is called auto-pause.
- It needs Aurora MySQL 3.08.0 or later, or Aurora PostgreSQL 13.15, 14.12, 15.7, 16.3 or later.
- On older versions, the minimum is 0.5 ACU.
- An instance with no user connections pauses after an idle time you choose: from 5 minutes (the default) to 1 day.
- While it's paused, you pay nothing for its capacity (compute), but you still pay for storage.
- The cluster volume keeps your data whether the instances run or not (see [What is the cluster volume, and how is it stored across Availability Zones?](#what-is-the-cluster-volume-and-how-is-it-stored-across-availability-zones)).
- A new connection resumes it, usually in about 15 seconds, or 30 seconds or more after a pause of over a day.
- Some things keep an instance awake, such as an RDS Proxy connected to it, or a provisioned writer in the same cluster.

### Can serverless and provisioned instances share a cluster?

- A cluster with both serverless and provisioned instances is called a mixed-configuration cluster.
- Either kind can be the writer or a reader.
- For example, a provisioned writer with serverless readers, or a serverless writer with provisioned readers.
- Serverless readers in priority tiers 0 and 1 (see [What are failover priority tiers?](#what-are-failover-priority-tiers)) never shrink below the writer's size.
- That way, they can take over from the writer after a failover.
- Serverless readers in tiers 2 to 15 scale on their own. If one becomes the writer, it may first need to scale up.

### When does serverless fit better than provisioned?

- Serverless fits workloads whose size changes or isn't known yet:
  - traffic with sudden peaks or that's hard to predict;
  - new applications, before you know how big they'll get;
  - development and test databases, which scale down when nobody uses them;
  - multi-tenant applications, such as one cluster per customer, where quiet clusters cost little.
- Provisioned fits steady workloads you can size in advance. Changing its class causes a short outage.
- A mixed cluster can combine both, such as a provisioned writer for steady traffic and serverless readers for peaks.

## Aurora Global Database

### What is a global database?

![Aurora global database: the primary Region's cluster volume replicates to read-only clusters in two secondary Regions](img/aurora-global-database.svg)

- An Aurora global database is one database spread over several AWS Regions, each with its own Aurora cluster.
- The primary Region holds the primary cluster: the only cluster that writes, that is, changes data.
- Each secondary Region holds a read-only secondary cluster. Apps there read nearby data, with low latency.
- Aurora copies the data at the storage level: from the primary's cluster volume to each secondary's volume.
- The copying uses dedicated AWS infrastructure, not the database engine, so it barely slows the primary cluster.
- Each secondary cluster has its own cluster volume, with its own copies of the data in that Region (see [What is the cluster volume, and how is it stored across Availability Zones?](#what-is-the-cluster-volume-and-how-is-it-stored-across-availability-zones)).
- The global writer endpoint is one hostname that always points to the writer of the current primary cluster.
- The global writer endpoint keeps its name after a switchover or failover, but apps must reconnect, like with any DNS name.
- With write forwarding, a secondary cluster can accept writes and send them on to the primary cluster.

### How many secondary Regions can it have?

- A global database has one primary Region and up to 10 secondary Regions, so 11 Regions in all.
- A secondary cluster can have up to 16 read-only instances, one more than a single cluster's 15 replicas.
- A global database works only in some Regions, and only with some engine versions and instance classes.

### How fast does data reach the other Regions?

- Data usually reaches the secondary Regions in under 1 second after the primary cluster writes it.
- This delay is called replication lag. CloudWatch shows it as the `AuroraGlobalDBRPOLag` metric, in milliseconds.
- Because of this lag, a read in a secondary Region may not yet see the newest writes.

### What is the difference between a switchover and a failover?

![Switchover and failover: a switchover waits for the data and loses nothing; a failover doesn't wait and may lose writes](img/aurora-global-switchover-failover.svg)

- A switchover and a failover both make a secondary cluster the new primary of the global database.
- A switchover waits for the secondary to have all the data first; a failover doesn't.
- A switchover is planned: you use it while all Regions are healthy, such as for maintenance or a recovery test.
- In a switchover, Aurora waits until the chosen secondary has all the data, then makes the old primary read-only.
- A switchover loses no data. On recent engine versions, writes are usually back in under 30 seconds.
- After a switchover, the old primary becomes a secondary, so the global database keeps the same Regions.
- A failover is unplanned: you use it when the primary Region has an outage, to write in another Region.
- In a failover, Aurora doesn't wait for the data, so writes not yet copied to the secondary can be lost.
- In a failover, the chosen secondary usually takes over in a few minutes. AWS recommends managed failover for outages.
- When the old primary Region is healthy again, Aurora adds it back as a secondary.
- AWS used to call a switchover a "managed planned failover", so older guides may use that name.
- Switchover and managed failover need the same major and minor engine version in all clusters.

### How does it help with disaster recovery (RPO and RTO)?

- Disaster recovery means bringing a service back after a big failure, such as the loss of a whole Region.
- The recovery point objective (RPO) is how much recent data you can afford to lose, measured in time.
- The recovery time objective (RTO) is how long the service can be down before it's working again.
- A global database survives the loss of a whole Region: a secondary Region takes over and accepts writes.
- With a failover, the RPO is usually a few seconds: the replication lag at the moment of the outage.
- The RTO is usually a few minutes in the AWS docs. AWS's product page says under 1 minute.
- In Aurora PostgreSQL, the `rds.global_db_rpo` parameter sets the most lag allowed, in seconds (20 at least).
- If every secondary falls further behind than that, the primary pauses commits until one catches up.
- A switchover has an RPO of 0, but it needs a healthy primary, so it fits tests, not real outages.
- Within one Region, failover to a replica handles the loss of an instance or an AZ (see [What happens when the writer fails?](#what-happens-when-the-writer-fails)).

## Sources

- [Aurora User Guide: What is Amazon Aurora?](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
  - What is Aurora, and is it part of RDS?
  - Which engines is it compatible with?
  - How much faster is it than MySQL and PostgreSQL?
- [Aurora User Guide: Amazon Aurora DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.html)
  - What is a DB cluster made of?
  - What do the writer and Aurora Replicas do, and how many replicas can a cluster have?
  - Is a one-instance database still a cluster?
- [Aurora User Guide: Amazon Aurora storage](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html)
  - What is the cluster volume, and how many AZs does it use?
  - Does adding an instance copy data?
  - Does the volume grow and shrink by itself, and what do you pay for?
  - Does replication depend on the number of instances?
- [Aurora User Guide: Quotas and constraints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_Limits.html)
  - How big can a cluster volume grow, by engine version?
- [Amazon Aurora FAQs](https://aws.amazon.com/rds/aurora/faqs/)
  - Do existing MySQL and PostgreSQL tools work with Aurora?
  - How many copies of the data does Aurora keep?
  - How are damaged copies repaired?
  - How far behind the writer are Aurora Replicas?
- [Aurora User Guide: Replication with Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Replication.html)
  - What do Aurora Replicas do, and how many can a cluster have?
  - How far behind the writer are replicas?
  - Which AZs and instance class should replicas use?
- [Aurora User Guide: Amazon Aurora endpoint connections](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)
  - What does the writer handle?
  - Where does the reader endpoint point during failover?
  - Which endpoints switch to another instance when one becomes unavailable?
- [Aurora User Guide: Cluster endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Cluster.html)
  - Where does the cluster endpoint point, and what happens on failover?
- [Aurora User Guide: Reader endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Reader.html)
  - Does the reader endpoint balance connections or queries?
  - Where does it connect when there are no replicas?
- [Aurora User Guide: Custom endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Custom.html)
  - What is a custom endpoint, and how many can a cluster have?
- [Aurora User Guide: Instance endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Instance.html)
  - What is an instance endpoint for?
  - Does every instance, the writer included, have an instance endpoint?
- [Aurora User Guide: High availability for Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.AuroraHighAvailability.html)
  - What happens when the writer fails, with and without replicas?
  - How long does failover take?
  - How do failover priority tiers work?
  - How should instances be spread across AZs?
- [Aurora User Guide: Using Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)
  - What is Aurora Serverless v2, and how is it billed?
  - Can it scale while transactions are open?
  - Is it vertical or horizontal scaling?
  - Which use cases does it fit?
- [Aurora User Guide: How Aurora Serverless v2 works](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html)
  - What is an ACU, and what capacity range is allowed by engine version?
  - How small are the scaling steps?
  - Can serverless and provisioned instances share a cluster?
  - How do readers in tiers 0 and 1 scale with the writer?
  - When do provisioned clusters fit better?
- [Aurora User Guide: Scaling to zero ACUs with automatic pause and resume](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)
  - Which engine versions can pause at 0 ACUs?
  - How long is the idle time before pausing?
  - What do you pay while paused, and how long does resuming take?
  - What resumes a paused instance, and what keeps it awake?
- [Aurora User Guide: Amazon Aurora Auto Scaling with Aurora Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Integrating.AutoScaling.html)
  - What does Aurora Auto Scaling add or remove?
- [Aurora User Guide: Using Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
  - What is a global database, and how does it replicate?
  - How many secondary Regions and secondary instances can it have?
  - How long does replication usually take, and does it slow the primary?
  - What are its limits on Regions, engine versions and instance classes?
- [Aurora User Guide: Using switchover or failover in Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html)
  - How do a switchover and a managed failover work, and when do you use each?
  - Can either one lose data, and how long do they take?
  - What happens to the old primary Region?
  - What RPO and RTO can you expect, and what does `rds.global_db_rpo` do?
  - How do you track replication lag?
- [Aurora User Guide: Connecting to Amazon Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-connecting.html)
  - What is the global writer endpoint, and does it keep connections open?
  - What does write forwarding do?
- [Amazon Aurora Global Database](https://aws.amazon.com/rds/aurora/global-database/)
  - What RPO and RTO does AWS state for a global database?
