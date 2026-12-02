`consign` 是 Boost.Asio 提供的一个**完成令牌适配器**(completion token adapter),作用是:**把一些对象"寄存"到异步操作里,让它们的生命周期持续到该操作完成为止**。

名字来自英文 consign(托付、寄存):你把对象托付给这个异步操作保管,操作结束时才会被销毁。

## 它做了什么

`net::consign(handler, obj1, obj2, ...)` 返回一个新的完成处理器,它会:

1. 把 `obj1, obj2, ...` 存放在处理器内部(拷贝或移动进去);
2. 当异步操作完成、处理器被调用时,先调用原来的 `handler`;
3. 随后这些对象随处理器一起销毁。

这些被托付的对象**不会作为参数传给 handler**,只是被"陪着"存活。这点和 `std::bind` 不同,`consign` 不会改变 handler 的调用签名。

## 在你代码里的作用

```cpp
conn->async_run(
    cfg,
    net::consign(net::detached, conn)
);
```

这里 `conn` 是 `std::shared_ptr<connection>`。`async_run` 是一个长期运行的异步操作,而 `co_main` 这个协程随时可能结束,局部变量 `conn` 也随之释放。

如果没有 `consign`:

- `co_main` 结束后,`conn` 的引用计数可能归零;
- `connection` 被销毁时,`async_run` 还在运行,会导致悬空引用或未定义行为。

加上 `consign(net::detached, conn)` 后:

- 处理器里持有了一份 `shared_ptr<connection>`,引用计数 +1;
- 只要 `async_run` 没结束,`connection` 就不会被销毁;
- `async_run` 结束后,处理器被销毁,`conn` 的这份引用才释放。

`net::detached` 在这里是实际的完成处理器(忽略结果),`consign` 只是给它"附加"了 `conn`。

## 一个简化的类比

```cpp
// 等价的手写思路:用 lambda 捕获 shared_ptr 延长生命周期
conn->async_run(cfg, [conn](boost::system::error_code) {
    // conn 被 lambda 捕获,所以在此处理器存活期间一直有效
});
```

lambda 捕获 `conn` 的效果和 `consign` 基本一致。`consign` 的好处是可以直接和 `net::detached`、`net::use_awaitable` 等现成的完成令牌组合,不用自己写 lambda。

## 相关的类似工具

- `net::bind_executor`:给处理器绑定 executor;
- `net::bind_cancellation_slot`:绑定取消槽;
- `net::consign`:专门用来绑定"需要延长生命周期的对象"。