# Awesome-Data-Persistence-Caching

## Top Data Persistence & Caching Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on In-Memory Data Grids (IMDG), Ultra-Low-Latency Key-Value Stores, Distributed Caches, Hybrid DRAM/NVMe Persistence & High-Throughput Storage Engines*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Persistence & Caching**. These tools deliver sub-millisecond read/write throughput, distributed in-memory data grids, write-through/write-behind persistence, semantic LLM caching, and high-availability clustering across cloud-native microservices, real-time analytics, and AI applications.



**Examples** include Oracle Coherence / Persistence, Redis Cloud, Memcached, Hazelcast Platform, Aerospike Cloud, Amazon ElastiCache, Upstash, Dragonfly Cloud, Couchbase Capella, and Apache Ignite / GridGain (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for Redis-compatible high-throughput caches (`Valkey`, `Dragonfly`, `KeyDB`, `Garnet`, `Kvrocks`, `Redict`), distributed in-memory data grids & compute platforms (`Apache Ignite`, `Hazelcast`, `Apache Geode`, `Infinispan`), ultra-fast embedded & persistent key-value engines (`RocksDB`, `ScyllaDB`, `Aerospike CE`, `Couchbase Server`), and caching proxies & semantic AI caches (`Twemproxy`, `Envoy`, `GPTCache`) — ideal for backend engineers, distributed systems architects, and SREs building low-latency persistence stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms



| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon ElastiCache & MemoryDB](https://amazon.com)** | Managed serverless and cluster-based in-memory caching service supporting Valkey, Redis OSS, and Memcached with multi-AZ durability and microsecond read performance. | **$0.012–$0.02/hr** (~$9–$15/mo for `cache.t4g.micro` node) | **750 hrs/mo** of `cache.t3.micro` for 12 months (or **$100–$200** in AWS Free Tier credits for newer accounts) | **~$2T+ Market Cap** (Amazon / AWS ~$100B+ ARR) |
| **[Oracle Coherence & Oracle Persistence Cloud](https://oracle.com)** | Enterprise distributed in-memory data grid and stateful persistence framework providing partitioned caching, ACID transactions, and continuous query observability for mission-critical Java/.NET apps. | **OCI Compute + BYOL/Marketplace** (starts at **~$0.05/hr** on OCI compute) | **30-day free trial** with **$300** OCI credits + Always Free up to **4 Ampere OCPUs & 24 GB RAM** | **~$400B+ Market Cap** (Oracle) |
| **[Redis Cloud (Redis Enterprise)](https://redis.io)** | Fully managed in-memory database and caching cloud featuring active-active geo-distribution, sub-millisecond latency, vector search, and durable AOF/RDB persistence. | **$5/month** ($0.007/hr Essentials plan) | **Always Free:** **30 MB** storage, 100 ops/sec, 30 concurrent connections, 5 GB/mo bandwidth | **~$2B Valuation** ($300M+ ARR) |
| **[Couchbase Capella](https://couchbase.com)** | Cloud-native distributed NoSQL database with a built-in memory-first managed cache, SQL++ querying, full-text search, and mobile edge synchronization. | **$0.15/hr** per node (~$110/mo Basic plan) | **30-day free trial** + **Always Free** tier (1 node, ~8 GB storage, no credit card required) | **~$1.4B Market Cap** ($260.5M ARR) |
| **[Aerospike Cloud](https://aerospike.com)** | Managed real-time NoSQL and Hybrid Memory Architecture (HMA) database delivering predictable sub-millisecond latency at petabyte scale across DRAM, NVMe Flash, and Intel Optane. | **Custom enterprise sizing** (Enterprise Edition / Cloud) | **60-day free trial** for Enterprise/Graph (or **Always Free** Community Edition up to 8 nodes / 2.5 TB) | **~$500M–$1B Est. Valuation** ($40M–$58M Est. ARR) |
| **[Hazelcast Platform (Viridian Cloud)](https://hazelcast.com)** | Unified real-time stream processing and distributed in-memory data grid combining ultra-fast key-value caching, SQL querying, and tiered DRAM/NVMe persistence. | **Pay-as-you-go** Cloud Standard (consumption-based) | **14-day free trial** (1 cluster, **512 MB** / 0.5 GiB storage, single member, auto-pauses after 24h idle) | **~$700M Est. Valuation** ($9M–$32M Est. ARR) |
| **[GridGain Cloud (Managed Apache Ignite)](https://gridgain.com)** | Enterprise managed in-memory computing and distributed database platform built on Apache Ignite with ACID persistence and high-speed SQL/compute co-location. | **$1.98/hr** (Managed Size S `r5.xlarge`) or **$0.11/hr** per attached node | **30-day free trial** for downloadable editions & Nebula cloud sandbox | **$10M–$50M Est. Revenue** ($33.4M+ funding; acquired by MariaDB) |
| **[Dragonfly Cloud](https://dragonflydb.io)** | Managed cloud service built atop the multi-threaded Dragonfly in-memory datastore, providing 25x higher throughput and lower memory footprint than legacy single-threaded caches. | **$36/month** (Flex tier, prorated hourly per GB) | **Free trial** with **$25 in credits** (~3 GB data store for ~1 month, no credit card required) | **~$60M Est. Valuation** ($21M funding) |
| **[Momento Cache](https://gomomento.com)** | Zero-ops serverless caching service engineered for instant auto-scaling, SDK-first developer ergonomics, and fine-grained per-topic/per-item access control. | **$0.018/GiB-hour** (~$13/GB-month Flex capacity) | **Always Free** tier up to **50 GB** data transfer/mo on serverless cache (or trial credits on Flex) | **~$6.3M Est. ARR** ($30M funding) |
| **[Upstash](https://upstash.com)** | Serverless, per-request data platform offering HTTP/REST and RESP-compatible Redis/Valkey caching, vector indexes, and durable multi-region storage for edge and serverless runtimes. | **$0.20 per 100K commands** (Pay-As-You-Go) | **Always Free:** **500K commands/month**, **250 MB** storage, 10 GB/mo bandwidth | **~$1M+ ARR** ($11.9M funding) |



## Open-Source GitHub Projects



- **[Valkey (Linux Foundation)](https://github.com)**  

  The premier community-driven, BSD-licensed open-source fork of Redis backed by AWS, Google Cloud, Oracle, and Ericsson—offering drop-in RESP compatibility, multi-threaded I/O, and AOF/RDB persistence.



- **[Dragonfly](https://github.com)**  

  Modern, shared-nothing multi-threaded in-memory datastore written in C++ fully compatible with Redis and Memcached APIs while delivering dramatically higher throughput and snapshotting speed.



- **[Garnet (Microsoft Research)](https://github.com)**  

  High-performance, extensible remote cache-store from Microsoft Research built on .NET and Tsavorite storage engine supporting RESP protocol, tiered DRAM/SSD persistence, and low tail latency.



- **[Memcached](https://github.com)**  

  Battle-tested, ultra-lightweight distributed memory object caching system engineered for extreme simplicity, multi-threaded slab allocation, and horizontal scale-out.



- **[Apache Ignite](https://github.com)**  

  Distributed database, caching, and processing platform built from the ground up for linear scalability, durable native persistence, ANSI-99 SQL, and ACID transactions.



- **[Hazelcast (Open Source)](https://github.com)**  

  Distributed in-memory compute and data grid platform providing partitioned maps, distributed locks, event listeners, and streaming pipelines for JVM and polyglot clients.



- **[Apache Kvrocks](https://github.com)**  

  Distributed key-value NoSQL database built atop RocksDB and compatible with the Redis protocol—ideal for storing datasets far larger than available RAM on low-cost SSDs.



- **[ScyllaDB](https://github.com)**  

  Ultra-low-latency, shard-per-core distributed NoSQL database written in C++ featuring an integrated row-level cache and Cassandra/DynamoDB API compatibility.



- **[RocksDB (Meta)](https://github.com)**  

  Embeddable, high-performance persistent key-value storage engine optimized for fast flash/NVMe storage using Log-Structured Merge-trees (LSM)—powering countless distributed databases.



- **[KeyDB (Snap Inc.)](https://github.com)**  

  High-performance, multi-threaded fork of Redis featuring active-active replication, FLASH storage tiering, subkey expiration, and full Redis module compatibility.



- **[Infinispan (Red Hat)](https://github.com)**  

  Distributed, highly available key-value NoSQL datastore and in-memory data grid supporting JCache, Hot Rod, RESP, Memcached, and persistent cache stores.



- **[Couchbase Server (Community Edition)](https://github.com)**  

  Memory-first distributed document and key-value database uniting an integrated sub-millisecond object cache with durable disk persistence and SQL++ queries.



- **[Aerospike Server (Community Edition)](https://github.com)**  

  Real-time, high-throughput NoSQL database utilizing a hybrid DRAM index and direct-to-NVMe storage engine for predictable sub-millisecond reads and writes.



- **[Apache Geode](https://github.com)**  

  Low-latency, consistent, fault-tolerant data management platform (open-source core of VMware GemFire) providing partitioned in-memory replication and continuous querying.



- **[Pika (OpenAtom)](https://github.com)**  

  Large-capacity, Redis-protocol-compatible persistent key-value storage system backed by RocksDB for workloads exceeding single-node DRAM limits.



- **[BadgerDB (Dgraph)](https://github.com)** & **[Pebble (Cockroach Labs)](https://github.com)**  

  Pure-Go embeddable persistent key-value stores inspired by WiscKey and RocksDB, optimized for SSDs and high-concurrency Go microservices.



- **[Groupcache](https://github.com)** & **[Ristretto (Dgraph)](https://github.com)**  

  High-hit-ratio, contention-free in-process Go caching libraries eliminating thundering-herd cache stampedes across distributed microservices.



- **[Caffeine](https://github.com)**  

  High-performance, near-optimal Java caching library implementing Window TinyLFU eviction—serving as the local L1 cache backbone across JVM ecosystems.



### Additional Strong Open-Source Options



- **[Twemproxy (nutcracker)](https://github.com)** and **[Envoy Proxy Redis Filter](https://github.com)** for transparent sharding, connection pooling, and failover across Redis/Valkey/Memcached clusters.

- **[GPTCache (Zilliz)](https://github.com)** for semantic vector-similarity caching of LLM prompts and embeddings to cut inference latency and token costs.

- **[Varnish Cache](https://github.com)** and **[NGINX Proxy Cache](https://github.com)** for high-throughput HTTP edge caching in front of APIs and web applications.

- **[etcd](https://github.com)** and **[Consul](https://github.com)** for strongly consistent distributed key-value coordination, leader election, and service discovery.

- Many community **Redis / Valkey Operator for Kubernetes** projects automating Sentinel/Cluster failover, TLS rotation, and Prometheus metrics exporters.
