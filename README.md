# Erdős Lean 4 Proofs

**Author:** Chucheng Xiang (`xcc2020@mail.ustc.edu.cn`, ORCID: [`0009-0000-3310-5528`](https://orcid.org/0009-0000-3310-5528))  
**Zenodo DOI:** [`10.5281/zenodo.25005460`](https://doi.org/10.5281/zenodo.25005460) (Concept DOI: [`10.5281/zenodo.25005459`](https://doi.org/10.5281/zenodo.25005459), [Record `25005460`](https://zenodo.org/records/25005460))  
**Release:** [`v1.0.0`](https://github.com/xccElephant/erdos-lean-proofs/releases/tag/v1.0.0)

Standalone, machine-checked Lean 4 + Mathlib formalizations of five Erdős problem variants from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures), verified and registered on the [Palomar Mathematical Formalization Registry](https://palomar-registry.org/).

Each top-level directory is a self-contained Lake project preserving the exact `.lean` source files, `comparator.json`, `formalization.yaml`, `lakefile.toml`, `lake-manifest.json`, and `lean-toolchain` verified by Palomar (`trust: high`, checked with Lean's kernel, `nanoda`, and `con-ron`, using only `[propext, Classical.choice, Quot.sound]`).

## Formalized Variants

| Directory | Problem | Formalized Theorem(s) | Lean Toolchain | Palomar Attestation | `formal-conjectures` PR |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`erdos162/`](erdos162/) | [Erdős #162](https://www.erdosproblems.com/162) | `Erdos162.erdos_162.variants.bounds` | `leanprover/lean4:v4.35.0` | [PALOMAR-2026-11-28-000062](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000062) | [#8601](https://github.com/google-deepmind/formal-conjectures/pull/8601) |
| [`erdos831/`](erdos831/) | [Erdős #831](https://www.erdosproblems.com/831) | `Erdos831.erdos_831.variants.szekeres` | `leanprover/lean4:v4.35.0-rc2` | [PALOMAR-2026-11-28-000079](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000079) | [#8672](https://github.com/google-deepmind/formal-conjectures/pull/8672) |
| [`erdos891/`](erdos891/) | [Erdős #891](https://www.erdosproblems.com/891) | `Erdos891.erdos_891.variants.weisenberg` | `leanprover/lean4:v4.35.0-rc2` | [PALOMAR-2026-11-28-000061](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000061) | [#8600](https://github.com/google-deepmind/formal-conjectures/pull/8600) |
| [`erdos1085/`](erdos1085/) | [Erdős #1085](https://www.erdosproblems.com/1085) | `Erdos1085.erdos_1085.variants.upper_d4_erdos` | `leanprover/lean4:v4.35.0-rc2` | [PALOMAR-2026-11-28-000059](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000059) | [#8599](https://github.com/google-deepmind/formal-conjectures/pull/8599) |
| [`erdos1087/`](erdos1087/) | [Erdős #1087](https://www.erdosproblems.com/1087) | `Erdos1087.erdos_1087.variants.lower`, `Erdos1087.erdos_1087.variants.upper` | `leanprover/lean4:v4.35.0` | [PALOMAR-2026-11-28-000064](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000064) | [#8602](https://github.com/google-deepmind/formal-conjectures/pull/8602) |

## Local Verification

Each subdirectory can be built independently using Lake:

```bash
cd erdos831   # or erdos162, erdos891, erdos1085, erdos1087
lake exe cache get
lake --wfail build
```

All challenge modules depend strictly on Mathlib and reproduce the upstream definitions and theorem signatures from `google-deepmind/formal-conjectures` verbatim.

## License

Licensed under the Apache License, Version 2.0. See [`LICENSE`](LICENSE) for details.
