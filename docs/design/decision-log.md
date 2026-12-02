# Decision log

Record every design decision and every metamodel change after Submission 1 (the requirements say changes after S1 must be documented and justified). Format: date — decision — reason — files touched.

- 2026-12-02 — Use **Xtext** (textual DSL), not Sirius — a textual grammar and validator can be written and reviewed as plain files, which suits AI-assisted work; the TA said either is fine for Submission 2 — docs/design/dsl-syntax.md
- 2026-12-02 — Package `smartclassroom`, nsURI `http://www.hacettepe.edu.tr/cmp453/smartclassroom` with no group number, so it never has to change — docs/design/metamodel.md
- 2026-12-02 — Runtime state (occupancy, temperature, illuminance, current equipment state) lives in the simulator, not in the metamodel. `Equipment.state` / `HVAC.mode` are initial values only — TA design tip — metamodel.md, simulation-semantics.md
- 2026-12-02 — Simulator is a plain Maven Java module that loads `.ecore` + `.xmi` with dynamic EMF — it runs and tests headless, and the TA confirmed an interpreter may run model instances directly — simulation-semantics.md
- 2026-12-02 — Initial state and sensor timeline come from a JSON input file (spec §9 + JSON is a required technology) — simulation-semantics.md
- 2026-12-02 — metamodel.md approved. `iD=true` only on `Classroom.id`; `Equipment.id`/`Sensor.id` are not EMF ids, because DC-03/DC-04 require uniqueness within a classroom only (two rooms may both have `L1`) — metamodel.md, smartclassroom.ecore
- 2026-12-02 — Extra invariant `Simulation.SingleDay` (start + duration ≤ 24:00): a simulation has one `day`, so it must not cross midnight — metamodel.md
- 2026-12-02 — Rule names unique **per classroom** (§3.8 "unique name" does not give a scope; rules live in their classroom and are logged with it) — metamodel.md
- 2026-12-02 — DC-09 kept literal ("two different courses"); the same course overlapping itself gets only an Xtext warning in S2 — metamodel.md
- 2026-12-02 — Repo moved to `~/dev/CMP453` (TA guide: no spaces, not on Desktop/iCloud); Eclipse workspace folder is `eclipse-workspace/` — CLAUDE.md, PLAN.md, .gitignore
- 2026-12-02 — Requirements audit (Project Requirements PDF + Domain Spec §3–§11 vs `.ecore`): all concepts, relationships 1–9, DC placement and R-01..R-03 covered. Gap fixed: identifier/name strings were optional; now `lowerBound=1` (DC-01 "must have a unique identifier", §3.1–3.4, §3.8). Numeric/enum attributes stay optional (EMF treats default values as unset) — smartclassroom.ecore, metamodel.md
