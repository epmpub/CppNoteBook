`use_awaitable`

 是一个**完成令牌**(completion token),作用是告诉异步操作:**"完成时不要调用回调,而是把结果交给 `co_await`,让协程恢复执行"**。

## 你贴的那行定义

```cpp
BOOST_ASIO_INLINE_VARIABLE constexpr use_awaitable_t<> use_awaitable(0, 0, 0);
```

拆开看:

- `use_awaitable_t<>`:一个类型,是完成令牌的"标签类型"。
- `use_awaitable`:该类型的一个**全局常量对象**,供你直接传参用。
- `BOOST_ASIO_INLINE_VARIABLE`:在 C++17 下展开为 `inline`,避免多个 .cpp 包含时重复定义;`constexpr` 表示编译期常量。
- `(0, 0, 0)`:构造参数是内部用的(源码位置信息,用于调试/追踪),可以忽略。

它本身没有行为,只是一个**用来选择"完成方式"的标记**。

## 在 `co_await timer.async_wait(net::use_awaitable)` 里发生了什么

Asio 的所有异步操作都是"模板化完成方式"的:

```cpp
timer.async_wait(token);
```

传入不同的 token,同一个函数的**返回类型和行为都不同**:

| token                | 完成时的行为 | 返回值                |
| -------------------- | ------------ | --------------------- |
| lambda 回调          | 调用回调     | `void`                |
| `net::detached`      | 忽略结果     | `void`                |
| `net::use_future`    | 填充 future  | `std::future<...>`    |
| `net::use_awaitable` | 恢复协程     | `net::awaitable<...>` |

传入 `use_awaitable` 后,`async_wait` 返回的是一个 `awaitable<void>` 对象。`co_await` 它的过程是:

1. 发起定时器的异步等待;
2. **挂起当前协程**,把控制权还给 `io_context`(此时线程可以去处理别的事件,比如 `async_run` 的网络 IO);
3. 5 秒到了,定时器完成,Asio 内部**恢复协程**,从 `co_await` 的下一行继续;
4. 如果出错(如被取消),错误码被转换成 `boost::system::system_error` 异常,从 `co_await` 处抛出。

## 对比:回调写法

用回调需要把后续逻辑拆到 lambda 里:

```cpp
timer.async_wait([&](boost::system::error_code ec) {
    if (ec) { /* 处理错误 */ return; }
    // 5 秒后的逻辑写在这里
});
```

用 `use_awaitable` 则可以写成顺序代码:

```cpp
co_await timer.async_wait(net::use_awaitable);
// 5 秒后的逻辑直接写在下一行
```

## 两个常见疑问

1. **为什么协程里不能省略它?** 不传 token 时,`async_wait` 默认需要一个回调,编译会报错。传 `use_awaitable` 才能让它变成可 `co_await` 的对象。

2. **为什么 `conn->async_exec(req, resp)` 没传 token 也能 `co_await`?** 因为 `boost::redis::connection::async_exec` 的默认完成令牌被设置成了 `asio::deferred`,deferred 对象本身就可以被 `co_await`。而 `steady_timer` 默认的 token 是普通回调,所以需要显式传 `use_awaitable`。

   另外,在 Asio 较新版本中,`steady_timer` 也可以写成 `co_await timer.async_wait();`(不带参数),前提是它的默认 token 已设为 `use_awaitable_t`。这取决于你使用的 Boost 版本和 timer 类型。