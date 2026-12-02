# CMP453 — Smart Classroom Twin (Ecore metamodel + Xtext DSL + Java digital twin)

You are helping **Sezai** (4th-year AI Engineering, Hacettepe) build the CMP453 *Software Development* course project. He knows the basics of MDSD but not Eclipse modeling tools in depth: explain GUI steps precisely and briefly. He prefers short, direct answers.

Team — **Group 19**: Berkay Yıldız (2230356177) · Rıza Çakır (2220356059) · Sezai Emre Konuk (2220765026). Use `group19` in file names (e.g. `cmp453-group19-submission1.zip`) and put all three names + numbers on every cover page.

## Read first (source of truth)
1. `docs/requirements/project-requirements.md` — deliverables + grading (S1 = 25 pts, S2 = 40 pts)
2. `docs/requirements/domain-analysis-spec.md` — concepts, relationships, **DC-01..DC-15**, **OR-01..OR-06**, **R-01..R-03**, ENG-101 scenario
3. `docs/requirements/course-notes.md` — dates, TA guides (Eclipse install, OCLinEcore, dynamic instances, Xtext from Ecore, troubleshooting)
4. `docs/design/metamodel.md`, `dsl-syntax.md`, `simulation-semantics.md`, `decision-log.md` — our design
5. `PLAN.md` — current milestone + checklist (keep it updated)

Priority on conflict: Project Requirements PDF > Domain Analysis Spec > TA guides > our design docs. The original PDF `1._Smart_Classroom_Twin-Project_Requirements.pdf` is in this folder.

## Deadlines
- **Submission 1** (metamodel, OCL, descriptions, traceability, valid/invalid examples): **Sun 13 Dec 2026, 23:59**, via Submit System
- **Demo**: 23, 26 or 30 Dec (schedule TBA). Be feature-complete by **22 Dec**. The instructor may ask us to run an unseen scenario.
- **Submission 2** (DSL + digital twin + docs + README): **Sun 3 Jan 2027, 23:59**

## Repository layout (target)
```
CMP453/                              ← git repo root, Claude Code project root
├── CLAUDE.md  PLAN.md  PROMPTS.md  README.md (S2 run instructions)
├── docs/requirements/  docs/design/  docs/submission1/  docs/submission2/
├── scenarios/                       ← canonical .sct DSL files + .json inputs (also an Eclipse project in the runtime workspace)
│   ├── eng101.sct  eng101-scenario.json  lab204.sct  lab204-scenario.json
│   └── invalid/  (one .sct per violated DC)
└── eclipse-workspace/               ← Eclipse workspace (.metadata ignored)
    ├── cmp453.smartclassroom/       Ecore Modeling Project: model/smartclassroom.ecore (+ .aird, .genmodel), examples/*.xmi
    ├── cmp453.smartclassroom.edit/ .editor/          (generated in S2)
    ├── cmp453.smartclassroom.dsl/ .dsl.ide/ .dsl.ui/  (Xtext, S2)
    └── cmp453.smartclassroom.sim/   plain Maven Java 21 simulator (headless; JUnit 5; Jackson; EMF from Maven Central)
```
Fixed names, never change them: project `cmp453.smartclassroom`; EPackage `smartclassroom`; nsPrefix `smartclassroom`; **nsURI `http://www.hacettepe.edu.tr/cmp453/smartclassroom`**; Xtext language `cmp453.smartclassroom.dsl.ClassroomDsl`, extension `sct`.

## Division of labour: you cannot click in Eclipse
- **AGENT (you):** write and edit text files: `.ecore` (XMI, including OCL EAnnotations), example `.xmi` instances, `.xtext`, Xtend/Java (validator, scoping, qualified-name provider, generator), the simulator (Maven), JSON, Markdown docs. Run the simulator and its tests headless.
- **YOU (Sezai), in Eclipse:** project wizards, opening the `.ecore` in Ecore Tools / OCLinEcore editor, **Validate**, diagram layout and image export, GenModel code generation, *Generate Xtext Artifacts*/MWE2, launching the runtime Eclipse, archive export.
- When a step needs the GUI: stop, give a short numbered checklist with exact menu paths (from `course-notes.md`), and wait for him to paste the result or errors.
- After you edit a file Eclipse has open: tell him to **Refresh (F5)** the project, and to close/reopen open editors.
- Ecore Tools diagram (`.aird`) does not auto-show classes added in the XMI. Tell him: in the diagram, use *Add existing elements* / *Arrange All*.

## Technical rules
- **Metamodel ≠ runtime.** No current occupancy/temperature in the `.ecore`. `Equipment.state` and `HVAC.mode` are initial values only.
- OCL invariants live in the `.ecore` (OCLinEcore EAnnotations; format in `docs/design/metamodel.md`). Name them `DCxx_ShortName`. Every DC must be listed as **OCL**, **structure**, or **runtime** in the constraint spec.
- Every metamodel element, relationship and constraint must appear in the traceability table (`docs/submission1/04-traceability.md`). Keep the docs in sync with the `.ecore` after every change.
- Xtext: generate the grammar from the existing Ecore; **do not** let Xtext infer its own metamodel. Use a custom `IQualifiedNameProvider` (references by `id`/`code`) and a scope provider (equipment scoped to the rule's classroom). Validator messages start with the DC id (`"DC-09: ..."`).
- Simulator: Java 21, Maven, no Eclipse plug-in dependencies. Load the model with dynamic EMF (`.ecore` + `.xmi`), load the scenario with Jackson, and run the tick loop defined in `docs/design/simulation-semantics.md`. Edge-triggered rules; temporal conditions on simulation time; DC-11 checked at runtime.
- **Never hard-code ENG-101** (ids, capacity, times) in grammar, validator or simulator. Spec §10 forbids it, and the instructor may run a different scenario.
- Tests first for the simulator: the ENG-101 golden trace (`simulation-semantics.md`) is a JUnit test that must pass before anything else counts as done.
- Every file submitted must build in a clean workspace. Do not leave absolute paths (like `/Users/...`) in code or launch configs; use relative paths or `${workspace_loc}`.

## Commands (once the simulator module exists)
```bash
# tests
mvn -q -f eclipse-workspace/cmp453.smartclassroom.sim/pom.xml test
# run ENG-101 headless (model = S1 example XMI until the Xtext generator exists)
mvn -q -f eclipse-workspace/cmp453.smartclassroom.sim/pom.xml exec:java -Dexec.args="--ecore eclipse-workspace/cmp453.smartclassroom/model/smartclassroom.ecore --model eclipse-workspace/cmp453.smartclassroom/examples/eng101-valid.xmi --simulation ENG101_Monday --scenario scenarios/eng101-scenario.json --out out/"
```
Prerequisites on Sezai's Mac: Eclipse IDE for Java and DSL Developers **2026-09** + plug-ins (course-notes.md); for headless runs `brew install openjdk@21 maven` and `git`. Check with `java -version && mvn -v` before relying on them.

## Working style
- Do one PLAN.md task at a time. At the end, tick its checkbox, note anything Sezai must do in Eclipse, and propose the next task.
- If a requirement is ambiguous, pick the reading most consistent with the spec, write it in `decision-log.md`, and tell Sezai in one line. Do not stall.
- Submission documents are graded: concise, precise, tables over prose, every claim traceable to a spec ID (DC-xx, OR-xx, R-xx, §x.y).

## Requirements alignment check (mandatory, before writing anything)
Before you create or change any deliverable (`.ecore`, OCL, `.xmi`, grammar, validator, simulator, submission docs):
1. Re-read the relevant parts of the **original** sources: `1._Smart_Classroom_Twin-Project_Requirements.pdf` and the Domain Spec (`docs/requirements/domain-analysis-spec.md`; the Domain Spec PDF wins if available). Do not rely on our design docs alone.
2. List which spec IDs the change serves (§x.y, DC-xx, OR-xx, R-xx, PDF deliverable/grading item).
3. Check what is already done for drift: does the existing work still match the spec? Fix the gaps first and log them in `decision-log.md`.
4. Say in one line what you checked and what you found before writing.

## Commit discipline (mandatory)
Work is committed systematically. Never end a turn with finished but uncommitted work.
- One commit per logical unit (one PLAN.md task, one fix, or one doc update), made as soon as that unit is done and verified (validator or tests pass). Don't batch unrelated changes; don't let several tasks pile up.
- Message: `S1: <what>` / `S2: <what>` (or `docs:` / `chore:` for repo housekeeping), imperative and specific, e.g. `S1: add DC01–DC15 OCL invariants`.
- Before committing: run `git status`, check that only intended files are staged, and that the `.ecore` still loads and validates and the tests still pass.
- Never commit `eclipse-workspace/.metadata`, `bin/`, `target/`, `out/`, or secrets.
- Commit code and its docs together (`.ecore` change + `metamodel.md`/`decision-log.md`/traceability in the same commit), so every commit is consistent.
- Push only when Sezai asks.
- **Commit before you report.** A task counts as done only after it is verified, ticked in PLAN.md, and committed.
