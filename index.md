---
layout: default
title: Home
nav_order: 1
---

# SureRoute

**SureRoute** is a high-performance routing engine built for ultra-low latency cross-chain and intra-chain liquidity aggregation. It is designed from the ground up to support the scale of modern centralized and decentralized exchanges, finding the absolute best execution path across millions of combinations in milliseconds.

## Why SureRoute?

The modern DeFi landscape is highly fragmented. Navigating between EVM rollups and high-throughput chains like Solana requires complex math and instant reaction times.

SureRoute achieves sub-millisecond route discovery through its custom **Direct-Mapped Persistence (DMP)** architecture—a memory-mapped (PMem) graph structure that eliminates database latency and completely bypasses standard garbage collection overhead.

### Key Features
- **Direct-Mapped Persistence:** A zero-copy memory-mapped file system that keeps millions of liquidity pools ready in active memory, mapping hardware persistence directly to Rust data structures.
- **Dynamic PDA Derivation:** For complex chains like Solana (CLMMs, Whirlpools), SureRoute runs the simulation and mathematically derives all required tick array and oracle PDAs natively on the server, saving the client from expensive SDK calculations.
- **Sub-Millisecond Quotes:** The Dijkstra-based core evaluates thousands of graph edges using fixed-point integer math to guarantee deterministic, lightning-fast price discovery.
- **Cross-Chain Attestation Handlers:** Natively integrated with CCTP and standard bridge logic to provide clients with exactly the sequence of `ExecutionSteps` needed for a seamless cross-chain transfer.

---

[Get Started with the API](/api-reference) | [Explore the Architecture](/architecture)
