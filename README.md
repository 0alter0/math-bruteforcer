# math-bruteforcer

Give it a string of digits and a target number. It searches for a mathematical expression that uses **every digit exactly once** (digits can be grouped into multi-digit numbers, permuted, or split with a decimal point) and evaluates to the target.

Not meant for anything specific. Built over about a month and a half in free time.

## Highlights

- **Fast.** A 12-digit input to a 12-digit target takes about 40 seconds (early versions took up to 20 minutes), usually landing within 20,000 of the target. A typical 12-to-12 run searches roughly 5 **billion** expressions to get close.
- **Hundreds of operations**: unary through quinary, plus complex-number and digit-level operations (lists below).
- **Multi-threaded**, using all cores by default.
- **Exact or closest.** Reports exact hits when it finds them, otherwise the closest candidates.
- **Up to 80 input digits** and up to 50 operations deep.

## Quick start

1. Download `math.exe`, or build it yourself (see [Building](#building)).
2. Open a command prompt and `cd` to the folder.
3. Run `math`.
4. Enter the input digits, the target, and the maximum number of operations.
5. Let it run. Progress is printed per operation-cost wave.

## How it works

The search is a dynamic program over **subsets of the input digits** and **operation cost** (number of operations used):

1. **Cost 0** - every subset of digits becomes plain numbers: all arrangements of the digits, with optional decimal points (`4489` -> `4489`, `44.89`, `9.448`, ...).
2. **Cost n** - for each subset, new values come from
   - applying a unary operation to a value of cost n-1, or
   - combining two disjoint subsets with a binary (or ternary, quaternary, quinary) operation, where the costs of the parts sum to n-1.
3. Each (subset, cost) cell keeps only the best candidates (closest to the target, with a diversity mode for long searches), so the search stays tractable. The result for the full digit set is what you see at the end.

Values are capped at 1e16 in magnitude. Intermediate results may be complex numbers.

## Configuration

| Setting | Meaning |
|---|---|
| `MATHBRUTE_THREADS` | Number of worker threads (default: all cores). |
| `MATHBRUTE_CANDIDATES` | Candidates kept per cell (default 24, max 2000). Higher = more thorough and slower; lower = faster and less accurate. |

Set these as environment variables before running, e.g. `set MATHBRUTE_CANDIDATES=200`.

**Tips**

- If an answer you can see by eye is missed, raise `MATHBRUTE_CANDIDATES`. Pruning is by closeness to the target, so promising-but-distant intermediates can get dropped.
- Cost-0 cells (the raw digit arrangements) always keep at least 128 candidates so simple results such as `sqrt(4489) = 67` are never pruned away.
- Allowing more operations does not slow down easy targets - the search stops at the cheapest exact hit.

## Building

```
rustc -O main.rs -o math.exe
```

For best speed:

```
rustc --edition 2021 -C opt-level=3 -C target-cpu=native main.rs -o math.exe
```

## Operations

Expressions are printed with function-call notation; `+ - * / % ^` are printed infix.

### Unary operations

| Category | Operations |
|---|---|
| Basic | `abs`, `neg`, `sign`, `ceil`, `floor`, `round`, `trunc`, `fract`, `frac`, `round_even`, `round_away`, `rint`, `nearbyint`, `one_minus`, `percent` |
| Powers | `square`, `cube`, `fourth_power`, `fifth_power`, `pow_1_5`, `reciprocal`, `reciprocal_square`, `inverse_square`, `inverse_cube` |
| Roots | `sqrt`, `sqrt_abs`, `cbrt`, `fourth_root`, `rsqrt`, `reciprocal_sqrt`, `isqrt`, `isqrt_ceil`, `sqrt_fract`, `sqrt_1_plus_sq`, `sqrt_1_minus_sq`, `sqrt_sq_minus_1` |
| Exponents & logarithms | `exp`, `exp2`, `10^`, `2^`, `exp_negative`, `expm1`, `ln`, `ln1p`, `log2`, `log10`, `ln_abs`, `log2_abs`, `log10_abs`, `log1mexp`, `log1pmx` |
| Trigonometric | `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `csc`, `sec`, `cot`, `acsc`, `asec`, `acot`, `sin_pi`, `cos_pi`, `tan_pi`, `versin`, `vercosine`, `haversine`, `havercosine`, `chord`, `exsec`, `excsc`, `gudermannian`, `inverse_gudermannian` |
| Hyperbolic | `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`, `sech`, `csch`, `coth`, `acsch`, `asech`, `acoth`, `sinhc`, `coshm1` |
| Angle conversion | `degrees`, `radians` |
| Factorials & combinatorics | `factorial`, `double_factorial`, `primorial`, `superfactorial`, `hyperfactorial`, `subfactorial`, `derangement`, `partition_number`, `bell_number`, `catalan`, `harmonic_number` |
| Integer sequences | `fibonacci`, `lucas`, `pell`, `tribonacci`, `padovan`, `jacobsthal`, `motzkin`, `triangular`, `repunit`, `bernoulli`, `euler_number` |
| Number theory | `is_prime`, `next_prime`, `prime_count`, `nth_prime`, `totient`, `divisor_count`, `divisor_sum`, `prime_omega`, `omega`, `big_omega`, `mobius`, `radical`, `liouville`, `carmichael_lambda`, `aliquot_sum`, `collatz_steps`, `is_squarefree`, `is_carmichael`, `is_perfect_number`, `is_perfect_square`, `is_composite`, `is_prime_power`, `smallest_prime_factor`, `largest_prime_factor`, `is_abundant`, `is_deficient`, `is_even`, `is_odd` |
| Digit & integer | `digit_sum`, `digit_product`, `digital_root`, `alternating_digit_sum`, `digit_count`, `reverse_digits`, `is_palindrome` |
| Bitwise | `popcount`, `bit_length`, `bit_not`, `count_ones`, `count_zero_bits`, `leading_zeros`, `trailing_zeros`, `reverse_bits`, `byte_swap` |
| Floating-point & classification | `is_finite`, `is_integer`, `is_nan`, `is_normal`, `is_subnormal`, `is_infinite`, `is_sign_positive`, `is_sign_negative`, `is_positive`, `is_negative`, `is_zero`, `next_up`, `next_down`, `ulp`, `ilogb` |
| Gamma family & zeta | `gamma`, `log_gamma`, `digamma`, `trigamma`, `zeta`, `eta`, `lambert_w` |
| Error functions & integrals | `erf`, `erfc`, `erfi`, `erfcx`, `inverse_erf`, `sine_integral`, `cosine_integral`, `expint`, `dawson` |
| Bessel, Airy & elliptic | `bessel_j0`, `bessel_y0`, `bessel_i0`, `bessel_i1`, `bessel_k0`, `bessel_k1`, `airy_ai`, `airy_bi`, `elliptic_k`, `elliptic_e` |
| Probability & statistics | `normal_pdf`, `normal_cdf`, `normal_quantile`, `logistic`, `softplus`, `logit`, `softsign`, `heaviside` |
| Other | `sinc`, `exprel` |

Notes: `elliptic_k` / `elliptic_e` are the complete integrals with parameter m = k^2 (`elliptic_k` needs m < 1). `repunit(n)` is 11...1 with n ones (n <= 16). `collatz_steps(n)` is the number of steps to reach 1.

### Binary operations

| Category | Operations |
|---|---|
| Basic arithmetic | `+`, `-`, `*`, `/`, `%`, `^` |
| Comparisons & selection | `min`, `max`, `min_magnitude`, `max_magnitude`, `next_after`, `equal`, `not_equal`, `less_than`, `greater_than`, `less_equal`, `greater_equal` |
| Powers, roots & logarithms | `root`, `integer_root`, `log_base`, `signed_pow`, `polylog`, `logaddexp`, `logaddexp2`, `log_sub_exp`, `xlogy`, `tetration`, `ackermann` |
| Square-root combinations | `sqrt_sum` (sqrt(a+b)), `sqrt_absdiff`, `sqrt_diff_squares` (sqrt(a^2-b^2)), `mul_sqrt` (a*sqrt(b)), `div_sqrt` (a/sqrt(b)), `add_sqrt`, `sub_sqrt`, `sqrt_add_sqrt`, `sqrt_sub_sqrt`, `nested_sqrt` (sqrt(a+sqrt(b))) |
| Number theory | `gcd`, `lcm`, `smallest_common_multiple`, `is_coprime`, `is_divisible`, `modular_inverse`, `is_power_of`, `multiplicative_order`, `legendre`, `jacobi`, `kronecker`, `sigma_k`, `jordan_totient`, `div_rem_quotient`, `div_rem_remainder`, `extended_gcd_gcd`, `extended_gcd_x`, `extended_gcd_y` |
| Combinatorics | `nCr`, `nPr`, `binomial`, `choose`, `permute`, `stirling1`, `stirling2`, `eulerian`, `lah`, `polygonal` |
| Orthogonal polynomials & Bessel | `legendre_p`, `chebyshev_t`, `chebyshev_u`, `hermite_h`, `hermite_he`, `laguerre`, `bessel_jn` |
| Means & averages | `average`, `geometric_mean`, `harmonic_mean`, `agm`, `logarithmic_mean`, `contraharmonic_mean`, `heronian_mean`, `identric_mean`, `lehmer_mean_3`, `rms` |
| Mathematical functions | `hypot`, `atan2`, `beta`, `hurwitz_zeta`, `incomplete_gamma`, `regularized_gamma_p`, `regularized_gamma_q` |
| Bitwise | `bit_and`, `bit_or`, `bit_xor`, `hamming_distance`, `shift_left`, `shift_right`, `rotate_left`, `rotate_right`, `bit_test`, `set_bit`, `clear_bit` |
| Probability & statistics | `exponential_pdf`, `exponential_cdf`, `poisson_pmf`, `poisson_cdf`, `student_t_pdf`, `student_t_cdf`, `chi_squared_pdf`, `chi_squared_cdf` |
| Digit-level | `concat`, `concat_reversed`, `repeat_digits`, `interleave`, `rotate_digits`, `digit_dot`, `common_digits`, `digitwise_add`, `digitwise_sub`, `digitwise_mul`, `digitwise_div`, `digitwise_mod`, `digitwise_pow`, `digitwise_max`, `digitwise_min`, `digitwise_absdiff`, `digitwise_xor`, `digitwise_avg` |
| Additional | `distance`, `copysign`, `floor_div`, `rem_euclid`, `fmod`, `remainder`, `quotient`, `sum_squares`, `difference_squares`, `product_minus_sum`, `parallel_sum`, `reciprocal_sum`, `smooth_minimum`, `round_to` |

**Orthogonal polynomials and Bessel** take the degree/order `n` first and the point `x` second: `legendre_p(3, 0.5)` is P_3(0.5). Degrees are limited (100 for most, 60 for Hermite and `bessel_jn`; `bessel_jn` also needs |x| <= 200). `hermite_h` is the physicists' form, `hermite_he` the probabilists'.

**Sequences**: `lah(n, k)` is the unsigned Lah number; `ackermann(m, n)` is supported where the result is representable (m <= 5, small n); `tetration(a, n)` is the power tower a^a^...^a of height n (n <= 8).

**Digit-level operations** work on the decimal digits of non-negative integers:

- `concat(12, 3)` = `123`, `concat_reversed(12, 34)` = `1243`, `repeat_digits(12, 3)` = `121212`, `interleave` weaves the digits of both numbers, `rotate_digits(123, 1)` = `231`.
- `digitwise_*` operations line the numbers up at the ones place (padding the shorter with zeros) and apply the operation to each digit pair, keeping the result mod 10. For example `digitwise_absdiff(54784273, 2401)` = `54782272`. `digitwise_mod` / `digitwise_div` leave a digit unchanged / zero when the divisor digit is 0.
- `digit_dot` is the sum of digit products; `common_digits` counts digits the two numbers share.

### Ternary operations

| Operation | Function |
|---|---|
| `clamp` | Restricts a value to a range |
| `lerp` | Linear interpolation |
| `inv_lerp` | Inverse linear interpolation |
| `smoothstep` | Smooth interpolation between two edges |
| `fma` / `mul_add` | Fused multiply-add / multiply-add |
| `median3` | Median of three values |
| `hypot3` | Three-dimensional hypotenuse |
| `is_between` | Whether a value lies between two bounds |
| `mod_pow` | Modular exponentiation |
| `modular_add`, `modular_sub`, `modular_mul` | Modular arithmetic |
| `multinomial` | Multinomial coefficient |
| `binomial_pmf`, `binomial_cdf` | Binomial distribution |
| `beta_inc`, `regularized_beta` | Incomplete / regularized incomplete beta |
| `gamma_pdf`, `gamma_cdf` | Gamma distribution |
| `beta_pdf`, `beta_cdf` | Beta distribution |
| `uniform_pdf`, `uniform_cdf` | Uniform distribution |

### Quaternary operations

| Operation | Function |
|---|---|
| `crt` | Chinese Remainder Theorem |
| `bilinear` | Bilinear interpolation |
| `multilinear` | Multilinear interpolation |
| `cubic_interp` | Cubic interpolation |

### Quinary operations

| Operation | Function |
|---|---|
| `remap` | Maps a value from one range to another |

### Complex unary operations

Complex values arise naturally from things like `sqrt` of a negative number or `complex_rect`. For real inputs, an operation is only generated when its result leaves the real numbers (otherwise the real version already covers it).

| Category | Operations |
|---|---|
| Parts | `conj`, `real`, `imag`, `arg`, `phase`, `norm`, `modulus`, `complex_signum` |
| Powers & roots | `complex_square`, `complex_cube`, `complex_fourth`, `complex_sqrt`, `complex_cbrt`, `complex_rsqrt`, `complex_recip`, `complex_neg` |
| Exponentials & logarithms | `complex_exp`, `complex_exp2`, `complex_expm1`, `complex_ln`, `complex_ln1p`, `complex_log2`, `complex_log10`, `complex_cis` |
| Trigonometric | `complex_sin`, `complex_cos`, `complex_tan`, `complex_sec`, `complex_csc`, `complex_cot`, `complex_asin`, `complex_acos`, `complex_atan`, `complex_asec`, `complex_acsc`, `complex_acot` |
| Hyperbolic | `complex_sinh`, `complex_cosh`, `complex_tanh`, `complex_sech`, `complex_csch`, `complex_coth`, `complex_asinh`, `complex_acosh`, `complex_atanh`, `complex_asech`, `complex_acsch`, `complex_acoth` |
| Special | `complex_sinc`, `complex_gamma` |

### Complex binary operations

| Category | Operations |
|---|---|
| Arithmetic | `complex_add`, `complex_sub`, `complex_mul`, `complex_div` |
| Powers & logs | `complex_pow`, `complex_root`, `complex_log` |
| Means | `complex_average`, `complex_geomean`, `complex_harmonic_mean`, `complex_parallel_sum` |
| Geometry | `complex_distance`, `complex_hypot`, `complex_dot`, `complex_cross`, `complex_conj_mul`, `complex_max_magnitude`, `complex_min_magnitude` |
| Construction | `complex_rect` (a + b*i), `complex_polar` (a * e^(b*i)) |

## Limitations

- Maximum 80 input digits, maximum depth 50, values capped at 1e16 in magnitude.
- The search is a heuristic beam search: it can miss exact answers when too few candidates are kept per cell. Raise `MATHBRUTE_CANDIDATES` if you suspect a miss.
- Floating-point results are double precision; "exact" means within the program's tolerance of the target.
