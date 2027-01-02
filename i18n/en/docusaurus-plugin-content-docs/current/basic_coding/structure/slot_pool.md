---
id: slot_pool
title: SlotPool
sidebar_position: 11
---

# SlotPool (Message Slot Pool)

`LibXR::SlotPool<T>` is a small MPMC message slot pool shared between tasks and interrupts: each slot carries a 32-bit atomic word (bits `[1:0]` hold the slot state, and while `SLOT_READY`, bits `[31:2]` hold the 30-bit publish sequence), and ready slots dequeue in publication order.

Take a CAN TX queue as an example: tasks and interrupt callbacks call `AddMessage()` to enqueue, and the TX service dequeues in a task or in the TX-complete interrupt. A task may be interrupted halfway through an enqueue or a dequeue; `SlotPool` guarantees that an interrupted operation only occupies its own slot without blocking other free or ready slots, so the FULL/EMPTY observed from an interrupt reflects the true state at that moment.

## Core features

- Each slot uses one 32-bit atomic word: bits `[1:0]` hold `SlotState` (`SLOT_FREE`, `SLOT_WRITING`, `SLOT_READY`, `SLOT_READING`), and while `SLOT_READY`, bits `[31:2]` hold the 30-bit publish sequence. Every transition is a CAS, so at any moment a slot belongs to exactly one execution context;
- `Publish()` increments the global `publish_seq_` first and then atomically publishes `(seq << 2) | SLOT_READY` via CAS; `Take()` picks the ready slot with the smallest sequence, preserving order within each publisher;
- `Acquire()`/`Take()` scan the slot array with relaxed loads and skip slots owned by other contexts, so an unwritten slot leaves other slots unblocked; when `Take()` sees any ready slot during a pass, it issues an acquire fence before loading `publish_end` so the prior `publish_seq_` increment for that ticket is visible;
- the release counter and the publish counter drive a bounded rescan of at most one extra pass; sequence numbers are compared with 30-bit wraparound-safe signed deltas;
- slots are allocated once at construction in a single contiguous backing block rather than at run time; the object is neither copyable nor movable;
- recommended capacity is `<= 16-32` slots, because `Acquire()`/`Take()` perform an O(N) scan.

## Common APIs

```cpp
template <typename T>
class SlotPool
{
 public:
  explicit SlotPool(size_t slot_count);

  ErrorCode Acquire(size_t& index);   // FREE -> WRITING; FULL when no slot is free
  void Publish(size_t index);         // WRITING -> READY with a 30-bit publish sequence
  ErrorCode Take(size_t& index);      // oldest ready slot READY -> READING; EMPTY when none is ready
  void Release(size_t index);         // WRITING/READING -> FREE; cannot fail
  T& At(size_t index);                // access an owned slot
  const T& At(size_t index) const;    // read-only access to an owned slot

  ErrorCode Put(const T& value);      // Acquire + copy + Publish
  ErrorCode Get(T& value);            // Take + copy + Release

  size_t Size() const;                // total number of slots
};
```

- `Acquire()`, `Publish()`, `Take()` and `Release()` are the low-level interface; data is written and read in place through `At()`, fitting the pattern of writing in the slot, sending from the slot, and releasing after the send completes;
- `Put()`/`Get()` are the convenience interface and complete an enqueue or dequeue in one call; they require `T` to be trivially copyable;
- `SlotPool<T>` manages raw byte storage directly without running constructors or destructors, so `T` must be trivially copyable;
- using only `Acquire()`/`Release()`, the pool serves as a fixed-capacity allocator, and abandoning a slot that was acquired but not published is also valid.

## Concurrency constraints

- supports multiple concurrent producers and consumers from tasks and normal interrupts; not safe for NMI;
- on a single core, low-priority contexts cannot change slots while an interrupt is scanning, so the FULL/EMPTY an interrupt observes reflects the true state at that moment; a slot held by an interrupted operation counts as occupied;
- dequeue order follows the publish sequence: per-producer order is preserved; an unpublished slot does not block other ready slots, so cross-producer global FIFO ordering is not guaranteed;
- 30-bit sequence wraparound requires `< 2^29` publishes across publish-to-take, prior-sync-to-take, and suspended `Take()` windows, and `< 2^30` before same-slot reuse for unsynchronized multi-core observers;
- callers of `Publish()` and `Release()` must own the slot; double publishing or releasing a slot owned by another context is a caller error.

## Example

```cpp
LibXR::SlotPool<LibXR::CAN::ClassicPack> tx_pool(8);

// Submit a frame from a task or an interrupt; FULL means no free slot
void AddMessage(const LibXR::CAN::ClassicPack& pack)
{
  if (tx_pool.Put(pack) != LibXR::ErrorCode::OK)
  {
    // Pool full: this frame was not enqueued
  }
}

// Take one frame in the TX service and hand it to the hardware
void TxService()
{
  LibXR::CAN::ClassicPack pack{};
  if (tx_pool.Get(pack) == LibXR::ErrorCode::OK)
  {
    // pack has been copied out, the slot is released, ready for the hardware
  }
}
```

## Choosing between the structures

- when interrupts both read and write and a FULL can only drop data (for example a TX queue shared by an interrupt and a task): use `SlotPool` (recommended `<= 16-32` slots); an interrupted operation only occupies its own slot, and FULL/EMPTY are accurate;
- one producer and one consumer: `SPSCQueue`;
- only the latest complete value matters: `LatestSnapshot`;
- reusable objects instead of messages: `ObjectPool`.
