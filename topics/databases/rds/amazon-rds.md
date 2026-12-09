# Amazon RDS

## What RDS is

A relational database stores data in tables of rows and columns, and an
application reads and changes it with SQL. Amazon Relational Database
Service (RDS) runs one for you as a managed service:

| AWS manages | You manage |
|---|---|
| Hardware, operating system installation and patching | Your data and SQL queries |
| Database software installation and patching | Tuning queries for your application |
| Automated backups | |
| High availability and scaling, when you turn them on | |

You have no access to the host operating system; only RDS Custom allows it.

- **Engine:** the database software. RDS supports IBM Db2, MariaDB,
  Microsoft SQL Server, MySQL, Oracle Database and PostgreSQL. Amazon
  Aurora is a separate engine with its own documentation.
- **DB instance:** one isolated database environment, the basic unit of
  RDS.
- **DB subnet group:** the subnets in your VPC, usually private, where RDS
  may place the DB instance. It must cover at least two Availability
  Zones (see "High availability with Multi-AZ").
- **Endpoint:** the DNS name and port that RDS assigns to the DB
  instance, for example `mydb.abc123.us-east-1.rds.amazonaws.com:3306`
  for MySQL. Applications connect to the name, never to an IP address.

## Sizing and storage

A DB instance has two parts that you size separately: the **DB instance
class**, which sets its CPU and memory, and its **storage**, which sets
how much data it holds and how fast it reads and writes.

```mermaid
flowchart TB
  DBI[("DB instance")]
  DBI --> Class["DB instance class<br/>CPU and memory"]
  DBI --> Storage["Storage<br/>size and speed (IOPS)"]
  Class --> M["db.m: general purpose"]
  Class --> R["db.r, db.x, db.z: memory optimized"]
  Class --> T["db.t: burstable, a baseline<br/>with bursts to full CPU"]
  Storage --> GP3["gp3: General Purpose SSD<br/>most workloads"]
  Storage --> IO["io2 Block Express, io1: Provisioned IOPS SSD<br/>I/O-intensive production workloads"]
  Class -. "change it: reboot, downtime" .-> Up1["Bigger or smaller class"]
  Storage -. "grow only, never shrink" .-> Up2["More storage<br/>(by hand or by storage autoscaling)"]
```

**DB instance class** (named like `db.m5.large`: family, generation,
size):

| Family | For |
|---|---|
| `db.m` (general purpose) | A balance of CPU, memory and network; most applications |
| `db.r`, `db.x`, `db.z` (memory optimized) | Memory-intensive workloads |
| `db.t` (burstable) | A baseline CPU level with short bursts to full CPU |

Changing the class is vertical scaling: a bigger or smaller DB instance,
not more of them. RDS reboots the DB instance, so the change causes
downtime. You either apply it immediately or let it wait for the next
maintenance window.

**Storage** is measured in size (GiB) and speed, in IOPS (input/output
operations per second) and throughput (MiB/s):

| Type | Speed | For |
|---|---|---|
| gp3 (General Purpose SSD) | 3,000 IOPS and 125 MiB/s included; more can be set without adding size | Most workloads |
| io2 Block Express, io1 (Provisioned IOPS SSD) | The IOPS you set, up to 256,000 (io2 Block Express) | I/O-intensive production workloads that need consistent speed |

gp2 and io1 are the previous generation; gp3 and io2 Block Express are the
recommended choices. Magnetic storage is deprecated.

- **Storage only grows.** You can increase allocated storage but never
  reduce it.
- **Storage autoscaling** increases storage automatically when free space
  runs low, up to a maximum you set. It never decreases storage.

## Backups and restores

RDS keeps two kinds of backups: **automated backups**, which RDS takes on
its own, and **manual snapshots**, which you take.

```mermaid
flowchart LR
  DB[("DB instance")]
  subgraph Auto["Automated backups (kept 0-35 days)"]
    Snap["Daily snapshot<br/>of the storage volume<br/>(backup window)"]
    Logs["Transaction logs<br/>to Amazon S3<br/>every 5 minutes"]
  end
  Manual["Manual snapshot<br/>(kept until you delete it)"]
  DB --> Snap
  DB --> Logs
  DB -- "you take it" --> Manual
  Snap -- "point-in-time restore:<br/>snapshot + logs up to the chosen time" --> New1[("New DB instance")]
  Logs --> New1
  Manual -- "restore" --> New2[("New DB instance")]
```

**Automated backups** have two parts:

- A daily **snapshot** of the whole storage volume (all databases on the
  DB instance), taken during the **backup window**, a daily time slot.
- The **transaction logs**, the record of every change, uploaded to
  Amazon S3 every five minutes.

Together they allow a **point-in-time restore**: RDS rebuilds the database
as it was at any moment within the **retention period**, the number of
days the automated backups are kept. The retention period ranges from 0
to 35 days; 0 turns automated backups off. The default is 7 days when you
create the DB instance in the console and 1 day through the API or CLI.
For example, with a 7-day retention period you can restore to any moment
in the last 7 days, but not to 10 days ago.

**Manual snapshots** are taken whenever you choose and kept until you
delete them, even after the DB instance is deleted. You can copy a
snapshot to another AWS Region or account, and share a manual snapshot
with up to 20 other AWS accounts.

| | Automated backups | Manual snapshots |
|---|---|---|
| Taken by | RDS, daily, plus transaction logs | You |
| Kept | For the retention period (0-35 days) | Until you delete them |
| Restore to | Any point in time within the retention period | The moment of the snapshot |

**Every restore creates a new DB instance**, with its own endpoint. RDS
never restores over an existing DB instance, so applications must be
pointed to the new endpoint.

When you delete a DB instance, you choose whether to take a **final
snapshot** and whether to keep the automated backups (kept for the
retention period) or delete them. Manual snapshots are never deleted with
the DB instance.

## High availability with Multi-AZ

A single DB instance lives in one Availability Zone; if that zone or the
host fails, the database is down. **Multi-AZ** keeps a copy of the
database in another Availability Zone and switches to it automatically.
RDS offers two forms.

**Where the copies go:** when you create a DB instance, you give RDS a
**DB subnet group**, a set of subnets in your VPC (usually private ones)
where RDS may place it. The subnet group must cover at least two
Availability Zones; AWS recommends one subnet in every Availability Zone
of the Region. RDS places the primary in one subnet and the standby (or
the readers) in subnets in other Availability Zones. A Multi-AZ DB cluster
needs at least three, one for each of its DB instances.

**Multi-AZ DB instance:** one primary and one **standby** in a different
Availability Zone.

```mermaid
flowchart LR
  App["Application"] -- "endpoint (DNS name)" --> P
  subgraph DSG["DB subnet group"]
    subgraph AZa["Availability Zone a"]
      P[("Primary<br/>reads and writes")]
    end
    subgraph AZb["Availability Zone b"]
      S[("Standby<br/>no traffic")]
    end
  end
  P -- "synchronous replication<br/>(every write)" --> S
  P -. "failure: RDS moves the DNS record<br/>to the standby (60-120 s)" .-> S
  style DSG stroke-dasharray: 5 5
```

- **Synchronous replication:** Each write to the primary DB instance is also copied to the standby before it's confirmed. That way, both always have the same data.
- **The standby serves no traffic.** It exists only to take over; it does
  not help with read load.
- **Failover:** the switch from the primary to the standby. RDS changes the
  endpoint's DNS record to point to the standby, so the application keeps
  the same endpoint. It typically takes 60 to 120 seconds.
- An existing Single-AZ DB instance can be converted to Multi-AZ by
  modifying it.

**Multi-AZ DB cluster:** one **writer** and two **readers**, each in its
own Availability Zone, three in total.

```mermaid
flowchart LR
  App["Application"]
  App -- "reads and writes" --> WE["Writer endpoint"]
  App -- "reads" --> RE["Reader endpoint"]
  WE --> W
  RE --> R1
  RE --> R2
  subgraph AZa["Availability Zone a"]
    W[("Writer")]
  end
  subgraph AZb["Availability Zone b"]
    R1[("Reader")]
  end
  subgraph AZc["Availability Zone c"]
    R2[("Reader")]
  end
  W -. "replication" .-> R1
  W -. "replication" .-> R2
```

- **Semisynchronous replication:** a write counts as done once at least
  one reader confirms it.
- **The readers serve read traffic**, through the reader endpoint, and
  are also the standbys.
- **Failover:** RDS promotes the reader with the most recent changes to
  writer; the writer endpoint follows it.
- Available only for MySQL and PostgreSQL.
- Despite the name, it is not Amazon Aurora.

| | Multi-AZ DB instance | Multi-AZ DB cluster |
|---|---|---|
| Copies | Primary + 1 standby (2 AZs) | Writer + 2 readers (3 AZs) |
| Replication | Synchronous | Semisynchronous |
| Standbys serve reads | No | Yes |
| Endpoints | One | Writer and reader |

**What triggers a failover:** an Availability Zone outage, an unhealthy or
unreachable primary host, a failure of its storage, operating system
patching, some modifications you make, or a manual reboot with failover.

## Read replicas

A **read replica** is a read-only copy of a DB instance that takes read
traffic off it. It helps when a database receives many more reads than
writes, which one DB instance can't handle alone.

```mermaid
flowchart LR
  App["Application"]
  App -- "writes (and reads)" --> P
  App -- "reads only" --> RR1
  App -- "reads only" --> RR2
  subgraph R1["Region A"]
    P[("Source DB instance")]
    RR1[("Read replica<br/>own endpoint")]
  end
  subgraph R2["Region B"]
    RR2[("Cross-Region<br/>read replica")]
  end
  P -. "asynchronous replication<br/>(may lag behind)" .-> RR1
  P -. "asynchronous replication<br/>(data transfer charges)" .-> RR2
  RR2 == "promote: becomes a standalone<br/>DB instance (one-way)" ==> SA[("Standalone<br/>DB instance")]
```

- **Asynchronous replication:** a write counts as done on the source
  without waiting for the replicas, which receive it shortly after. A
  replica can therefore lag behind the source; the delay is the
  **replica lag** (CloudWatch metric `ReplicaLag`).
- **The application chooses where to send each query.** A read replica
  is a DB instance with its own endpoint and accepts only reads; writes
  still go to the source.
- **Up to 15 read replicas** per source DB instance.
- **Cross-Region read replicas** live in another AWS Region, to serve
  reads closer to users there or to prepare for a disaster in the source
  Region. Replicating to another Region incurs data transfer charges;
  within the same Region it doesn't.
- **Promotion** turns a read replica into a standalone DB instance that
  accepts writes. It is one-way: replication stops and the instance is
  no longer a replica. It is a manual way to recover if the source fails.
- The source must have automated backups turned on (retention period
  above 0).
- A read replica can itself be a Multi-AZ DB instance.

**Read replicas versus Multi-AZ:** both Multi-AZ DB clusters and read
replicas serve reads from extra copies, but a Multi-AZ DB cluster is built
to survive a failure, and read replicas to handle more reads. They can be
used together: a Multi-AZ DB instance or a Multi-AZ DB cluster can have
read replicas.

| | Multi-AZ DB instance | Multi-AZ DB cluster | Read replicas |
|---|---|---|---|
| Purpose | Survive a failure | Survive a failure, plus some read capacity | Handle more reads |
| Copies | 1 standby | 2 readers | 1 to 15 read replicas, as you choose |
| Location | 2 Availability Zones, same Region | 3 Availability Zones, same Region | Same Region or another Region |
| Replication | Synchronous | Semisynchronous | Asynchronous |
| Serves reads | No | Yes, through one reader endpoint | Yes, each through its own endpoint; the application spreads the reads |
| On failure of the primary | Automatic failover, same endpoint | Automatic failover, the writer endpoint follows | Manual promotion; the application switches to the replica's endpoint |

## Security

Securing a DB instance takes several layers, each answering a different
question:

| Question | Controlled by |
|---|---|
| Who can create, change or delete DB instances? | IAM policies |
| Which computers can reach the DB instance? | The VPC and the DB instance's security group |
| Who can log in to the database? | Database users and passwords, or IAM database authentication |
| Can someone read the data while it travels? | SSL/TLS (encryption in transit) |
| Can someone read the stored data? | Encryption at rest with AWS KMS |

```mermaid
flowchart LR
  Internet["Internet"]
  subgraph VPC["VPC"]
    subgraph AppSG["Security group of the application"]
      App["Application<br/>(EC2 instance)"]
    end
    subgraph DbSG["Security group of the DB instance:<br/>allows the database port<br/>from the application's security group"]
      DB[("DB instance")]
    end
  end
  KMS["KMS key"]
  App -- "SSL/TLS connection;<br/>password or IAM token" --> DB
  Internet -. "no public access,<br/>no matching rule" .-x DB
  KMS -. "encrypts storage, logs,<br/>backups, snapshots" .-> DB
```

**Network access:**

- **Private by default:** inside its VPC, the DB instance has a private IP
  address that isn't reachable from the internet.
- **Security group:** a firewall attached to the DB instance. It allows
  no inbound connections by default; each rule opens a port to an IP
  address range or to another security group. A common pattern is to
  allow the database port only from the application's security group.
- **Public access:** a setting, off unless you turn it on. When on, the
  endpoint resolves to a public IP address from outside the VPC, and all
  subnets in the DB subnet group must be public (routed to an internet
  gateway). The security group still decides who can connect.

**Logging in:**

- **Master user:** the first database user, created with the DB instance.
  RDS can generate its password and store it in **AWS Secrets Manager**,
  a service that keeps secrets and changes (rotates) them; RDS rotates
  this password every seven days by default.
- **IAM database authentication** (MariaDB, MySQL and PostgreSQL): the
  application logs in with an authentication token from IAM instead of a
  password. A token is valid for 15 minutes and is used only to log in.
  It suits applications that shouldn't store database passwords.

**Encryption in transit:** an application can connect to any RDS engine
over SSL/TLS, so the data is encrypted between the application and the DB
instance. To confirm that it's talking to the real DB instance, the client
trusts the RDS certificate authority, downloaded from AWS as a certificate
bundle. Each engine has a setting that rejects connections without SSL/TLS
(for PostgreSQL, the `rds.force_ssl` parameter).

**Encryption at rest:** RDS encrypts the DB instance's storage with an
**AWS KMS key** (a key stored and managed in AWS Key Management Service).

- **What it covers:** the storage, logs, automated backups, snapshots and
  read replicas. Applications need no changes, and the performance impact
  is minimal.
- **Which key:** the AWS managed key `aws/rds` by default, or a customer
  managed key for full control over it. KMS keys belong to one AWS Region.
- **Only at creation:** encryption is chosen when the DB instance is
  created. It can't be turned on later, turned off, or switched to
  another KMS key. An unencrypted snapshot can't be restored as an
  encrypted DB instance either.
- **Encrypting an existing DB instance:** encrypt a copy of a snapshot,
  then restore from it:

```mermaid
flowchart LR
  A[("Unencrypted<br/>DB instance")] -- "1. take a snapshot" --> S1["Unencrypted<br/>snapshot"]
  S1 -- "2. copy it with encryption<br/>(choose a KMS key)" --> S2["Encrypted<br/>snapshot"]
  S2 -- "3. restore it" --> B[("New encrypted<br/>DB instance")]
```

- **Read replicas:** a read replica has the same encryption status as its
  source: an encrypted source can't have an unencrypted read replica, and
  the other way around. In the same Region, an encrypted read replica
  uses the source's KMS key; in another Region, it uses a KMS key from
  that Region.

## RDS Proxy

Each connection to a DB instance uses some of its memory and CPU.
Applications that open many connections, or open and close them often
(such as AWS Lambda functions), can overload a DB instance or hit its
connection limit ("too many connections" errors). **RDS Proxy** sits
between the application and the DB instance and shares a small number of
database connections among many application connections.

```mermaid
flowchart LR
  App["Many application connections<br/>(for example, from Lambda functions)"]
  SM["Secrets Manager<br/>(database credentials)"]
  subgraph VPC["VPC"]
    P["RDS Proxy<br/>(connection pool)"]
    DB[("Primary<br/>DB instance")]
    SB[("Standby<br/>DB instance")]
  end
  App -- "connect to the<br/>proxy endpoint" --> P
  SM -. "credentials" .-> P
  P -- "fewer, reused<br/>connections" --> DB
  P -. "after a failover, same<br/>application connections" .-> SB
```

- **Connection pooling:** the proxy keeps a pool of open database
  connections and reuses them, by default after each transaction. The DB
  instance needs less memory and CPU than with one connection per client.
- **How applications use it:** they connect to the proxy's endpoint
  instead of the DB instance's endpoint.
- **Faster failover:** with a Multi-AZ deployment, the proxy keeps the
  application connections open and sends them to the new primary itself,
  without waiting for the DNS change. This shortens failover time by up
  to 66% for Multi-AZ DB instances. Only connections in the middle of a
  transaction or SQL statement are canceled.
- **Security:** the proxy logs in to the database with credentials
  stored in Secrets Manager, or with IAM database authentication.
  Applications can be required to log in to the proxy with IAM, so they
  don't store database passwords. Connections to the proxy can use TLS.
- **Network:** the proxy must be in the same VPC as the database and is
  never publicly accessible, even when the DB instance is.
- **Managed by AWS:** the proxy runs across multiple Availability Zones
  and scales automatically with the workload.
- **Engines:** RDS for MariaDB, MySQL, PostgreSQL and SQL Server.
- **Cost:** charged per hour for each vCPU of the database it serves.

## Sources

- [What is Amazon Relational Database Service (Amazon RDS)?](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html):
  shared responsibility, supported engines, DB instance definition.
- [DB instances](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.DBInstance.html):
  DNS endpoint, no host access except with RDS Custom.
- [Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html):
  DB subnet groups, public access, security group control.
- [Finding the connection information for an RDS DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.EndpointAndPort.html):
  endpoint and port, MySQL example on port 3306.
- [DB instance classes](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.DBInstanceClass.html)
  and [DB instance class types](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.DBInstanceClass.Types.html):
  what a class determines, the class families.
- [Modifying an Amazon RDS DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.DBInstance.Modifying.html)
  and [Settings for DB instances](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ModifyInstance.Settings.html):
  downtime on a class change, apply immediately or in the maintenance
  window, storage can't be reduced.
- [Amazon RDS DB instance storage](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Storage.html)
  and [Amazon RDS storage types](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.StorageTypes.html):
  gp3 baseline and independent performance, Provisioned IOPS, previous
  generation and deprecated types.
- [Managing capacity automatically with Amazon RDS storage autoscaling](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.Autoscaling.html):
  automatic increases up to a maximum, no decreases.
- [Introduction to backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
  and [Backup retention period](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.BackupRetention.html):
  storage volume snapshots, retention range and defaults.
- [CreateDBInstance](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateDBInstance.html)
  (Amazon RDS API Reference): daily backup window.
- [Restoring a DB instance to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html):
  transaction logs every five minutes, restore within the retention period.
- [Restoring to a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html):
  a restore always creates a new DB instance.
- [Copying a DB snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CopySnapshot.html)
  and [Sharing a DB snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ShareSnapshot.html):
  copies to another Region or account, sharing with up to 20 accounts.
- [Deleting a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html):
  final snapshot, retained automated backups, manual snapshots kept.
- [Configuring and managing a Multi-AZ deployment](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html):
  the two Multi-AZ forms, which standbys serve reads.
- [Multi-AZ DB instance deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html):
  synchronous standby in another Availability Zone, no reads, conversion
  from Single-AZ.
- [Failing over a Multi-AZ DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html):
  failover reasons, DNS record change, 60-120 seconds.
- [Multi-AZ DB cluster deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html)
  and [Connection management for Multi-AZ DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-connection-management.html):
  writer and two readers in three Availability Zones, semisynchronous
  replication, failover to a reader, writer and reader endpoints.
- [Creating a Multi-AZ DB cluster](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/create-multi-az-db-cluster.html):
  DB subnet group covering at least three Availability Zones.
- [Working with DB instance read replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html):
  use cases, asynchronous replication, read-only connections, no charge
  for replication within a Region.
- [Creating a read replica](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Create.html):
  automated backups required on the source, read replica as a Multi-AZ
  DB instance.
- [Monitoring read replication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Monitoring.html):
  the `ReplicaLag` metric.
- [Creating a read replica in a different AWS Region](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.XRgn.html):
  purposes, data transfer charges.
- [Promoting a read replica to be a standalone DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Promote.html):
  promotion is one-way, use for failure recovery.
- [Working with read replicas for Multi-AZ DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_MultiAZDBCluster_ReadRepl.html):
  DB instance read replicas of a Multi-AZ DB cluster.
- [Supported Regions and DB engines for Multi-AZ DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RDS_Fea_Regions_DB-eng.Feature.MultiAZDBClusters.html):
  MySQL and PostgreSQL only.
- [Quotas and constraints for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Limits.html):
  15 read replicas per source.
- [Security in Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html):
  the layers of access control.
- [Controlling access with security groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html):
  no network access by default, rules by address range or security group.
- [Password management with Amazon RDS and AWS Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html):
  generated master user password, rotation every seven days by default.
- [IAM database authentication for MariaDB, MySQL, and PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html):
  authentication tokens, 15-minute lifetime, supported engines.
- [Using SSL/TLS to encrypt a connection to a DB instance or cluster](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)
  and [Using SSL with a PostgreSQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html):
  supported engines, certificate bundle, `rds.force_ssl`.
- [Encrypting Amazon RDS resources](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html)
  and [AWS KMS key management](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.Keys.html):
  what is encrypted, encryption only at creation, the snapshot copy
  workaround, read replica rules, default and customer managed keys.
- [Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)
  and [RDS Proxy concepts and terminology](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.howitworks.html):
  connection pooling and reuse, failover behavior, authentication, same
  VPC and no public access, multiple Availability Zones, automatic
  scaling, engine limitations.
- [Planning where to use RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-planning.html):
  use cases, failover time reduced by up to 66%.
- [Amazon RDS Proxy pricing](https://aws.amazon.com/rds/proxy/pricing/):
  price per vCPU per hour, supported engines.
