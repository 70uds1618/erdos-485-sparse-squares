# Polynomials whose squares have few terms: an O(√k) construction for the Erdős–Rényi problem

**Author:** Mahmoud Elgamal

**Paper:** [elgamal-sparse-squares.pdf](elgamal-sparse-squares.pdf)

## Main result
Let T(P) be the number of non-zero coefficients of a polynomial P, and f(k) = min{T(P²) : T(P) = k}
(Erdős Problem #485). For every k ≥ 30 there is P ∈ ℤ[x] with T(P) = k and

    T(P²) < 4√(3(k+1)) + 25(k+1)^(1/4),

so f(k) ≤ (4√3 + o(1))√k. The previous best upper bound had exponent log 8 / log 13 ≈ 0.811 (Verdenius).

The construction uses a non-trivial square root of 1 in the group ring ℚ[ℤ/Mℤ], lifted modulo (x^M − 1)².
The number of terms of the resulting squares is determined exactly, which requires finding all integral
points on an auxiliary elliptic curve. The same idea gives
min{T(P^l) : T(P) = k} < l²√(2(l+1)k) + (l+1)l⁴ for every fixed l ≥ 2 and every k ≥ 2(l+1)l⁴.

## How to cite
```bibtex
@misc{elgamal2026sparse,
  author = {Mahmoud Elgamal},
  title  = {Polynomials whose squares have few terms: an {$O(\sqrt{k})$} construction for the {E}rd{\H{o}}s--{R}{\'e}nyi problem},
  year   = {2026},
  note   = {Preprint}
}
```
