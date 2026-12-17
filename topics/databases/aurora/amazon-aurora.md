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

![Aurora cluster volume: split into 10 GB segments, each holding many pages, and each page holding rows](img/aurora-volume-pages.svg)

- The cluster volume is a single virtual disk, built on SSDs, that every instance in the cluster shares.
- It keeps copies of the data in three Availability Zones (AZs) of one AWS Region. An AZ is one or more separate data centers in a Region.
- Aurora splits the data into 10 GB pieces and stores 6 copies of each piece across the three AZs.
- Each 10 GB piece, or segment, holds many pages, and each page holds rows of a table or entries of an index.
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

## Backups, Backtrack and cloning

### How do automated backups and point-in-time restore work?

![Point-in-time restore builds a new cluster from any time in the retention period; Backtrack rewinds the same cluster, up to 72 hours back](img/aurora-restore-backtrack.svg)

- Aurora backs up every cluster automatically. Automated backups are always on; you can't turn them off.
- Automated backups are continuous and incremental: Aurora keeps saving changes, not a full copy each time.
- Aurora stores automated backups in Amazon S3. Writing them causes no slowdown or pause in the database.
- The backup retention period sets how many days of backups Aurora keeps: from 1 to 35 days.
- The retention period defaults to 7 days in the console, and to 1 day with the AWS CLI or the API.
- Point-in-time restore (PITR) brings back the data as it was at any second within the retention period.
- PITR always creates a new cluster. The original cluster keeps running, unchanged.
- The earliest restorable time is the oldest point you can restore to, at the start of the retention period.
- The latest restorable time is usually about 5 minutes before now, so the newest few minutes can't be restored yet.
- In the console, a restore also creates the writer. With the CLI or API, you add the instances yourself.
- When you delete a cluster, you can keep its automated backups; they still expire at the end of the retention period.

### How are snapshots different from automated backups?

- A DB cluster snapshot is a full copy of the cluster volume at one moment, often called a manual snapshot.
- You take a manual snapshot whenever you want, for example before a risky change or before deleting a cluster.
- Manual snapshots never expire. They stay until you delete them, even after the cluster itself is deleted.
- Automated backups expire at the end of the retention period, and they're deleted with the cluster unless you keep them.
- Automated backups let you restore to any second; a snapshot restores only to the moment it was taken.
- Restoring a snapshot, like PITR, creates a new cluster; the original cluster isn't changed.
- You can copy a manual snapshot to another Region, and share it with up to 20 other AWS accounts.
- Aurora's automated backups can't be copied to another Region automatically, so a snapshot copy is the way to do that.
- Automated backup storage is free up to the size of the cluster volume. Beyond that, you pay per GB-month.
- A manual snapshot is free while it's within the retention period. After that, it's charged per GB-month.
- AWS recommends taking a final snapshot before deleting a cluster, even if you keep its automated backups.

### What is Backtrack, and which engine supports it?

- Backtrack rewinds a cluster to an earlier time, in place: it's the same cluster, with no new one created.
- Backtrack works only with Aurora MySQL (versions 2, 3 and 8.4). Aurora PostgreSQL doesn't support it.
- Backtrack is useful to undo a mistake quickly, such as a `DELETE` without a `WHERE` clause.
- A backtrack takes minutes. Restoring a large database with PITR or from a snapshot can take hours.
- The backtrack window is how far back you can rewind a cluster. You set it, up to 72 hours.
- You can enable Backtrack only when you create a cluster or restore one from a snapshot, not on an existing cluster.
- To keep the history, Aurora stores change records, which are charged by the hour.
- Backtracking causes a short disruption to the instances, so stop or pause applications first.
- Backtrack doesn't replace backups: it covers at most 72 hours, and it changes the cluster you rewind.
- Backtrack is available only in some Regions, so check the list before you plan on it.

### What is database cloning?

![Aurora cloning: right after cloning, the source and clone share all pages; when the clone changes a page, only that page gets a new copy](img/aurora-clone.svg)

- A clone is a new Aurora cluster that starts with the same data as the source cluster.
- A page is a fixed-size block of data: 16 KB in Aurora MySQL and 8 KB in Aurora PostgreSQL.
- A clone starts out sharing the source's data pages instead of making its own copy of them.
- Aurora uses copy-on-write: a page is copied only when the source or the clone changes it.
- Because no data is copied at first, a clone is faster to create and uses less space than restoring a snapshot.
- You pay extra storage only for changed pages. Pages that are still shared are charged once, to the source.
- The source and the clone are separate: changes in one don't show up in the other.
- Clones are useful for testing changes, trying new settings, or running heavy reports away from the source.
- A cluster can have up to 15 copy-on-write clones. After that, each new clone is a full copy of the data.
- A clone must be in the same Region as the source, but you can share it with other AWS accounts.
- A clone can itself be the source of more clones, so you can clone a clone again.

## Storage configurations and cost

### What are Aurora Standard and Aurora I/O-Optimized?

![Aurora Standard charges for instances, storage and each I/O request; Aurora I/O-Optimized charges more for instances and storage but nothing for I/O](img/aurora-storage-cost.svg)

- A storage configuration sets how Aurora bills a cluster's storage: either Aurora Standard or Aurora I/O-Optimized.
- An I/O operation is one read from or write to the cluster volume, which Aurora performs as the database runs queries.
- Aurora Standard charges for the DB instances, the storage used, and every I/O, at a rate per million requests.
- Aurora I/O-Optimized charges only for the DB instances and storage; read and write I/O operations are free.
- In exchange, Aurora I/O-Optimized has higher prices per instance-hour and per GB-month of storage than Aurora Standard.
- Aurora Standard is the default when you create a cluster with the AWS CLI or API, where it's called `aurora`.
- Aurora Standard works with every Aurora MySQL and Aurora PostgreSQL version.
- Aurora I/O-Optimized needs a recent version, such as Aurora MySQL 3.03.1 or Aurora PostgreSQL 13.10 and higher.
- The storage configuration applies to the whole cluster, provisioned and Aurora Serverless v2 instances alike.
- Reserved Instances, a discount for committing to 1 or 3 years, apply to both Aurora storage configurations.
- With Aurora I/O-Optimized, a global database still pays for the write I/O it replicates to other Regions.
- Prices for backups, snapshots and Backtrack are the same under both Aurora storage configurations.

### When is each one cheaper?

- AWS's rule of thumb compares the I/O charges with the whole Aurora bill: instances, storage and I/O together.
- Aurora I/O-Optimized can lower costs when I/O is 25% or more of the total Aurora bill.
- AWS says Aurora I/O-Optimized can save up to 40% for such I/O-heavy workloads.
- Aurora Standard is usually cheaper when I/O is less than 25% of the total Aurora bill.
- Aurora I/O-Optimized also makes costs predictable: a burst of I/O no longer raises the bill.
- To decide for a real workload, AWS suggests comparing instance, storage and I/O costs under both configurations.

### How often can you switch between them?

![You can switch an Aurora cluster from Standard to I/O-Optimized once every 30 days, and back to Standard at any time](img/aurora-storage-switch.svg)

- You can change the storage configuration of an existing Aurora cluster; there's no need to create a new cluster.
- You can switch an Aurora cluster from Standard to I/O-Optimized once every 30 days.
- You can switch an Aurora cluster from I/O-Optimized back to Standard at any time.
- Switching the storage configuration causes no downtime or reboot for most instances, Aurora Serverless v2 included.
- Instances with local NVMe storage, a fast disk attached to the server, need an engine restart: a brief downtime.
- The 30-day limit lets you try Aurora I/O-Optimized for a month, then move back to Standard if it costs more.

## Security and connections

### How is Aurora data encrypted at rest?

![To encrypt an unencrypted cluster, take a snapshot and restore it to a new cluster, choosing a KMS key](img/aurora-encryption-restore.svg)

- Encryption at rest protects stored data: without the key, anyone who gets the disks or backups sees scrambled bytes.
- An encrypted Aurora cluster encrypts all its data, including the cluster volume, logs, automated backups and snapshots.
- Aurora encrypts data with AES-256 as it writes it and decrypts it as it reads, so applications need no changes.
- AWS Key Management Service (KMS) creates and stores the encryption keys that Aurora uses, called KMS keys.
- The KMS key can be an AWS owned key (the default), the AWS managed key `aws/rds`, or a customer managed key you control.
- New Aurora clusters created on or after February 18, 2026, are encrypted by default with an AWS owned key.
- You can't turn off encryption on an encrypted Aurora cluster, and you can't change its KMS key after creating it.
- To encrypt an unencrypted cluster or change its key, restore a snapshot of it to a new cluster, choosing a KMS key.
- For snapshots and copies, see [How are snapshots different from automated backups?](#how-are-snapshots-different-from-automated-backups)

### What is IAM database authentication?

![The application signs a token with its IAM credentials, connects to Aurora over SSL/TLS with it, and Aurora checks the token with IAM](img/aurora-iam-auth.svg)

- IAM database authentication lets you log in to an Aurora database with an IAM identity instead of a database password.
- IAM (Identity and Access Management) is the AWS service that controls who can do what in an AWS account.
- Instead of a password, the client sends an authentication token, signed with its IAM credentials and valid 15 minutes.
- IAM database authentication works with Aurora MySQL and Aurora PostgreSQL; you turn it on for each cluster.
- Connecting with IAM needs two things: an IAM policy that allows it, and a database user set up for IAM.
- With IAM database authentication, traffic is encrypted with SSL/TLS, the standard protocol for data in transit.
- IAM database authentication lets you manage access to many clusters centrally in IAM, not user by user on each one.
- Applications on EC2 can use the instance's IAM role credentials, so no database password is stored on the server.

### How does RDS Proxy work with Aurora?

![Many Lambda functions open short connections to RDS Proxy, which reuses a few connections to the writer and, through a read-only endpoint, to Aurora Replicas](img/aurora-rds-proxy.svg)

- Amazon RDS Proxy is a managed proxy: a service that sits between applications and an Aurora cluster.
- Opening a database connection costs time and memory, so many short ones, as from Lambda functions, can overload Aurora.
- RDS Proxy keeps a pool of open connections and reuses them for one transaction after another: connection pooling.
- Because connections are reused, many application connections share a much smaller number of database connections.
- Most applications need no code changes; they just connect to the RDS Proxy endpoint instead of the cluster endpoint.
- During a failover, RDS Proxy keeps most application connections open and sends them to the new writer.
- RDS Proxy avoids waiting for DNS changes during failover; AWS says it can cut Aurora failover time by up to 66%.
- For how failover itself works, see [What happens when the writer fails?](#what-happens-when-the-writer-fails)
- The default RDS Proxy endpoint sends reads and writes to the writer; a read-only one sends reads to Aurora Replicas.
- For Aurora's own endpoints, see [What are the cluster, reader, custom and instance endpoints?](#what-are-the-cluster-reader-custom-and-instance-endpoints)
- RDS Proxy signs in to Aurora with a secret from AWS Secrets Manager or with IAM, and can require apps to use [IAM](#what-is-iam-database-authentication) too.
- RDS Proxy must be in the same VPC as the Aurora cluster, and it can never be publicly accessible.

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
  - What do Aurora Standard and Aurora I/O-Optimized charge for?
  - At what share of I/O spending is each one cheaper?
  - How often can you switch, and does switching cause downtime?
- [Aurora User Guide: Quotas and constraints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_Limits.html)
  - How big can a cluster volume grow, by engine version?
- [Amazon Aurora FAQs](https://aws.amazon.com/rds/aurora/faqs/)
  - Do existing MySQL and PostgreSQL tools work with Aurora?
  - How many copies of the data does Aurora keep?
  - How are damaged copies repaired?
  - How far behind the writer are Aurora Replicas?
  - How big is a page?
  - How often can you switch to Aurora I/O-Optimized, and back?
  - How much can Aurora I/O-Optimized save, and does it work with Reserved Instances?
  - Do backup, snapshot and Backtrack prices change with Aurora I/O-Optimized?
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
- [Aurora User Guide: Overview of backing up and restoring an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html)
  - Are automated backups continuous, and can you turn them off?
  - What is the retention period, and what is its default?
  - Do backups slow the database, and where are they stored?
  - What are the earliest and latest restorable times?
- [Aurora User Guide: Restoring a DB cluster to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html)
  - Does point-in-time restore create a new cluster?
  - Do you add instances yourself after a restore?
- [Aurora User Guide: Retaining automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.Retaining.html)
  - What happens to automated backups when you delete a cluster?
  - Why take a final snapshot, and can automated backups be copied to another Region?
- [Aurora User Guide: Creating a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_CreateSnapshotCluster.html)
  - Do manual snapshots expire?
- [Aurora User Guide: Understanding Aurora backup storage usage](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-storage-backup.html)
  - How much backup storage is free, and when are snapshots charged?
  - Do manual snapshots survive deleting the cluster?
- [Aurora User Guide: Sharing a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-share-snapshot.html)
  - How many accounts can you share a snapshot with?
- [Aurora User Guide: Copying a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-copy-snapshot.html)
  - Can you copy a snapshot to another Region?
- [Aurora User Guide: Backtracking an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraMySQL.Managing.Backtrack.html)
  - What does Backtrack do, and which engine and versions support it?
  - How far back can it go, and when can you enable it?
  - How fast is it compared with a restore, and does it disrupt the cluster?
  - Is it a replacement for backups, and how is it charged?
- [Aurora User Guide: Cloning a volume for an Aurora DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.html)
  - What is a clone, and how does copy-on-write work?
  - What does a clone cost, and how many can a cluster have?
  - Can a clone be in another Region, or be cloned again?
- [Aurora User Guide: Cross-account cloning](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Clone.Cross-Account.html)
  - Can you share a clone with other AWS accounts?
- [Aurora User Guide: Supported Regions and Aurora DB engines for cluster storage configurations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.Aurora_Fea_Regions_DB-eng.Feature.storage-type.html)
  - Which Aurora versions support Aurora I/O-Optimized?
- [Amazon RDS API Reference: CreateDBCluster](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateDBCluster.html)
  - What is the default storage type for a new Aurora cluster?
- [Amazon Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)
  - What do instances, storage and I/O cost under each configuration?
  - Does a global database still pay for replicated write I/O with Aurora I/O-Optimized?
  - Do Reserved Instances apply to both configurations?
- [Aurora User Guide: Encrypting Amazon Aurora resources](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Overview.Encryption.html)
  - What does Aurora encrypt at rest, and with which algorithm?
  - Are new clusters encrypted by default, and with which key?
  - Can you turn off encryption or change the KMS key?
  - How do you encrypt an unencrypted cluster?
  - What key does a cross-Region snapshot copy need, and which snapshots can't be shared?
- [Aurora User Guide: AWS KMS key management](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Overview.Encryption.Keys.html)
  - What are the AWS owned, AWS managed and customer managed keys?
- [Aurora User Guide: IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.html)
  - What replaces the password, and how long does a token last?
  - Which engines support it, and what are its benefits?
  - When does AWS suggest using it?
- [Aurora User Guide: Creating and using an IAM policy for IAM database access](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.IAMPolicy.html)
  - Which IAM action and resource ARN allow a connection?
- [Aurora User Guide: Connecting to your DB cluster using IAM authentication](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.Connecting.html)
  - How is a token generated, and what happens if it has expired?
- [Aurora User Guide: Creating a database account using IAM authentication](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.DBAccounts.html)
  - How do you set up a database user for IAM in Aurora MySQL and Aurora PostgreSQL?
- [Aurora User Guide: Enabling and disabling IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/UsingWithRDS.IAMDBAuth.Enabling.html)
  - Is it on by default, and when can you turn it on?
- [Aurora User Guide: Amazon RDS Proxy for Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.html)
  - What does RDS Proxy do, and how does it reach the database?
  - Must it be in the cluster's VPC, and can it be public?
  - Which Aurora serverless versions does it work with?
- [Aurora User Guide: RDS Proxy concepts and terminology](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy.howitworks.html)
  - How do connection pooling, reuse and pinning work?
  - What happens to connections during a failover?
  - Is the proxy spread across Availability Zones?
- [Aurora User Guide: Working with Amazon RDS Proxy endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/rds-proxy-endpoints.html)
  - Where do the default and read-only proxy endpoints send connections?
- [Amazon RDS Proxy FAQs](https://aws.amazon.com/rds/proxy/faqs/)
  - How much can RDS Proxy cut failover time, and does it need code changes?
  - Which engines does it support, and how does it help Lambda functions?
- [Amazon RDS Proxy pricing](https://aws.amazon.com/rds/proxy/pricing/)
  - How is RDS Proxy billed for provisioned and serverless Aurora?
