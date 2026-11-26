```c++
#define _WIN32_WINNT 0x0A00
#include <boost/redis/src.hpp> 

#include <boost/redis/connection.hpp>

#include <boost/asio/co_spawn.hpp>
#include <boost/asio/consign.hpp>
#include <boost/asio/detached.hpp>
#include <boost/asio/io_context.hpp>
#include <boost/asio/use_awaitable.hpp>

#include <iostream>
#include <memory>
#include <string>
#include <tuple>

namespace net = boost::asio;

using boost::redis::config;
using boost::redis::connection;
using boost::redis::request;
using boost::redis::response;
using boost::redis::ignore_t;

auto co_main(config const& cfg) -> net::awaitable<void>
{
    // 1. 创建 Redis 连接
    auto conn = std::make_shared<connection>(
        co_await net::this_coro::executor
    );

    // 2. 启动连接管理任务
    conn->async_run(
        cfg,
        net::consign(net::detached, conn)
    );

    try
    {
        // 在循环外创建一次定时器即可,循环里复用
        net::steady_timer timer(co_await net::this_coro::executor);

        for (size_t i = 0; i < 15; i++)
        {
            // 3. 创建 Redis 请求
            request req;
            req.push("PING", "Hello world");
            req.push("SET", "name", "utools");
			req.push("GET", "name");

            // 4. 创建响应对象
            response<std::string, std::string, std::string> resp;

            // 5. 异步执行 Redis 命令
            co_await conn->async_exec(req, resp);

            // 6. 输出结果
            auto& [pong, ignore_t, name] = resp;

            std::cout << "PING: " << pong.value() << std::endl;       // Hello world
            std::cout << "GET:  " << name.value() << std::endl;       // utools

            // 等待 5 秒(非阻塞,不会卡住 io_context)
            timer.expires_after(std::chrono::seconds(5));
            co_await timer.async_wait(net::use_awaitable);
        }

    }
    catch (std::exception const& e)
    {
        std::cerr << "Redis error: "
            << e.what() << std::endl;
    }

    // 7. 停止连接管理任务
    conn->cancel();
}

int main(int argc, char* argv[])
{
    config cfg;
    cfg.addr.host = "utools.run";
    cfg.addr.port = "10000";
    cfg.password = "Redis@2013.";
    cfg.reconnect_wait_interval = std::chrono::seconds(5);

    net::io_context ioc{ 1 };

    net::co_spawn(
        ioc,
        co_main(cfg),
        net::detached
    );

    ioc.run();

    return 0;
}
```

这个错误说明 `resp` 的元素数**不是 3**,多半是 `response<...>` 那一行没有真正改成 3 个类型。

## 先检查声明

看你代码里 `resp` 现在是不是还是原来的:

```cpp
response<std::string> resp;   // 只有 1 个元素,绑定 3 个名字就会报 too many identifiers
```

必须改成:

```cpp
response<std::string, std::string, std::string> resp;
```

或者用你想要的:

```cpp
response<std::string, boost::redis::ignore_t, std::string> resp;
```

改完后,`auto& [pong, set_result, name] = resp;` 才合法。

## 如果确认已经改成了 3 个仍报错

那就是 tuple 的元素数与预期不符,可以用 `static_assert` 快速确认实际数量:

```cpp
static_assert(std::tuple_size_v<decltype(resp)> == 3);
```

如果这里失败,说明 `resp` 的类型不是你以为的那个(比如改的是另一处声明,或同名变量被遮蔽了)。

## 不想用结构化绑定时

直接用 `std::get` 最不容易出错:

```cpp
std::cout << "PING: " << std::get<0>(resp).value() << std::endl;
std::cout << "SET:  " << std::get<1>(resp).value() << std::endl;
std::cout << "GET:  " << std::get<2>(resp).value() << std::endl;
```

`std::get<2>` 如果越界,同样会在编译期报错,能帮你更快定位是元素个数的问题。

## 方案2:

忽略某些字段:

```cpp
using resp_t = response<std::string, std::string, std::optional<std::string>>;
resp_t resp;
auto& [pong, set_result, name] = resp;
```