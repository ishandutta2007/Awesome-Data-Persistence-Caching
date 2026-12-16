<div align="center">

![Awesome Data Persistence & Caching Banner](assets/banner.svg)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Persistence-Caching/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Persistence-Caching?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🚀 Awesome Data Persistence & Caching

> **Curated List of Top In-Memory Data Grids (IMDG), Distributed Caches, Ultra-Low-Latency Key-Value Stores, Hybrid DRAM/NVMe Persistence & High-Throughput Storage Engines**  
> **Last updated: December 2026**

This repository tracks notable **managed SaaS platforms** and **open-source GitHub projects** for **Data Persistence & Caching**. These tools deliver sub-millisecond read/write throughput, distributed in-memory data grids, write-through/write-behind persistence, semantic LLM caching, and high-availability clustering across cloud-native microservices, real-time analytics, and AI applications.

**Keywords:** *in-memory database, distributed cache, Redis alternative, Valkey, key-value store, low-latency persistence, DRAM/NVMe storage engine, semantic AI caching, cloud-native caching.*

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global in-memory database and distributed caching market is estimated at **$12B–$15B+ in 2026**, growing rapidly at ~18–22% CAGR driven by real-time AI inference, semantic LLM caching, and low-latency microservices.  
The sector is **moderately fragmented**: hyperscalers (AWS ElastiCache/MemoryDB) and established leaders (Redis, Oracle, Couchbase) command significant enterprise share, while high-performance open-source challengers (Valkey, Dragonfly, Garnet, Kvrocks) and serverless platforms (Upstash, Momento) actively compete on multi-threaded throughput, DRAM/NVMe cost-efficiency, and developer ergonomics.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[etcd](https://github.com/etcd-io/etcd)** [![GitHub_Stars](https://img.shields.io/github/stars/etcd-io/etcd?style=social&color=white)](https://github.com/etcd-io/etcd/stargazers)  
  Strongly consistent, distributed key-value store used as the backing coordination and configuration store for Kubernetes and cloud-native clusters.

- **[RocksDB (Meta)](https://github.com/facebook/rocksdb)** [![GitHub_Stars](https://img.shields.io/github/stars/facebook/rocksdb?style=social&color=white)](https://github.com/facebook/rocksdb/stargazers)  
  Embeddable, high-performance persistent key-value storage engine optimized for fast flash/NVMe storage using Log-Structured Merge-trees (LSM)—powering countless distributed databases.

- **[Dragonfly](https://github.com/dragonflydb/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  Modern, shared-nothing multi-threaded in-memory datastore written in C++ fully compatible with Redis and Memcached APIs while delivering dramatically higher throughput and snapshotting speed.

- **[Consul](https://github.com/hashicorp/consul)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/consul?style=social&color=white)](https://github.com/hashicorp/consul/stargazers)  
  Distributed service mesh, service discovery, and strongly consistent key-value configuration store for multi-cloud infrastructure.

- **[Envoy Proxy (Redis Filter)](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  Cloud-native edge and service proxy with a built-in Redis/Valkey protocol filter for transparent sharding, connection pooling, and failover.

- **[Valkey (Linux Foundation)](https://github.com/valkey-io/valkey)** [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  The premier community-driven, BSD-licensed open-source fork of Redis backed by AWS, Google Cloud, Oracle, and Ericsson—offering drop-in RESP compatibility, multi-threaded I/O, and AOF/RDB persistence.

- **[Caffeine](https://github.com/ben-manes/caffeine)** [![GitHub_Stars](https://img.shields.io/github/stars/ben-manes/caffeine?style=social&color=white)](https://github.com/ben-manes/caffeine/stargazers)  
  High-performance, near-optimal Java caching library implementing Window TinyLFU eviction—serving as the local L1 cache backbone across JVM ecosystems.

- **[TiKV](https://github.com/tikv/tikv)** [![GitHub_Stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  Distributed transactional key-value database written in Rust and backed by RocksDB and Raft consensus for horizontal scalability.

- **[BadgerDB (Dgraph)](https://github.com/dgraph-io/badger)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/badger?style=social&color=white)](https://github.com/dgraph-io/badger/stargazers)  
  Pure-Go embeddable persistent key-value store inspired by WiscKey, separating keys from values for high-throughput SSD workloads.

- **[ScyllaDB](https://github.com/scylladb/scylladb)** [![GitHub_Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers)  
  Ultra-low-latency, shard-per-core distributed NoSQL database written in C++ featuring an integrated row-level cache and Cassandra/DynamoDB API compatibility.

- **[Memcached](https://github.com/memcached/memcached)** [![GitHub_Stars](https://img.shields.io/github/stars/memcached/memcached?style=social&color=white)](https://github.com/memcached/memcached/stargazers)  
  Battle-tested, ultra-lightweight distributed memory object caching system engineered for extreme simplicity, multi-threaded slab allocation, and horizontal scale-out.

- **[Groupcache](https://github.com/golang/groupcache)** [![GitHub_Stars](https://img.shields.io/github/stars/golang/groupcache?style=social&color=white)](https://github.com/golang/groupcache/stargazers)  
  Distributed caching and cache-filling library in Go designed as an in-process replacement for memcached in many read-heavy workloads.

- **[KeyDB (Snap Inc.)](https://github.com/Snapchat/KeyDB)** [![GitHub_Stars](https://img.shields.io/github/stars/Snapchat/KeyDB?style=social&color=white)](https://github.com/Snapchat/KeyDB/stargazers)  
  High-performance, multi-threaded fork of Redis featuring active-active replication, FLASH storage tiering, subkey expiration, and full Redis module compatibility.

- **[Twemproxy (nutcracker)](https://github.com/twitter/twemproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/twitter/twemproxy?style=social&color=white)](https://github.com/twitter/twemproxy/stargazers)  
  Fast, lightweight proxy for memcached and Redis protocols, reducing open connection counts on backend caching servers.

- **[Garnet (Microsoft Research)](https://github.com/microsoft/garnet)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers)  
  High-performance, extensible remote cache-store from Microsoft Research built on .NET and Tsavorite storage engine supporting RESP protocol, tiered DRAM/SSD persistence, and low tail latency.

- **[GPTCache (Zilliz)](https://github.com/zilliztech/GPTCache)** [![GitHub_Stars](https://img.shields.io/github/stars/zilliztech/GPTCache?style=social&color=white)](https://github.com/zilliztech/GPTCache/stargazers)  
  Semantic vector-similarity caching library for LLM prompts and embeddings to cut inference latency and API token costs.

- **[Ristretto (Dgraph)](https://github.com/dgraph-io/ristretto)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/ristretto?style=social&color=white)](https://github.com/dgraph-io/ristretto/stargazers)  
  High-hit-ratio, contention-free memory-bound Go cache library eliminating thundering-herd cache stampedes.

- **[Hazelcast (Open Source)](https://github.com/hazelcast/hazelcast)** [![GitHub_Stars](https://img.shields.io/github/stars/hazelcast/hazelcast?style=social&color=white)](https://github.com/hazelcast/hazelcast/stargazers)  
  Distributed in-memory compute and data grid platform providing partitioned maps, distributed locks, event listeners, and streaming pipelines for JVM and polyglot clients.

- **[Pebble (Cockroach Labs)](https://github.com/cockroachdb/pebble)** [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/pebble?style=social&color=white)](https://github.com/cockroachdb/pebble/stargazers)  
  RocksDB-inspired key-value storage engine written in Go, built for CockroachDB and high-concurrency storage workloads.

- **[Pika (OpenAtom)](https://github.com/OpenAtomFoundation/pika)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenAtomFoundation/pika?style=social&color=white)](https://github.com/OpenAtomFoundation/pika/stargazers)  
  Large-capacity, Redis-protocol-compatible persistent key-value storage system backed by RocksDB for workloads exceeding single-node DRAM limits.

- **[Apache Ignite](https://github.com/apache/ignite)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ignite?style=social&color=white)](https://github.com/apache/ignite/stargazers)  
  Distributed database, caching, and processing platform built from the ground up for linear scalability, durable native persistence, ANSI-99 SQL, and ACID transactions.

- **[Apache Kvrocks](https://github.com/apache/kvrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kvrocks?style=social&color=white)](https://github.com/apache/kvrocks/stargazers)  
  Distributed key-value NoSQL database built atop RocksDB and compatible with the Redis protocol—ideal for storing datasets far larger than available RAM on low-cost SSDs.

- **[Varnish Cache](https://github.com/varnishcache/varnish-cache)** [![GitHub_Stars](https://img.shields.io/github/stars/varnishcache/varnish-cache?style=social&color=white)](https://github.com/varnishcache/varnish-cache/stargazers)  
  High-performance HTTP accelerator and reverse proxy cache designed for content-heavy dynamic websites and APIs.

- **[Apache Geode](https://github.com/apache/geode)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/geode?style=social&color=white)](https://github.com/apache/geode/stargazers)  
  Low-latency, consistent, fault-tolerant data management platform (open-source core of VMware GemFire) providing partitioned in-memory replication and continuous querying.

- **[Aerospike Server (Community Edition)](https://github.com/aerospike/aerospike-server)** [![GitHub_Stars](https://img.shields.io/github/stars/aerospike/aerospike-server?style=social&color=white)](https://github.com/aerospike/aerospike-server/stargazers)  
  Real-time, high-throughput NoSQL database utilizing a hybrid DRAM index and direct-to-NVMe storage engine for predictable sub-millisecond reads and writes.

- **[Infinispan (Red Hat)](https://github.com/infinispan/infinispan)** [![GitHub_Stars](https://img.shields.io/github/stars/infinispan/infinispan?style=social&color=white)](https://github.com/infinispan/infinispan/stargazers)  
  Distributed, highly available key-value NoSQL datastore and in-memory data grid supporting JCache, Hot Rod, RESP, Memcached, and persistent cache stores.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing formatting.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Persistence-Caching&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Persistence-Caching&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Persistence & Caching**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or benchmarks
- 📢 **Sharing** it with your team or community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

Pricing, free tier limits, valuations, and GitHub Stars_Counts are subject to change over time. Always verify current terms on each provider's official website.
