## 最简单的线程池

```c++
#define _WIN32_WINNT 0x0601
#include <boost/asio.hpp>
#include <iostream>
#include <thread>
#include <syncstream>

int main()
{
    boost::asio::thread_pool pool(4);

    for (int i = 0; i < 10; ++i)
    {
        boost::asio::post(pool, [i]
            {
                std::osyncstream(std::cout) << "Task " << i
                    << " | Thread ID: "
                    << std::this_thread::get_id()
                    << '\n';
            });
    }

    pool.join();
}
```

