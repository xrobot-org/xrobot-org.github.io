## 参考资料（本节只用“硬件串口”，先不管 USB / 终端）
- STM32 硬件串口代码生成（CodeGenerator）：https://xrobot.work/docs/code_gen/stm32/stm32-code-gen-uart
- LibXR UART 驱动文档（概念与接口）：https://xrobot.work/docs/basic_coding/driver/uart
- I/O 操作模型概念（异步回调与 `MakeSync` 同步封装）：https://xrobot.work/docs/concept
- ReadPort / WritePort 与 `MakeSync` 抽象：https://xrobot.work/docs/basic_coding/core/core-rw
- 原始数据封装 RawData / ConstRawData：https://xrobot.work/docs/basic_coding/core/core-rawdata
- LibXR C++ API 参考文档（查某个类 / 函数的具体接口定义时使用）：https://xrobot.work/libxr/
本节只做“硬件串口 + 简单文本输出”，先不启用 USB CDC、终端和 STDIO::Printf。
## 本任务目标
- 在已有的 LibXR STM32 工程中，把一组硬件串口（例如 USART1）配置完整，并通过 CodeGenerator 生成对应的 STM32UART 对象。
- 理解一件事：在 LibXR 2.0.2 中，`uart.Read` / `uart.Write` 是异步操作句柄，调用时传入可选的 `Callback<ErrorCode>` 决定完成后如何通知；如果需要在任务上下文里阻塞等待完成，使用 `LibXR::MakeSync` 构造常驻同步包装对象。
- 在 app_main() 中，通过 STM32UART 周期性向 PC 串口工具发送一行简单文本（例如 "Hello from LibXR"），验证串口和 I/O 操作模型的基本用法。
## 前置条件
- 已有一个可以在 VS Code 中正常编译、下载的 LibXR STM32 工程：
  - main()（或 FreeRTOS 线程入口）中已经调用 app_main()；
  - 至少有一个 LED 闪烁示例已经跑通。
- 开发板已连接到电脑，PC 端有任意串口调试工具（例如 PuTTY、Termite、串口监视器等）。
## 一、在 STM32CubeMX 中配置硬件串口（只做 USART，不管 USB）
1. 选择一路硬件串口：
   - 打开当前工程的 .ioc。
   - 选择一组可用的串口实例（例如 USART1），将其模式设置为 Asynchronous。
   - 将 TX / RX 引脚映射到实际有连线的引脚（开发板丝印上通常会标出 TX / RX）。
2. 启用中断和 DMA：
   - 在 NVIC 配置中启用该串口的全局中断（例如 USART1 global interrupt）。
   - 在 DMA 配置中：
     - 为该串口配置发送（TX）和接收（RX）的 DMA 通道。
     - 保持默认模式即可。
   - 保存 .ioc 并重新生成 STM32 代码。
## 二、重新运行 CodeGenerator，找到 STM32UART 对象
1. 在工程根目录重新生成 LibXR 相关代码：
   - 回到 VS Code，确认当前打开的是 STM32 工程根目录（包含 .ioc 和 CMakeLists.txt 的那一层）。
   - 打开终端，在根目录执行一次完整的代码生成流程，例如：libxr stm32 setup -d .。
   - 生成结束后重新构建工程，确保仍然可以通过编译。
2. 在 app_main.cpp 中找到硬件串口对象：
   - 打开 User/app_main.cpp，搜索 "STM32UART"。
   - 应当能看到类似下面的定义（名称可能不同）：STM32UART usart1(&huart1, usart1_rx_buf, usart1_tx_buf, 5);
   - 构造参数可以这样理解：
     - &huart1：CubeMX 生成的 HAL 串口句柄。
     - usart1_rx_buf / usart1_tx_buf：CodeGenerator 为 DMA 分配的接收 / 发送缓冲区。
     - tx_queue_size（默认 5）：发送请求队列容量，控制同时可以排队的写请求数量。
     - rx_queue_size（可选，默认 0）：接收软件队列字节容量，0 时默认取 `usart1_rx_buf.size_`。
## 三、本节只需要记住的几个类型
1. STM32UART：
   - 针对 STM32 平台的 UART 驱动类，实现了 LibXR::UART 接口。
   - 负责协调 HAL 串口句柄、DMA 缓冲区和 LibXR 的 I/O 抽象（ReadPort / WritePort）。
2. `uart.Read` / `uart.Write` 与 ReadPort / WritePort：
   - `LibXR::UART` 对外暴露两个异步操作句柄：
     - `Read`（底层绑定 `ReadPort`）：`AsyncRequest operator()(RawData data, Callback<ErrorCode> done = {}, bool in_isr = false)`
     - `Write`（底层绑定 `WritePort`）：`ErrorCode operator()(ConstRawData data, Callback<ErrorCode> done = {}, bool in_isr = false)`
   - 不传回调（默认 `{}`）时，请求入队后立即返回，不需要等待完成。
3. RawData / ConstRawData（长度从哪里来）：
   - RawData 和 ConstRawData 用来把“一段内存的起始地址 + 字节数”打包在一起：
     - RawData 用于可读写数据。
     - ConstRawData 用于只读数据。
   - 当你准备了一段待发送的数据时，例如：`uint8_t msg[] = "Hello from LibXR\r\n";` 可以构造一个 `ConstRawData data(msg);`。构造函数会自动记录 `msg` 的起始地址和有效长度（不包含结尾的 `\0`）。
4. `Callback<ErrorCode>`：
   - 异步操作完成时调用的完成回调，参数是 `ErrorCode`（例如 `ErrorCode::OK` 或错误码）。
   - 如果只关心“把数据放进发送队列”，可以直接省略该参数（使用默认空回调 `{}`）。
5. `LibXR::MakeSync`：
   - 将异步操作句柄（如 `usart1.Write` / `usart1.Read`）包装为**常驻的同步调用对象**，仅在任务上下文串行调用（不可在中断中使用）。
   - 支持默认无限等待，或传入 `std::chrono::milliseconds` 作为默认超时（拒绝裸整数）；也可以在单次调用时通过 `.WithTimeout(ms, ...)` 覆盖超时时间。
   - 内部已封装信号量与超时/取消状态机，无需再手动创建信号量。
6. LibXR::Thread::Sleep：
   - 与前面点灯时使用的一致，用于在主循环中控制节奏。
## 四、在 app_main() 里通过串口周期性发送文本
1. 从最简单的异步写开始：
   - 直接调用 `usart1.Write(data)`（省略 `done` 回调）：
     - 写操作把数据放入发送队列后立即返回，不会等待物理发送完毕。
     - 底层驱动在后台通过 DMA 完成发送。
2. 在 app_main() 的 User Code 区域中添加发送逻辑：
   - 打开 User/app_main.cpp，找到 app_main() 函数中最后一个 while(1) 所在的 User Code 区块。
   - 在该循环内添加类似逻辑：
     - 准备要发送的文本：
       - `static const uint8_t msg[] = "Hello from LibXR\r\n";`
     - 构造数据对象并调用异步写：
       - `ConstRawData data(msg);`
       - `usart1.Write(data);`  // 省略回调，入队后立即返回
     - 调用 `LibXR::Thread::Sleep(1000);` 控制发送间隔（例如 1 秒一次）。
   - 重新编译并下载程序。
   - 打开 PC 串口调试工具，选择正确的串口号和波特率，观察是否有周期输出。
3. 使用 `MakeSync` 进行同步等待写（可选）：
   - 在循环外（或 `static` 生命周期）创建一个常驻同步包装对象：
     - `auto write_sync = LibXR::MakeSync(usart1.Write, std::chrono::milliseconds(100));`
   - 在主循环中调用 `ErrorCode err = write_sync(data);`：
     - 当前任务会等待本次写操作完成或超时（100 ms），再继续执行后续逻辑。
     - 注意：`MakeSync` 返回的对象必须常驻（覆盖所有在飞调用及超时后延迟到达的完成通知），且只能在任务上下文串行调用。
   - 对比两种方式：
     - 直接调用 `usart1.Write(data)`：只要发送队列未满就立即返回，节奏主要由 Sleep 控制。
     - 使用 `write_sync(data)`：主循环还要等待本次写操作完成或超时，再进入下一轮。
## 五、（选做）尝试做一个最简单的串口回显
- 在 app_main() 中准备接收缓冲区 `uint8_t rx_buf[16];`。
- 使用 `auto read_sync = LibXR::MakeSync(usart1.Read, std::chrono::milliseconds(500));` 创建常驻同步读对象（或直接向 `usart1.Read(rx_data, cb)` 传入 `Callback<ErrorCode>`）。
- 读取成功后，把收到的数据通过 `usart1.Write(ConstRawData(rx_buf, sizeof(rx_buf)))` 或 `write_sync` 发回串口。
- 在 PC 串口工具中键入字符，如果能被原样回显，说明收发路径已经打通。
## 完成标准
- 已在 .ioc 中为至少一路硬件串口配置了 Asynchronous 模式、NVIC 中断和 TX/RX DMA，并重新生成 STM32 代码。
- 通过 CodeGenerator 重新生成工程后，能在 app_main.cpp 中找到对应的 STM32UART 对象，并能说清每个构造参数的含义（特别是 `tx_queue_size` 发送请求队列容量）。
- 在 app_main() 的 User Code 区域中，实现了周期性向串口发送文本的逻辑，在 PC 串口工具中能看到稳定输出。
- 能用自己的话描述：
  - `usart1.Write(data)` 省略回调时的行为是什么。
  - `Callback<ErrorCode>` 在异步串口操作中的作用。
  - 使用 `LibXR::MakeSync` 包装 `usart1.Write` / `usart1.Read` 后，主循环行为和对象生命周期有什么要求。
- （选做）完成一个最简单的“串口回显”实验：PC 端发什么，板子通过同一串口原样发回。
