

## MPI、OpenMP、oneTBB 的职责对比

| 技术   | 核心抽象               | 主要职责               |
| ------ | ---------------------- | ---------------------- |
| MPI    | Process                | 多进程分布式通信与协作 |
| OpenMP | Thread / Loop          | 共享内存并行           |
| oneTBB | Task                   | 任务划分、调度与执行   |
| HPX    | Future / Task / Parcel | 异步执行与分布式计算   |

- oneTBB 更关注如何把任务分配给 CPU 工作线程。
- OpenMP 更关注如何让多个线程并行执行代码。
- MPI 更关注如何让多个独立进程交换数据、协调计算。