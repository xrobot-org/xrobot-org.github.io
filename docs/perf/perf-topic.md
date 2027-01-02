---
id: perf-topic
title: 消息系统性能测试
sidebar_position: 3
---

# 消息系统性能测试

ROS 2 与 LibXR 在图像消息链路上的延迟和 CPU 占用对比见 [LibXR 与 ROS 2 的延迟对比基准](https://github.com/Jiu-xiao/FuckingRosLatency)，其中 ROS 2 的 intra-process 通信对应 LibXR 的普通 `Topic`，多进程 pub/sub 对应 `LibXR::LinuxSharedTopic`。

LibXR 仓库在 `test/middleware/test_linux_shm_topic.cpp` 中提供 `LinuxSharedTopic` 的主机侧测试，覆盖跨进程挂载与回收、慢订阅者下的 `FULL` 与 `DROP_OLD`，以及广播、丢旧和 `BALANCE_RR` 负载分担模式。[LinuxSharedTopic 设计](../adv_coding/middleware/linux_shared_topic_design.md) 的第 6 节和第 9 节给出了一组 Linux 主机实测结果，分别对比：

- 连续发布：统计持续发布时的吞吐、排队延迟和错误计数；
- 逐条确认：每条消息等待接收端确认后再发下一条，统计单条跨进程交接延迟；
- 慢订阅者过载：在固定消费延时下比较 `FULL` 与 `DROP_OLD` 的送达条数和延迟分布。

读取结果时要区分两条数据路径：进程内 `Topic::Publish()` 在发布者上下文同步分发；`LinuxSharedTopic` 通过共享 payload 槽和描述符在进程间交接。两者的 payload 大小、订阅方式和消费者处理量应保持一致后再比较。

基准输出中的吞吐、延迟和错误计数需要一起看。共享内存测试若只更新 payload 的部分字节，则按完整帧大小折算出的带宽表示逻辑消息交接速率，不等同于 CPU 实际逐字节读写了同样的数据量。

比较不同配置或不同 LibXR 版本时，使用同一套基准代码在相同主机负载下重新测量，不直接混用旧环境下的数值。
