**Current version**: _v0.4.0-public.1_ (the documentation is current for this version).

### Division Operations

**Contract:** Division operations (`/scalar`, `normalize()`, `normalized()`, `inverse()`) require a non-zero divisor.

**Violation consequence:** Division by zero produces `±inf` or `NaN` values. Matrix inversion with zero determinant performs division by zero internally, yielding a matrix containing `NaN`. Further use of such values leads to undefined numerical results.

### Index Access

**Contract:** `operator[](i)` for vectors, matrices, and colors requires `0 <= i < N`, where `N` is the dimensionality of the type.

**Violation consequence:** Out-of-bounds access results in reading or writing arbitrary memory. No bounds checking is performed in any build configuration.

### AABB (Box2f/d, Box3f/d)

**Contract:** An empty box is defined by `min > max` on at least one axis. The default constructor produces this state (`min = +inf`, `max = -inf`). Methods `center()` and `size()` are valid only for non-empty boxes.

**Violation consequence:** Calling `center()` or `size()` on an empty box returns `NaN` (from `(+inf + -inf) / 2`) or negative dimensions.

### Normal Vector Transformation

**Contract:** `transform_normal(m, n)` requires the upper 3x3 submatrix of `m` to be invertible.

**Violation consequence:** A singular submatrix causes division by zero during inversion, producing `NaN` in the result.

### Perspective Projection

**Contract for `perspective(fovy, aspect, near, far)`:**
- `0 < fovy < pi`
- `aspect > 0`
- `near > 0`, `far > near`

**Violation consequence:** Invalid parameters produce degenerate projection matrices containing infinite or negative values.

### Half-Precision Type

**Contract:** `half` is a raw storage container (`uint16_t data`) without arithmetic operations. It is intended solely for compact storage. Color comparison for `half` types is performed bitwise via the `.data` field.

**Violation consequence:** Attempting arithmetic with `half` types results in compilation errors or unintended integer operations. Comparing converted `half` values using floating-point equality yields incorrect results due to precision loss.

### Quaternions and Rotations

**Contract:** The `rotate(q, v)` function assumes quaternion `q` is normalized (`length() == 1.0`).

**Violation consequence:** A non-normalized quaternion applies rotation combined with scaling by `length(q)^2`.

### Memory Layout

**Contract:** All structures (`VecNf/d`, `MatNf/d`, `ColorNf/h`, `BoxNf/d`) have a dense memory layout without padding: `sizeof(T) == N * sizeof(scalar)`.

**Violation consequence:** A `static_assert` enforces this contract at compile time. Compilation fails if padding is introduced.

---

### Critical Contracts Summary

| Operation                | Precondition                              | Violation                    |
|--------------------------|-------------------------------------------|------------------------------|
| `inverse(m)`             | `determinant(m) != 0`                     | `NaN`/`±inf` in matrix       |
| `normalize(v)`           | `length(v) > epsilon`                     | Division by zero -> `NaN`    |
| `operator[](i)`          | `0 <= i < N`                              | Arbitrary memory access      |
| `transform_normal(m, n)` | Upper 3x3 submatrix invertible            | `NaN` in result              |
| `perspective(...)`       | `near > 0`, `far > near`, `0 < fovy < pi` | Degenerate projection matrix |
| `rotate(q, v)`           | `q` normalized                            | Rotation with scaling        |
| Arithmetic on `half`     | Not permitted                             | Compilation error            |