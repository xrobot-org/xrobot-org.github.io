---
id: rbtree
title: Red-Black Tree
sidebar_position: 8
---

# RBTree (Red-Black Tree)

`LibXR::RBTree<Key>` is a generic, intrusive red-black tree with zero heap allocation and no internal locking. It supports insertion, deletion, lookup, and traversal, making it suitable for embedded scenarios such as key-value indexing, sorted storage, and resource mapping.

## Key Features

- Self-balancing binary search tree with O(log n) insertion/deletion complexity
- Supports generic Key and Value types
- Provides templated node class `Node<Data>` and base class `BaseNode`; node storage is caller-owned with zero heap allocation
- No internal locking: zero lock overhead in single-owner contexts; when sharing one tree across threads or task/ISR contexts, callers must synchronize access externally (e.g., outer mutex, single-owner context, or IRQ guard)
- Supports traversal and in-order iteration
- Internally uses classic red-black tree rotations and color fix-up mechanisms

## Class Structure

- `BaseNode`: Intrusive base node type containing `key`, `color`, parent/child pointers (`left`, `right`, `parent`), and payload `size`
- `Node<Data>`: Templated node type derived from `BaseNode`, encapsulating user data `data_` with implicit conversion, `operator=`, `operator->`, and `operator*`
- `RBTree<Key>`: Red-Black Tree container supporting generic key comparison

## Interface Overview

### Constructor and Initialization

```cpp
explicit RBTree(int (*compare_fun)(const Key&, const Key&));
```

- `compare_fun` is a user-defined comparison function pointer `int(const Key&, const Key&)`, asserted non-null at construction
- `Key` must be default-constructible (`BaseNode` holds a `Key key` member).

### Insertion and Deletion

```cpp
template <typename KeyType>
void Insert(BaseNode& node, KeyType&& key);
void Delete(BaseNode& node);
```

- Assigns `key` on insertion and automatically rebalances the tree
- Deletion works on any node and rebalances the tree structure

### Search

```cpp
template <typename Data, SizeLimitMode LimitMode = SizeLimitMode::MORE>
Node<Data>* Search(const Key& key);
```

- Returns a pointer to the node with the given key, or `nullptr` if not found
- Node payload size is checked via `ASSERT` against `LimitMode` only when `LIBXR_DEBUG_BUILD` is enabled. Because downcasting uses no RTTI, passing a `Data` type that does not match the inserted `Node<Data>` dynamic type is undefined behavior.

### Traversal

```cpp
template <typename Data, typename Func>
ErrorCode Foreach(Func func);
```

- In-order traversal; the callback signature is `ErrorCode(Node<Data>&)`; `Foreach` does not check node sizes.
- Traversal continues while the callback returns `ErrorCode::OK`; any non-`OK` code stops traversal immediately and is returned to the caller.

### Node Count

```cpp
uint32_t GetNum();
```

- Returns the current number of nodes in the tree.

### Iteration Interface

```cpp
template <typename Data>
Node<Data>* ForeachDisc(Node<Data>* node);
```

- Returns the next node in in-order sequence; pass `nullptr` to start
  - Passing `nullptr` starts from the current leftmost node in the tree.
  - Each subsequent call passes the previously returned node; `nullptr` is returned when the in-order walk reaches the end.

### Node Usage Example

```cpp
static int cmp(const int& a, const int& b) { return (a > b) - (a < b); }

RBTree<int> tree(cmp);
RBTree<int>::Node<std::string> n1("hello");
tree.Insert(n1, 42);
```

## Notes

- `RBTree` has no internal locking or atomic synchronization and is not thread-safe by itself. When sharing one instance across threads or task/ISR contexts, callers must serialize all reads, writes, and traversals externally (e.g., outer mutex, IRQ guard, or single-owner context).
- Nodes are created and owned by the caller; node lifetime is caller-managed and the tree does not manage node memory.
- Node type must be known and fixed before usage. `Search` checks node data size when `LIBXR_DEBUG_BUILD` is enabled; `Foreach` and `ForeachDisc` do not.

## Application Scenarios

- Ordered object storage and retrieval
- Configuration item lookup (e.g., string-to-value maps)
- Mapping structures (e.g., resource ID to object mapping)
