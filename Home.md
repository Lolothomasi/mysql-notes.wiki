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


1.0.x之前的master thread工作方式
每秒一次：
日志缓冲刷新，即使事务没有提交（总是）
合并插入（可能）（需要前一秒IO次数小于5次才触发）
至多刷新100个脏页到磁盘（可能）（根据参数innodb_max_dirty_page_pct默认90决定是否触发）
如果当前没有用户活动，则切换到backgroud loop(可能)


每10秒一次：
刷新100个脏页到磁盘（可能的情况下）（需要前10秒IO次数小于200次）
合并至多5个插入缓冲（总是）
将日志缓冲刷新到磁盘（总是）
删除无用的Undo页（总是）
刷新100个或者10个脏页到磁盘（总是）（脏页比例大于70%刷新100个，小于70%刷新10个）

background loop
删除无用的Undo页（总是）
合并20个插入缓冲（总是）
跳回到主循环（如果不空闲，总是）
不断刷新100个页直到符合条件（可能，跳转到flush loop中）（条件：buf_get_modified_ratio_pct>innodb_max_diry_pages_pct）


1.0.x之后1.2.x之前的master thread工作方式
变动如下：
引入innodb_io_capacity的百分比来控制：
在合并插入缓冲时，合并插入缓冲的数量为innodb_io_capacity值得5%
在从缓冲区刷新脏页时，刷新脏页的数量为innodb_io_capacity

innodb_max_dirty_pages_pct默认参数调整为75

引入innodb_adaptive_flushing（自适应刷新）

引入innodb_purge_batch_size,默认为20，控制每次回收undo页的数量，可以对其动态修改。

1.2.x之后的master thread工作方式
if Innodb is idle
 srv_master_do_idle_tasks();
else
 srv_master_do_active_tasks();
srv_master_do_idle_tasks:之前版本10秒操作，srv_master_do_active_tasks之前版本1秒操作

Innodb关键特性
Innodb存储引擎的关键特性包括：
插入缓冲
两次写
自适应哈希索引
异步IO
刷新邻接页

insert buffer插入缓冲：
insert buffer和数据页一样，也是物理页的一个组成部分，物理块在system表空间中
解决非聚集索引插入的离散问题，提高插入和更新性能
插入或者更新非聚集索引时，先判断该页是否在缓冲池中，若在直接插入，若不在，放入insert buffer对象中，然后再以一定的频率和情况进行insert buffer和辅助索引叶子节点的merge（合并）操作。
insert buffer触发的两个条件：
索引时辅助索引
索引不是唯一的（避免唯一校验引起的随机读）
默认最大会占用1/2的buffer pool空间
percona发布patch修正insert buffer占用过多内存。引入ibuf_poll_size_per_max_size参数，如值为3，则最大只能使用1/3的缓冲池内存。

change buffer：
1.0.x版本开始引入change buffer,可视为insert buffer的升级。这个版本开始，insert，delete，update都进行缓冲，他们分别是：insert buffer，delete buffer，purge buffer
update可分为两个两个过程：
1、将记录标记为删除（delete buffer）
2、真正将记录删除（purge buffer）
innodb存储引擎提供参数innodb_change_buffering参数开启各种buffer的选项：
inserts、deletes、purges、changes、all、none。
insrets、deletes、purges就是前面讨论过的三种buffer。change表示启用inserts和deletes，all表示启用所有，none表示都不启用。默认参数为all。
1.2.x版本开始，可以通过参数innodb_change_buffer_max_size来控制change buffer最大使用内存的数量，默认值为25，表示多使用1/4的缓冲池内存空间，最大值为50。
show engine innodb status\G
。。。。。。。
merged operation:
insert 20462, delete mark 20158, delete 4215
discarded operations:
insert 0, delete mark 0, delete 0
insert表示Insert Buffer；delete mark表示delete buffer；delete表示purge buffer；discarded operation表示当change buffer发生merge时，表已经删除，无需合并记录到辅助索引中。
insert buffer结构为b+树。

merge insert buffer
可能发生在以下几种情况下：
1、辅助索引被读取到缓冲池中
2、insert buffer bitmap页追踪到该辅助索引页已经无可用空间时
3、Master Thread

double write两次写
解决部分写失效（partial page write）问题
当写入失效时，先通过页的副本来还原该页，再进行重做。
doublewrite buffer大小为2MB，128个页，2个区。
对脏页进行刷新时，不直接写磁盘，而是会通过memcpy函数将脏页先复制到内存中的doublewrite buffer，之后通过doublewrite buffer再分两次，每次1M顺序写入共享表空间的物理磁盘上，并马上调用fsync函数，同步磁盘，避免缓冲写带来的问题。顺序写，开销不大。
show global status like 'innodb_dblwr%'\G
innodb_dblwr_pages_written:doublewrite一共写入页数，innodb_dblwr_writes实际写入次数次数。
若innodb_dblwr_pages_written:innodb_dblwr_writes远小于64:1,说明写入压力不高。
skip_innodb_doublewrite可以禁用doublewrite功能。有些文件系统提供了部分写失效的防范机制，如ZFS文件系统。

自适应hash索引
innodb存储引擎会自动根据访问的频率和模式来自动地为某些热点页建立哈希索引。
对页构造AHI的条件：
以一种模式访问100次（模式指查询的条件）
页通过该访问模式访问N次，其中N=页中的记录*1/16
哈希索引只能用来搜索等值条件的查询
官方文档显示，启用AHI后，读取和写入速度提高2倍，辅助索引的连接操作性能提高5倍。
show engine innodb status可以看到AHI的使用情况：
hash searches/s   non-hash searches/s
innodb_adaptive_hash_index来考虑是否禁用或启动该特性，默认启用

异步IO
从1.1.x开始提供了内核级别的AIO支持，称为Native AIO。编译或者运行该版本mysql时，需要libaio库的支持。windows和linux都支持Native AIO。
innodb_use_native_aio参数控制是否启用Native AIO，linux默认ON。
innodb中，read ahead方式的读取,脏页的刷新全部由AIO完成。   

刷新邻接页
刷新脏页时，检测该页所在extent的所有页，如果是脏页，一起进行刷新。
考虑两个问题：
是不是可能将不怎么脏的页进行刷新，而该页之后又会很快变成脏页？
固态硬盘有较高的IOPS，是否还需要该特性？
innodb存储引擎从1.2.x版本开始提供参数innodb_flush_neighbors来控制是否启用该特性。
对于传统机械硬盘建议启用该特性，对于固态硬盘有着超高IOPS性能的磁盘，建议关闭，设置该值为0。

启动、关闭与恢复
innodb_fast_shutdown影响着表的存储引擎为innodb的行为。可取值为0、1、2，默认值为1。
0表示数据库关闭时，innodb需要完成所有的full purge和merge insert buffer，并且将所有的脏页刷新回磁盘。这需要一些时间，有时甚至要几个小时来完成。如果在innodb升级时，必须将这个参数调为0，然后再关闭数据库。
1是默认值，表示不需要完成full purge和merge insert buffer操作，但是在缓冲池中的一些脏页还是会刷新到磁盘。
2表示不完成full purge和merge insert buffer操作，也不将缓冲池中的脏页刷新到磁盘，而是将日志都写入文件。这样不会有任何事物的丢失，但是下次Mysql数据库启动，会进行恢复操作。

参数innodb_force_recovery影响了整个Innodb存储引擎恢复的状况。该参数值得默认为0。
可以设置为以下参数
0:当发生需要恢复时，进行所有的恢复操作，当不能进行恢复时，如数据页发生了corruption,数据库可能发生宕机，并把错误写入错误日志中去。
1:忽略检查到的corrupt页
2:阻止master thread线程的运行，如master thread线程需要进行full purge操作，而这会导致crash
3:不进行事务的回滚操作
4:不进行插入缓冲的合并操作
5:不查看撤销日志，innodb存储引擎会将未提交的事务视为已提交
6:不进行前滚得操作

在设置了参数innodb_force_recovery大于0后，用户可以对表进行select、create和drop操作，但insert、update和delete这类DML操作是不允许的。

第3章 文件
