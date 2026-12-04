# Exact Distributional Envelopes, Continuum Quadratic Moment Duality, Scarf Curvature Bounds, and a 37-Site U.S. Census of Wind-Turbine Ranking Reversals (v2)

[![CI](https://github.com/lluiseriksson/wind-turbine-reversal-bounds-v2/actions/workflows/ci.yml/badge.svg)](https://github.com/lluiseriksson/wind-turbine-reversal-bounds-v2/actions/workflows/ci.yml)

Official verification repository for **`ARR-2026-76FTWW50T38K2RSY` v2** (Lluis Eriksson, Independent Researcher, Östersund, Sweden).

Live paper record: https://airr.science/papers/ARR-2026-76FTWW50T38K2RSY/

## Contents

- `lean/WindTurbineReversalV2.lean` — 23 standalone Mathlib-free Lean 4.36.0 theorems (`-DwarningAsError=true`, `0 sorry`, `0 native_decide`, `0` custom axioms).
- `lean/AuditAxioms.lean` — Exhaustive `#print axioms` audit for every public theorem.
- `scripts/verify_wind_v2.py` — Pure stdlib AST-audited zero-float exact-$\mathbb{Q}$ verifier (`ZERO_FLOAT_AST_CLEAN`, 37 official NREL SAM U.S. 80 m wind sites = 324,120 hourly speeds, 15,788 equal-rating turbine pairs, continuum Borel-measure quadratic duals & 3-point primal witnesses, knot-aligned zero-error verification, $K$-bin phase transitions, and `24/24` live red-team rejections).
- `scripts/generate_certificates.py` — Offline primal-dual solver projecting exact rational quadratic moment certificates (`data/quadratic_moment_certificates.json`).
- `scripts/generate_figures.py` — Generates publication figures (`fig1_differential_curve_and_moment_duality.pdf`, `fig2_us37_census_and_kbin_transition.pdf`).
- `tests/test_wind_v2.py` — Automated pytest suite (`4/4` tests).
- `data/` — Pinned NREL SAM turbine library, ND & MN `.srw` files, complete 37-site 80 m archive (`sam_us_sites_80m.json`), and exact-$\mathbb{Q}$ quadratic moment certificates.

## Quick Verification

```bash
cd lean
lean -DwarningAsError=true -o WindTurbineReversalV2.olean WindTurbineReversalV2.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
cd ..

python scripts/verify_wind_v2.py --strict --no-write
pytest -v tests/test_wind_v2.py
```

## Licensing & Governance

- Manuscript (`paper/`): **CC-BY-4.0**
- Metadata & derived JSON archives/certificates (`data/*.json`, `results/`): **CC0-1.0**
- Lean 4 & Python verification code (`lean/`, `scripts/`, `tests/`): **MIT License**
- Raw upstream NREL SAM files retain their original open-source terms.
- Governance: `AIRR-FOUNDER-1.0`
