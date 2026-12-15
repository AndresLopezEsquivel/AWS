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
