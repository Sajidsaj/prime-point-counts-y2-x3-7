# Prime point counts of y² = x³ + 7 over GF(p)
[![DOI](https://zenodo.org/badge/github/1475820313.svg)](https://doi.org/10.5281/zenodo.24633896)

Data, proofs and verification code for an integer sequence about the elliptic curve

$$E:\; y^2 = x^3 + 7 .$$

For every prime p ≠ 7 for which the number of points of E over GF(p) (point at infinity included) is itself prime,
let a(n) be that number of points; p runs through the primes of OEIS [A399358](https://oeis.org/A399358) in increasing order.

```
7, 31, 61, 79, 67, 79, 127, 139, 199, 313, 397, 397, 547, 613, 691, 829, 967, 907, ...
```

The sequence has been submitted to the [OEIS](https://oeis.org); it can be found by
[searching for its first terms](https://oeis.org/search?q=7%2C31%2C61%2C79%2C67%2C79%2C127%2C139%2C199%2C313).
This repository is the permanent, versioned home of the supporting material.

## Highlights

* Every term is a prime ≡ 1 (mod 6), and a(n) = p + 1 − t with t² + 3u² = 4p.
* Each value occurs at most twice (first repeats: 79, 397, 4597).
* a(n) = p exactly for the *anomalous primes* 61, 127, 397, 547, 4447, 6211, …
* *Amicable pairs* (Silverman–Stange): (67, 79), (907, 967), (1249, 1303), …
  The amicable condition reduces to a finite table modulo 84 (proved, see `docs/PROOFS.md`).
* Below 2·10⁶: 5670 terms, 32 anomalous primes, 738 amicable pairs.
* The secp256k1 prime p = 2²⁵⁶ − 2³² − 977 is in the underlying list of primes (`code/check_secp256k1.py`).

## Repository layout

| Path | Content |
|---|---|
| `data/b-file.txt` | b-file: `n  a(n)` for n = 1..5670 |
| `data/sequence.csv` | `n,p,a_n` for n = 1..5670, with p the n-th prime of A399358 |
| `data/SHA256SUMS` | Checksums of the data files |
| `docs/PROOFS.md` | Proofs of all structural claims, including the mod-84 amicable criterion |
| `docs/SEQUENCE_ENTRY.txt` | Snapshot of the text submitted to the OEIS |
| `RESULTS.md` | One-page summary: what is proved, what is only computed |
| `code/verify.py` | Recomputes the data and checks every numerical claim of the entry |
| `code/verify_amicable_criterion.py` | Finite table check used in the proof of the amicable criterion |
| `code/check_secp256k1.py` | Certificate for the secp256k1 prime |
| `code/a_n.py`, `code/a_n.gp` | Short Python and PARI/GP programs for the first 47 terms |
| `CITATION.cff` | Citation metadata (used by GitHub and Zenodo) |
| `CHANGELOG.md` | Version history |

## Reproduce

Python ≥ 3.8 and `sympy` are enough (PARI/GP is optional).

```bash
pip install -r requirements.txt
python3 code/a_n.py                          # first 47 terms
gp -q code/a_n.gp                            # same with PARI/GP (optional)
python3 code/verify.py 300000                # quick check, about a minute
python3 code/verify.py                       # full check up to 2·10^6 incl. data files, several minutes
python3 code/verify_amicable_criterion.py    # amicable criterion table, about a minute
python3 code/check_secp256k1.py
sha256sum -c data/SHA256SUMS                 # run inside data/
```

The same checks run automatically on every push (GitHub Actions, `.github/workflows/ci.yml`).

## What is proved and what is computed

See `RESULTS.md`. In short: the structural claims and the mod-84 amicable criterion are proved
(the latter from cubic and quadratic reciprocity plus a finite table); counts below 2·10⁶ are computed.
Nothing is claimed about the infinitude or density of A399358.

## How to cite

Please cite the archived release via its DOI (see the badge or the "Cite this repository" button on GitHub,
which reads `CITATION.cff`).

<!-- After the first Zenodo release, put the DOI badge here:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX) -->

## References

* K. Ireland, M. Rosen, *A Classical Introduction to Modern Number Theory*, 2nd ed., GTM 84, Springer, 1990, Ch. 18, §3.
* J. H. Silverman, K. E. Stange, *Amicable pairs and aliquot cycles for elliptic curves*, Exp. Math. 20 (2011), 329–357, [arXiv:0912.1831](https://arxiv.org/abs/0912.1831).

## License

* Code: MIT (see `LICENSE`).
* Data and text (`data/`, `docs/`, `RESULTS.md`): Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0),
  the same terms as the OEIS, <https://creativecommons.org/licenses/by-sa/4.0/>.
