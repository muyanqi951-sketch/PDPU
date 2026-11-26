# PDPU 源码学习导读

本文面向第一次阅读本项目 RTL 的读者。目标不是重复每一行代码，而是回答三个问题：

1. PDPU 要计算什么？
2. 数据依次经过哪些模块，为什么需要这些模块？
3. 应该按什么顺序阅读和调试源码？

源码包含两个等价顶层：

- [`pdpu_top.sv`](./pdpu_top.sv)：纯组合实现，最适合先理解算法数据流。
- [`pdpu_top_pipelined.sv`](./pdpu_top_pipelined.sv)：在同一数据流中加入 5 组寄存器边界，对应论文所称的 6 个计算阶段。

建议先读组合版，理解之后再读流水版。不要一开始就从门级模块或流水寄存器入手。

## 1. 整体功能

PDPU（Posit Dot-Product Unit）计算：

```text
result = acc + a[0] * b[0] + a[1] * b[1] + ... + a[N-1] * b[N-1]
```

其中：

- `operands_a`、`operands_b` 是低精度 Posit 向量；
- `acc` 是较高精度的 Posit 累加输入；
- `result_o` 是较高精度的 Posit 输出；
- 所有乘积和 `acc` 先在内部完成指数对齐与定点累加，最后只编码、舍入一次。

默认配置为：

| 参数 | 默认值 | 含义 |
|---|---:|---|
| `N` | 4 | 点积包含 4 对乘法 |
| `n_i` | 8 | 输入 Posit 总位宽 |
| `es_i` | 2 | 输入 Posit 指数字段最大位宽 |
| `n_o` | 16 | `acc` 和输出 Posit 总位宽 |
| `es_o` | 2 | `acc` 和输出 Posit 指数字段最大位宽 |
| `ALIGN_WIDTH` | 14 | 指数对齐前保留的尾数位宽 |

`ALIGN_WIDTH` 是精度与硬件开销之间的直接权衡：越大，右移对齐时保留的信息越多，但移位器和加法树也越宽。

## 2. 阅读代码前需要知道的 Posit 表示

普通非零、非 NaR 的 Posit 数可以写成：

```text
value = (-1)^sign * useed^k * 2^exp * (1 + fraction)
useed = 2^(2^es)
```

位串由以下字段构成：

```text
[ sign | regime（变长） | exponent（最多 es 位） | fraction（剩余位） ]
```

本项目没有让后续运算模块一直处理变长字段，而是在译码时转换为三个固定宽度分量：

| 分量 | 源码名称 | 含义 |
|---|---|---|
| 符号 | `sign` | 正负号 |
| 合并指数 | `rg_exp` | `k * 2^es + exp`，不是原始 exponent 字段 |
| 规格化尾数 | `mant_norm` | `{隐含位, fraction}`；数值 0 的隐含位为 0 |

这样，两数相乘就变为：

```text
product_sign = sign_a XOR sign_b
product_rg_exp = rg_exp_a + rg_exp_b
product_mantissa = mant_norm_a * mant_norm_b
```

这三条关系是理解整个顶层的关键。

## 3. 从顶层看完整数据流

```mermaid
flowchart LR
    AB["a、b 的 Posit 译码"] --> M["尾数相乘"]
    AB --> E["乘积指数相加"]
    AB --> S["乘积符号异或"]
    C["acc 的 Posit 译码"] --> MAX["最大指数比较"]
    E --> MAX
    M --> A["尾数定宽与右移对齐"]
    C --> A
    MAX --> A
    A --> T["转补码"]
    S --> T
    C --> T
    T --> SUM["CSA 压缩与最终加法"]
    SUM --> N["取绝对值与规格化"]
    MAX --> N
    N --> P["Posit 编码与舍入"]
    P --> OUT["result_o"]
```

对应到 [`pdpu_top.sv`](./pdpu_top.sv)，可以分为以下步骤。

### 3.1 译码

每一对 `a[i]`、`b[i]` 各实例化一个 [`posit_decoder.sv`](./posit_decoder.sv)，`acc` 另外实例化一个输出格式的译码器。

输出分别是：

```text
signs_a/signs_b/sign_acc
rg_exp_a/rg_exp_b/rg_exp_acc
mants_norm_a/mants_norm_b/mant_norm_acc
```

输入乘积的符号通过异或得到：

```systemverilog
signs_ab = signs_a ^ signs_b;
```

输入乘积的合并指数通过有符号加法得到：

```systemverilog
rg_exp_c[i] = rg_exp_a[i] + rg_exp_b[i];
```

### 3.2 尾数相乘，同时寻找最大指数

每一路尾数进入 [`radix4_booth_multiplier.sv`](./radix4_booth_multiplier.sv)。乘法器暂不执行最后一次进位传播，而是输出满足下式的两个数：

```text
exact_product = mul_sum + mul_carry
```

与此同时，[`comp_tree.sv`](./comp_tree.sv) 在 `N` 个乘积指数和 1 个 `acc` 指数中找出 `rg_exp_max`。

乘法和指数比较互不依赖，因此在流水版中位于同一阶段，可以并行完成。

### 3.3 尾数定宽与指数对齐

乘法器的 `sum`、`carry` 先相加，形成实际尾数乘积 `mants_norm_c[i]`。随后所有乘积和 `acc` 的尾数统一调整到 `ALIGN_WIDTH`：

- 原尾数更窄：左移并补零；
- 原尾数更宽：右移并截去低位。

每一项与最大指数的差为：

```text
rg_exp_diff[i] = rg_exp_max - rg_exp_items[i]
```

再用右移桶形移位器完成指数对齐：

```text
product_shifted[i] = product[i] >> rg_exp_diff[i]
```

指数差达到或超过 `ALIGN_WIDTH` 时，该项的保留尾数全部被移出，对最终和的贡献变为 0。实现中，如果指数差的高位超出了移位量端口容量，就将移位量钳制为 `ALIGN_WIDTH`；其他可表示的差值直接用于右移。

### 3.4 转补码并累加

前面的乘法始终对尾数绝对值进行无符号运算，正负号单独保存。对齐后，源码才根据 `signs[i]` 把各项转换为二进制补码：

```text
positive item -> mantissa
negative item -> ~mantissa + 1
```

[`csa_tree.sv`](./csa_tree.sv) 把 `N+1` 个数压缩成 `csa_sum` 和 `csa_carry`，并保持：

```text
sum(all inputs) = csa_sum + csa_carry
```

这里的等价关系要结合输出位宽理解：顶层把 `WIDTH_I` 和 `WIDTH_O` 都设置为 `SUM_WIDTH+1`，保持的是这个位宽下的模 `2^(SUM_WIDTH+1)` 加法。把最终位串解释为补码，才得到有符号的累加结果；不能把多个负数的补码位串当作无符号整数直接求和比较。

最后一次普通加法生成 `sum_result`。最高位给出 `final_sign`，负数再次取补码得到绝对值 `sum_c`，供无符号规格化逻辑处理。

### 3.5 规格化与指数修正

[`mantissa_norm.sv`](./mantissa_norm.sv) 使用前导零计数器确定第一个有效位的位置：

- 左移 `sum_c`，使最高有效位回到目标位置；
- 输出相应的 `rg_exp_adjust`；
- 顶层计算 `final_rg_exp = rg_exp_max + rg_exp_adjust`。

若规格化尾数宽于输出所需宽度，被丢弃的低位会归并成 `sticky_bit`，供最终舍入使用。

### 3.6 Posit 编码与舍入

[`posit_encoder.sv`](./posit_encoder.sv) 执行译码的逆过程：

1. 从 `final_rg_exp` 拆出 `regime_k` 和 exponent；
2. 生成变长 regime；
3. 拼接 regime、exponent 和 mantissa；
4. 根据 regime 长度右移到目标 Posit 位宽；
5. 使用 RNE（round to nearest, ties to even）规则舍入；
6. 若结果为负，对最终幅值编码取补码。

至此得到 `result_o`。

## 4. 模块依赖关系

下面按“从功能模块到基础单元”的方向列出依赖。缩进表示上层会实例化下层。

```text
pdpu_top / pdpu_top_pipelined
|-- posit_decoder
|   |-- lzc
|   |   `-- cf_math_pkg
|   `-- barrel_shifter
|-- radix4_booth_multiplier
|   |-- gen_prods
|   |   `-- gen_product
|   |       `-- booth_encoder
|   `-- csa_tree
|       |-- compressor_3to2
|       |   `-- fulladder
|       `-- compressor_4to2
|           `-- counter_5to3
|-- comp_tree
|   `-- comparator
|-- barrel_shifter
|-- csa_tree
|-- mantissa_norm
|   |-- lzc
|   `-- barrel_shifter
`-- posit_encoder
    `-- barrel_shifter

pdpu_top_pipelined only
`-- registers.svh (`FFNR macro)
```

## 5. 每个源文件负责什么

### 顶层与流水

| 文件 | 职责 | 阅读重点 |
|---|---|---|
| [`pdpu_top.sv`](./pdpu_top.sv) | 组合版完整数据通路 | 六个计算步骤如何串接，建议第一个阅读 |
| [`pdpu_top_pipelined.sv`](./pdpu_top_pipelined.sv) | 同一数据通路的流水版 | `pipe1_*` 到 `pipe5_*` 如何跨阶段保持数据对应关系 |
| [`registers.svh`](./registers.svh) | 通用触发器宏 | 本设计只使用无复位宏 `FFNR(q,d,clk)` |

### Posit 前后端

| 文件 | 职责 | 阅读重点 |
|---|---|---|
| [`posit_decoder.sv`](./posit_decoder.sv) | Posit 位串拆成符号、合并指数、规格化尾数 | 负数取补码、regime 游程、隐含位 |
| [`mantissa_norm.sv`](./mantissa_norm.sv) | 累加结果规格化并生成指数修正量 | `DECIMAL_POINT` 与前导零个数的关系 |
| [`posit_encoder.sv`](./posit_encoder.sv) | 将分量重新打包成 Posit | 变长 regime、右移和 RNE 舍入 |

### 尾数乘法

| 文件 | 职责 | 阅读重点 |
|---|---|---|
| [`radix4_booth_multiplier.sv`](./radix4_booth_multiplier.sv) | 乘法器外壳 | 部分积生成后只压缩为 `sum/carry` |
| [`gen_prods.sv`](./gen_prods.sv) | 将乘数按重叠 3 bit 分组，生成并移位所有部分积 | 改进的符号扩展和组间补偿位 |
| [`gen_product.sv`](./gen_product.sv) | 根据 Booth 码选择 `0`、`A`、`2A` 及正负 | 负部分积先按位取反，补偿位由上层加入 |
| [`booth_encoder.sv`](./booth_encoder.sv) | 3 bit Radix-4 Booth 译码 | `000..111` 到 `0, +/-A, +/-2A` 的映射 |

### 归约树

| 文件 | 职责 | 阅读重点 |
|---|---|---|
| [`csa_tree.sv`](./csa_tree.sv) | 任意数量输入递归压缩为两个数 | `N=1..4` 的终止分支，以及 `N>4` 的二分递归 |
| [`compressor_3to2.sv`](./compressor_3to2.sv) | 三个数压缩成 `sum+carry` | 各 bit 并行实例化全加器，carry 左移一位 |
| [`compressor_4to2.sv`](./compressor_4to2.sv) | 四个数压缩成 `sum+carry` | 逐位 5:3 counter 与级联 `cin/cout` |
| [`fulladder.sv`](./fulladder.sv) | 1 bit 全加器 | 3:2 压缩器的最小单元 |
| [`counter_5to3.sv`](./counter_5to3.sv) | 1 bit 5:3 计数器 | 4:2 压缩器的最小单元 |
| [`comp_tree.sv`](./comp_tree.sv) | 任意数量的有符号数递归求最大值 | 与 `csa_tree` 相同的二分递归思想 |
| [`comparator.sv`](./comparator.sv) | 两个有符号数取较大者 | 先比较符号，再比较低位数据 |

### 通用基础模块

| 文件 | 职责 | 阅读重点 |
|---|---|---|
| [`barrel_shifter.sv`](./barrel_shifter.sv) | 参数化左移或右移 | 每一级按 `1, 2, 4, ...` 位选择性移位 |
| [`lzc.sv`](./lzc.sv) | 前导零或尾随零计数 | `MODE=1` 时先反转视角，再用树形优先选择有效索引 |
| [`pdpu_pkg.sv`](./pdpu_pkg.sv) | PDPU 的常量函数 | `maximum`、向上取整意义的 `clog2` 位宽计算 |
| [`cf_math_pkg.sv`](./cf_math_pkg.sv) | `lzc` 使用的常量数学函数 | `clog`、`idx_width`；主要在 elaboration 阶段求值 |

## 6. 默认配置下的位宽推导

阅读参数化 RTL 时，先代入默认值能显著降低理解难度。

```text
N = 4, n_i = 8, es_i = 2, n_o = 16, es_o = 2, ALIGN_WIDTH = 14
```

| 名称 | 公式 | 默认结果 | 说明 |
|---|---|---:|---|
| `EXP_WIDTH_I` | `clog2(n_i-1) + es_i` | 5 | 输入合并指数不计符号位的位宽参数 |
| `MANT_WIDTH_I` | `n_i-es_i-3` | 3 | 不含隐含位的输入尾数最大宽度 |
| `EXP_WIDTH_O` | `clog2(n_o-1) + es_o` | 6 | 输出合并指数不计符号位的位宽参数 |
| `MANT_WIDTH_O` | `n_o-es_o-3` | 11 | 不含隐含位的输出尾数最大宽度 |
| `EXP_WIDTH` | `max(EXP_WIDTH_I+1, EXP_WIDTH_O)` | 6 | 乘积和累加数共用的指数参数 |
| `MUL_WIDTH` | `2*(MANT_WIDTH_I+1)` | 8 | 两个含隐含位尾数的乘积宽度 |
| `CARRY_WIDTH` | `clog2(N+1)` | 3 | 累加 `N+1` 项所需的增长位 |
| `SUM_WIDTH` | `ALIGN_WIDTH+CARRY_WIDTH` | 17 | 累加结果的幅值宽度 |

注意 SystemVerilog 的范围是包含两端的。例如 `[EXP_WIDTH:0]` 实际有 `EXP_WIDTH+1` 位，其中额外一位用于有符号表示。

实际波形中的几种重要宽度如下：输入尾数 4 位、输入指数 6 位、共用指数 7 位、尾数乘积 8 位、对齐尾数 14 位、含符号的累加结果 18 位。

`MUL_WIDTH=8` 的乘积有 2 个整数位和 6 个小数位：两个 `1.xxx` 相乘可能得到 `10.xxxxxx`。定宽到 14 位后，仍按 2 个整数位、12 个小数位解释。因此 `acc` 的 12 位 `1.fraction` 要额外考虑这一个整数位，顶层使用的是 `ALIGN_WIDTH-MANT_WIDTH_O-2`，不能简单套用乘积的定宽公式。

## 7. 六阶段流水如何对应源码

[`pdpu_top_pipelined.sv`](./pdpu_top_pipelined.sv) 的组合逻辑与 `pdpu_top.sv` 一致，只是在阶段之间加入 `FFNR` 寄存器。

| 论文阶段 | 本阶段的主要逻辑 | 阶段末寄存器 |
|---|---|---|
| S1 Decode | Posit 译码、乘积符号、指数相加 | `pipe1_*` |
| S2 Multiply | Booth 尾数乘法、最大指数比较 | `pipe2_*` |
| S3 Align | 乘法器最终加法、定宽、右移对齐、转补码 | `pipe3_*` |
| S4 Accumulate | CSA 树压缩和最终进位传播加法 | `pipe4_*` |
| S5 Normalize | 求符号和绝对值、尾数规格化、指数修正、sticky 位 | `pipe5_*` |
| S6 Encode | Posit 打包和 RNE 舍入 | 无输出寄存器，直接产生 `result_o` |

时序接口有两个重要事实：

- 一笔输入从送入流水线到输出，需要经过 5 个上升沿采样边界；流水填满后吞吐率为每周期一笔。
- 顶层没有 `rst`、`valid`、`ready`。仿真启动时寄存器是 `X`，集成者必须忽略填充期，或在外层同步流水一个有效位。

## 8. 常见信号名速查

| 名称片段 | 含义 |
|---|---|
| `rg` | regime |
| `exp` | exponent，`rg_exp` 特指合并后的尺度指数 |
| `mant` / `mants` | mantissa，尾数 |
| `norm` | normalized，规格化 |
| `comp` | complement，补码；在 `comp_tree` 中则是 comparator |
| `csa` | carry-save adder，进位保存加法器 |
| `pipeN_` | 第 N 个寄存器边界之后的信号 |
| `_i` / `_o` | 模块输入 / 输出 |

最值得在波形中观察的信号依次是：

```text
operands_a, operands_b, acc
signs, rg_exp_c, rg_exp_max
mul_sum, mul_carry, mants_norm_c
rg_exp_diff, product_shifted
mantissa_comp, csa_sum, csa_carry, sum_result
final_sign, rg_exp_adjust, final_rg_exp, final_mant
result_o
```

沿这个顺序追踪，通常可以很快定位错误首次出现在哪个计算阶段。

## 9. 阅读本项目会遇到的 SystemVerilog 写法

### 9.1 多维 packed array

```systemverilog
logic [N-1:0][n_i-1:0] operands_a;
```

它表示 `N` 个 `n_i` 位元素，`operands_a[i]` 就是第 `i` 个 Posit。这里两个维度都是 packed，不是传统意义上的 unpacked memory。

### 9.2 `generate` 是生成硬件，不是运行时循环

```systemverilog
for (genvar i = 0; i < N; i++) begin
    // 实例化 N 份并行硬件
end
```

类似地，模块级的 `if (N == 1)` 是 elaboration 时选择硬件结构，不是数据到来后执行的软件分支。

### 9.3 递归实例化在 elaboration 时展开

`csa_tree` 和 `comp_tree` 都把输入分成两半，再实例化两个更小的自身。参数 `N` 持续减小，最终落到明确的终止分支，因此综合后得到有限的树形硬件。

### 9.4 显式 signed cast 很重要

合并指数可能为负。多维 packed array 的切片和拼接容易丢失 signed 属性，所以顶层多处使用：

```systemverilog
signed'(value)
unsigned'(value)
```

修改指数逻辑时不要随意删除这些转换。

### 9.5 `FFNR` 只是宏展开

```systemverilog
`FFNR(pipe1_signs, signs, clk_i)
```

等价于一个无复位的上升沿触发寄存器：

```systemverilog
always_ff @(posedge clk_i) begin
    pipe1_signs <= signs;
end
```

### 9.6 `lzc` 的全零输入必须看 `empty_o`

`empty_o=1` 表示输入所有位均为 0。对这种输入，不能把 `cnt_o` 当作正常的前导零个数直接使用；译码器会显式改用 `n-1`，规格化模块则将指数调整量设为 0。

`lzc.sv` 的头部英文注释有一句“input does not contain a zero”，容易读反；应以端口定义和实现为准：判断的是没有任何有效的 1。`barrel_shifter.sv` 右移分支的注释“Left Right”也是笔误，实际使用 `>>`。

## 10. 推荐学习顺序

### 第一遍：只建立主干

1. 阅读本文第 1 至 4 节。
2. 打开 [`pdpu_top.sv`](./pdpu_top.sv)，只看分段注释、模块实例和段间信号。
3. 暂时把 Booth、CSA、LZC 都当成已有积木，只确认每段输入和输出的数学含义。

### 第二遍：理解 Posit 前后端

1. 阅读 [`posit_decoder.sv`](./posit_decoder.sv)。
2. 手算 `P(8,2)` 的 `0x00`、`0x40`（+1）、`0xc0`（-1）和 `0x48`（+2）。
3. 阅读 [`mantissa_norm.sv`](./mantissa_norm.sv) 和 [`posit_encoder.sv`](./posit_encoder.sv)。
4. 核对编码器如何把 +1 重新编码成 `0x4000` 的 `P(16,2)`。

### 第三遍：理解乘法和归约树

1. 按 `booth_encoder -> gen_product -> gen_prods -> radix4_booth_multiplier` 阅读。
2. 记住乘法器输出不是单一 product，而是保持等价和的 `sum/carry`。
3. 按 `fulladder/counter_5to3 -> compressor -> csa_tree` 阅读。
4. 最后阅读结构相似但功能更简单的 `comparator -> comp_tree`。

### 第四遍：理解流水线

1. 将 [`pdpu_top_pipelined.sv`](./pdpu_top_pipelined.sv) 与组合版并排比较。
2. 逐组检查 `pipe1_*` 到 `pipe5_*`，确认同一笔事务的符号、指数和尾数总在同一阶段。
3. 在波形中连续每周期输入一笔数据，观察填充期与稳定吞吐。

## 11. 用现有仿真辅助学习

项目根目录的 `sim/vivado` 已包含可自检环境：

| 文件 | 用途 |
|---|---|
| [`../../sim/vivado/tb_pdpu_smoke.sv`](../../sim/vivado/tb_pdpu_smoke.sv) | 6 组容易手算的定向用例，最适合入门 |
| [`../../sim/vivado/tb_pdpu_regression.sv`](../../sim/vivado/tb_pdpu_regression.sv) | 512 组组合版与流水版流式回归 |
| [`../../sim/vivado/generate_pdpu_vectors.py`](../../sim/vivado/generate_pdpu_vectors.py) | 独立的精确有理数 Posit 参考模型 |
| [`../../sim/vivado/SIMULATION_REPORT.md`](../../sim/vivado/SIMULATION_REPORT.md) | 仿真配置、结论、复现方法和验证边界 |
| [`../../sim/vivado/sources.f`](../../sim/vivado/sources.f) | 可工作的 SystemVerilog 编译顺序 |

最简单的学习用例是：

```text
a[0] = P8(+1) = 0x40
b[0] = P8(+1) = 0x40
其他乘积和 acc 均为 0
期望 result_o = P16(+1) = 0x4000
```

建议先在组合顶层沿第 8 节列出的信号逐级观察，再用同一组数据观察流水版的 `pipe1_*` 到 `pipe5_*`。

### 11.1 手算一路 `1 * 1`

以下数值使用默认参数，只有 `a[0]=b[0]=0x40`，其他输入和 `acc` 为零。十六进制数是内部位串，必须结合定点小数点理解。

| 步骤 | 应观察的信号 | 预期值 | 含义 |
|---|---|---|---|
| 译码 | `signs_a[0]`、`signs_b[0]` | 0、0 | 两数均为正 |
| 译码 | `rg_exp_a[0]`、`rg_exp_b[0]` | 0、0 | 尺度均为 `2^0` |
| 译码 | `mants_norm_a[0]`、`mants_norm_b[0]` | `4'b1000`，即整数 8 | 定点解释为 `1.000` |
| 乘法 | `mants_norm_c[0]` | `8'h40`，即整数 64 | 定点解释为 `01.000000`，仍然是 1 |
| 指数比较 | `rg_exp_max` | 0 | 有效乘积的尺度为 `2^0` |
| 定宽 | `product[0]` | `14'h1000`，即 4096 | `64 << (14-8)`，解释为 `1 * 2^12` |
| 对齐 | `rg_exp_diff[0]`、`product_shifted[0]` | 0、`14'h1000` | 无需右移 |
| 补码与累加 | `sum_result` | `18'h01000` | 全部正值且仅一项非零 |
| 符号与绝对值 | `final_sign`、`sum_c` | 0、`17'h01000` | 正数无需取补码 |
| 规格化 | 前导零个数 | 4 | 17 位中第一个 1 位于 bit 12 |
| 指数修正 | `rg_exp_adjust` | 0 | `DECIMAL_POINT=5`，所以 `5-4-1=0` |
| 规格化 | `sum_norm` | `17'h10000` | `4096 << 4`，最高位变为 1 |
| 尾数准备 | `final_mant` | `14'h2000` | 保留高位，低位 sticky 为 0 |
| 输出 | `result_o` | `16'h4000` | `P(16,2)` 的 +1 |

对于正的 `P(8,2)` 编码 `0x40`，符号后的位串为 `1000000`。regime 的连续 1 长度为 1，后面一个 0 是终止位，因此 `k=1-1=0`；指数为 `00`，fraction 为 `000`，数值正好是 1。

### 11.2 在同一用例上做三个小变化

| 输入变化 | 内部变化 | 输出 |
|---|---|---|
| `a[0]` 改为 `0xc0`（-1） | 尾数仍为 8，符号变为 1；累加值为 -4096 的 18 位补码 `0x3f000` | `0xc000`（-1） |
| 四对输入全为 `0x40`（+1） | 和为 16384，前导零为 2，指数调整为 `5-2-1=2` | `0x5000`（+4） |
| 仍仅一路 `1*1`，再令 `acc=0x4000`（+1） | `acc` 尾数为 `12'h800`，定宽左移一位后也是 4096；总和 8192，指数调整为 1 | `0x4800`（+2） |

这三个变化分别帮助理解符号路径、累加后的指数增长，以及乘积与 `acc` 的小数点如何统一。

## 12. 编译顺序

SystemVerilog package 必须先于引用它的模块编译，基础模块也应先于顶层。仓库中已经验证的顺序记录在 [`../../sim/vivado/sources.f`](../../sim/vivado/sources.f)。概括如下：

```text
1. pdpu_pkg.sv, cf_math_pkg.sv
2. fulladder.sv, counter_5to3.sv
3. compressor_3to2.sv, compressor_4to2.sv
4. csa_tree.sv
5. booth_encoder.sv, gen_product.sv, gen_prods.sv
6. radix4_booth_multiplier.sv
7. comparator.sv, comp_tree.sv
8. barrel_shifter.sv, lzc.sv
9. posit_decoder.sv, mantissa_norm.sv, posit_encoder.sv
10. pdpu_top.sv, pdpu_top_pipelined.sv
```

流水顶层还需要把本目录加入 include path，使 `` `include "registers.svh" `` 可解析。

## 13. 阅读和复用时要注意的边界

- `pdpu_top_pipelined` 没有复位和有效握手接口，不能把启动阶段输出直接当成有效结果。`acc` 也是每笔事务的外部输入，模块没有内部反馈累加寄存器；连续相依的累加不能直接按每周期反馈 `result_o` 来实现。
- 源码没有独立的 NaR 检测与传播通路，不应在未验证前假设它完整实现所有 Posit 特殊值语义。
- `ALIGN_WIDTH` 会主动截断低位；“最后只舍入一次”不代表内部绝对无精度损失。
- 参数是高度可配置的，但源码没有为所有非法或极端组合提供 elaboration 断言。改变 `N`、`n`、`es` 或 `ALIGN_WIDTH` 后应重新执行参数矩阵验证。
- 已有回归重点是默认的 `N=4, P(8,2) -> P(16,2), ALIGN_WIDTH=14`，随机非零输入的绝对值主要选在 `[1/4, 4]`，累加值由同范围 P8 数提升到 P16；它证明有限向量在该配置下的前仿真结果，不等价于全动态范围、所有参数组合、综合时序或面积功耗均已验证。本文整理时读取了这些脚本及既有报告，没有重新运行 RTL 回归。
