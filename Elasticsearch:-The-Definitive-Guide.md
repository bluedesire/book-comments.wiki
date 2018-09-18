# 基本概念

## Document

应用中的实体或对象序列化为json对象，有key/value pair组成。

## ES 的基本概念和关系数据的对比

Relational DB ⇒ Databases ⇒ Tables ⇒ Rows ⇒ Columns

Elasticsearch ⇒ Indices ⇒ Types ⇒ Documents ⇒ Fields

## Index在ES中的几种含义

Index作为名词时，指ES中的一个数据库。

Index作为动词时，指存储一个文档到一个数据库。

倒排索引，默认情况下，文档中的每个字段都会建立倒排索引，以便该字段可以被搜索。

## Java API

Node client是client加入到ES集群作为一个非数据节点，不持有数据，但知道集群中数据在哪个节点上，能直接转发请求至持有数据的节点。

Transport client是一个轻量级的client，负责发送请求至远端集群，不加入集群本身，简单的转发请求至集群中的一个节点。

## Node

每个集群有一个或多个节点组成，每个节点运行一个ES的实例，每个集群内的节点拥有相同的cluster.name。用户可以直接与集群内任意节点交互，包括master node，每个节点都知道文档存储在哪个node，并转发请求至相应node。和客户端交互的node负责收集响应并最后返回结果只客户端。

## Master node

集群中的每个节点都可能被选举为master node，master node集群内的创建、删除index，增加、删除节点。master node不参与文档级别的查询、修改，不会成为集群的瓶颈。

## Shard

Index只是逻辑命名空间，存储index数据分片的基本单元是shard，shard可以认为是数据的容器。shard分为primary和replica，每个document属于唯一的primary shard，replica shard是primary shard的拷贝，提供数据冗余。

## Document Metadata

_index 文档存储的数据库名

_type 文档的类型

_id 文档id

## 文档查询路由

ES通过路由字符串来确定文档的primary shard，算法是shard = hash(routing) % number_of_primary_shards。routing的取值默认是文档的_id，但可以自定义该值。

## Mapping

Index中的每篇Document都属于一个类型，每个类型都有自己的mapping（schema定义）。

Mapping中包括properties/metadata/setting/other setting几部分内容。

#### properties

其中properties是文档中包含的每个field的mapping定义，包括type/index/analyzer。

type定义每个field的数据类型。ES支持的类型：

String: string
Whole number: byte, short, integer, long
Floating-point: float, double
Boolean: boolean
Date: date
index设置field是否可以搜索，有analyzed/not_analyzed/no三个选项，默认是对字符串analyzed，会字符串进行分析。

analyzer设置文本filed的分析器

#### metadata

_source field中用json格式存储了整个文档的内容，如果不想存储存储空间，可以禁用_source字段。在所有条件中也可以通过_source字段来指定返回结果的field，而不是返回整个文档。

_all将所有field作为一个大字符串来索引，可以禁用所有该字段，但也可以include_in_all来细粒度的控制哪些field被加入到_all中。

_id 文档的字符串ID，ES中并不存储和索引该字段

_type文档的类型名，ES中只索引，但不存储该字段

_index文档所属的index，ES中不存储和索引该字段

_uid由_type和_id组合成的 type##id，ES存储并索引该字段

## Dynamic Mapping

dynamic mapping是ES碰到文档中一个未知的field，使用dynamic mapping来决定datatype，自动增加新的field到type mapping中。通过dynamic setting来控制是否打开，true（默认）/false（忽略）/strict（抛出异常）。

如果是字符串，可以设置date_detection来关闭自动检测是否为字符串类型。

dynamic_templates可以对新检测到的field拥有完全的控制，可以针对filed名字或datatype来应用不同的mapping。

_default mapping可以通过_default_可以作为新的type的模板。

## Index Aliases

Index alias类似于符号链接或者快捷方式，指向一个或多个index，可以用在所有需要index参数的API中。主要用于数据reindex，从一个index切换到另一个index，对多个index分组，对一个index上一部分文档创建视图。alias还可以指定routing和filter来过滤index中的一部分文档。

## Analysis

对文本进行去停用词、分词、规则化。

## Query DSL

query是判断文档内是否和查询条件的相似度，性能不如filter。query用在全文搜索的场景或需要计算相似性的场景，其他情况都用filter。

* match_all Query 匹配所有文档，常和filter结合使用，所有文档被认为是同等相关，_score都为1。
* match Query 标准查询Query，如果用在全文索引的field上查询，ES会用改field相同的分析器分词查询条件。如果是查询确切值field或者not_analyzed字符串field，ES会查询查询条件的确切值。确切值查询最好用filter代替，因为查询结果可以被缓存。
* multi_match Query 在多个field上查询
* bool Query 合并must和should匹配的结果

## Filter DSL

filter是判断文档内是否包含某个确切值的判断，性能好，结果可缓存。filter的目的是减少query的文档数量。

filter会自动缓存结果，加速后续查询。

* term Filter 用于匹配确切值

* terms Filter 用于匹配多个确切值

* range Filter 用于匹配值区间， gt/gte/lt/lte

* exists and missing Filters exists和missing filter用来查找指定field是否有一个或多个值或者有无值，类似于IS_NULL(missing)和 NOT IS_NULL(exists)

* bool Filter 用布尔逻辑连接多个filter，可用三个参数must(and)/must_not(not)/should(or)

## Filter Order

Filter的顺序对性能影响很大，尽量将更具体的过滤条件放在前面，就是能过滤掉更多文档的条件放在前面。

将有cache的filter放在没有cache的filter前面。

## 组合Query和Filters

因为search api只能接受一个“query"参数，通过“filtered”将filter和query条件包进另一个query查询中，这个叫filtered query，这个是将filter应用到query上。但很少将query应用到filter上的场景，也就是将query嵌套进filter。只用Filter的query，其实和将filter应用到match_all。

#### search_type

* count 只包含query phase，不返还搜索结果，只返回满足查询条件的文档数量

* query__and__fetch 将query和fetch phase结合为一步，属于ES内部优化，不需要主动指定

* dfs_query\_then\_fetch

* dfs__query_and__fetch

* scan 和scroll API结合使用，用户读取高效地读取大量文档

## Sorting

ES 默认根据相关性分数也就是_score的值降序排序查询结果，match_all query返回的_score值全部为1。

自定义排序字段，通过sort来配置排序field，自定义排序后_score默认不计算值。

多级排序，首选按照第一个排序标准排序，当第一个排序字段相同时，按照第二排序字段排序。

多值field可以通过操作函数合并为一个值再排序。

字符串排序对也是多值排序，全文analyzed字符串会消耗大量内存，慎用。解决方案是对需要对字符串排序的字段用fileds设置为not_analyzed的index，就是将同一个field设置两个不同index。

## 相似度

ES中使用的计算相似度的算法是TF/IDF

## Fielddata

fileddata是为了解决倒排索引查找一篇文档中存在哪些词引入的，倒排索引是将词映射到文档，fielddata是将文档映射到词。搜索主要利用倒排索引查找文档，而aggregation主要利用fielddata来计算值。为了加快排序，ES将准备排序field的值全部加载到内存。其实ES会将所有文档的值加载到内存。fielddata会在field排序、对field聚合运算、某些过滤器或者脚本引用到filed时。fielddata会消耗大量内存，特别是存在高基数的field。

## 搜索过程

搜索过程包括两个步骤，第一步是找到匹配条件的文档，第二步是对匹配的文档排序。

## Query phase

查询请求被广播到index的所有shard（primary或者replica），每个shard执行本地搜索，构建一个匹配文档的优先级队列。请求节点负责合并所有shard的优先级队列，并最终排序。

## fetch

query阶段识别了哪个文档满足搜索条件，但fetch阶段负责读取对应的文档。协调节点从query结果中识别哪些文档需要获取，通过发起mget请求至相关的shard，每个shard加载对应的文档并返回给协调节点。一旦协调节点获得了所有文本，返回结果给客户端。

## Deep Pagination

协调节点需要对number_of_shards * (from + size)篇文档进行排序才能找到正确的size参数设定的文档。一般10k-50k是极限，超过这个量级会对ES造成很大cpu、内存、网络的压力。

如果确实需要获取大量文档，可以用带禁用排序的scan搜索。

## scan-and-scroll

scroll搜索取ES的一个快照，在scroll请求发生后index中的任何修改都被忽略，只保持请求启动时历史数据快照。

scan操作是禁用排序，从每个shard返回批量的文档。

index setting

number_of_shards设置primary shard的个数，创建后不可修改

number_of_replicas设置拷贝的份数，随时可以修改

document在Lucene中式key/value pair列表，Lucene中也没有type和mapping的概念。

## Refresh API

由于ES底层依赖Lucene的倒排索引，新写入的文件需要等待写入segment后才能被搜索到。refresh API是文档写入到文件系统的cache后，Lucene即可以搜索到，但是还是一个代价很高的操作，仅可以用于测试。ES默认每秒钟都会refresh一次，实现近实时搜索效果。可以通过index的settings设置refresh_interval来设置更长的refresh时间来提高吞吐率。

## Structured search

查询结构化的field，例如时间、日期、数字等，可以对这些field进行逻辑、数学运算。

对结构化查询，结构是yes/no。

## full-text search

全文搜索和基于词的查询的区别在于，基于词的不会对查询的词进行分析，只是做完全匹配操作。

全文搜索是想将查询的字符串用分析器分成一个词的列表，再将每个词用基于词的查询结果，再将结果组合。

## Aggregations

用于生产数据的统计信息

* buckets 满足条件的文档集合
* metrics 对一个bucket内文档的统计量
* scope aggregation对query的结果context下进行聚合计算
* global bucket 会旁路掉query scope，直接包含所有文档进行聚合计算
* filtered query 会对搜索结果和聚合都
* Filter Bucket 在aggs中加入filter，filter bucket会叠加在query scope上进行聚合计算
* post filter 在query后再执行filter，所以不影响query scope，也就不影响aggregation的范围
* ES支持两个近似聚合操作approximate aggregation（cardinality和percentiles)，cardinality是基于hyperloglog算法实现，percentile是基于TDidest算法实现。
* significant_terms 是找出非常识性共性的数据，就是对聚合计算的scope来说具有的共同特性，但和全量的数据又有显著性差异

## circuit breaker

ES会检查一个查询涉及的fielddata预计消耗内存大小，如果预计内存使用大于限制，circuit breaker会触发，query会被中断并返回异常。

## Doc Values

fielddata在存入时写入到磁盘的方式保存fielddata

## Application-side join

在文档中保存不同类型文档的关联key，实现join操作。适合的场景是有一类文档的数量很少并且很少修改，可以缓存搜索结果，避免经常执行第一个query。

## Denormalize

将数据去范式化，在文档中存储冗余数据，保证一篇文档有所有需要查询的字段。

## Field Collapsing

将字符串字段保存not_analyzed的原始特性，使该字段既可以全文搜索又可以作为聚合的确切值

## Parent-child relationship

可以通过指定文档的parent来将建立文档之间的一对多连接，parent、child文档是独立的文档，这点是和nested object的区别。父文档和子文档都可以独立的更新删除。父子文档都会存储在同一个shard上，父子关系映射作为fielddata数据存储。子文档的routing使用父亲文档的id而不是自身的文档id。子文档更新、查询、删除等操作时需要指定父亲文档id。

## nested object

是为了解决存储对象object数组时导致对象的属性对应关系损失的问题，每个nested object被保存为一个隐藏的独立文档。但由于这些对象是隐藏的，不能直接访问、更新、删除nested object，只能整个文档更新。通过mapping中的type指定为nested

## Index template

在ES中设置index模板，来设置自动创建或手动创建的index的setting和mapping。通过index的名称来匹配模板。

## cluster state

在集群中每个节点上包括client node都保存着集群级别的setting、集群中所有节点信息、index及setting/mapping/alias、每个index的shard及其所在位置等信息。只有master node会更新这个cluster state。

# 配置优化

## Heap Size

不要使用超过50%的可用内存

不要超过32G内存，JVM使用了压缩指针（4字节），超过了32G会使用8字节指针，会多消耗很多内存。

## Fielddata

配置indices.fielddata.cache.size参数，默认该参数是无限制，不会从内存中淘汰fielddata，达到极限将无法加载新的field值。

## circuit breaker

indices.breaker.fielddata.limit 设置circuit breaker触发条件，这个值一定要比fielddata_cache大

## Doc Values

可以在mapping中开启fielddata写磁盘的选型，对数值、日期、布尔、not_analyzed字符串有效

## preloading fielddata

ES默认是延迟加载fielddata到内存。可以通过mapping来配置fielddata.loading为eager提前将fielddata加载只内存，减少数据加载延迟。

## Global oridnals

通过将字符串的fielddata编码为数字来节约fielddata的内存使用空间，通过mapping的fielddata.loading设置为eager_global_oridnals

## Depth-First vs Breadth-First

ES在默认的aggregation操作中使用的是depth-first策略，也就是先构建完整的tree，在通过剪枝减少结果。都大部分聚合是合理的，但是在少数情况下会产生combinatorial explosion。breadth-first策略是先执行第一层次的聚合，在执行下一步聚合计算前执行剪枝，去掉无用数据。通过设置aggregation中的collect_mode为breadth-first。breadth-first只有在聚合产生的bucket数量比文档数还多时才使用。

## Migrate Old Indices

启动node的时候可以设定标识，index的setting可以指定标识来指定index存储的node。

## Optimize indices

可以将index下的多个shard合并为只有一个segment，可以优化查询的性能，节约资源，不过需要注意在合并shard时，将replica关闭在合并。

## Close Old indices

当index中的数据变得没有访问时，可以暂时将其关闭，这样只占用硬盘资源而不会消耗其他资源。

## ES的硬件配置

64G内存比较理想，大于64G内存可能会遇到麻烦，对cpu的要求不高，多核比主频重要

硬盘容量足够大，SSD或者高转速的硬盘能提高性能，RAID0也能提高性能，SSD硬盘注意修改操作系统的IO调度策略

网卡千兆网足够

JVM推荐用java 7，不要修改JVM的参数。

## ES recovery设置

为了防止ES集群部分机器重启，导致数据被大范围的误恢复，可以设置recovery的门槛，最少有多少台机器在线，或者等待多长时间。

## 组播Vs单播

关闭组播使用单播来发现集群

## 一定不要修改的配置

不要修改默认的GC
不要修改线程池大小，默认线程池大小和cpu核数一致

## 堆内存

修改堆内存大小

通过系统变量ES_HEAP_SIZE或者启动参数 Xmx和Xms来设定堆内存大小

将堆内存设置为总内存的一半，留一半内存给Lucene使用

堆内存大小不要超过32G，这样JVM可以使用压缩指针，节约总线带宽和CPU资源和内存。

如果有大内存机器（大于64G），可以考虑在一台物理机上运行多个node，但要打开配置cluster.routing.allocation.same_shard.host: true，防止primary/replica shard存储在同一台物理机上

## 内存swap

关闭os的swapping

## 文件句柄

修改文件句柄和MMap的数量

## bulk操作

使用bulk操作存储文档，每次存储的大小5-15MB之间比较合理

## Refresh周期

对日志应用，不追求实时性，可以将内存缓存刷到文件系统缓存的周期设置得更长一些，refresh_interval为10s或者更长，默认的是1s。

## Flush周期

ES默认每30分钟主动flush一次或者文件大小大于512M。flush才是将segment写入到磁盘。

# HTTP基本操作

## ES http请求的模式

curl -X<VERB> '<PROTOCOL>://<HOST>:<PORT>/<PATH>?<QUERY_STRING>' -d '<BODY>'

VERB
The appropriate HTTP method or verb: GET, POST, PUT, HEAD, or DELETE.

PROTOCOL
Either http or https (if you have an https proxy in front of Elasticsearch.)

HOST
The hostname of any node in your Elasticsearch cluster, or localhost for a node on your local machine.

PORT
The port running the Elasticsearch HTTP service, which defaults to 9200.

QUERY_STRING
Any optional query-string parameters (for example ?pretty will pretty-print the JSON response to make it easier to read.)

BODY
A JSON-encoded request body (if the request needs one.)

## 创建Index和mapping

PUT /{index}/_mapping/{type}

curl -XPUT 'localhost:9200/test/_mapping' -d'

{

"type1": {

"properties": {

  "field1": {

    "type": "text"

  }

}
}

}'

或者直接在index级别连带setting一起设置

curl -XPUT 'localhost:9200/test?pretty' -d'

{

"settings" : {

    "number\_of\_shards" : 1

},

"mappings" : {

    "type1" : {

        "properties" : {

            "field1" : { "type" : "text" }

        }

    }

}
}'

## 删除index

DELETE /{index_name}

## 查看index基本信息

GET /{index_name}

也可以指定部分信息

GET /{index_name}/_settings,_mappings

## 关闭、打开index

POST /{index_name}/_close

POST /{index_name}/_open

## 创建别名

POST /_aliases

{

"actions" : \[

    { "remove" : { "index" : "test1", "alias" : "alias1" } },

    { "add" : { "index" : "test2", "alias" : "alias1" } }

\]
}

## 删除别名

/{index}/_alias/{name}

## 写入文档

PUT /{index}/{type}/{id}

POST /{index}/{type}/ 自动参数文档id

## 通过id访问文档

GET /website/blog/123

## Delete-By-Query

Delete /{index}/{type}/_query -d @deleteQuery.json

## Search Lite

简单查询可以使用search lite
GET /megacorp/employee/_search ，使用_search这个endpoint会返回top10的结果
GET /megacorp/employee/_search?q=last_name:Smith，使用q=参数加上查询条件
GET /_search 查询index所有类型的文档
GET /gb/_search 查询index下所有文档
GET /gb,us/_search 查询多个index
GET /g*,u*/_search
搜索
"query" : {} 和 "query" : { "match_all" : {} } 是等效

## 扫描
POST /{index}/{type}/_search?scroll=1m

{

"size": 100,

"query": {

    "match" : {

        "title" : "elasticsearch"

    }

}
}

再scan出来

POST /_search/scroll

{

"scroll" : "1m", 

"scroll\_id" : "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAD4WYm9laVYtZndUQlNsdDcwakFMNjU1QQ=="
}

## 使用_source字段过滤查询字段

GET /website/blog/123?_source=title,text

## 检查文档是否存在

curl -i -XHEAD http://localhost:9200/website/blog/123

## 查看mapping

GET /gb/_mapping/tweet

## Query DSL

典型语法结构

{

QUERY_NAME: {

ARGUMENT: VALUE,

ARGUMENT: VALUE,...

}

}

对特定field搜索

{

QUERY_NAME: {

FIELD\_NAME: {

ARGUMENT: VALUE,

ARGUMENT: VALUE,...

}
}

}

## 验证query

GET /gb/tweet/_validate/query

{

"query": {

"tweet" : {

  "match" : "really powerful"

}
}

}

## 分析查询错误

GET /gb/tweet/_validate/query?explain

{

"query": {

"tweet" : {

  "match" : "really powerful"

}
}

}

## 查看所有index

curl -G 'localhost:9200/_cat/indices?v'

## 查看所有type

curl -G 'localhost:9200/_mapping?pretty=true'

## 查询集群基本信息

curl 'http://localhost:9200/?pretty' 即 GET /

## 查看集群的健康度

集群级别健康信息 GET _cluster/health

index级别健康信息 GET _cluster/health?level=indices

shard级别健康信息 GET _cluster/health?level=shards

## 查看集群统计信息

node节点统计信息 GET _nodes/stats

集群统计信息 GET _cluster/stats

index统计信息 GET my_index/_stats

所有index统计信息 GET _all/_stats

## 使用CAT API查看集群情况

GET /_cat 会列出所有可用API

GET /_cat/health?v 增加?v参数会打印头部信息

GET /_cat/nodes?help ?help参数可以显示所有可用参数

GET /_cat/nodes?v&h=ip,port,heapPercent 用h参数来指定要显示的字段

GET /_cat/aliases