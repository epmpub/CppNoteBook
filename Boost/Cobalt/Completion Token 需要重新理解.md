## 核心概念:Completion Token



```c++

#define _WIN32_WINNT 0x0601

#include <boost/cobalt.hpp>
#include <boost/asio/steady_timer.hpp>

#include <chrono>
#include <iostream>

namespace cobalt = boost::cobalt;
namespace asio = boost::asio;


cobalt::promise<void> delay(std::chrono::milliseconds ms)
{
    asio::steady_timer tim{ co_await cobalt::this_coro::executor, ms };
    co_await tim.async_wait(cobalt::use_op);
}

cobalt::task<void> example()
{
    co_await delay(std::chrono::seconds(5));
    std::cout << "delay finished\n";
}


cobalt::main co_main(int argc, char* argv[])
{

	co_await example();

    co_return 0;
}

```



Asio 的所有异步操作最后一个参数都是 **completion token**(完成令牌)。它决定了"操作完成后怎么通知你",以及这个函数**返回什么**:

| token                 | `async_wait` 的返回                                  |
| --------------------- | ---------------------------------------------------- |
| 回调函数 / lambda     | `void`,完成时调用回调                                |
| `asio::use_future`    | `std::future<void>`                                  |
| `asio::use_awaitable` | `asio::awaitable<void>`(Asio 自带协程)               |
| **`cobalt::use_op`**  | **`cobalt::op<error_code>`**(可被 `co_await` 的对象) |

`cobalt::use_op` 本身是一个 `constexpr` 的 token 对象(类型为 `use_op_t`),内部通过特化 `asio::async_result` 把异步操作包装成 `cobalt::op<...>`。

## 执行过程拆解

```cpp
co_await tim.async_wait(cobalt::use_op);
```

1. **调用 `async_wait(use_op)`**:此时**并不会真正启动定时器**,只是返回一个 `cobalt::op<error_code>`,里面保存了启动操作所需的信息(initiation 和参数)。
2. **`co_await` 该 op**:
   - `await_ready()` 先检查操作是否可以同步完成(通常不行);
   - `await_suspend()` 里才真正启动定时器,并把一个内部 handler 作为完成回调,同时挂起当前协程;
3. **定时器到期**:Asio 调用该 handler,handler 把结果存入 op,并恢复协程。
4. **`await_resume()`**:取出结果返回给你。

所以它是 **lazy** 的:不 `co_await` 就不会启动。

## 错误处理

`async_wait` 的完成签名是 `void(error_code)`。`use_op` 默认的行为是:**如果 `error_code` 非零,就抛出 `boost::system::system_error`**,正常完成则 `co_await` 表达式的结果是 `void`。

```cpp
try {
    co_await tim.async_wait(cobalt::use_op);
} catch (boost::system::system_error& e) {
    // 例如被取消时是 asio::error::operation_aborted
}
```

如果不想用异常,可以用 Asio 的 token 适配器包装:

```cpp
// 返回 std::tuple<error_code>
auto [ec] = co_await tim.async_wait(asio::as_tuple(cobalt::use_op));

// 或返回 system::result<void>
auto res = co_await tim.async_wait(asio::as_result(cobalt::use_op));
```

(`as_result` 取决于你的 Boost 版本,较老版本可能不可用;`as_tuple` 更通用。)

## 取消支持

`use_op` 会自动把**当前协程的取消槽(cancellation slot)**绑定到这次操作上。因此当外部取消协程(例如 `race`、`with_timeout` 或 `task.cancel()`)时,取消信号会传递给定时器,使 `async_wait` 以 `operation_aborted` 结束。你不需要手动处理这一点。

## 总结

`cobalt::use_op` 的作用就是**把任何 Asio 风格的异步函数变成 Cobalt 能 `co_await` 的对象**,同时自动处理执行器、错误转异常和取消传递。这也是 Cobalt 与第三方 Asio 异步库(socket、timer、process 等)集成的标准方式。