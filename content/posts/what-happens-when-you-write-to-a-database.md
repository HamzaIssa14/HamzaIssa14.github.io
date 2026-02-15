---
title: "What Actually Happens When You Write to a Database"
date: 2026-02-01
tags: ["databases", "storage-engines", "internals"]
description: "Tracing the path of a single write from SQL statement to bytes on disk."
---

You run `INSERT INTO users (name, email) VALUES ('alice', 'alice@example.com')`. What happens next?

I've been digging into this for my toy database project and the answer involves more layers than I expected. Let's trace the path of a single write.

## Layer 1: SQL parsing

The raw SQL string gets tokenized and parsed into an abstract syntax tree (AST). Our insert statement becomes something like:

```
InsertStatement {
  table: "users",
  columns: ["name", "email"],
  values: [["alice", "alice@example.com"]]
}
```

This is the "what do you want" layer. No execution yet.

## Layer 2: Query planning

The planner looks at the AST and figures out *how* to execute it. For a simple insert, this is straightforward — find the table, validate the schema, prepare the tuple. For more complex queries (joins, subqueries), this is where the optimizer does its work.

## Layer 3: The write-ahead log

Before touching any data pages, the database writes a log record describing the change. This is the WAL — the write-ahead log.

```
LSN: 42
Type: INSERT
Table: users
Tuple: {name: "alice", email: "alice@example.com"}
```

The WAL record is fsynced to disk. This is the **durability guarantee**. If the database crashes at any point after this fsync, it can replay the log and recover the write.

Why not just write directly to the data file? Because data files are organized in pages (typically 4KB or 8KB), and a single logical write might touch multiple pages (the heap page, one or more index pages). Writing all of those atomically is hard. Writing a single sequential log record is much simpler.

## Layer 4: Buffer pool

Now we need to actually modify the data page. But we don't read and write the file directly — we go through the buffer pool.

The buffer pool is an in-memory cache of disk pages. When we need page 7 of the users table:

1. Check if page 7 is already in the buffer pool
2. If not, read it from disk into a free frame
3. If no free frames, evict a page (LRU, clock, etc.)
4. Pin the page so it doesn't get evicted while we're using it

We find a slot in the page, write our tuple, and mark the page as **dirty**. The dirty page will be flushed to disk later by a background process.

## Layer 5: Indexes

If there's an index on `email`, we also need to insert an entry into the B+ tree index. This is another page modification (or several, if the tree needs to split), going through the same buffer pool.

## Layer 6: The actual disk write

Eventually, the buffer pool's background flusher writes dirty pages back to disk. This can happen lazily — the WAL already guarantees durability.

When the checkpoint process runs, it flushes all dirty pages and records a checkpoint in the WAL. This means during recovery, we only need to replay log records after the last checkpoint, not the entire log.

## The takeaway

A single `INSERT` touches: the parser, the planner, the WAL, the buffer pool, the heap page, the index, and eventually the disk. Each layer exists for a reason — correctness, performance, or durability.

Building each of these layers for my toy database has given me a much deeper appreciation for why real databases are as complex as they are. Nothing is accidental.
