---
title: '16位有符号数数组平均值的汇编代码'
date: 2026-12-19
permalink: /posts/2026/12/two-signed-number-addition/
tags:
  - 汇编与接口
---

# 16位有符号数数组平均值的汇编代码

*舒高峰*

## 问题

有一个 16 位有符号数数组，数组元素个数已知，现要求该有符号数数组的平均值。例如 `-125, 300, -2766, 412, 1024`，其平均值为 0FF19H；又如 `201, 76, -1000, 35, -2, 896`，其平均值为 22H。

## 常规思路

为避免累加和超过 16 位，应将累加和存放在两个 16 位寄存器（如 `DX:AX`）或存储单元中。因为要在 16 位寄存器上进行 32 位数的相加，所以需要对低位数据进行符号扩展，用到的指令为 `CWD`。但是 `CWD` 指令默认操作数是 `AX` 和 `DX`，也就是说每次从存储单元取出 16 位数据后，应存放到 `AX`，然后将其符号扩展到 `DX`。这样一来就需要使用另外两个寄存器保存累加和，比如 `BP:BX`。需要注意的是，最后求平均值要做除法，而除法指令 `IDIV` 的被除数默认为 `DX:AX`，所以在做除法以前需要把累加和从 `BP:BX` 寄存器移动到 `DX:AX`。完整代码如下：

```
; 将有符号字数组的平均值保存至AVERAGE单元
; 数组元素个数保存在数组的第一个元素上
DATA  SEGMENT
    ARRAY1  DW  5, -125, 300, -2766, 412, 1024       ; 平均值FF19H
   ;ARRAY1  DW  6,  201,  76, -1000,  35,   -2, 896  ; 平均值22H
    AVERAGE DW  ?
DATA  ENDS
CODE  SEGMENT
    ASSUME  CS:CODE, DS:DATA
START:
    MOV  AX, DATA
    MOV  DS, AX

    LEA  SI, ARRAY1+2  ; 数据指针
    MOV  CX, ARRAY1    ; 循环次数
    MOV  BX, 0         ; 和的低16位
    MOV  BP, 0         ; 和的高16位
AGAIN:
    MOV  AX, [SI]      ; 先将数组元素送至 AX
    CWD                ; 后将其符号扩展是 DX
    ADD  BX, AX        ; 累加和低位保存至 BX
    ADC  BP, DX        ; 累加和低位保存至 BP

    INC  SI            ; 指针+2
    INC  SI
    LOOP  AGAIN
    MOV  AX, BX        ; 将累加和保存至 DX:AX
    MOV  DX, BP

    IDIV  ARRAY1
    MOV  AVERAGE, AX

    MOV  AX, 4C00H
    INT  21H
CODE  ENDS
    END  START
```

## 其他思路

部分学生采用了另一种思路，主要代码如下：

```
    ......
    LEA  SI, ARRAY1+2      ; 数据指针
    MOV  CX, ARRAY1        ; 循环次数
    MOV  AX, 0             ; 累加和低位保存至 AX
    MOV  DX, 0             ; 累加和低位保存至 DX
AGAIN:
    ADD  AX, [SI]          ; 低位相加
    ADC  DX, 0             ; 高位相加
    CMP  WORD PTR [SI], 0  ; 判断数组元素的符号
    JGE  SKIP              ; 若为正数直接跳过
    DEC  DX                ; 若为负数高位-1
SKIP:
    INC  SI
    INC  SI
    LOOP  AGAIN

    IDIV  ARRAY1
    MOV  AVERAGE, AX
    ......
```

这种方法的优点是不需要借助额外的寄存器，缺点是不太直观，让我一度以为结果没错只是因为这两个数组是特例。那么，这段代码为什么是正确的呢？

假设第 $n$ 次累加和用 $S_n$ 来表示，其可人为拆分为高 16 位和低 16 位，分别记为 $S_n^\mathrm{H}$ 和 $S_n^\mathrm{L}$。当 $n=0$ 时表示尚未累加，$S_0^\mathrm{H} = S_0^\mathrm{L} = 0$。第 $n+1$ 个要相加的元素记为 $a_{n+1}$，则根据上面第 7 至 11 行代码，可以得到如下表达式

$$
\begin{aligned}
S_{n+1}^\mathrm{L} &= S_n^\mathrm{L} + a_{n+1}\\
S_{n+1}^\mathrm{H} &= S_n^\mathrm{H} - \operatorname{sign}\left( a_{n+1} \right) + \mathrm{CF}
\end{aligned}
$$

其中，$\mathrm{CF}$ 是低位相加产生的进位（若有进位，则 $\mathrm{CF}=1$；反之 $\mathrm{CF}=0$），$\operatorname{sign}$ 为符号函数（当 $x<0$ 时，$\operatorname{sign}(x)=1$；反之，$\operatorname{sign}(x)=0$）。

很显然，当 $a_{n+1}<0$ 时，$-\operatorname{sign}(a_{n+1}) = -1$，即 $-\operatorname{sign}(a_{n+1})$ 是 $a_{n+1}$ 的符号扩展；当 $a_{n+1}\ge 0$ 时，$-\operatorname{sign}(a_{n+1}) = 0$，即 $-\operatorname{sign}(a_{n+1})$ 仍然是 $a_{n+1}$ 的符号扩展。因此，$-\operatorname{sign}(a_{n+1}) = 0$ 相当于对 $a_{n+1}$ 进行了符号扩展，也就是实现了 `CWD` 指令的功能。上面两个公式就完整实现了两个由 16 位数表示的 32 位数相加的过程，低位与低位相加，高位与高位考虑进位相加。因此，这段代码与第一段代码是等效的，它是通用的算法，不是偶然地凑巧。