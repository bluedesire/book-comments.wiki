这本书比较详细的介绍了kafka使用和配置的方法，也介绍了一些kafka比较底层的机制，最后还介绍了一些流式处理系统的模式和框架。

# 1 Meet Kafka
Kafka是一个Pub/Sub消息中间件，是系统之间解耦的重要工具。

kafka中message是最基础的数据单元，一个batch可以包含发往同一个topic和partition的消息的集合。batch主要的目的是降低消息的额外网络开销，batch大小是吞吐量和延迟的一个权衡问题。

message在kafka中用topic来分类，一个topic可以有多个partition组成。

Kafka对消息的格式是不感知的，但推荐对消息采用某种schema，一致性的数据格式有利于读写消息程序解耦。

producer负责生产消息，consumer负责消费消息。consumer group可以包含多个consumer，每个partition只能被同一个consumer group中的一个consumer消费。

一个kafka服务器就是一个broker，broker负责响应消费请求和写入请求，管理多个partition，多个broker组成kafka集群。在一个集群中，只有一个broker作为集群的controller，controller负责管理集群的工作，包括broker的partition分配、监控broker的是否失效等。

每个partition在集群中属于一个broker，这个broker是这个partition的leader，partition可以被分配到多个broker上去，这些broker从leader复制partition，其他partition作为冗余，leader失效后接管。所有的消费和生产请求都必须连接到leader，有leader来处理。

# 2 Installing Kafka
选择Linux，安装Java，安装Zookeeper（zookeeper不建议超过7个节点，一致性协议的性能开始下降），安装Kafka Broker。

Broker配置broker.id、端口、zookeeper.connect（hostname、port、path）、log.dirs（数据存储路径，可以有多个目录）等。

Topic配置主要是num.partitions（partition个数，由读写的吞吐量来决定）、log.retention.ms（数据过期时间）、log.retention.bytes（数据过期partition大小）、log.segment.bytes(log segment文件大小)、log.segment.ms(log segment关闭时间)、message.max.bytes（broker限制每天消息的最大长度）。

硬件选择:需要考虑硬盘的吞吐量(直接影响kafka的吞吐量)、容量、内存大小（kafka本身使用内存很小，主要用于缓存log segment）、网络、CPU（没有硬盘和内存重要，主要是用于压缩和解压消息）

OS配置：限制虚拟内存的大小防止内存swapping、dirty page的比例、磁盘格式XFS比EXT4性能更好、网络的socket/TCP buffer的大小.

JVM 使用G1垃圾回收器.

broker尽量分布在不同的rack上，并通过配置rack-awareness参数.

kafka利用zookeeper保存关于broker、topics、patitions的元数据信息，只有consumer group的成员信息kafka集群自身的变化才在zookeeper写入。

# 3 Kafka Producers:
生成message从创建ProducerRecord开始，指定topic和message的值（也可以指定key和partition），如果制定了partition，partitioner直接把record放到对应partition，否则partitioner为record选择一个partition，然后把record加入到发送给同一个topic、partition的列表中。独立的线程会负责发现批量的记录到合适的broker。dang broker接收到消息，消息成功写入kafka，broker返回REcordMetadata对象（topic/partition/offset信息）。如果写入失败，会返回报错。

kafka的producer有三种发送模式Fire-and-forget/Synchronous/Asynchronous

Producer配置，可以配置acks（控制多少个副本收到记录才认为是写入成功）、buffer.memory（producer的缓存消息的大小）、compression.type（压缩类型）、retries（失败重试次数）、batch.size（每个发送批次的字节大小）、linger.ms（批次最长等待发送时间）、client.id、max.in.flight.requests.per.connection（控制没有接到响应producer可以发送多少条消息、可能会导致乱序）、timeout.ms/request.timeout.ms/metadata.fetch.timeout.ms（broker超时时间、请求超时、获取partition leader超时）、max.block.ms（send阻塞时间）、max.request.size（单条message或batch的总大小限制）、receive.buffer.bytes/send.buffer.bytes（TCP socket缓存）

序列化，可以实现自定义序列化接口，但不建议采用，建议用Avro序列化.

Partition如果提供了key，使用默认的partitioner是hash key到对应partition，也可以自定义实现partitioner.

# 4 Kafka consumers
consumer group可以包含多个consumer，每个partition只能由一个consumer消费，如果consumer的数量多于partition的个数，多余的consumer将空闲。

如果consumer加入、退出、崩溃都会导致partition rebalance，在Rebalance期间，consumer暂停消费。group coordinator（由某个broker担任）负责分配consumer group的partition归属关系及收集consumer的heartbeat。

Consumer API由一个无限的poll循环处理协调、rebalance、心跳、数据获取等。注意不要用多个线程使用同一个consumer，非线程安全的。

consumer配置：fetch.min.bytes（从broker接收的最少数据量）、fetch.max.wait.ms（等待接收数据最长时间）、max.partition.fetch.bytes（每个partition返回的最大数据量，必须大于max.message.size）、session.timeout.ms（consumer与broker之间的超时时间）、auto.offset.reset（offset无效或不存在时，offset是否自动重置）、enable.auto.commit（consumer是否自动提交offset）、partition.assignment.strategy（partition分配策略，range/roundrobin)、client.id、max.poll.records（poll最大消息数）、receive.buffer.bytes/send.buffer.bytes（TCP缓存）

commits and offset: kafka有个特殊的topic_offsets，记录每个partition的提交的offset。如果enable.auto.commit为true，consumer每auto.commit.interval.ms为周期自动提交offset，或者每次poll都会提交上次返回的message的offset。也可以手动提交offset，包括同步或一部提交。

rebalance可以提供实现一个接口来自定义partition增加或删除时的逻辑，可以实现特定的offset提交和清理。

可以通过seek函数来定位到partition指定的offset位置来读取消息。

通过consumer.wakeup()方法来干净地退出poll循环，必须在另外的线程调用wakeup才是安全的。

可以通过实现反序列化接口来自定义反序列化类，但建议使用Avro来反序列化。

如果需要consumer不属于某个consumer group的场景，不订阅某个topic，而是直接获取topic的partition信息，让后将这些partition赋值给consumer，但需要注意需要程序维护partition变更。

# 5 Kafka Internals
Kafka使用zookeeper维护broker的列表，broker在zookeeper上注册ephemeral node，其他组件订阅/brokers/ids路径，就可以及时了解broker退出与加入。

第一个加入的集群的broker自动创建为controller，其他broker加入试图创建controller会得到通知controller已经存在，其他broker会监控controller的变化。当controller失效，其他broker会试图创建controller。

kafka使用zero-copy的方法，直接从文件复制到网络，不需要中间缓存。

partition由多个segment file组成，每个segment或者达到文件大小限制或者达到时间限制，就关闭segment，重开一个新的segment，每个partition只有一个active segment。文件格式和消息的格式保持一致，避免解压和重新压缩的消耗。每个消息包含key/value/offset/checksum/消息格式版本/压缩编码/时间戳。如果生产者在一个批次数据都被压缩在一个请求中，broker接收到单个消息，整个消息中value中嵌套了消息，会被作为一个整体发送给消费者，消费者再解压出各条消息。

kafka中有index来帮助定位partition特定offset在segment的位置。

# 6 Reliable Data Delivery
kafka提供每个partition内消息顺序的保证、生产的消息在写入到所有同步的副本就可以认为是提交了、提交了的消息，只要有一个副本可用，就不会丢失、消费者只能读到提交了的消息。这些是kafka提供的基本保障。

副本复制是kafka提供可靠性保障的基本机制。

broker可靠性相关配置，副本梳理、是否允许unclean leader election、最小同步副本数

保障消息可靠的使用Producer，需要正确配置acks(0,1,all)参数、retry次数和正确处理错误和异常。retry可以保障at least once，但无法保障exactly once。

保障消息可靠地消费使用consumer，group.id/auto.offset.reset/enable.auto.commit/auto.commit.interval.ms这些参数都需要配置。如果要保证数据的不丢失，需要明确地提交offset，在时间处理完后主动提交offset，提交offset的频率需要在性能和消息被重复处理的可能性之间权衡，需要考虑rebalance时处理情况。

# 7 Building Data Pipelines
设计data-pipeline的几个主要考虑点，数据及时性、可靠性、吞吐量、数据格式、数据转换（ETL还是ELT）、安全性、错误处理、解耦和敏捷性

在自己开发的应用中使用producer/consumer API比较合适，在第三方应用、无法更改代码的应用，使用Connector API比较合适。

connector API 提供了很多特性，比如配置管理、offset管理、并行化、错误处理、REST管理API等。

# 8 Cross-Cluster Data Mirroring
kafka mirror 提供能在多个kakfa集群之间复制的功能，主要用过多地DC、冗余、云迁移等场景。

# 9 Administering Kafka
kafka提供了命令行管理接口，比如创建topic、删除topic、增加partition、描述topic，消费组的管理命令（list和describe组、删除组、offset管理），还有动态修改配置等。

partition管理（修改 preferred replica election、改变partition 副本数、改变副本的分布)

设置producer、consumer配置

# 10 Monitoring Kafka
监控kafka状态，可以通过JMX来获取kafka的各类指标。

一些比较重要的指标：under-replicated partition（非常重要的指标，未同步的partition个数，通常表示kafka集群有大问题了）

broker指标 active controller count/request handler idle ratio/all topics bytes in/all topic bytes out/all topics message in /partition count/leader count/offline partitions

Topic和partition的指标通常不需要太多的监控和告警，一般用于定位问题。

JVM和OS指标

producer和consumer的指标在客户端监控，主要是一些吞吐量和响应时间及错误率的指标

# 11 Stream Processing
data stream是指没有边界的数据集，主要特征包括事件流是有序的，不可变的，可重放的。

数据系统的几种架构：Request-response、Batch processing、Stream processing

流式系统的几个关键概念：Time（event-time，log append time，processing time）、状态、stream-table duality、Time windows

流处理设计模式：单个事件处理、局部状态信息的聚合、多段处理（需要全局状态）、需要外部数据的处理stream-table join、streaming join、乱序的事件处理、reprocessing