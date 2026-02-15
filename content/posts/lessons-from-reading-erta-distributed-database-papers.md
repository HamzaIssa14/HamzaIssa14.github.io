---
title: "Lessons From Reading Distributed Database Papers"
date: 2026-02-08
tags: ["distributed-systems", "databases", "papers"]
description: "Patterns and takeaways from reading Spanner, CockroachDB, TiDB, and other distributed database papers."
---

I've been on a paper-reading binge lately. Spanner, CockroachDB, TiDB, Aurora, Neon — all trying to solve the same fundamental problem: how do you build a database that spans multiple machines without giving up consistency?

Here are the patterns I keep seeing across these systems.

## Everyone uses Raft (or something like it)

Raft has become the de facto consensus protocol for modern distributed databases. CockroachDB, TiKV (the storage layer for TiDB), and etcd all use it directly. Even systems that don't use Raft typically use something in the same family — a replicated log with leader-based writes.

The consensus layer is what lets these systems replicate data across nodes and survive failures. It's the foundation everything else is built on.

## The storage and SQL layers are separated

Almost every modern distributed database separates the **SQL layer** (parsing, planning, execution) from the **storage layer** (data persistence, replication, transactions).

- CockroachDB has a SQL layer on top of a distributed KV store
- TiDB has a SQL layer (TiDB) on top of a distributed KV store (TiKV)
- Aurora separates compute from storage entirely

This separation lets each layer evolve independently and makes it easier to scale them separately.

## Distributed transactions are hard but solvable

The standard approach is **two-phase commit (2PC)** with some mechanism to handle the coordinator failure problem. Spanner uses TrueTime (GPS + atomic clocks) to order transactions globally. CockroachDB uses a hybrid logical clock. TiDB uses a centralized timestamp oracle.

They all make different trade-offs, but the core idea is the same: you need a way to order transactions across nodes, and you use 2PC to atomically commit across shards.

## Range-based sharding wins

Most of these systems shard data by key range rather than by hash. Range-based sharding preserves key ordering, which means range scans work efficiently without touching every shard. The downside is hotspots — if one key range gets all the traffic, that shard becomes a bottleneck. CockroachDB and TiKV handle this by automatically splitting hot ranges.

## The clock problem is everywhere

Distributed systems don't have a global clock, and this causes real problems for transactions. How do you determine if transaction A happened before transaction B when they ran on different nodes?

- **Spanner:** Uses TrueTime (physical clocks with bounded uncertainty). Waits out the uncertainty window before committing. Requires specialized hardware.
- **CockroachDB:** Hybrid logical clocks. Mostly uses physical time but falls back to logical timestamps when clock skew is detected. Requires reasonably synchronized clocks.
- **TiDB:** Centralized timestamp oracle. Simple but creates a single point of contention.

There's no free lunch. Each approach trades off something — latency, availability, hardware requirements, or throughput.

## What I'm taking away

Building a distributed database is a game of composing well-understood primitives: consensus for replication, 2PC for distributed transactions, LSM trees or B-trees for storage, Raft logs for durability. The innovation is in how these pieces are combined and the specific trade-offs each system makes.

Reading these papers has given me a much better mental model for debugging production issues too. When replication lag spikes or a transaction times out, I now have a better intuition for what might be happening under the hood.
