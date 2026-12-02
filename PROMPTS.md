# Prompts for Claude Code (CMP453)

Start Claude Code in this folder (`cd ".../CMP453" && claude`). It reads `CLAUDE.md` automatically. Paste the prompts in order; each one maps to a PLAN.md milestone. If something breaks in Eclipse, paste the error text or a screenshot and say "fix".

**Any time:**
> Read PLAN.md and the current files. Tell me where we are, what's blocking, and the next 3 tasks (mark which ones need me in Eclipse).

---
**P1 — Setup (M1)**
> Set up the repo: git init, a .gitignore for Eclipse/Maven/macOS (eclipse-workspace/.metadata, bin, target, out, .DS_Store), first commit. Check java -version, mvn -v and git, and tell me what to install if anything is missing. Then give me the Eclipse install checklist from docs/requirements/course-notes.md as a short numbered list, plus the exact Ecore Modeling Project settings from CLAUDE.md.

**P2 — Design review (M2)**
> Walk me through docs/design/metamodel.md in 10 bullet points, as if I'll have to defend it in the demo. Challenge it: does it cover every concept, relationship, DC, OR and R in the domain spec? List gaps or risky choices, propose fixes, and update metamodel.md + decision-log.md with what we agree.

**P3 — Write the .ecore (M2)**
> The Ecore Modeling Project cmp453.smartclassroom exists in eclipse-workspace/. Write model/smartclassroom.ecore exactly per docs/design/metamodel.md: classes, abstract classes, enums, attributes with types/defaults, containment and references with multiplicities, eOpposites for the container references. No OCL yet. Then give me the Eclipse steps to refresh, validate, and add all elements to the diagram.

**P4 — OCL constraints (M2)**
> Add the OCL invariants from docs/design/metamodel.md to smartclassroom.ecore as OCLinEcore annotations (package delegate annotation + per-class constraints/Pivot annotations), named DCxx_ShortName, plus the extra well-formedness rules. Show me the OCLinEcore text view of every constrained class so I can compare it in the OCLinEcore editor. Tell me what to check in Eclipse.

**P5 — Example models (M3)**
> Create examples/eng101-valid.xmi (the full ENG-101 scenario incl. R-01..R-03, the FacilityDesk channel and the ENG101_Monday simulation) and examples/invalid-all-dcs.xmi, which violates every DC that OCL can catch (DC-01,02,03,04,08,09,10,12,13,14,15). Name each offending element after the DC it breaks. Explain why DC-05/06/07 can't be violated in a well-formed XMI (structure), and why DC-11 is runtime. Then tell me how to validate both and which screenshots to take.

**P6 — Submission 1 docs (M4)**
> Write docs/submission1/01..05 per PLAN.md M4, generated from the actual .ecore (not from memory). The traceability table must cover every item in domain-analysis-spec.md §3, §4, §5, §6, §7 and every metamodel element. Keep it concise: tables, one-line justifications, spec IDs everywhere. Then list anything in the .ecore that the docs don't explain.

**P7 — Submission 1 package (M4)**
> Build docs/submission1/Submission1.pdf: cover page (course, group no, members, date), diagram image, the 5 sections, validation screenshots. Then give me the archive-export + import-test checklist, and a final pre-submit checklist against project-requirements.md Submission 1 deliverables 1–6.

**P8 — Simulator, tests first (M5)**
> Create the Maven module eclipse-workspace/cmp453.smartclassroom.sim (Java 21, JUnit 5, Jackson, EMF ecore/xmi/common from Maven Central). First write the ENG-101 golden-trace test from docs/design/simulation-semantics.md and scenarios/eng101-scenario.json, and run it so it fails. Then implement ModelLoader (dynamic EMF from .ecore + .xmi), ScenarioLoader, Engine, EventLog until it passes. Then add the extra tests listed in the doc. Show me the console output of the ENG-101 run.

**P9 — Xtext grammar (M6)**
> I created the Xtext project from the genmodel (cmp453.smartclassroom.dsl, language cmp453.smartclassroom.dsl.ClassroomDsl, extension sct). Write the grammar per docs/design/dsl-syntax.md, mapped to the existing smartclassroom package, plus the qualified-name provider and scope provider. Write scenarios/eng101.sct and scenarios/lab204.sct. Tell me exactly when to run Generate Xtext Artifacts and relaunch.

**P10 — Validation (M6)**
> Implement the Xtext validator: one @Check per static DC (messages start with "DC-xx:"), plus the warnings in dsl-syntax.md. Create scenarios/invalid/dcXX-*.sct, one file per DC, each with a header comment. Give me a table of file → expected error so I can verify in the runtime editor.

**P11 — Generator + end-to-end (M6)**
> Implement doGenerate so saving a .sct writes src-gen/<name>.xmi (a metamodel instance), and make the simulator run on it. Give me the runtime-Eclipse steps to run ENG-101 end to end, and a one-command headless run for the README.

**P12 — Demo + Submission 2 docs (M7–M8)**
> Write README.md and docs/submission2/technical-documentation.md (architecture, grammar, static vs runtime DC table, execution semantics, tests, metamodel changes since S1). Then write a surprise scenario (new room, different rules, a DC-11 violation in the JSON) for me to practise running cold. Finally, draft a 10-slide outline following project-requirements.md §7.
