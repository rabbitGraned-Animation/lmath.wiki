# lmath - Documentation

**Current version**: _v0.4.1-public.2_ (the documentation is current for this version).

### Description
«lmath» is a lightweight header-only C++ library of vectors, matrix, quats, and other math operations for computer graphics. Implements fundamental linear algebra primitives with support for single (`float`), double (`double`), and half (`half`) precision. All operations are marked `constexpr` where technically feasible and all components are implemented as **aggregate types** with minimal semantics.

**Standard language**: C++20

**Memory model**: POD-compatible types, layout guarantees via `static_assert`

---
##  Contracts and Undefined Behaviour

The library comes from a contract programming model, so you need to meet some conditions. More detailed: C&UB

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

---

### Data Types

#### Basic Scalars
- `f32`, `f64` -- aliases for `float`/`double`.
- `half` -- 16-bit storage format (raw `uint16_t`, no arithmetic). Intended exclusively for compact color storage.

#### Vectors
| Type      | Components | Notes                          |
|-----------|------------|--------------------------------|
| `Vec2f/d` | x, y       | 2D vectors                     |
| `Vec3f/d` | x, y, z    | 3D vectors, includes `cross()` |
| `Vec4f/d` | x, y, z, w | 4D vectors (homogeneous coords)|

Operations: `+`, `-`, `*scalar`, `/scalar`, `dot()`, `length()`, `normalize()`, `try_normalize(eps)`. Index access via `operator[]` (0..N-1).

#### Matrices
Column-major storage (`col0`, `col1`, ...).

| Type      | Size | Default  |
|-----------|------|----------|
| `Mat2f/d` | 2×2  | Identity |
| `Mat3f/d` | 3×3  | Identity |
| `Mat4f/d` | 4×4  | Identity |

Operations: matrix-matrix and matrix-vector multiplication, `transpose()`, `determinant()`, `inverse()`. Column access via `operator[]`.

#### Quaternions
- `Quatf` / `Quatd` -- scalar-vector representation (x, y, z, w).
- Operations: quaternion multiplication, `conjugate()`, `dot()`, `rotate(vector)`, conversion to matrices (`to_mat3()`, `to_mat4()`), construction from axis-angle (`from_axis_angle()`).

#### Colors
| Type        | Components | Precision | Notes                                      |
|-------------|------------|-----------|--------------------------------------------|
| `Color3f/h` | r, g, b    | f32/half  | No alpha channel                           |
| `Color4f/h` | r, g, b, a | f32/half  | Default alpha: 1.0 (`Color4f`), 1.0 in half (`Color4h`) |

Operations: `+`, `-`, `*scalar`, `/scalar`. Comparison for `half` is bitwise (via `.data`). `Color4f` constructible from `Color3f + alpha`.

#### AABB (Axis-Aligned Bounding Box)
| Type      | Dimension | Fields  | Notes                                      |
|-----------|-----------|---------|--------------------------------------------|
| `Box2f/d` | 2D        | min, max| `empty()` when bounds are invalid          |
| `Box3f/d` | 3D        | min, max| `extend(point/box)`, `center()`, `size()`  |

Default constructor creates an "empty" box (min = +∞, max = -∞).

---

### Utility Components

#### Constants
- `pi_f`, `pi_d`, `two_pi_f`, `two_pi_d`
- `epsilon_f` (1e-5), `epsilon_d` (1e-9)

#### Matrix Transformations (in `mat/mat4f.h`)
- `identity()` -- 4×4 identity matrix.
- `translation(v)`, `scale(s)`, `rotation_axis_angle(axis, angle)`.
- `from_trs(t, r, s)` -- combined transform (scale → rotation → translation).
- `perspective(fovy, aspect, near, far)` -- perspective projection.
- `ortho(left, right, bottom, top, near, far)` -- orthographic projection.
- `transform_point(m, p)` -- point transformation (w-divide applied).
- `transform_vector(m, v)` -- direction transformation (w=0).
- `transform_normal(m, n)` -- normal transformation (via inverse-transpose of 3×3 submatrix).

#### Utilities
- `approx_equal(a, b, eps)` -- approximate comparison.
- `radians()`, `degrees()` -- angle conversion.
- `clamp(v, lo, hi)` -- value clamping.
- Type traits: `is_vec<T>`, `is_mat<T>`, `is_quat<T>` (for type introspection).

---

### Notes
- All structs enforce `static_assert` on `sizeof` to guarantee tight memory layout.
- `half` has no arithmetic support -- used solely as a storage container.
- `half` color comparison is bitwise (via `.data` field), critical for compressed textures.
- `try_normalize()` methods return `bool` (success/failure) and leave the vector unmodified if length < ε.
- Library has no external runtime dependencies (fully `constexpr`-oriented).