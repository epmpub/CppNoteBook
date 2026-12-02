Simple main app

```c++

#define _WIN32_WINNT 0x0601
#include <boost/cobalt/main.hpp>
#include <boost/cobalt/this_coro.hpp>
#include <boost/cobalt/op.hpp>
#include <boost/asio/steady_timer.hpp>

#include <chrono>
#include <iostream>

namespace cobalt = boost::cobalt;
namespace asio = boost::asio;

cobalt::main co_main(int argc, char* argv[])
{
    std::cout << "Timer started\n";

    auto exec = co_await cobalt::this_coro::executor;

    asio::steady_timer tim{
        exec,
        std::chrono::seconds(5)
    };

    co_await tim.async_wait(cobalt::use_op);
    
    //

    std::cout << "Timer completed\n";

    co_return 0;
}

```

