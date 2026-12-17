

### 你的 Benchmark 代码有一个值得注意的问题**

目前：

```
for (auto _ : state)
{
    auto copy = data;
    std::sort(copy.begin(), copy.end());

    benchmark::DoNotOptimize(copy.data());
}
```

你测量的不仅仅是排序，还包括：

1. vector 内存分配。
2. vector 数据复制。
3. 排序。
4. 内存释放。

其中，`copy = data` 的操作也占用了计时。

建议使用 `PauseTiming()` 和 `ResumeTiming()`，将数据准备排除在计时之外：

```
static void BM_StdSort(benchmark::State& state)
{
    std::vector<int> data(100000);

    std::mt19937 rng(42);
    std::generate(data.begin(), data.end(), rng);

    for (auto _ : state)
    {
        state.PauseTiming();
        auto copy = data;
        state.ResumeTiming();

        std::sort(copy.begin(), copy.end());

        benchmark::DoNotOptimize(copy.data());
    }
}
```

`BM_rngSort` 也做相同修改。

这样可以更集中地测量排序操作。不过，暂停和恢复计时本身也有一定开销，需要注意。

