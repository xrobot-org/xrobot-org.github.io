---
id: perf-topic
title: Message System Performance
sidebar_position: 3
---

# Message System Performance

A comparison of latency and CPU usage between ROS 2 and LibXR on an image-message path is available in the [LibXR and ROS 2 latency comparison benchmark](https://github.com/Jiu-xiao/FuckingRosLatency); there, ROS 2 intra-process communication corresponds to the ordinary LibXR `Topic`, and multi-process pub/sub corresponds to `LibXR::LinuxSharedTopic`.

The LibXR repository covers host-side `LinuxSharedTopic` behavior in `test/middleware/test_linux_shm_topic.cpp`, including cross-process attachment and reclamation, `FULL` versus `DROP_OLD` under slow subscribers, and broadcast, drop-old, and `BALANCE_RR` subscriber modes. Sections 6 and 9 of [LinuxSharedTopic Design](../adv_coding/middleware/linux_shared_topic_design.md) present a set of Linux host measurements across three workloads:

- Continuous publication: sustained publish rate, queueing latency, and error counts;
- Per-message acknowledgement: single-message handoff latency when waiting for subscriber acknowledgement before each send;
- Slow-subscriber overload: delivered counts and latency percentiles of `FULL` versus `DROP_OLD` under fixed consumer delay.

Keep the two data paths separate when reading results. In-process `Topic::Publish()` dispatches synchronously in the publisher context, while `LinuxSharedTopic` hands shared payload slots and descriptors between processes. Match payload size, subscription mode, and consumer work before comparing them.

Read throughput together with latency and error/drop counters. If a shared-memory benchmark touches only part of a payload, bandwidth calculated from the full logical frame size represents message handoff rate; it does not mean the CPU read or wrote every payload byte at that rate.

When comparing configurations or LibXR revisions, rerun the same benchmark harness under matching host load rather than comparing numbers across different environments.
