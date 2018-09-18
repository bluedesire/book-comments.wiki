这应该是最近两年读过信息量最大的一本书了，涉及了基础的数据结构、查询语言、存储引擎、编解码技术、数据库理论、分布式理论（复制、分区、事务、一致性）、各类批处理、流式引擎等，而且技术都是当前流行的最新技术，非常实在。

# Foundations of Data System
## Reliable, Scalable, and Maintainable Applications
这本书主要关注数据系统的三个方面：可靠性（reliability）、可扩展性（scalability）、可维护性（maintainability）。

可靠性是指系统在面临各类软硬件故障、人为故障等情况下，能继续正确工作的能力。

可扩展性是指系统在某种负载增长的情况下，应对增长的手段是什么，在负载增加的情况下，保持性能良好的策略。一定要能定量地描述负载和性能。首先要定义系统的负载参数（load parameters）是什么，然后定义性能参数（performance）。

可维护性是指运维的简易程度、系统结构简单程度、演进能力（实现新功能特性）

## Data Model and Query Languages
数据模型不但影响软件如何实现，而且反映我们如何看待正在解决的问题的思考方式，是软件开发中最重要的部分。基于不同抽象层面，大部分系统是一个数据模型叠加在另一个数据模型之上的。

### 数据模型
关系模型适合描述many to one 这种关系，适合做join操作。而文档模型适合描述one to many这种关系，不适合join操作。文档模型不适合描述many to many关系，出现了关系模型和图模型两种解决方案。为了描述更好的描述many to many关系，又发明了network model。文档模型适合一次性读取、无固定schema、内容由层级关系的应用，无schema是一个误导性叫法，准确应该是schema-on-read（数据结构是隐含的，在数据被读取是才解释），对应的是schema-on-write（数据结构是显式定义的，在数据写入时就确定了）。

### 数据查询语言
SQL是一种声明式的语言（指定需要数据的模式，结果需要满足的条件及需要做的转化，而不需要指明如何实现），而大多数编程语言是命令式的（指示计算机用特定的顺序执行特定的操作）。

web语言中css也是声明式语言，而js则是命令式语言

MapReduce查询语言既不是命令式的也不是声明式的查询语言，介乎之间的一种查询语言，通过将查询逻辑代码段放入到map-reduce框架中重复调用代码段。

### Graph-Like Data Models
适合表示复杂的many to many关系，图包含点（vertices）和边（edges）。主要两类的图property graph和triple-store，声明式查询语言包括Cypher/SPARQL/Datalog，命令式的查询语言包括Gremlin和pregel的查询框架。

## Storage and Retrieval
主要是两类存储引擎：log-structured 和page-oriented

### Data structure
索引是从主数据衍化出来的附加数据，用于辅助快速定位数据的作用，维护索引会招致写性能的损失。

Hash Index

类似于编程语言里的字典，优点是key-value查询高效，确定是必须能在内存中存储和不方便做范围扫描。

SSTables and LSM-Trees

按照key进行排序序列文件，每个key只在一个segment file中出现一次。这种结构具有合并segment算法简单、不需要将所有key存储在内存、支持范围扫描。

Constructing and maintaining SSTables

将新写入的记录加入到内存中的平衡树数据结构中，也就是memtable。

当memtable变大，写入到磁盘为SSTable文件。

读数据时，首先从memtable中读，如果没有再从最近的segment中读，如果没有再读下一个segment。

后台程序运行合并压缩segment。

B-Trees

log-structured索引是将数据库按写入顺序拆分为若干个大小不一的segment，而B树则是将数据库拆分为固定大小的page，每次读写一个page。B树组织成树结构，每个节点包含子节点的key和引用。B树每次写都是覆盖整个page内容，而不改变page的位置，这样保持其他page不需要改写。当page容量满了，就需要拆分为两个page，这时会涉及到覆盖父节点的page。而通过write-ahead log来保障crash后的恢复。

B树和LSM树的比较，通常认为B树读更快，而LSM树写更快。LSM写的吞吐量更高，压缩率更高，写开销小。缺点是后台进程压缩合并segment对性能的影响。B树的有点事每个key只存在于唯一一份，方便进行实物隔离之类的操作。

### Transaction Processing or Analytics
事务处理和分析主要是两种不同的访问模式的区别，如下图



数据仓库是从各OLTP数据库使用ETL技术导入的只读拷贝数据，从而不影响OLTP情况下分析师可以进行核心查询。

星型和雪花模型

事实表（fact table）表示事件，维度表（dimension table）作为事实表的外键引用

### Column-Oriented Storage
将数据按照列来集中存储，而不是按照行存储，具有压缩率高、内存带宽和矢量化操作等优点，但写入的代价很高。

Data Cubes and Materialized Views 为了提高查询的性能，提前将一些查询的结果预计算存储为实际的表。

## Encoding and Evolution
为了应对需求的变更，实现服务器端的滚动升级和客户端兼容，向后兼容（backward compatibility）是指新代码能读取老代码写的数据，向前兼容（forward compatibility）是指老代码能读取新代码写入的数据。

### Formats for Encoding Data
数据有两种表现方式，在内存中和写入到磁盘和网络的字节流。在内存表示和磁盘网络表示之间的转换就是编解码。

常见的编码格式包括JSON、XML、CSV及各种二进制变种。

需要schema的二进制编码主要有Thrift、Protocol Buffer及Avro。Avro的编解码运行读写端使用不同版本的schema，通过schema翻译来转换，版本可以嵌入在数据中或加入版本号来识别shema版本。

有schema协议的优势在于结构更紧凑、schema具有很好的文档记录作用，更方便做兼容性验证，静态语言支持更好（类型检查，自动生成代码）。

### Modes of Dataflow
在不同进程之间数据流动的方式：通过数据库、通过服务调用、通过异步消息传递。

通过数据库来作为数据交换途径时，如果存在schema演进的情况，需要注意新老版本的程序写入数据的相互影响。

web services的技术包括REST及SOAP。

老式的RPC技术包括EJB、RMI、CORBA、DCOM等，这些技术复杂而且不提供向前或向后兼容性。rpc的目的是使一个远程网络请求像调用本地编程语言的一个方法一样。但远程调用和本地方法的调用存在很多本质的区别，rpc掩盖了这种区别，逐渐被淘汰了。

通过消息代理或actor来交换数据，actor模型是一种在单一进程中并发的模型，将逻辑封装为actor，通过异步消息通信，保留本地状态，不直接处理线程。

# Distributed Data
将数据分布到多台机器的原因：容量或处理能力超过单台机器的能力、容错和高可用、在不同地区部署降低延迟。

提高处理能力有shared-memory architecture/shared-disk architecture/share-nothing architectures几种。

## 将数据分布到多个节点的方法：复制和分区。

## Replication

### Leader and Followers
复制可以通过主从模式，先写入主节点，然后主节点将数据按照相同的顺序写入到其他副本。

复制方式可以是同步或异步方式，同步方式好处是主副本数据的一致性有保证，确定是延时不确定而且可靠性差。异步方式好处是延时短，缺点是主节点故障时容易出现数据丢失。

复制处理新节点加入和节点失效（从节点catch-up recovery，主节点failover）。主节点failover有很多可能导致数据不一致的问题需要注意。

复制日志的实现方式：通过数据库操作语句复制、WAL日志复制、logical（row-based) 日志复制、Trigger-based 复制。

### Problems with Replication Lag
为了容错只是复制数据的一个原因，还有原因是为了可扩展性和延时。

Read Your Own Writes 需要保证read-after-write consistency。

Monotonic Reads 保证多次顺序的读取，后面的读取的值不会看到时间回退。

Consistent Prefix Reads 一系列的写按照顺序发生，任何读取这些写入都是相同的顺序。

### Multi-Leader Replication
在同一个数据中心中采用多主节点的场景很少见，主要用于异地多数据中心的场景，具有离线操作的客户端，协同编辑等场景。主要可以提升访问性能、数据中心故障及网络故障的可用性。

Handling Write Conflicts 多主节点的问题在于可能找出数据冲突，需要有冲突解决机制，冲突处理比较麻烦。

Multi-Leader Replication Topologies 从一个节点到另一个节点写数据的通信路径，有环形、星型、全网络型几种。

### Leaderless Replication
无主节点的数据写入和读取主要要依赖quorum consistency来处理容错和数据正确性问题。

也存在并发写入冲突、并发读写问题、部分写入成功部分失败、部分节点失效恢复旧数据导致数据失效、时间同步等很多问题。

缺乏良好处理数据顺序的机制。

主要用在强调高可用、低延时但对过期数据不敏感的场景。

sloppy quorum 读写仍然要求w和r的个数满足大多数的限制，但是包括一些不是数据宿主的节点，待网络恢复后临时宿主将数据迁移至真正数据的宿主。

对并发写入可以通过版本控制、合并写入等机制来处理。

## Partitioning
分区主要的目的为了可扩展性，一般与复制一起组合起来使用。

### Partitioning of Key-Value Data
将数据按照key分布到多台机器上

Partitioning By Key Range 通过key的范围来分区，在每个分区中key排序，分区范围可以通过人工指定或其他策略。存在的问题可能有数据热点和写入分布不均衡。

Partitioning By Hash of Key 为了避免数据倾斜和热点，可以采用hash函数来确定key的分区，但无法进行范围扫描。有一些折中方案，利用key的第一部分hash，其他部分作为范围来分区。

### Partitioning and Secondary Indexes
Partitioning Secondary Indexes By Document 每个分区维护自己的二级索引，只覆盖本分区的文档，也叫本地索引。这种方式带来到了查询代价高的问题，写数据只需要在本分区内进行更新。

Partitioning Secondary Indexes by Term 构建全局的索引覆盖所有分区，然后将二级索引也进行分区。优点是查询效率高，缺点是更新索引非常复杂，代价高。

### Rebalancing Partitions
在扩容、更新硬件等情况下，需要对Partition进行重新均衡操作。Rebalance操作需要满足一些基本条件，重新均衡后，每个partition负载相对平均；重分布的过程不影响数据读写；不会在节点间移动不必要的数据，使重分布更快和节约IO。

Strategies for Rebalancing 分配固定个数分区，保证每个节点上有足够多的分区。动态分区，当分区达到一定大小就拆分为两个分区。正比于节点数分区策略。

Operations：Automatic or Manual Rebalancing 手工操作比较繁琐、自动操作后果不可预知，可能会造成服务雪崩效应。

### Request Routing
一般有三种策略，客户端直接与所有服务节点交互，随机请求任意节点，节点再转发；客户端与路由节点交互，路由节点负责分发；客户端自己感知分区信息，直接与分区节点交互。

## Transactions
为了处理各类数据库、硬件、网络、应用程序崩溃、客户端重复提交、客户端资源竞争等异常情况，抽象出事务机制简化这些异常的处理。

### The Slippery Concept of a Transaction
The meaning of ACID

Atomicity是指一组写操作被归为一个事务，如果发生错误，这一组操作要么一起没撤销，要么一起被提交。 Consistency 是一个被滥用的词，在不同上下文的含义差异很大，在ACID上下文是指数据库应用层面的良好状态，这个状态有应用来定义，也应该有应用来维护，在数据库层面谈consistency的意义不大。Isolation指并发运行的事务相互隔离。serializable isolation指事务顺序执行，这种级别的隔离实际中很少采用，代价太高。连oracle都只是实现快照隔离的级别。Durability保证事务提交后数据不会丢失。

Weak Isolation Levels

由于serializable isolation实现代价太高，各种弱隔离方案被使用

read committed 只看到已经提交的事务的数据（no dirty reads），只会覆盖已经提交了数据（no dirty writes）

Snapshot Isolation and Repeatable Read 在备份和分析类应用场景需要保持数据库的快照一致性，就是事务可以看到所有本事务之前提交的所有事务数据。

Preventing Lost Updates 在并发写同一个对象的情况下，如何避免数据丢失，可以通过原子写操作、显示锁、compare-and-set来解决。

Write Skew and Phantoms 在先运行一个查询，基于查询结果判断是否进行写入并提交，而另一个事务的写入结果改变了当前这个事务的查询结果叫phantom。

### Serializability
一种比较可行和安全的方式是使用serializable isolation被认为是最强的隔离级别，所有的事务可以被认为是串行执行的。

通常使用三种方式来实现串行，Actual Serial Execution，Two-Phase Locking（当A事务已经读了一个对象，B事务想写同一个对象必须阻塞等A事务提交或终止；当A事务已经写某个对象，B事务读同一对象必须阻塞等待A事务提交或终止），Serializable Snapshot Isolation是乐观并发控制，而串行执行是悲观并发控制，通过MVVC技术来控制事务在提交时检查。

## The Trouble with Distributed Systems
分布式系统可能存在网络消息的丢失或延迟、时钟不同步，进程无限制暂停等部分失效的场景。为了检测失效，一般只能用超时机制，但有不能区分节点失效还是网络失效。即使检测到故障，也很难处理故障，由于没有同步的时钟，缺乏共享的内存磁盘等消息共享机制，只能通过不可靠的网络通信，很难达成一致的决定。

### Faults and Partial Failures
分布式环境和单机软件或硬件的故障不同，不会完全失效，存在部分不可用的状态。

### Unreliable Networks
由于节点之间唯一通信方式由异步的不可靠的网络传输，可能出现各种传输故障。

### Unreliable Clocks
即使有NTP、GPS等设备，多节点间做到精确的时钟同步也不太可能。

Knowledge，Truth，and Lies
The Truth Is Defined by the Majority

Byzantine Faults

System Model and Reality

synchronous model / partially synchronous model / Asynchronous model

crash-stop faults / crash-recovery faults / byzantine faults

safety(nothing bad happens) and liveness(something good eventually happens)

## Consistency and Consensus

### Linearizability
使系统看起来只有一份数据拷贝，并且所有操作都是原子的。和serializability概念并不同，serializability强调的是事务串行执行，可能事务中包含多个对象的读写。Linearizability强调的是单个对象读写的时效性，不会读写不是最新的数据。

CAP 理论其实更准确的表达式当网络分区是选择一致性还是选择可用性。CAP理论只考虑了分布式中多种状况的一种故障和一种一致性模型。

### Ordering Guantees
顺序与因果关系，causal order不是total order。lineariability是全序，任意事件都可以比较，而causality是偏序。

Sequence Number Ordering来对事件排序，采用lamport timestamp之类的序列号来实现。

Total Order Broadcast 是指节点之间的通信不存在丢失、且消息递送在所有节点保持一致。

### Distributed Transactions and Consensus
consensus是分布式系统里最重要和最基本的问题。consensus目标很简单，就是让一些节点对某件事达成一致意见。

Atomic commit and Two-Phase Commit

Atomic Commit and Two-Phase Commit (2PC) coordinator在阶段1发送一个prepare请求到每个节点，询问他们是否能够commit。coordinator收集所有节点的响应，如果所有节点yes，表示他们准备好commit，然后coordinator在阶段2发送commit请求，随后commit确实发生。如果有任何参与节点返回no，coordinator发送中止给所有节点。

### Distributed Transactions in Practice

XA是一个实现2PC的API接口

# Derived Data

## Batch Processing
系统通常可以分为三类，在线服务、批处理、流式系统

批处理的设计理念与unix的命令行程序类似，鼓励实验性操作，输入是不可修改的，输出可以完全用重跑结果替代，不会有副作用。如果批处理代码有bug或者人为操作错误，可以通过重跑来覆盖输出。如果有任务失效，可以简单重跑就可以得到和没有发生错误一样的结果，从而保证了容错。

批处理主要的框架就是MapReduce，其中join有几种方式reduce-side join / map-side join，而map-side又可以有broadcast hash join和partitioned hash join

Hadoop和MPP的区别在于MPP焦点是如何在多台机器上并行执行分析SQL查询，而Hadoop提供了更通用的执行框架（类似于操作系统）。Hadoop对数据格式没有要求，而数据库都要求满足一种数据模型。MPP是孤立的紧耦合的软件系统，为特点查询场景优化的。MapReduce给与了工程师等多的灵活表达能力。在处理错误和使用硬件资源的设计方法上存在很大差异。MPP倾向于故障发生中止整个查询，而MapReduce通过重试任务来兼容故障.MPP趋向于尽量多地使用内存来优化性能，而mapreduce尽量将每个步骤的结果写入磁盘来保存状态偏于恢复。这与google的使用环境有很大关系。

## Stream Processing
Transmitting Events Streams
Messaging System可以通过ZeroMQ等实现生产者与消费者之间的直接联系，也可以通过Message Broker(Message Queue)来中转。Databases and Streams 通过Change Data Capture等技术来捕获数据库的数据变化从而复制到其他系统。

Event Sourcing是基于事件不可变的时间日志，事件只追加方式增加。



Event Time vs Processing Time

Tumbling window vs Hopping window vs Sliding window vs Session window

Stream-Stream join vs Stream-Table join vs Table-Table join

Micro-batching and checkpointing