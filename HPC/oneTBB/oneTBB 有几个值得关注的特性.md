oneTBB 有几个值得关注的特性。

**3.1 Partitioning：任务划分策略**

oneTBB 不只是把循环拆分成任务，还允许控制任务划分方式。

例如：

```
#include <oneapi/tbb/parallel_for.h>
#include <oneapi/tbb/blocked_range.h>
#include <oneapi/tbb/partitioner.h>

oneapi::tbb::parallel_for(
    oneapi::tbb::blocked_range<int>(0, 1000000),
    [](const oneapi::tbb::blocked_range<int>& range) {
        for (int i = range.begin(); i != range.end(); ++i) {
            // Compute
        }
    },
    oneapi::tbb::static_partitioner{}
);
```

oneTBB 提供多种 Partitioning 策略：

| Partitioner            | 作用                                         |
| ---------------------- | -------------------------------------------- |
| `simple_partitioner`   | 按指定 grain size 划分任务                   |
| `auto_partitioner`     | 自动调整任务划分                             |
| `static_partitioner`   | 预先确定任务划分                             |
| `affinity_partitioner` | 尽可能保持任务与之前执行它的线程之间的亲和性 |

这些策略对 Cache Locality、负载均衡和任务调度开销都有影响。

**3.2 Concurrent Containers**

oneTBB 提供了一系列并发容器：

| 容器                        | 功能           |
| --------------------------- | -------------- |
| `concurrent_queue`          | 并发队列       |
| `concurrent_priority_queue` | 并发优先级队列 |
| `concurrent_hash_map`       | 并发哈希映射   |
| `concurrent_vector`         | 并发向量       |
| `concurrent_unordered_map`  | 并发无序映射   |

例如：

```
#include <oneapi/tbb/concurrent_queue.h>

oneapi::tbb::concurrent_queue<int> queue;

queue.push(100);
queue.push(200);

int value;
queue.try_pop(value);
```

这些容器允许多个线程并发访问和更新，内部采用细粒度锁或其他并发技术实现。

oneTBB documentation



**3.3 Scalable Memory Allocator**

这是 oneTBB 一个比较有特色的功能。

多线程程序中，如果所有线程频繁调用全局 `new/delete`，内存分配器可能成为竞争热点。

oneTBB 提供：

- `scalable_allocator`
- `scalable_malloc`
- `scalable_free`
- `scalable_aligned_malloc`

它们针对多线程内存分配场景进行了优化。

aling 和线程资源管理方面有什么本质区别？这也是理解现代 C++ 并行计算框架的关键。