---
id: rbtree
title: 红黑树
sidebar_position: 8
---

# 红黑树（RBTree）

`LibXR::RBTree<Key>` 是一个泛型、侵入式的红黑树实现，零堆分配，不自带内部锁。它支持插入、删除、查找、遍历操作，适用于键值索引、自动排序、内存资源映射等嵌入式数据结构场景。

## 核心特性

- 自平衡二叉查找树，插入/删除复杂度 O(log n)
- 支持泛型 Key 和 Value
- 提供模板化节点类 `Node<Data>` 和基础节点 `BaseNode`，节点存储由调用方持有，零堆分配
- 不带内部锁：单执行者场景无额外开销；跨线程或任务/中断共享同一树实例时，调用方须在外层自行串行化（如互斥量、单执行者上下文或关中断保护）
- 可遍历与中序迭代支持
- 内部使用传统红黑树旋转与颜色修复机制

## 类结构

- `BaseNode`：侵入式基础节点类型，包含 `key`、颜色 `color`、父子指针 `left`/`right`/`parent`、数据大小 `size`
- `Node<Data>`：模板节点类型，继承自 `BaseNode`，封装用户数据 `data_` 并提供隐式转换、`operator=`、`operator->` 和 `operator*`
- `RBTree<Key>`：红黑树容器，支持泛型 Key 比较

## 接口说明

### 构造与初始化

```cpp
explicit RBTree(int (*compare_fun)(const Key&, const Key&));
```

- `compare_fun` 为自定义比较函数指针 `int(const Key&, const Key&)`，构造时通过 `ASSERT` 检查非空
- `Key` 须可默认构造（`BaseNode` 含 `Key key` 成员）。

### 插入与删除

```cpp
template <typename KeyType>
void Insert(BaseNode& node, KeyType&& key);
void Delete(BaseNode& node);
```

- 插入节点时设定 `key`，自动修复树平衡
- 删除节点支持任意节点位置，自动修复树结构

### 查找节点

```cpp
template <typename Data, SizeLimitMode LimitMode = SizeLimitMode::MORE>
Node<Data>* Search(const Key& key);
```

- 返回键为 `key` 的节点指针，若无则为 `nullptr`
- 仅在 `LIBXR_DEBUG_BUILD` 下按 `LimitMode` 通过 `ASSERT` 校验节点数据大小；无 RTTI 向下转型，传入与插入时 `Node<Data>` 动态类型不匹配的 `Data` 属于未定义行为。

### 遍历节点

```cpp
template <typename Data, typename Func>
ErrorCode Foreach(Func func);
```

- 中序遍历，回调签名为 `ErrorCode(Node<Data>&)`；`Foreach` 不检查节点大小。
- 回调返回 `ErrorCode::OK` 时继续遍历；返回任意非 `OK` 错误码时立即中断并把该错误码返回给调用方。

### 节点数量

```cpp
uint32_t GetNum();
```

- 返回当前树中的节点数量。

### 迭代接口

```cpp
template <typename Data>
Node<Data>* ForeachDisc(Node<Data>* node);
```

- 依次返回中序下一个节点，初始调用时传入 `nullptr`
  - 传入 `nullptr` 时，从当前树中的最左节点开始。
  - 之后每次传入上一次返回的节点，得到中序下一个节点；遍历结束时返回 `nullptr`。

### 节点定义示例

```cpp
static int cmp(const int& a, const int& b) { return (a > b) - (a < b); }

RBTree<int> tree(cmp);
RBTree<int>::Node<std::string> n1("hello");
tree.Insert(n1, 42);
```

## 注意事项

- `RBTree` 不自带任何锁或原子同步，本身非线程安全；多线程或任务/中断共享同一实例时，所有读写和遍历操作均须由调用方在外层串行化（如互斥量、关中断保护或单线程拥有）。
- 节点由调用方创建并持有，生命周期由调用方控制；树本身不负责节点内存管理。
- 节点类型需在使用前明确；`Search` 在 `LIBXR_DEBUG_BUILD` 下检查节点数据大小，`Foreach` 与 `ForeachDisc` 不检查。

## 应用场景

- 有序对象存储与检索
- 配置项查找（如字符串键映射）
- 映射类结构（如资源 ID 与对象映射）
