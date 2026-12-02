# Decision log

Record every design decision and every metamodel change after Submission 1 (the requirements say changes after S1 must be documented and justified). Format: date — decision — reason — files touched.

- 2026-12-02 — Use **Xtext** (textual DSL), not Sirius — a textual grammar and validator can be written and reviewed as plain files, which suits AI-assisted work; the TA said either is fine for Submission 2 — docs/design/dsl-syntax.md
- 2026-12-02 — Package `smartclassroom`, nsURI `http://www.hacettepe.edu.tr/cmp453/smartclassroom` with no group number, so it never has to change — docs/design/metamodel.md
- 2026-12-02 — Runtime state (occupancy, temperature, illuminance, current equipment state) lives in the simulator, not in the metamodel. `Equipment.state` / `HVAC.mode` are initial values only — TA design tip — metamodel.md, simulation-semantics.md
- 2026-12-02 — Simulator is a plain Maven Java module that loads `.ecore` + `.xmi` with dynamic EMF — it runs and tests headless, and the TA confirmed an interpreter may run model instances directly — simulation-semantics.md
- 2026-12-02 — Initial state and sensor timeline come from a JSON input file (spec §9 + JSON is a required technology) — simulation-semantics.md
