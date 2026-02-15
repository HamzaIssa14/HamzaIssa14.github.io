---
title: "Understanding Raft: The Consensus Protocol That Makes Sense"
date: 2026-01-24
tags: ["distributed-systems", "consensus", "raft"]
description: "My notes on the Raft consensus protocol after reading the paper and implementing a simplified version."
---

If you've worked with distributed systems, you've heard of consensus. It's the problem of getting multiple machines to agree on something — a value, the order of operations, who the leader is. Paxos is the famous answer, but it's also famously hard to understand.

Raft was designed to be understandable. After reading [the paper](https://raft.github.io/raft.pdf) and implementing a stripped-down version, I think it delivers on that promise. Here are my notes.

## The core idea

Raft splits consensus into three sub-problems:

1. **Leader election** — One node is the leader. If it fails, a new one is elected.
2. **Log replication** — The leader accepts client requests, appends them to its log, and replicates them to followers.
3. **Safety** — The protocol guarantees that if a log entry is committed, it will eventually be present in the logs of all future leaders.

This decomposition is what makes Raft digestible. You can understand each piece independently.

## Leader election

Every node is in one of three states: **follower**, **candidate**, or **leader**. Time is divided into *terms* (logical clocks).

The key insight: a follower that hasn't heard from a leader in a while assumes the leader is dead and starts an election. It increments its term, votes for itself, and asks other nodes for votes. If it gets a majority, it becomes leader.

```
Follower --[timeout]--> Candidate --[majority votes]--> Leader
                             |
                             +--[higher term seen]--> Follower
```

The randomized election timeout is clever. By having each node wait a random amount of time before starting an election, Raft avoids the scenario where multiple nodes start elections simultaneously and split the vote. Simple, but effective.

## Log replication

Once a leader is elected, it handles all client requests. Each request becomes a log entry. The leader sends `AppendEntries` RPCs to all followers. Once a majority of nodes have written the entry, it's considered **committed**.

The critical invariant: if two logs contain an entry with the same index and term, then all entries up to that index are identical. This is enforced by the leader checking consistency during `AppendEntries` — if a follower's log doesn't match, the leader backs up and resends earlier entries.

## What I learned implementing it

A few things that weren't obvious from reading the paper:

- **Persistence matters more than you think.** The current term, voted-for, and log entries must be persisted before responding to any RPC. If you get this wrong, you can violate safety after a crash.
- **The heartbeat mechanism is load-bearing.** It's not just a "keep alive" — it's how followers know the leader is still legitimate and how they learn about committed entries.
- **Term comparison is the backbone.** Almost every decision in Raft comes down to comparing terms. If you see a higher term, you step down. This simple rule prevents so many edge cases.

## How this connects to real systems

etcd uses Raft. CockroachDB uses Raft. TiKV uses Raft. It's everywhere in modern infrastructure. Understanding the protocol helps when you're debugging replication lag, leader failovers, or split-brain scenarios in production.

Next up, I want to dig into how these systems handle **snapshotting** — because you can't keep an infinitely growing log.
