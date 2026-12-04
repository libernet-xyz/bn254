# BN254 Scalar Field

[![CI](https://img.shields.io/github/actions/workflow/status/libernet-xyz/bn254/ci.yml?label=CI)](https://github.com/libernet-xyz/bn254/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/starkom-bn254)](https://crates.io/crates/starkom-bn254)
[![license](https://img.shields.io/crates/l/starkom-bn254)](https://github.com/libernet-xyz/bn254/blob/main/LICENSE)

## Overview

This crate contains Starkom's implementation of the scalar field of the BN254 elliptic curve.

It's provided mostly for compatibility with existing protocols based on that curve.

The order of the field is the prime
`p = 0x30644e72e131a029b85045b68181585d2833e84879b9709143e1f593f0000001`.

## Factors of `p-1`

`p-1`, the greatest integer that fits in a BN254 scalar, is factorized as follows:

$$
2^{28} \cdot 3^2 \cdot 13 \cdot 29 \cdot 983 \cdot 11003 \cdot 237073 \cdot 405928799 \cdot
1670836401704629 \cdot 13818364434197438864469338081
$$

The 2-adicity of 28 supports FFTs and binary FRI over evaluation domains of up to $2^{28}$ elements.
The 3-adicity is only 2, so this field doesn't implement `ThreeAdicField`.

## S-box

The factorization of `p-1` contains 2 and 3 but not 5, so 5 is the smallest exponent that makes
raising to a power a permutation of the field, and $x^5$ is the S-box used by algebraic hashes such
as [Poseidon][poseidon] over this field.

## Implementation

The implementation is based on the interface from the [`starkom-ff`][ff] crate and uses Montgomery
form.

Native targets use four 64-bit limbs (with $R = 2^{256}$). WebAssembly lacks a 64x64->128-bit
multiplication, so on `wasm32` the crate uses nine 29-bit limbs instead (with $R = 2^{261}$).

[ff]: https://crates.io/crates/starkom-ff
[poseidon]: https://www.poseidon-hash.info/
