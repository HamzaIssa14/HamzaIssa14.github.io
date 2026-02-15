---
title: "Toy DB — Part 1: Kicking Off the Project"
date: 2026-01-10
tags: ["databases", "projects", "storage-engines"]
description: "Starting a toy database from scratch. The motivation, the plan, and the stack."
---

I've spent a lot of time working *with* databases. But I've always wanted to understand what happens beneath the abstraction — how bytes get laid out on disk, how a query actually gets executed, how transactions maintain their guarantees when everything is happening concurrently.

So I'm building one. A toy database. From scratch.

## Why bother?

There's a classic piece of advice in systems programming: if you want to understand something, build it. I've read papers and blog posts about B-trees, WALs, and buffer pools. But reading about something and implementing it are very different exercises.

When you implement a B-tree, you discover all the edge cases the textbook glossed over. When you write a WAL, you start asking questions like "what happens if the process crashes halfway through writing a log record?" Those are the questions that make you actually understand the system.

## The plan

I'm starting simple and layering on complexity:

1. **Storage engine** — A simple key-value store backed by a B+ tree on disk
2. **Write-ahead log** — Crash recovery so we don't lose data
3. **Buffer pool** — Because we can't read from disk on every query
4. **SQL parser** — A basic parser for a subset of SQL
5. **Query executor** — Table scans, index lookups, joins
6. **Transactions** — MVCC-based isolation

Each of these will be a separate entry (probably several). I'll make mistakes, backtrack, and refactor. That's the point.

## Language choice

Going with Go. It's not the traditional choice for database internals (C and C++ dominate there), but it has a few things going for it:

- Simple memory model that makes reasoning about concurrency easier
- Good standard library for file I/O
- Fast enough for a learning project
- I already know it well, so I can focus on the database concepts rather than fighting the language

## What's next

Next up: the storage layer — how to lay out data on disk using a B+ tree, and the decisions you have to make when you start from a blank file.
