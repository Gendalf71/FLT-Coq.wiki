# FLT-Coq Wiki

> Machine-checked **global normalization** route to Fermat’s Last Theorem (conditional on a coverage identity).

---

## Contents

* [[Overview](https://github.com/Gendalf71/FLT-Coq/wiki/_new#overview)](#overview)
* [[Mathematical idea (informal)](https://github.com/Gendalf71/FLT-Coq/wiki/_new#mathematical-idea-informal)](#mathematical-idea-informal)

  * [[Coverage identity](https://github.com/Gendalf71/FLT-Coq/wiki/_new#coverage-identity)](#coverage-identity)
  * [[Bridge lemma](https://github.com/Gendalf71/FLT-Coq/wiki/_new#bridge-lemma)](#bridge-lemma)
  * [[Maximum coverage](https://github.com/Gendalf71/FLT-Coq/wiki/_new#maximum-coverage)](#maximum-coverage)
  * [[FLT corollaries](https://github.com/Gendalf71/FLT-Coq/wiki/_new#flt-corollaries)](#flt-corollaries)
* [[Repository layout](https://github.com/Gendalf71/FLT-Coq/wiki/_new#repository-layout)](#repository-layout)
* [[Building the project](https://github.com/Gendalf71/FLT-Coq/wiki/_new#building-the-project)](#building-the-project)

  * [[Using Docker (CI-compatible)](https://github.com/Gendalf71/FLT-Coq/wiki/_new#using-docker-ci-compatible)](#using-docker-ci-compatible)
  * [[Local build](https://github.com/Gendalf71/FLT-Coq/wiki/_new#local-build)](#local-build)
* [[Using the module in your Coq projects](https://github.com/Gendalf71/FLT-Coq/wiki/_new#using-the-module-in-your-coq-projects)](#using-the-module-in-your-coq-projects)
* [[API reference (public interface)](https://github.com/Gendalf71/FLT-Coq/wiki/_new#api-reference-public-interface)](#api-reference-public-interface)

  * [[Core predicate](https://github.com/Gendalf71/FLT-Coq/wiki/_new#core-predicate)](#core-predicate)
  * [[Key public lemmas](https://github.com/Gendalf71/FLT-Coq/wiki/_new#key-public-lemmas)](#key-public-lemmas)
  * [[Internal auxiliaries](https://github.com/Gendalf71/FLT-Coq/wiki/_new#internal-auxiliaries)](#internal-auxiliaries)
* [[Sanity goals and regression checks](https://github.com/Gendalf71/FLT-Coq/wiki/_new#sanity-goals-and-regression-checks)](#sanity-goals-and-regression-checks)
* [[Limitations and status](https://github.com/Gendalf71/FLT-Coq/wiki/_new#limitations-and-status)](#limitations-and-status)
* [[Citation and license](https://github.com/Gendalf71/FLT-Coq/wiki/_new#citation-and-license)](#citation-and-license)
* [[FAQ](https://github.com/Gendalf71/FLT-Coq/wiki/_new#faq)](#faq)

---

## Overview

`FLT-Coq` is a **single-module Coq development** that formalizes a *coverage-parameter* route to **Fermat’s Last Theorem (FLT)**.

* Core file: `GlobalNormalization.v`
* Coq version: **≥ 8.18** (CI uses **8.18.0** via `coqorg/coq` image)
* Goal: show that a certain **coverage identity** for a real parameter $(o>1)$ is strong enough to force **small exponents** and thus contradict any putative counterexample to FLT with $(n>2).$

> ⚠️ **Important (Scope / Дисклеймер)**
> The development is **conditional**: the key coverage identity
> [
> $o^n = 2 \cdot \mathrm{INR}(n)$
> ]
> is **assumed** for putative counterexamples and **not derived** inside Coq.
> Coq then checks that this assumption is sufficient to obtain FLT.

Интуитивно: в модуле формализована одна «дорожка» с параметром покрытия $(o>1)$; это допущение принимается как гипотеза, а Coq-скрипт проверяет переход к противоречию с $(n>2).$

---

## Mathematical idea (informal)

### Coverage identity

The central predicate of the module is

```coq
covers_with (o: R) (n: nat) : Prop
```

defined as the real equation

[
$\mathtt{covers_with}; o; n \quad:!\iff\quad o^n = 2 \cdot \mathrm{INR}(n).$
]

The **global normalization** viewpoint is:

* Suppose there exists a putative counterexample to FLT with exponent $(n>2)$ :
  [
  $x^n + y^n = z^n, \quad x,y,z \in \mathbb{N},; n>2.$
  ]
* From such a configuration (at the level of the accompanying manuscript) one postulates the existence of a **single real normalization parameter** $(o>1)$ so that the exponent $(n)$ is *covered* by
  [
  $o^n = 2 \cdot \mathrm{INR}(n).$
  ]
* Coq *does not* prove that this identity holds; instead, it **assumes** `covers_with o n` for any putative counterexample and explores its consequences.

### Bridge lemma

The key structural result is a **bridge** from *two* coverage identities to a purely arithmetic statement over the naturals. The lemma

```coq
two_real_normalizations_imply_nat_power_eq
```

informally states:

> If $(o^n = 2\cdot \mathrm{INR}(n))$ and $(o^m = 2\cdot \mathrm{INR}(m)),$ then
> [
> $(2n)^m = (2m)^n \quad \text{over } \mathbb{N}.$
> ]

This links the real parameter $(o)$ and exponents $(m,n)$ to a **symmetry of natural powers**, which can then be constrained using classical growth and parity arguments.

### Maximum coverage

The **maximum-coverage principle**, formalized as

```coq
maximum_coverage_as_theorem
```

captures the idea that the coverage parameter $(o)$ is chosen so as to **maximize coverage** across exponents. In the Coq development this yields the two crucial consequences:

* The normalization parameter must be
  [
  $o = 2;$
  ]
* Any exponent satisfying `covers_with 2 n` must be **small**:
  [
  $n \in {1,2}.$
  ]

So the combination “`covers_with o n` for some global $(o>1)$ ” + maximum coverage **forces**:

```text
o = 2         and          n = 1 or n = 2.
```

### FLT corollaries

Under the global hypothesis that any putative counterexample ( $(x,y,z,n)$ ) with $(n>2)$ induces such a coverage identity, Coq proves that this is impossible:

* theorems
  `normalization_parameter_is_two` and
  `normalization_forces_small_exponent`
  show $(o=2)$ and $(n\in{1,2})$ ;
* this contradicts the assumption $(n>2)$ ;
* hence we obtain **conditional FLT corollaries**:

```coq
fermat_last_theorem_from_global_normalization.
fermat_last_theorem_via_maximum_coverage.
```

These are stated in a “real wrapper” form using the identity
[
$2^n = 2\cdot \mathrm{INR}(n)$ .
]

---

## Repository layout

Main components:

* **`GlobalNormalization.v`**
  Single Coq source file containing:

  * definition of `covers_with`;
  * auxiliary lemmas (declared `#[local]` where appropriate);
  * the bridge lemma `two_real_normalizations_imply_nat_power_eq`;
  * the maximum-coverage theorem;
  * conditional FLT corollaries;
  * end-of-file sanity goals used as regression checks.

* **`README.md`**
  Short description and build instructions (the source for this wiki).

* **`LICENSE`**
  BSD-3-Clause license.

* **`CITATION.cff`**
  Metadata for citation (used by GitHub, Zenodo, etc.).

* **`.github/workflows/coq.yml`**
  CI configuration; runs Coq (via Docker) on every push / PR.

There is **no project hierarchy** beyond this: it is intentionally a **single-module development**.

---

## Building the project

You can build the project either via **Docker** (matching the CI environment) or via a **local Coq installation**.

### Using Docker (CI-compatible)

This uses the official `coqorg/coq:8.18.0` image, the same as in CI.

```bash
docker run --rm -v "$PWD":/coq -w /coq coqorg/coq:8.18.0 \
  bash -lc 'coqc -Q . "" GlobalNormalization.v'
```

* Mounts the current directory at `/coq` inside the container.
* Compiles `GlobalNormalization.v` with logical root `""`.

### Local build

If you have Coq **≥ 8.18** installed locally:

```bash
coqc -Q . "" GlobalNormalization.v
```

This produces `GlobalNormalization.vo` in the current directory.

> 💡 If you use `coq_makefile` or Dune, you can integrate the same `-Q . ""` convention into your build system so that `GlobalNormalization` can be `Require`d from other developments.

---

## Using the module in your Coq projects

Once compiled (or if Coq is pointed at the repository), you can import the module as follows:

```coq
From Coq Require Import Reals Arith.
Require Import GlobalNormalization.

(* Example: refer to public lemmas directly *)
Check covers_with_one_forces_two.
Check maximum_coverage_as_theorem.
```

At the end of `GlobalNormalization.v` the module is exported so that its public names are available after a single `Require Import`.

Typical usage patterns:

* **As a library of lemmas** about the coverage predicate `covers_with`.
* **As a case study** in:

  * mixing `R`, `Z`, and `nat` arithmetic in Coq;
  * structuring a conditional proof where the main assumption is a real identity.
* **As a reference** for encoding “exponential vs linear” growth arguments in Coq.

---

## API reference (public interface)

### Core predicate

```coq
covers_with (o: R) (n: nat) : Prop
```

> **Meaning:**
> Real exponentiation vs linear growth:
> [
> $\mathtt{covers_with}; o; n \quad\iff\quad o^n = 2\cdot\mathrm{INR}(n).$
> ]

This is the single entry point for talking about **coverage identities** in the development.

---

### Key public lemmas

Below is a selection of the most important public lemmas, with informal descriptions. For the precise Coq statements, see `GlobalNormalization.v`.

* `covers_with_one_forces_two`

  > Shows that the coverage hypothesis **pins down** the exponent in the “small” regime; used as a base case for subsequent arguments.

* `two_real_normalizations_imply_nat_power_eq`

  > If `covers_with o n` and `covers_with o m` both hold, then
  > ( $(2n)^m = (2m)^n$ ) over `nat`.
  > This is the **bridge lemma** from real normalizations to a symmetric natural-power identity.

* `covers_with_two_characterisation`

  > Characterizes which exponents can be covered when the parameter is actually `2`.
  > Intuitively: `covers_with 2 n` severely restricts possible `n`.

* `maximum_coverage_as_theorem`

  > Formalizes the **maximum-coverage principle**.
  > Conclusion (informally):
  >
  > * The global normalization parameter must be (o = 2);
  > * Any covered exponent must lie in ({1,2}).

* `normalization_parameter_is_two`

  > Under the global normalization hypothesis, proves that the only consistent parameter is `o = 2`.

* `normalization_forces_small_exponent`

  > Shows that if an exponent is covered under normalization, then it must be **small** (`n = 1` or `n = 2`), contradicting claims with `n>2`.

* `fermat_last_theorem_from_global_normalization`

  > FLT in a conditional form: starting from a putative counterexample with `n > 2` and the global normalization assumption, Coq derives a contradiction.

* `fermat_last_theorem_via_maximum_coverage`

  > Variant FLT corollary using the maximum-coverage theorem and a real “wrapper” identity
  > [
  > $2^n = 2\cdot\mathrm{INR}(n)$
  > ]
  > to link back to the coverage predicate.

---

### Internal auxiliaries

The file contains numerous `#[local]` lemmas, used internally and not meant as part of the stable external API. They fall into a few groups:

* **Integer arithmetic (`Z`)**

  * Binomial divisibility facts for expressions of the form
    [
    $z := m^n + p^n, \quad x := m^n - p^n;$
    ]
  * parity lemmas over `Z`.

* **Natural and real growth**

  * Lemmas such as `pow2_gt_linear`, `pow_eq_linear_positive`, etc., which capture that an exponential function eventually dominates any linear one.
  * Bridges between `nat` and `R`, e.g.

    ```coq
    covers_two_nat
    INR_two_mul_nat
    ```

    relating `covers_with 2 n` to elementary facts about `INR n`.

These lemmas are mostly **implementation details** but may be useful as examples if you study the file as a tutorial.

---

## Sanity goals and regression checks

At the end of `GlobalNormalization.v`, the development includes **sanity goals** — simple statements that must be provable if everything is consistent. They serve as **quick regression checks** when the file is recompiled or refactored.

Informally, they include statements like:

[
$\mathtt{covers_with}, 2, 3 \to \mathsf{False}$
$\quad\text{and}\quad$
$\forall n>2,; \mathtt{covers_with}, 2, n \to \mathsf{False}.$
]

These are not exported as main theorems but act as **unit tests**:

* If a later change accidentally weakens a key lemma, these goals may fail.
* They provide a compact way to check that the *intended* interaction of growth lemmas, parity, and maximum coverage still holds.

---

## Limitations and status

> 🔒 **Conditional development, not a full derivation of FLT from ZFC**

* The module **assumes** that any putative counterexample to FLT with $(n>2)$ satisfies a coverage identity
  [
  $o^n = 2\cdot\mathrm{INR}(n)$
  ]
  for a fixed $(o>1)$ .
* Coq then shows that **if** such a global normalization parameter exists and the maximum-coverage principle holds, **then** no counterexample with $(n>2)$ can exist.

In particular:

* There is **no Coq proof inside this repository** that derives the coverage identity from the raw FLT equation $(x^n + y^n = z^n).$
* Parity and parameterization lemmas are primarily used as **consistency checks** and **bridges** between `R`, `Z`, and `nat`, not as a standalone proof of FLT.

Think of this development as:

* A **machine-checked skeleton** of the global normalization strategy;
* A precise formalization of what follows **once** the coverage assumption is granted.

---

## Citation and license

* **License:** BSD-3-Clause (see `LICENSE` in the repository).
* **Citation:** Via `CITATION.cff` and the Zenodo record linked by the badge in `README.md`.

When citing, you can use the Zenodo DOI exposed in the badge, or import the `CITATION.cff` entry into your reference manager.

---

## FAQ

**Q1. Is this a complete Coq proof of Fermat’s Last Theorem?**
**A.** No. It is a **conditional** development. It shows that a certain coverage identity (and maximum-coverage principle) is *sufficient* to rule out counterexamples with $(n>2)$ , but it does **not** derive that identity from first principles.

---

**Q2. Which Coq versions are supported?**
**A.** The repository targets **Coq 8.18.0** in CI and should work with **Coq ≥ 8.18**. Earlier versions are not tested.

---

**Q3. Can I reuse the lemmas in other projects?**
**A.** Yes. Import `GlobalNormalization` and use the public predicates and lemmas listed above. The internal `#[local]` lemmas are not guaranteed to remain stable but can serve as examples of mixed `R`/`Z`/`nat` reasoning.

---

**Q4. Where should I start reading the code?**
**A.** A suggested reading order:

1. The definition of `covers_with` and initial lemmas around it;
2. The bridge lemma `two_real_normalizations_imply_nat_power_eq`;
3. The growth lemmas (`pow2_gt_linear`, `pow_eq_linear_positive`, etc.);
4. The maximum-coverage theorem `maximum_coverage_as_theorem`;
5. The FLT corollaries at the end of the file.

---
