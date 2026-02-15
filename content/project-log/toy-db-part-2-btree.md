---
title: "Toy DB — Part 2: Implementing the B+ Tree"
date: 2026-02-14
tags: ["databases", "projects", "data-structures", "storage-engines"]
description: "The decisions and trade-offs I ran into while implementing a disk-backed B+ tree in Go."
---

This is part 2 of the toy database project. In [part 1](/project-log/toy-db-part-1-kickoff/), I outlined the plan. Now it's time to build the foundation: a B+ tree that stores data on disk.

## Why B+ trees?

B+ trees are the dominant data structure for on-disk indexes in relational databases. PostgreSQL, MySQL (InnoDB), and SQLite all use them. The reason comes down to disk access patterns.

A B+ tree is optimized for systems where reading a block of data is much cheaper than reading individual bytes scattered across the disk. Each node in the tree corresponds to a page on disk (typically 4KB), and the branching factor is high — a single node might have hundreds of children. This means you can find any key in 3-4 disk reads, even with millions of rows.

## Page layout

The first decision: how do I lay out data within a page?

I went with a slotted page format:

```
+------------------+
| Page Header      |  (page type, num keys, free space offset)
+------------------+
| Key Pointers     |  (offsets into the page for each key-value pair)
| (slot array)     |
+------------------+
|                  |
| Free Space       |
|                  |
+------------------+
| Key-Value Data   |  (actual data, growing from the bottom)
+------------------+
```

The slot array grows downward from the header, and the actual key-value data grows upward from the bottom. They meet in the middle when the page is full.

## The insertion algorithm

1. Start at the root, traverse down to the correct leaf node
2. If the leaf has space, insert the key in sorted order
3. If the leaf is full, **split** it — create a new leaf, move the upper half of keys over, insert a separator into the parent
4. If the parent is also full, split recursively up the tree

I had a bug where I was using the wrong separator key after a split — copying the first key of the new node instead of promoting it. Took an embarrassing amount of time to find.

## Concurrency (or lack thereof)

For now: a single global lock. One operation at a time. Correct but terrible for performance. Real databases use latch crabbing to allow concurrent access to different parts of the tree. That's a problem for future me.

## Testing

The most valuable test I wrote generates random insertions and then verifies two invariants:

1. Every inserted key can be found via search
2. A full scan in key order returns all keys in sorted order

Property-based testing is underrated for data structure work.

## What's next

The write-ahead log. Right now, if the database crashes, any data in the buffer pool that hasn't been flushed to disk is gone. The WAL fixes that.
