---
layout: default
title: Architecture
nav_order: 2
---

# Direct-Mapped Persistence Architecture

SureRoute's performance stems from its novel **Direct-Mapped Persistence (DMP)** architecture. Instead of relying on traditional relational databases (like PostgreSQL) or key-value stores (like Redis/RocksDB), SureRoute maps data directly to the hardware using memory-mapped files (PMem).

## How DMP Works

In traditional architectures, loading a liquidity pool requires querying a database, receiving a payload, allocating memory, and deserializing the bytes into a usable object (like JSON or Protobuf). This incurs significant CPU and memory overhead, known as the serialization penalty.

**Direct-Mapped Persistence** solves this by storing raw Rust structs directly on disk using `mmap`. 

1. **Zero-Copy Access:** When a route request comes in, SureRoute doesn't deserialize data. It simply casts a pointer directly into the memory-mapped file. The OS handles paging the data into RAM.
2. **Fixed-Size Structs:** Every `Pool` and `Token` is packed into a strict, fixed-size byte array. This allows the engine to jump directly to any pool using an index `(offset = index * sizeof(Pool))`.
3. **No Garbage Collection:** Because the memory is owned by the OS page cache and mapped into Rust as a pointer, there is virtually zero memory allocation during the routing hot-path. 
4. **Instant Restarts:** If the routing engine restarts, it doesn't need to perform a multi-minute "warm-up" phase. It simply re-maps the file and is instantly ready to serve requests.

## The Routing Engine Flow

1. **Polling:** Lightweight background pollers (`re-feed`) listen to WebSocket and RPC feeds, continuously writing price and tick updates directly to the DMP files.
2. **Routing:** The `re-algo` Dijkstra engine reads from the DMP files concurrently, finding the most optimal path via simulated AMM math.
3. **Building:** The `re-build` engine calculates the necessary transaction calldata and PDAs, returning an execution state machine payload back to the client.
