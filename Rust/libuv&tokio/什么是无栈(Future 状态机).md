## 是的:`async` 生成的就是一个 Future

`async fn` 或 `async {}` 块会被编译器转换成一个**匿名类型**,这个类型实现了 `Future` trait,内部是一个**状态机**。

```rust
async fn foo() -> i32 {
    let a = step1().await;
    let b = step2(a).await;
    a + b
}
```

调用 `foo()` 时**不会执行函数体**,只是构造并返回这个状态机对象。函数体直到有人对它调用 `poll`(通常是 runtime,或外层的 `.await`)才开始运行。

## 编译器大致生成了什么

可以粗略理解为:

```rust
enum FooFuture {
    Start,
    Awaiting1 { fut1: Step1Future },
    Awaiting2 { a: i32, fut2: Step2Future },
    Done,
}

impl Future for FooFuture {
    type Output = i32;
    fn poll(self: Pin<&mut Self>, cx: &mut Context) -> Poll<i32> {
        // 根据当前状态推进:
        // fut1 返回 Pending → 保存状态,返回 Pending
        // fut1 就绪 → 进入 Awaiting2,继续
        // ...
        // 全部完成 → 返回 Poll::Ready(a + b)
    }
}
```

每个 `.await` 点对应一个状态,**跨越 `.await` 仍然存活的局部变量**(如上面的 `a`)会被存进状态机里。

## "无栈"具体指什么

**有栈协程**(goroutine、早期 Rust 绿色线程)给每个协程分配一块独立的栈,挂起时整个调用栈连同局部变量都留在这块栈上。

**无栈协程**(Rust async)没有这样的独立栈:

- 需要跨 `.await` 保存的数据,存在 Future 对象自身里(大小在编译期确定)。
- `.await` 遇到 `Pending` 时,`poll` 函数直接 **return**,调用栈随之展开,worker 线程的栈被完全释放去执行别的 task。
- 之后被唤醒时,runtime 再次调用 `poll`,在 worker 线程**当前的栈**上从保存的状态继续。

所以任务挂起期间不占用任何栈空间,只占用 Future 对象本身那一点内存,这也是 task 如此轻量的原因。

## 几个相关细节

**嵌套 await 是内嵌的。** 外层 Future 的状态里直接包含内层 Future,整个 async 调用链最终是一个大的、嵌套的状态机,大小取决于各状态中最大的那个。因此递归 async 函数需要 `Box::pin` 来打断无限大小。

**自引用与 `Pin`。** 状态机里的局部变量可能互相引用(比如一个变量借用了另一个),Future 一旦被 poll 就不能在内存中移动,这就是 `Pin` 存在的原因。

**并非所有 Future 都是编译器生成的。** `tokio::time::Sleep`、`JoinHandle` 等都是手写实现 `poll` 的类型。`async` 只是让你不必手写状态机的语法糖,编译器生成的和手写的 Future 对 runtime 来说没有区别。

**Task 与 Future 的关系。** `task::spawn(fut)` 是把一个顶层 Future 交给 runtime,它成为这个 task 的"根"。task 内部所有 `.await` 的子 Future 都嵌套在这个根 Future 的状态机里。

## 一个直接的取舍

|              | 有栈               | 无栈(Rust async)             |
| ------------ | ------------------ | ---------------------------- |
| 挂起时占用   | 一块栈             | 仅 Future 对象               |
| 任意位置挂起 | 可以(深层调用也行) | 只能在 `.await` 点           |
| 函数着色     | 无                 | 有(async 与 sync 函数需区分) |
| FFI/栈切换   | 需要切栈           | 无需,运行在普通线程栈上      |

"只能在 `.await` 处挂起"正是前面提到的**协作式调度**的根源:不 `.await`,就没有让出的机会。