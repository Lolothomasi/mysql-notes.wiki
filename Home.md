# Welcome to the mysql-notes wiki!
show engine\G
create table t1 engine=Innodb;
行锁设计 支持MVCC 支持外键提供一致性非锁定读

Innodb插入/更新 操作 800次每秒

Innodb plugin 历史产品

inoodb io 线程:
insert buffer thread/log thread/read thread/write thread
数量为1/1/4/4

purge thread
回收使用并分配的undo页
1.1版本后出现的新进程，缓解master thread进程压力。
innodb_purge_threads
1.1版本默认数量为1，只能为1
1.2开始支持多个


page cleaner thread
1.2引入，处理脏页的刷新操作，减轻master压力以及对用户查询线程的阻塞。

内存：
缓冲池：
innodb_buffer_pool_size
缓存页类型：
索引页，数据页，undo页，插入缓冲，自适应哈希索引，innodb存储的锁信息，数据字典信息等。
1.0版本开始，允许有多个缓冲池实例，没个页根据哈希值平均分配到不同的缓冲池中。
innodb_buffer_pool_instances

查看池信息：
show engine innodb status\G
---BUFFER POOL 0
.
.
.
---BUFFER POOL 1
.
.
.
MYSQL 5.6开始，通过information_schema下的表INNODB_BUFFER_POOL_STATS来观察缓冲的状态
select pool_id,pool_size,free_buffers,database_pages
from innodb_buffer_pool_stats

缓冲池中页大小16k

innodb_old_blocks_pct控制LRU新数据插入的midpoint的位置默认为5/8（尾端37%）处
midpoint之前为new list之后为old list

innodb_old_blocks_time
用户表示页读取到mid位置后需要等待多久才会被加入到LRU列表的热端

页从LRU列表的old部分加入到new部分，称为page made young
因为innodb_old_blocks_time限制，没有加入，称为page not made yong

show engine innodb status\G中（输出的不是当前状，是过去一段时间的数据库状态）
buffer pool hit rate通常不应该小于95%，需要观察是否由全表扫描引起

版本1.2开始，可以通过表INNODB_BUFFER_POOL_STATS来观察缓冲池的运行状态：
select pool_id,hit_rate,pages_made_young,pages_not_young
from information_schema.innodb_buffer_pool_stats\G
可以通过INNODB_BUFFER_PAGE_LRU查询页类型

脏页即在LRU列表中又在Flush列表中
show engine innodb status中的modified db pages 24673显示脏页的数量
通过查询innodb_buffer_page_lru来查看脏页类型，需要加上条件old_modification>0
输出table_name为null表示该页属于系统表空间

重做日志缓冲
innodb存储引擎首先将重做日志信息放入这个缓冲区，然后将一定频率将其刷新到重做日志文件。
不需要很大，每秒会刷新缓冲中的数据到日志文件，只要保证每秒产生的事务量在缓冲大小之内即可。
默认8M满足绝大部分的应用。
刷新条件：
1、master thread每一秒刷新一次
2、每次事务提交时会刷新
3、当重做日志缓冲池剩余空间小于1/2时，刷新

额外的内存池
在申请很大的Innodb缓冲池时，也应考虑相应地增加这个值。



checkpoint技术：
checkpoint解决以下几个问题：
缩短数据库的恢复时间
缓冲池不够用时，将脏页刷新到磁盘
重做日志不可用时，刷新脏页

LSN(Log Sequence Number)，用来标记版本。
show engine innodb status

Sharp checkpoint：刷新所有脏块，关数据库时会触发，默认工作方式，参数innodb_fast_shutdown=1
Furry checkpoint：刷新部分脏块，innodb中可能发生如下几种情况的，fuzzy checkpoint：
master thread checkpoint:每秒或每10秒，异步动作
flush_lru_list checkpoint：1.2.X版本开始，这个检查点放在page cleaner线程中进行，用户通过innodb_lru_scan_depth控制LRU中的可用页数量，默认值为1024，小于该参数触发checkpoint
async/sync flush checkpoint：重做日志不可用的情况，需要强制将一些页刷新回磁盘，page cleaner thread处理不会阻塞用户查询线程
dirty page too much checkpoint：脏块太多，innodb引擎强制进行刷新，innodb_max_dirty_page_pct，默认值75，表示脏块占据缓冲池75%触发


master thread工作方式
每秒一次：
日志缓冲刷新，即使事务没有提交（总是）
合并插入（可能）
至多刷新100个脏页到磁盘（可能）（dirty page too much checkpoint）
如果当前没有用户活动，则切换到backgroud loop(可能)

每10秒一次：




