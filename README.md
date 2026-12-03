# RSA from Scratch in C++17

RSA built from the ground up for Discrete Structures (Fall 2026). Every function is written by hand using only `+ - * / %` on integers. There are no big-integer libraries, no `__int128`, and no `pow`. The project also breaks a small toy key by trial division.

## Features

- **`mul_mod`**: computes (a·b) mod m by repeated doubling, so it never overflows for m < 2^63
- **`mod_exp`**: fast modular exponentiation using `mul_mod` for every product
- **`gcd`, `extended_gcd`, `mod_inverse`**: the Euclidean algorithm and Bézout coefficients, with the inverse brought into the range 0 … m−1
- **`is_prime`**: trial division with the loop condition `d <= n / d`
- **`generate_keys`**: validates p, q and e, then computes n and d
- **`encrypt` / `decrypt`**: block RSA with range checks
- **`encrypt_text` / `decrypt_text`**: letters become A = 00 … Z = 25, are packed into blocks, padded with `X`, and written as zero-padded numbers
- **`break_key.cpp`**: factors a small n and recovers the private key and the message

## Files

| File | Purpose |
|---|---|
| `rsa.h`, `rsa.cpp` | Declarations and implementations of B0–B8 |
| `test_rsa.cpp` | Asserts for every function (prints `All tests passed`) |
| `demo.cpp` | Interactive demo: keys, encrypt, decrypt |
| `break_key.cpp` | Breaks the toy key |
| `index.html` (optional) | Browser UI, a JavaScript port of the same code |

## Build and run

Tests:
```
g++ -std=c++17 -O2 rsa.cpp test_rsa.cpp -o test_rsa
./test_rsa
```
Output: `All tests passed`

Demo:
```
g++ -std=c++17 -O2 rsa.cpp demo.cpp -o demo
./demo
```

Break the toy key:
```
g++ -std=c++17 -O2 rsa.cpp break_key.cpp -o break_key
./break_key
```

## Demo output

```
Enter p q e: 43 59 13
Public key: n = 2537, e = 13
Private key: d = 937
Block size: 2 letters
Message: Stop!
Cleaned: STOP
Plaintext blocks: 1819 1415
Ciphertext: 2081 2182
Decrypted: STOP
```

The demo re-asks if p, q and e are not three positive integers, if p or q is not prime, if p = q, or if e is not coprime to (p−1)(q−1).

## Breaking a toy key

Public key and ciphertext:

```
n = 1000036000099
e = 65537
ciphertext = 0614157364221 0502078796304 0031583460315
```

Output of `./break_key`:

```
p = 1000003
q = 1000033
d = 983264276609
Message: NUMBERTHEORYISFUNX
```

The final `X` is padding. The attack works only because n is small: trial division needs about 10^6 steps here, but about 10^308 steps for a real 2048-bit key.

## How it works

1. Choose primes p and q, and set n = p·q and φ = (p−1)(q−1).
2. Choose e with 1 < e < φ and gcd(e, φ) = 1. It must be coprime to φ so that an inverse exists, which is why e = 2 can never work.
3. Compute d, the inverse of e modulo φ, with the extended Euclidean algorithm.
4. Encrypt with C = M^e mod n and decrypt with M = C^d mod n. Since ed ≡ 1 (mod φ), Fermat's little theorem and the CRT give back M.
5. Anyone who knows n and φ gets p + q = n − φ + 1 and can solve x² − (p+q)x + n = 0 for p and q. This is why p and q must stay secret.

## Browser UI

`index.html` runs a JavaScript port of the C++ code (B0–B8) in the browser: forge keys, encrypt and decrypt messages, and crack a vault by trial division. It was built with AI help (Claude) and is for the UI only. All the cryptography logic in the C++ files is written by us.

## Sources

- Kenneth H. Rosen, *Discrete Mathematics and Its Applications*, §4.1–4.4 and §4.6
- Course lecture slides on number theory
- (Add any other source you used here.)

## Authors

- Amna Khalid ([@Amnakhalid-hub](https://github.com/Amnakhalid-hub))
- Maha Khan
