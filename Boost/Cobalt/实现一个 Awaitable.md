**Awaitable 协议（Awaitable Protocol）是 C++20 协程定义的一套接口约定，它规定了一个对象如何支持** `co_await` **操作。**

简单说：一个类型只要实现了符合 C++ 协程规范的 Awaitable 接口，就可以被 `co_await` 等待。

## **1. Awaitable 协议解决什么问题？**

例如：

```
co_await timer.async_wait(cobalt::use_op);
```

编译器需要知道：

1. 如何判断这个操作是否已经完成？
2. 如果没有完成，如何挂起当前协程？
3. 操作完成后，如何恢复协程？
4. 如何取得操作的返回值？

Awaitable 协议就是为这些问题提供统一接口。

## **2. Awaitable 的三个核心接口**

一个典型的 Awaitable 对象需要提供三个成员函数：

```
class MyAwaitable {
public:
    bool await_ready();

    void await_suspend(
        std::coroutine_handle<> handle
    );

    int await_resume();
};
```

它们分别负责不同阶段：

| 接口              | 作用                                 |
| ----------------- | ------------------------------------ |
| `await_ready()`   | 判断是否可以立即完成，不需要挂起     |
| `await_suspend()` | 当前协程挂起时调用，负责安排后续恢复 |
| `await_resume()`  | 协程恢复时调用，获取最终结果         |

注意：这三个函数不一定都必须是成员函数，也可以通过 `operator co_await` 提供 Awaiter 对象。

## **3. 执行过程**

假设：

```
int result = co_await MyAwaitable{};
```

编译器可以将其概念性地理解为：

```
auto awaiter = MyAwaitable{};

if (!awaiter.await_ready()) {

    // 获取当前协程句柄并挂起
    awaiter.await_suspend(handle);
}

// 协程恢复后
int result = awaiter.await_resume();
```

实际编译器生成的代码比这个更复杂，但这个过程足以理解其基本机制。

## **Awaitable 生命周期**

**co****_****await expression**

```
await_ready()
```

检查是否已经完成

**true**

直接继续

**false**

调用 await_suspend()

**协程挂起**

等待外部事件或异步操作完成

```
await_resume()
```

获取结果或重新抛出异常

**继续执行协程**

## **4. 自己实现一个 Awaitable**

下面实现一个简单的定时等待对象。为了便于理解，使用独立线程模拟异步操作：

```
#include <coroutine>
#include <iostream>
#include <thread>
#include <chrono>

class SleepAwaitable {
public:
    explicit SleepAwaitable(int ms) : ms_(ms) {}

    bool await_ready() const noexcept {
        return ms_ <= 0;
    }

    void await_suspend(
        std::coroutine_handle<> handle
    ) const {
        std::thread([handle, ms = ms_] {
            std::this_thread::sleep_for(
                std::chrono::milliseconds(ms)
            );

            handle.resume();
        }).detach();
    }

    void await_resume() const noexcept {}

private:
    int ms_;
};

struct Task {
    struct promise_type {
        Task get_return_object() {
            return {};
        }

        std::suspend_never initial_suspend() noexcept {
            return {};
        }

        std::suspend_never final_suspend() noexcept {
            return {};
        }

        void return_void() noexcept {}

        void unhandled_exception() {
            std::terminate();
        }
    };
};

Task run() {
    std::cout << "Start\n";

    co_await SleepAwaitable{1000};

    std::cout << "After 1 second\n";
}

int main() {
    run();

    std::this_thread::sleep_for(
        std::chrono::seconds(2)
    );
}
```

这里的 `SleepAwaitable` 实现了 Awaitable 协议。

需要注意：这个示例仅用于理解协议，实际工程中还需要处理线程安全、协程生命周期、异常和取消等问题。

## **5. 与 Boost.Asio / Cobalt 的关系**

这是最值得理解的部分。

你之前使用的：

```
co_await tim.async_wait(cobalt::use_op);
```

实际上涉及三个不同层次：

| 层次               | 负责什么                                            |
| ------------------ | --------------------------------------------------- |
| Boost.Asio         | 发起异步 I/O，处理操作完成通知                      |
| `cobalt::use_op`   | 将 Asio Completion Token 适配成 Cobalt 可等待的操作 |
| C++ Awaitable 协议 | 定义协程如何挂起、恢复和获取结果                    |

因此，`cobalt::use_op` 是连接 Asio 异步操作与 C++ 协程机制的重要适配器。

**总结：Awaitable 是 C++20 协程的核心扩展机制之一。它使得定时器、网络 I/O、任务、同步原语等不同类型的异步操作，都能够统一使用** `co_await` **表达。**

官方参考：[C++ Coroutines](https://en.cppreference.com/w/cpp/language/coroutines.html?utm_source=chatgpt.com)。