`std::enable_shared_from_this` 主要解决一个问题：**当一个对象已经由** `std::shared_ptr` **管理时，如何在对象自己的成员函数中安全地获取指向自身的** `std::shared_ptr`**，并共享同一个引用计数控制块。**

这在异步编程中尤其重要，例如 Boost.Asio 的网络连接对象、定时器对象和异步任务。

## **1. 它解决什么问题？**

先看一个错误的实现：

```
class Session
{
public:
    void start()
    {
        auto self = std::shared_ptr<Session>(this);
    }
};

int main()
{
    auto session = std::make_shared<Session>();
    session->start();
}
```

这里会发生什么？

`std::make_shared` 已经为 `session` 创建了一个控制块，管理对象的生命周期。

但是：

```
std::shared_ptr<Session>(this);
```

又创建了一个新的控制块。

结果就是：

**同一个对象，两个独立的控制块**

控制块 A

```
session
```

引用计数 = 1

控制块 B

```
self
```

引用计数 = 1

两个控制块分别认为自己拥有对象

当其中一个 `shared_ptr` 销毁时，对象可能被释放；另一个 `shared_ptr` 随后又尝试释放同一个对象。

这会导致 Double Free（重复释放），属于未定义行为。

## **2. enable_shared_from_this 如何解决？**

修改为：

```
#include <memory>
#include <iostream>

class Session :
    public std::enable_shared_from_this<Session>
{
public:
    void start()
    {
        auto self = shared_from_this();

        std::cout << self.use_count() << '\n';
    }
};

int main()
{
    auto session = std::make_shared<Session>();

    session->start();
}
```

关键是：

```
std::enable_shared_from_this<Session>
```

以及：

```
auto self = shared_from_this();
```

`shared_from_this()` 不会创建新的控制块，而是获取已经管理当前对象的 `shared_ptr`，共享原来的控制块。

因此：

**共享同一个控制块**

**Control Block**

Shared reference count

```
session
self
```

共享引用计数，统一管理对象生命周期

## **3. 为什么 Boost.Asio 特别需要它？**

这是最重要的应用场景。

假设你开发一个 TCP Session：

```
#include <boost/asio.hpp>
#include <memory>
#include <array>

namespace asio = boost::asio;
using tcp = asio::ip::tcp;

class Session :
    public std::enable_shared_from_this<Session>
{
public:
    explicit Session(tcp::socket socket)
        : socket_(std::move(socket))
    {
    }

    void start()
    {
        do_read();
    }

private:
    void do_read()
    {
        auto self = shared_from_this();

        socket_.async_read_some(
            asio::buffer(buffer_),

            [self](boost::system::error_code ec,
                   std::size_t n)
            {
                if (!ec)
                {
                    self->do_read();
                }
            }
        );
    }

private:
    tcp::socket socket_;
    std::array<char, 1024> buffer_;
};
```

这里最关键的是：

```
auto self = shared_from_this();
```

以及：

```
[self](...)
```

为什么要捕获 `self`？

因为异步操作具有以下特点：

1. `do_read()` 启动异步读取。
2. `do_read()` 返回。
3. 外部可能释放原来的 `Session` 智能指针。
4. 但异步读取可能尚未完成。
5. 当异步操作完成时，回调仍然需要访问 `Session`。

如果 Lambda 只捕获 `this`：

```
[this](...)
{
    do_read();
}
```

那么外部释放 `Session` 后，回调可能访问已经销毁的对象，产生 Use-After-Free。

而捕获 `self`：

```
[self](...)
{
    self->do_read();
}
```

会让异步操作持有 Session 的共享所有权，确保回调执行期间对象仍然有效。

## **4. shared_from_this 的几个注意事项**

**① 必须先由 shared****_****ptr 管理对象**

下面是错误的：

```
Session session;
session.start(); // shared_from_this() 会抛出 std::bad_weak_ptr
```

因为对象没有关联有效的 shared_ptr 控制块。

**② 不要在构造函数中调用 shared****_****from****_****this()**

```
Session()
{
    auto self = shared_from_this(); // 错误
}
```

因为对象构造期间，`shared_ptr` 通常还没有完成对 `enable_shared_from_this` 内部弱引用的初始化。

**③ C++17 提供 weak****_****from****_****this()**

```
auto weak = weak_from_this();
```

它返回 `std::weak_ptr`，不会增加强引用计数。

适合不希望回调长期持有对象所有权的场景：

```
auto weak = weak_from_this();

some_async_operation(
    [weak](auto ec)
    {
        if (auto self = weak.lock())
        {
            self->handle(ec);
        }
    }
);
```

如果对象已经销毁，`lock()` 会返回空的 `shared_ptr`，避免访问无效对象。

## **5. 总结**

| 机制                      | 作用                              |
| ------------------------- | --------------------------------- |
| `shared_ptr`              | 共享对象所有权                    |
| `enable_shared_from_this` | 允许对象安全获取自身的 shared_ptr |
| `shared_from_this()`      | 获取共享所有权                    |
| `weak_from_this()`        | 获取弱引用，不增加强引用计数      |
| Lambda 捕获 `self`        | 延长异步回调所需对象的生命周期    |
| Lambda 捕获 `this`        | 仅保存裸指针，不延长对象生命周期  |

**从 Boost.Asio 的角度看，**`enable_shared_from_this` **是管理异步对象生命周期的一种重要手段。**

不过要注意，它不是 Asio 专用机制。对于不需要共享所有权的场景，也可以使用 `unique_ptr`、显式生命周期管理或其他所有权设计。