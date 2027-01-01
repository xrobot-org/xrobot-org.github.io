---
id: structure-coding
title: Data Structures
sidebar_position: 2
---

# Data Structures

This chapter covers the general-purpose data structures LibXR uses for task scheduling, data communication and resource management.

## Features

- Interfaces are platform-independent.
- Capacity is fixed at construction. `SPSCQueue` and `SlotPool` allocate their storage at construction; `ObjectPool` can use internal or caller-provided storage, `DoubleBuffer` uses only caller-provided storage, and the three slots of `LatestSnapshot` are constructed inline with the object; nodes of `LockFreeList` and `RBTree` are owned by the caller. Reads and writes after construction do not allocate.
- `SPSCQueue`, `LatestSnapshot`, and `LockFreeList` are lock-free; `SlotPool` supports concurrent producers and consumers across tasks and normal interrupts; `ObjectPool` pairs single-acquirer writes with concurrent multi-reader releases; `RBTree` has no internal lock and requires external synchronization when shared across threads or task/ISR contexts.

## Contents

- [SPSCQueue](./spsc_queue.md)
- [SlotPool](./slot_pool.md)
- [LockFreeList](./lockfree_list.md)
- [ObjectPool](./object_pool.md)
- [LatestSnapshot](./latest_snapshot.md)
- [RBTree](./rbt.md)
- [DoubleBuffer](./double_buffer.md)

For usage, performance comparisons, and application scenarios, see the individual pages.
