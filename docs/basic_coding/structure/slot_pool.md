---
id: slot_pool
title: SlotPool
sidebar_position: 11
---

# SlotPool（消息槽池）

`LibXR::SlotPool<T>` 是面向任务与中断的小容量消息槽池：每个槽一个 32 位原子状态字（低 2 位存槽状态，`SLOT_READY` 时高 30 位存发布序号），写完的槽按发布顺序出队。

以 CAN 发送队列为例：任务和中断回调都会调用 `AddMessage()` 入队，发送服务在任务或发送完成中断里出队。任务在入队或出队做到一半时可能被中断打断；`SlotPool` 保证一个被打断的操作只占住它自己的槽，不阻塞其余空闲槽或就绪槽，中断拿到的 FULL/EMPTY 反映那一刻的真实状态。

## 核心特性

- 每个槽使用一个 32 位原子字：`[1:0]` 为槽状态（`SLOT_FREE`、`SLOT_WRITING`、`SLOT_READY`、`SLOT_READING`），`SLOT_READY` 时 `[31:2]` 为 30 位发布序号；所有状态转换用 CAS 完成，同一时刻一个槽只属于一个执行上下文；
- `Publish()` 先递增全局 `publish_seq_` 取号，再以 CAS 将 `(seq << 2) | SLOT_READY` 原子发布；`Take()` 在已就绪的槽中选序号最小的，保证同一发布者内部保序；
- `Acquire()`/`Take()` 使用 relaxed 读扫描全部槽位，被其他上下文占着的槽直接跳过，一个还没写完的槽不会挡住其他槽；`Take()` 若在本轮观察到就绪槽，会在读取 `publish_end` 前发一次 acquire 栅栏，保证已看到的就绪票对应的计数推进可见；
- 释放计数和发布计数用于扫描后的重扫判断，最多重扫一次；序号采用 30 位带符号差值比较，允许回绕；
- 槽在构造时一次性分配为连续内存，运行期不再分配；对象不可拷贝、不可移动；
- 建议槽数不超过 16–32，`Acquire()`/`Take()` 为 O(N) 扫描。

## 常用接口

```cpp
template <typename T>
class SlotPool
{
 public:
  explicit SlotPool(size_t slot_count);

  ErrorCode Acquire(size_t& index);   // FREE -> WRITING；没有空闲槽返回 FULL
  void Publish(size_t index);         // WRITING -> READY，并取得 30 位发布序号
  ErrorCode Take(size_t& index);      // 序号最小的就绪槽 READY -> READING；没有就绪槽返回 EMPTY
  void Release(size_t index);         // WRITING/READING -> FREE，不会失败
  T& At(size_t index);                // 访问自己持有的槽
  const T& At(size_t index) const;    // 只读访问自己持有的槽

  ErrorCode Put(const T& value);      // Acquire + 拷贝 + Publish
  ErrorCode Get(T& value);            // Take + 拷贝 + Release

  size_t Size() const;                // 槽总数
};
```

- `Acquire()`、`Publish()`、`Take()`、`Release()` 是底层接口，数据通过 `At()` 在槽内原地读写，适合“数据在槽里原地写、原地发送，发送完成后再释放”的用法；
- `Put()`/`Get()` 是便捷接口，一次调用完成入队或出队，要求 `T` 平凡可拷贝；
- `SlotPool<T>` 只管理原始字节，不调用构造或析构函数，因此 `T` 必须是平凡可拷贝类型；
- 只用 `Acquire()`/`Release()` 时，槽池可以当固定容量的分配器使用，放弃一个只认领未发布的槽也是合法用法。

## 并发约束

- 支持任意数量的多生产者与多消费者，任务和普通中断里都能调用；禁止在 NMI 中使用；
- 单核上，中断扫描期间低优先级上下文不会改动槽，中断里拿到的 FULL/EMPTY 反映那一刻的真实状态；被打断的操作占着的槽算作占用；
- 出队顺序按发布序号：同一发布者内部保序；一个还没发布完的槽不会挡住其他就绪槽，因此不保证跨发布者的全局 FIFO；
- 30 位序号回绕要求：从 `Publish()` 取号到 `Take()` 认领、消费者上次同步到 `Take()`、以及单次 `Take()` 挂起期间累计发布 `< 2^29`；多核未同步观察者至同槽复用 `< 2^30`；
- `Publish()` 和 `Release()` 的调用方必须持有对应槽，重复发布或释放其他上下文持有的槽属于调用方错误。

## 使用示例

```cpp
LibXR::SlotPool<LibXR::CAN::ClassicPack> tx_pool(8);

// 任务或中断中提交一帧；FULL 表示确实没有空闲槽
void AddMessage(const LibXR::CAN::ClassicPack& pack)
{
  if (tx_pool.Put(pack) != LibXR::ErrorCode::OK)
  {
    // 池满：这一帧没有入队
  }
}

// 发送服务中取出并交给硬件
void TxService()
{
  LibXR::CAN::ClassicPack pack{};
  if (tx_pool.Get(pack) == LibXR::ErrorCode::OK)
  {
    // pack 已拷出，槽已释放，可以直接交给硬件发送
  }
}
```

## 选择建议

- 中断会读写、拿到 FULL 只能丢数据的场合（例如中断与任务共享的发送队列）：用 `SlotPool`（建议槽数 `<= 16`–`32`），一个被打断的操作只占自己的槽，FULL/EMPTY 反映真实状态；
- 生产者和消费者各只有一个：`SPSCQueue`；
- 只关心最新一份完整值：`LatestSnapshot`；
- 管理可复用的对象而不是消息：`ObjectPool`。
