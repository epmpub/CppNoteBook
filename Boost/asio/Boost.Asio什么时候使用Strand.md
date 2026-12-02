

## 什么时候应该使用 Strand?



| 场景                          | 推荐方案                    |
| ----------------------------- | --------------------------- |
| 多个 Coroutine 修改同一个对象 | Strand                      |
| 多个线程访问共享数据          | Strand 或 Mutex             |
| Coroutine 之间传递命令        | Channel                     |
| Coroutine 等待其他任务的结果  | Channel / Future            |
| 需要主动取消异步操作          | Cancellation                |
| 需要保证一个业务事务不可交错  | 异步 Mutex 或专门的事务设计 |

