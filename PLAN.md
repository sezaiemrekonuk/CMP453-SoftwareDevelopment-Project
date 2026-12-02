# CMP453 plan — Smart Classroom Twin

**[AGENT]** = Claude Code · tick boxes as you go.

YOU means; a project member. Either Sezai, Berkay, or Cakir.

## Milestone 1 — Tooling (2–3 Dec)
- [x] **[YOU]** Install **Eclipse IDE for Java and DSL Developers 2026-09** + Sirius + Ecore Tools + *OCL Examples and Editors SDK* (exact steps in `docs/requirements/course-notes.md` → Installation). Verify File → New → Other shows Ecore Modeling Project, Sirius, Xtext.
- [x] **[YOU]** `brew install openjdk@21 maven git` (for the headless simulator), and install Claude Code if you haven't.
- [x] **[AGENT]** `git init`, `.gitignore`, first commit. Check `java -version`, `mvn -v`.
- [x] **[YOU]** Start Eclipse with workspace `<this folder>/eclipse-workspace`. File → New → Ecore Modeling Project: name `cmp453.smartclassroom`, package `smartclassroom`, nsPrefix `smartclassroom`, nsURI `http://www.hacettepe.edu.tr/cmp453/smartclassroom`. Close the diagram.

## Milestone 2 — Metamodel + OCL (3–7 Dec) → Submission 1 core
- [ ] **[YOU + AGENT]** Review `docs/design/metamodel.md` together. Agree or change it, and log changes in `decision-log.md`.
- [ ] **[AGENT]** Write `eclipse-workspace/cmp453.smartclassroom/model/smartclassroom.ecore` (classes, enums, refs, multiplicities, eOpposites, defaults).
- [ ] **[YOU]** Refresh → right-click `.ecore` → Validate → paste errors to the agent until clean. Open the diagram → add all elements → Arrange All → make it readable.
- [ ] **[AGENT]** Add OCL invariants DC01…DC15 (+ extra well-formedness rules) as OCLinEcore annotations.
- [ ] **[YOU]** Open With → OCLinEcore Editor (answer Yes to OCL project) → no red markers; Problems view clean.

## Milestone 3 — Example models (7–9 Dec)
- [ ] **[AGENT]** `examples/eng101-valid.xmi` — the full ENG-101 configuration (3 equipment, 3 sensors, CENG301 schedule, R-01..R-03, simulation 09:00/120 min/5 min).
- [ ] **[AGENT]** `examples/invalid-all-dcs.xmi`, violating as many DCs as possible (each element named after the DC it breaks); optionally one small invalid file per DC.
- [ ] **[YOU]** Open each with the Sample Reflective Ecore Model Editor → Validate. Screenshot the "Validation completed successfully" dialog and the error list for the invalid model. Save the screenshots in `docs/submission1/img/`.
- [ ] **[AGENT]** Check every DC that is enforced by OCL produced an error in the invalid model; fix the model or the OCL if not.

## Milestone 4 — Submission 1 documents (9–12 Dec)
In `docs/submission1/`:
- [ ] `01-metamodel-description.md` — every class/enum: responsibility, attributes (type, default)
- [ ] `02-relationship-specification.md` — every reference: containment?, multiplicity, eOpposite, **design decision + reason** (incl. conditions, actions, temporal conditions, runtime vs design time)
- [ ] `03-constraint-specification.md` — DC-01..15 + extras: kind (OCL / structure / runtime), OCL text, context, example violation
- [ ] `04-traceability.md` — Spec concept / relationship / DC / OR / R → metamodel element / reference / invariant (every spec item has a row; every metamodel element appears at least once)
- [ ] `05-example-models.md` — what the valid/invalid models contain + validation screenshots
- [ ] **[YOU]** Export the diagram image (right-click diagram → Export representations as images) → `docs/submission1/img/metamodel.png`
- [ ] **[AGENT]** Assemble `Submission1.pdf` from the five docs + images (pandoc, or a docx/pdf skill), cover page with group number and members.
- [ ] **[YOU]** File → Export → Archive File → `cmp453-group19-submission1.zip`. Test the import in an empty workspace.
- [ ] **[YOU] Submit by Sun 13 Dec 23:59** (Submit System). Aim for 12 Dec.

## Milestone 5 — Simulator, headless (can start 8 Dec, parallel to M4)
- [ ] **[AGENT]** Create the Maven module `eclipse-workspace/cmp453.smartclassroom.sim` (Java 21, JUnit 5, Jackson, EMF ecore/xmi/common).
- [ ] **[AGENT]** Write the ENG-101 golden-trace JUnit test from `simulation-semantics.md` first. It should fail.
- [ ] **[AGENT]** ModelLoader (dynamic EMF) → runtime records; ScenarioLoader (JSON); Engine (tick loop, edge-triggered rules, temporal conditions, DC-11); EventLog (console + `out/event-log.json`). Make the test pass.
- [ ] **[AGENT]** Extra tests: re-trigger, DC-11 rejection, temporal reset, AND, mixed sensor intervals; static pre-run validation of all static DCs.
- [ ] **[AGENT]** `scenarios/eng101-scenario.json` + `lab204` example (different room) to prove reusability.

## Milestone 6 — Xtext DSL (14–19 Dec)
- [ ] **[YOU]** Open the `.genmodel` (create it if missing) → Generate Model / Edit / Editor Code.
- [ ] **[YOU]** Ctrl+N → *Xtext Project From Existing Ecore Models* → `.genmodel`, entry rule `ClassroomModel`, project `cmp453.smartclassroom.dsl`, language `cmp453.smartclassroom.dsl.ClassroomDsl`, extension `sct`.
- [ ] **[AGENT]** Write the grammar per `docs/design/dsl-syntax.md`; qualified-name provider; scope provider.
- [ ] **[YOU]** Generate Xtext Artifacts → "Workflow - Done" → Run As → Eclipse Application from the `.dsl.ui` project. In the runtime: New Java Project `scenarios`, untick *Use default location*, point it at `<this folder>/scenarios`, no module-info. Open `eng101.sct` → no errors.
- [ ] **[AGENT]** Validator `@Check`s for all static DCs (messages "DC-xx: …") + warnings; `scenarios/invalid/*.sct`, one per DC.
- [ ] **[AGENT]** Generator (`doGenerate`): on save, write `src-gen/<model>.xmi` (metamodel instance) and optionally a `RunSimulation.java` launcher. Simulator runs on the generated XMI.
- [ ] **[YOU]** End-to-end in runtime Eclipse: edit `eng101.sct` → save → run the simulator → R-01/R-02/R-03 evidence appears.

## Milestone 7 — Demo-ready (19–22 Dec)
- [ ] **[AGENT]** `README.md` (prerequisites, import projects, generate, run ENG-101, run your own scenario, JSON schema, troubleshooting).
- [ ] **[AGENT]** `docs/submission2/technical-documentation.md`: architecture diagram, grammar, validation (static vs runtime DCs), execution semantics, tests, metamodel changes since S1.
- [ ] **[AGENT]** Optional `out/report.html` dashboard (timeline + equipment states). Nice to show, not required.
- [ ] **[AGENT]** Slides outline (~10 slides) following the demo checklist in project-requirements.md §7.
- [ ] **[YOU]** Dry run: the agent writes a *surprise* scenario (new room, new rules) → you run it cold in under 5 minutes.
- [ ] Demo on 23/26/30 Dec (check the Presentation Schedule sheet).

## Milestone 8 — Submission 2 (by 3 Jan, aim for 31 Dec)
- [ ] Fix demo feedback; document metamodel changes since S1 in `decision-log.md` + technical doc.
- [ ] **[YOU]** Export all projects as an archive; test the import in a clean workspace; README steps work from scratch.
- [ ] **[YOU] Submit by Sun 3 Jan 23:59.**
