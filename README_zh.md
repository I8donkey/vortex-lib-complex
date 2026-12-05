# complex.vt — Vortex 复数库

> 面向 Vortex 脚本语言的单文件复数库。基于 `double`，支持极坐标形式、完整的代数运算以及全套初等超越函数。

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## 特性

- ✅ **精确代数运算** — `+ - * /`、一元 `-`、共轭、倒数、整数快速幂（平方-乘算法）
- ✅ **与实数混合运算** — `z + 1.5`、`2.0 * z`、`z / 4`、`1.0 - z`
- ✅ **运算符重载** — 自然书写：`z + w`、`-z`、`z == w`（通过顶层 `operator` 声明）
- ✅ **极坐标形式** — `abs`、`arg`、`to_polar`、`from_polar`、`conj`、`abs2`
- ✅ **初等函数** — `exp`、`log`、`sqrt`、`sin`、`cos`、`tan`、`sinh`、`cosh`、`tanh`，以及一般复数幂 `cpow`
- ✅ **解析与格式化** — `parse("3+4i")`、`to_str()`（`"3 + 4i"`、`"2i"`、`"-1 - i"`）
- ✅ **两种比较** — 精确的 `eq` / `ne`，以及带容差的 `approx_eq(a, b, eps)`
- ✅ **类型化异常** — 除以零或零求逆抛出 `ZeroDivisionError`；`log(0)` 抛出 `ValueError`
- ✅ **单文件** — 无需构建，`import complex;` 即可使用

---

## 快速开始

`complex.vt` 是一个**单文件模块**：把 `src/main.vt` 复制到你的工程中并命名为 `complex.vt`：

```
my_project/
    main.vt
    complex.vt
```

```vt
import complex;

auto z = complex.parse("3+4i");
auto w = complex.c(1.0, -2.0);

print(z.to_str());                  # 3 + 4i
print((z + w).to_str());            # 4 + 2i
print((z * w).to_str());            # 11 - 2i
print((z / w).to_str());            # -1 + 2i
print(complex.abs_(z));             # 5
```

---

## API 参考

### 构造

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `Complex(re, im)` | `Complex` | 由实部与虚部构造 |
| `c(re, im)` | `Complex` | `Complex(re, im)` 的简写 |
| `from_real(x)` | `Complex` | 实数 `x + 0i` |
| `from_imag(y)` | `Complex` | 纯虚数 `0 + yi` |
| `from_polar(r, theta)` | `Complex` | 由模 `r` 与辐角 `theta`（弧度）构造 |
| `parse(s)` | `Complex` | 解析 `"3+4i"`、`"1 - 2i"`、`"2i"`、`"-i"`、`"7"`；忽略空格 |

```vt
auto a = complex.c(1.5, -2.0);
auto b = complex.from_polar(2.0, math.pi / 2.0);
auto p = complex.parse(" -1.5 + 2.5i ");
```

### 字段与访问器

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `real(z)` | `double` | 实部（也可直接读 `z.re`） |
| `imag(z)` | `double` | 虚部（也可直接读 `z.im`） |
| `abs_(z)` | `double` | 模长 `sqrt(re² + im²)` |
| `abs2(z)` | `double` | 模长平方 `re² + im²` |
| `arg(z)` | `double` | 辐角，范围 `(-π, π]`（弧度） |
| `conj(z)` | `Complex` | 共轭复数 |
| `to_polar(z)` | `tuple` | `(模, 辐角)` |
| `is_real(z)` | `bool` | `im == 0.0` 时为 `true` |
| `is_imag(z)` | `bool` | `re == 0.0` 时为 `true` |
| `to_str(z)` | `str` | 规范文本形式 |

```vt
auto z = complex.c(3.0, 4.0);
print(z.re);                    # 3
print(z.im);                    # 4
print(complex.abs_(z));         # 5
print(complex.arg(z));          # 0.927295218001612
print(complex.to_polar(z));     # (5, 0.927295218001612)
```

### 算术运算（模块级）

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `add(a, b)` | `Complex` | `a + b` |
| `sub(a, b)` | `Complex` | `a - b` |
| `mul(a, b)` | `Complex` | `a * b` |
| `div(a, b)` | `Complex` | `a / b`；`b == 0` 时抛出 `ZeroDivisionError` |
| `neg(a)` | `Complex` | `-a` |
| `inv(a)` | `Complex` | `1 / a`；`a == 0` 时抛出 `ZeroDivisionError` |
| `pow_int(a, n)` | `Complex` | 整数幂 `a ** n`（允许负指数） |
| `cpow(a, b)` | `Complex` | 一般复数幂 `a ** b`，按 `exp(b * log(a))` 计算 |

### 与实数混合

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `add_real(a, k)` | `Complex` | `a + k` |
| `sub_real(a, k)` | `Complex` | `a - k` |
| `mul_real(a, k)` | `Complex` | `a * k` |
| `div_real(a, k)` | `Complex` | `a / k`；`k == 0` 时抛出 `ZeroDivisionError` |

### 初等函数

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `exp(a)` | `Complex` | `e^a` |
| `log(a)` | `Complex` | 主值对数 `ln|a| + i·arg(a)`；`log(0)` 抛出 `ValueError` |
| `sqrt(a)` | `Complex` | 主值平方根（实部 ≥ 0） |
| `sin(a)` / `cos(a)` / `tan(a)` | `Complex` | 三角函数 |
| `sinh(a)` / `cosh(a)` / `tanh(a)` | `Complex` | 双曲函数 |

### 比较

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `eq(a, b)` | `bool` | 实部、虚部均精确相等 |
| `ne(a, b)` | `bool` | `eq` 取反 |
| `approx_eq(a, b, eps = 1e-12)` | `bool` | `|a - b| <= eps` |

### 常量

| 名称 | 值 |
| --- | --- |
| `complex.ZERO` | `0 + 0i` |
| `complex.ONE` | `1 + 0i` |
| `complex.I` | `0 + 1i` |

### 运算符重载

| 表达式 | 结果 |
| --- | --- |
| `a + b`、`a - b`、`a * b`、`a / b` | `Complex`（任一侧为 `double` 也可） |
| `-a` | `Complex` |
| `a == b`、`a != b` | `bool` |

---

## 示例

### 基本运算

```vt
import complex;

auto a = complex.parse("3+4i");
auto b = complex.parse("1-2i");

print((a + b).to_str());        # 4 + 2i
print((a - b).to_str());        # 2 + 6i
print((a * b).to_str());        # 11 - 2i
print((a / b).to_str());        # -1 + 2i
print((-a).to_str());           # -3 - 4i
```

### 极坐标形式

```vt
import complex;
import math;

auto z = complex.from_polar(2.0, math.pi / 3.0);
print(z.to_str());              # 1 + 1.73205080756888i

auto p = z.to_polar();
print(p);                       # (2, 1.0471975511966)
print(complex.abs_(z));         # 2
```

### 欧拉恒等式

```vt
import complex;
import math;

auto e = complex.exp(complex.I * math.pi);
print(e.approx_eq(complex.c(-1.0, 0.0), 1e-9));   # true
```

### 整数幂

```vt
import complex;

print(complex.pow_int(complex.I, 4).to_str());            # 1
print(complex.pow_int(complex.c(1.0, 1.0), -2).to_str()); # -0.5i
```

### 负实数的平方根

```vt
import complex;

print(complex.sqrt(complex.c(-4.0, 0.0)).to_str());   # 2i
```

### 异常处理

```vt
import complex;

try {
    complex.div(complex.ONE, complex.ZERO);
} catch (ZeroDivisionError e) {
    print("caught:", e);        # caught: Complex: division by zero
}

try {
    complex.log(complex.ZERO);
} catch (ValueError e) {
    print("caught:", e);        # caught: Complex: logarithm of zero
}
```

### 近似比较

```vt
import complex;

auto a = complex.c(0.3, 0.0);
auto b = complex.c(0.1 + 0.2, 0.0);
print(a == b);                                  # false
print(complex.approx_eq(a, b, 1e-9));           # true
```

---

## 设计说明

### 表示

`Complex` 仅保存两个 `double` 字段 `re` 与 `im`，不做任何归一化：`-0.0`、无穷大和 `nan` 的行为与 Vortex 中 `double` 完全一致。

### 分支切割

- `arg` 返回 `(-π, π]` 内的主值，与 `math.atan2` 一致。
- `log` 与 `sqrt` 使用该主值分支：`sqrt` 的实部始终非负，故 `sqrt(-4) == 2i`。

### 格式化

`to_str` 在 `im == 0.0` 时只输出实部，在 `re == 0.0` 时只输出虚部，其余情况输出 `"a + bi"` / `"a - bi"`；虚部为 `1` 或 `-1` 时省略 `1`。例如：

| 值 | `to_str()` |
| --- | --- |
| `3 + 4i` | `3 + 4i` |
| `0 + 2i` | `2i` |
| `0 - 1i` | `-i` |
| `2 + 1i` | `2 + i` |
| `2 + 0i` | `2` |

### 异常

| 场景 | 抛出 |
| --- | --- |
| `div(a, ZERO)` | `ZeroDivisionError("Complex: division by zero")` |
| `div_real(a, 0.0)` | `ZeroDivisionError("Complex: division by zero")` |
| `inv(ZERO)` | `ZeroDivisionError("Complex: inverse of zero")` |
| `log(ZERO)` | `ValueError("Complex: logarithm of zero")` |
| `cpow(ZERO, w)`，且 `w` 不是正实数 | `ValueError("Complex: zero to a non-positive power")` |
| `parse("")` | `ValueError("Complex: empty string")` |

它们都是类型化异常，可用 `catch (ZeroDivisionError e)` / `catch (ValueError e)` 精确捕获。

### 依赖

仅依赖内置模块：

- `math` — `hypot`、`atan2`、`sqrt`、`exp`、`log`、`sin`、`cos`、`sinh`、`cosh`
- `text` — `parse` 中使用 `trim`、`replace`、`len`、`char_at`、`slice`

没有外部 DLL，也没有构建步骤。

---

## 许可证

GNU Lesser General Public License v3.0 — 见 [LICENSE](LICENSE)。

---

## 贡献

欢迎提交 Issue 与 PR。提交时请：

1. 保持 `src/main.vt` 为**单文件**（这是本库的核心设计）
2. 提交前用 `vortex` 解释器验证行为
3. 保持 `to_str` 输出稳定（属于公共 API）

---

## 另见

- [Vortex 主仓库](https://www.github.com/i8doney/vortex)
- [Vortex 语言参考](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex 使用指南](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs 库仓库](https://www.github.com/i8donkey/vortex-libs)
