数据在现实生活中普遍存在，而目前普通消费数据的方式批量计算，这中间存在割裂，这导致了Lambda架构来弥补这中间的裂痕。

提倡以流为核心来构建整个系统架构，其中核心部件就是消息队列（kafka）+ 流处理引擎（Flink），其他系统都围绕这个核心来重构。

事件时间（event time）事件在真实世界发生的时间，通常是数据记录内部的时间戳。

处理时间（Processing Time）由处理事件机器处理数据的时间。

Tumbling Window 窗口周期不重叠，是滑动窗口的一个特例。

Sliding Window 由一个统计周期和一个滑动周期两个参数控制，多久输出一次最近多长时间内的指标。

Count Window 基于计数来定义周期，而不是时间。

Session Window 基于一个过期时间来定义周期，而不限定窗口的长度。

Triggers用来自定义结果产生的触发机制来替代内置的window机制。

Watermark用于触发window的底层机制，可以自定义watermark的产生方法。

一致性的概念：at most once （没有一致性） / at least once / exactly once

checkpoint机制：通过将处理数据的位置及当时的状态写入持久化存储来实现容错。

savepoint机制：checkpoint是Flink自动产生的，当状态失效后，用来重新处理记录的一个机制。savepoint是Flink提供给用户使用的状态版本管理特征。可以通过命令行手工触发一个savepoint，也可以周期性的保持版本。

批处理是流处理的一种特例，Flink针对批处理做了一些优化处理包括backtrack的调度和恢复，特殊的内存数据结构用于hash和排序等