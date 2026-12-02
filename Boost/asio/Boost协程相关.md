`io_context` **本身不直接负责释放 Coroutine Frame，而是 Boost.Asio 的** `awaitable`**、**`co_spawn` **等机制负责管理 Coroutine 生命周期。**

`io_context` 负责驱动异步操作及 Handler 执行。