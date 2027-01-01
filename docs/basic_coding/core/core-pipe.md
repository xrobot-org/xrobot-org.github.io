---
id: core-pipe
title: Pipe 单向管道
sidebar_position: 12
---

# Pipe 单向管道

`Pipe`（`src/core/libxr_pipe.hpp`）把一个 `WritePort` 和一个 `ReadPort` 通过同一条 SPSC 字节队列连接成单向数据通道：写端分配队列并复制写入字节，读端借用同一队列直接读取，两端之间无需再次复制。适用于线程、任务或 ISR 与任务之间的数据转发和环回测试。

---

## 特性概览

- 写端拥有一条 `buffer_size` 字节的 SPSC 队列，读端在构造时绑定并直接消费该队列。
- 写端采用入队即完成模式（`queue_size == 0`），数据入队并通知读端后立即完成，无需等待读端消费全部数据；挂起的读请求会在写入调用内被满足并同步触发完成回调。
- `WritePort::Stream` 追加的字节在 `Commit()` 前即可被读端读取，`Commit()` 负责通知挂起的读请求。
- 两端分别通过 `Callback<ErrorCode>` 报告完成结果，需要阻塞等待时使用 [`MakeSync`](./core-op.md) 包装 `GetReadPort()` / `GetWritePort()`。

---

## 公共接口

```cpp
class Pipe
{
 public:
  // 使用给定共享数据队列容量（字节）构造
  explicit Pipe(size_t buffer_size);

  // 非拷贝/非赋值
  Pipe(const Pipe&) = delete;
  Pipe& operator=(const Pipe&) = delete;
  ~Pipe();

  // 端口访问
  ReadPort&  GetReadPort();
  WritePort& GetWritePort();
};
```

- `buffer_size`：共享队列容量（字节），必须大于 0，创建后不可更改。
- `Pipe` 不直接提供 `Size()` 等方法，通过 `GetReadPort()` / `GetWritePort()` 使用端口接口。
- 析构不取消挂起请求，也不释放队列存储；销毁前须确保相关请求、回调及持有写入权的 `Stream` 已结束。

---

## 使用方式

### 异步回调示例

```cpp
LibXR::Pipe pipe(256);

auto& r = pipe.GetReadPort();
auto& w = pipe.GetWritePort();

int read_done = 0;
int write_done = 0;

auto on_read = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, int* flag, LibXR::ErrorCode ec)
    {
      UNUSED(in_isr);
      *flag = (ec == LibXR::ErrorCode::OK) ? 1 : -1;
    },
    &read_done);

auto on_write = LibXR::Callback<LibXR::ErrorCode>::Create(
    [](bool in_isr, int* flag, LibXR::ErrorCode ec)
    {
      UNUSED(in_isr);
      *flag = (ec == LibXR::ErrorCode::OK) ? 1 : -1;
    },
    &write_done);

uint8_t buf[16];
const uint8_t data[16] = {};

LibXR::AsyncRequest req = r({buf, sizeof(buf)}, on_read);  // 数据不足，读请求进入 PENDING
LibXR::ErrorCode wec = w({data, sizeof(data)}, on_write);  // 写入后同步完成挂起读并触发 on_read / on_write
UNUSED(req);
UNUSED(wec);
```

### 通过 `MakeSync` 包装端口

```cpp
static LibXR::Pipe pipe(256);
static auto pipe_read =
    LibXR::MakeSync(pipe.GetReadPort(), std::chrono::milliseconds{100});
static auto pipe_write =
    LibXR::MakeSync(pipe.GetWritePort(), std::chrono::milliseconds{100});

const uint8_t tx[16] = {};
uint8_t rx[16] = {};

LibXR::ErrorCode wec = pipe_write({tx, sizeof(tx)});
LibXR::ErrorCode rec = pipe_read({rx, sizeof(rx)});
```

> `Pipe` 的写完成表示字节已经进入共享队列，不等待读端消费；队列空间不足时，写入返回 `FULL`。
