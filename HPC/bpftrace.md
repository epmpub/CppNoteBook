

事件event

考虑到你正在学习 Linux 内核、ftrace、kprobe、eBPF，我建议按照下面顺序学习：

1. **Probe 类型**：理解 Tracepoint、Kprobe、Uprobe 的差异。
2. **bpftrace 语法**：掌握 `$var`、`@map`、`count()`、`hist()`、`avg()`。
3. **系统调用跟踪**：统计 openat、read、write、connect 等系统调用。
4. **内核函数跟踪**：测量函数执行时间、调用频率。
5. **进程调度分析**：观察进程切换、运行延迟。
6. **I/O 性能分析**：观察磁盘 I/O 延迟和网络事件。

官方学习资料：

- [bpftrace 官方网站](https://bpftrace.org/?utm_source=chatgpt.com)
- [bpftrace One-Liner Tutorial（12 个循序渐进的实验）](https://bpftrace.org/tutorial-one-liners?utm_source=chatgpt.com)
- [bpftrace Language Reference](https://github.com/bpftrace/bpftrace/blob/master/docs/language.md?utm_source=chatgpt.com)
- [bpftrace Manual](https://github.com/bpftrace/bpftrace/blob/master/man/adoc/bpftrace.adoc?utm_source=chatgpt.com)

**我的建议：**先学习 bpftrace，再深入学习 libbpf 和原生 eBPF C 编程。bpftrace 让你快速掌握内核事件观测的思路，而 libbpf 则更适合开发可长期部署、可维护的 eBPF 工具。