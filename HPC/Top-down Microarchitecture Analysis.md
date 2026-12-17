## **2.** `tma_`**：Top-down Microarchitecture Analysis**

TMA 是 Intel 提出的一套 CPU 微架构性能分析方法。

它不是简单统计某条指令执行了多少次，而是从 CPU Pipeline 的角度分析性能瓶颈。

经典 Top-down 分析将 CPU Pipeline Slots 分为四类：

**Top-down Microarchitecture Analysis**

**Retiring**

有效工作，指令正常退休

**Bad Speculation**

错误推测，例如分支预测失败

**Frontend Bound**

前端供给不足，无法及时提供指令

**Backend Bound**

后端执行资源或数据供给受限

四类指标共同描述 CPU Pipeline Slots 的使用情况。



`uops` 是 Micro-operations（微操作）



fp_arith_inst_retired.256b_packed_double
│  │     │      │      │    │
│  │     │      │      │    └── double precision
│  │     │      │      └─────── packed vector
│  │     │      └────────────── retired
│  │     └───────────────────── arithmetic instructions
│  └────────────────────────── arithmetic
└───────────────────────────── floating point

其中：

| 名称      | 含义                     |
| --------- | ------------------------ |
| `fp`      | 浮点运算                 |
| `arith`   | 算术运算                 |
| `inst`    | 指令                     |
| `retired` | 指令退休，即完成架构执行 |
| `128b`    | 128-bit 向量             |
| `256b`    | 256-bit 向量             |
| `packed`  | 一条指令处理多个数据元素 |
| `double`  | 双精度浮点数             |
| `single`  | 单精度浮点数             |
| `scalar`  | 标量浮点运算             |