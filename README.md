# complex.vt — Vortex Complex Number Library

> A single-file complex number library for the Vortex scripting language. Built on `double`, with polar form, exact algebra, and the full set of elementary transcendental functions.

![License](https://img.shields.io/badge/License-LGPL--3.0-blue)
![Platform](https://img.shields.io/badge/Backend-interpreter%20%2B%20vtcc-green)

---

## Features

- ✅ **Exact algebra** — `+ - * /`, unary `-`, conjugate, inverse, integer powers by repeated squaring
- ✅ **Mixed arithmetic with numbers** — `z + 1.5`, `2.0 * z`, `z / 4`, `1.0 - z`
- ✅ **Operator overloading** — natural syntax: `z + w`, `-z`, `z == w` (via top-level `operator` declarations)
- ✅ **Polar form** — `abs`, `arg`, `to_polar`, `from_polar`, `conj`, `abs2`
- ✅ **Elementary functions** — `exp`, `log`, `sqrt`, `sin`, `cos`, `tan`, `sinh`, `cosh`, `tanh`, and general `cpow`
- ✅ **Parsing and formatting** — `parse("3+4i")`, `to_str()` (`"3 + 4i"`, `"2i"`, `"-1 - i"`)
- ✅ **Two kinds of comparison** — exact `eq` / `ne`, and tolerant `approx_eq(a, b, eps)`
- ✅ **Typed exceptions** — division or inverse of zero throws `ZeroDivisionError`; `log(0)` throws `ValueError`
- ✅ **Single file** — no build step required; just `import complex;`

---

## Quick Start

`complex.vt` is a **single-file module**; copy `src/main.vt` into your project as `complex.vt`:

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

## API Reference

### Construction

| Function | Returns | Description |
| --- | --- | --- |
| `Complex(re, im)` | `Complex` | Construct from real and imaginary parts |
| `c(re, im)` | `Complex` | Shorthand for `Complex(re, im)` |
| `from_real(x)` | `Complex` | Real number `x + 0i` |
| `from_imag(y)` | `Complex` | Pure imaginary number `0 + yi` |
| `from_polar(r, theta)` | `Complex` | Build from modulus `r` and argument `theta` (radians) |
| `parse(s)` | `Complex` | Parse `"3+4i"`, `"1 - 2i"`, `"2i"`, `"-i"`, `"7"`; spaces are ignored |

```vt
auto a = complex.c(1.5, -2.0);
auto b = complex.from_polar(2.0, math.pi / 2.0);
auto p = complex.parse(" -1.5 + 2.5i ");
```

### Fields and Accessors

| Function | Returns | Description |
| --- | --- | --- |
| `real(z)` | `double` | Real part (also `z.re`) |
| `imag(z)` | `double` | Imaginary part (also `z.im`) |
| `abs_(z)` | `double` | Modulus `sqrt(re² + im²)` |
| `abs2(z)` | `double` | Squared modulus `re² + im²` |
| `arg(z)` | `double` | Argument in `(-π, π]` (radians) |
| `conj(z)` | `Complex` | Complex conjugate |
| `to_polar(z)` | `tuple` | `(modulus, argument)` |
| `is_real(z)` | `bool` | `true` when `im == 0.0` |
| `is_imag(z)` | `bool` | `true` when `re == 0.0` |
| `to_str(z)` | `str` | Canonical text form |

```vt
auto z = complex.c(3.0, 4.0);
print(z.re);                    # 3
print(z.im);                    # 4
print(complex.abs_(z));         # 5
print(complex.arg(z));          # 0.927295218001612
print(complex.to_polar(z));     # (5, 0.927295218001612)
```

### Arithmetic (module-level)

| Function | Returns | Description |
| --- | --- | --- |
| `add(a, b)` | `Complex` | `a + b` |
| `sub(a, b)` | `Complex` | `a - b` |
| `mul(a, b)` | `Complex` | `a * b` |
| `div(a, b)` | `Complex` | `a / b`; throws `ZeroDivisionError` when `b == 0` |
| `neg(a)` | `Complex` | `-a` |
| `inv(a)` | `Complex` | `1 / a`; throws `ZeroDivisionError` when `a == 0` |
| `pow_int(a, n)` | `Complex` | `a ** n` for integer `n` (negative allowed) |
| `cpow(a, b)` | `Complex` | `a ** b` for complex `b`, via `exp(b * log(a))` |

### Mixed with Real Numbers

| Function | Returns | Description |
| --- | --- | --- |
| `add_real(a, k)` | `Complex` | `a + k` |
| `sub_real(a, k)` | `Complex` | `a - k` |
| `mul_real(a, k)` | `Complex` | `a * k` |
| `div_real(a, k)` | `Complex` | `a / k`; throws `ZeroDivisionError` when `k == 0` |

### Elementary Functions

| Function | Returns | Description |
| --- | --- | --- |
| `exp(a)` | `Complex` | `e^a` |
| `log(a)` | `Complex` | Principal logarithm `ln|a| + i·arg(a)`; `log(0)` throws `ValueError` |
| `sqrt(a)` | `Complex` | Principal square root (real part ≥ 0) |
| `sin(a)` / `cos(a)` / `tan(a)` | `Complex` | Trigonometric functions |
| `sinh(a)` / `cosh(a)` / `tanh(a)` | `Complex` | Hyperbolic functions |

### Comparison

| Function | Returns | Description |
| --- | --- | --- |
| `eq(a, b)` | `bool` | Component-wise exact equality |
| `ne(a, b)` | `bool` | Negation of `eq` |
| `approx_eq(a, b, eps = 1e-12)` | `bool` | `|a - b| <= eps` |

### Constants

| Name | Value |
| --- | --- |
| `complex.ZERO` | `0 + 0i` |
| `complex.ONE` | `1 + 0i` |
| `complex.I` | `0 + 1i` |

### Operator Overloading

| Expression | Result |
| --- | --- |
| `a + b`, `a - b`, `a * b`, `a / b` | `Complex` (also with a `double` on either side) |
| `-a` | `Complex` |
| `a == b`, `a != b` | `bool` |

---

## Examples

### Basic Arithmetic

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

### Polar Form

```vt
import complex;
import math;

auto z = complex.from_polar(2.0, math.pi / 3.0);
print(z.to_str());              # 1 + 1.73205080756888i

auto p = z.to_polar();
print(p);                       # (2, 1.0471975511966)
print(complex.abs_(z));         # 2
```

### Euler's Identity

```vt
import complex;
import math;

auto e = complex.exp(complex.I * math.pi);
print(e.approx_eq(complex.c(-1.0, 0.0), 1e-9));   # true
```

### Integer Powers

```vt
import complex;

print(complex.pow_int(complex.I, 4).to_str());            # 1
print(complex.pow_int(complex.c(1.0, 1.0), -2).to_str()); # -0.5i
```

### Square Root of a Negative Real

```vt
import complex;

print(complex.sqrt(complex.c(-4.0, 0.0)).to_str());   # 2i
```

### Error Handling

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

### Approximate Comparison

```vt
import complex;

auto a = complex.c(0.3, 0.0);
auto b = complex.c(0.1 + 0.2, 0.0);
print(a == b);                                  # false
print(complex.approx_eq(a, b, 1e-9));           # true
```

---

## Design Notes

### Representation

A `Complex` stores two `double` fields, `re` and `im`. There is no normalization: `-0.0`, infinities and `nan` behave exactly as they do for `double` in Vortex.

### Branch Cuts

- `arg` returns the principal value in `(-π, π]`, matching `math.atan2`.
- `log` and `sqrt` use that principal branch: `sqrt` always has a non-negative real part, and `sqrt(-4) == 2i`.

### Formatting

`to_str` prints the real part alone when `im == 0.0`, the imaginary part alone when `re == 0.0`, and otherwise `"a + bi"` / `"a - bi"` with `i` and `-i` written without the `1`. For example:

| Value | `to_str()` |
| --- | --- |
| `3 + 4i` | `3 + 4i` |
| `0 + 2i` | `2i` |
| `0 - 1i` | `-i` |
| `2 + 1i` | `2 + i` |
| `2 + 0i` | `2` |

### Exceptions

| Scenario | Thrown |
| --- | --- |
| `div(a, ZERO)` | `ZeroDivisionError("Complex: division by zero")` |
| `div_real(a, 0.0)` | `ZeroDivisionError("Complex: division by zero")` |
| `inv(ZERO)` | `ZeroDivisionError("Complex: inverse of zero")` |
| `log(ZERO)` | `ValueError("Complex: logarithm of zero")` |
| `cpow(ZERO, w)` with `w` not a positive real | `ValueError("Complex: zero to a non-positive power")` |
| `parse("")` | `ValueError("Complex: empty string")` |

All are typed exceptions and can be filtered with `catch (ZeroDivisionError e)` / `catch (ValueError e)`.

### Dependencies

Depends only on built-in modules:

- `math` — `hypot`, `atan2`, `sqrt`, `exp`, `log`, `sin`, `cos`, `sinh`, `cosh`
- `text` — `trim`, `replace`, `len`, `char_at`, `slice` in `parse`

No external DLLs and no build step.

---

## License

GNU Lesser General Public License v3.0 — see [LICENSE](LICENSE).

---

## Contributing

Issues and PRs are welcome. When submitting, please:

1. Keep `src/main.vt` as a **single file** (this is the whole point of this library)
2. Verify behaviour with the `vortex` interpreter before opening a PR
3. Keep `to_str` output stable — it is part of the public API

---

## See Also

- [Vortex main repository](https://www.github.com/i8doney/vortex)
- [Vortex language reference](https://www.github.com/i8doney/vortex/blob/main/README.md#language-reference)
- [Vortex usage guide](https://www.github.com/i8doney/vortex/blob/main/USAGE.md)
- [vortex-libs library repository](https://www.github.com/i8donkey/vortex-libs)
