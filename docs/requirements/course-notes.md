# CMP453 — Course notes from Piazza (read Dec 2 2026)

Instructor: Ayça Kolukısa (AK). TAs: M. Aslı Taşgetiren, Hikmet Can Doğancı.
Piazza class: https://piazza.com/class/mtud7oygvxr4 · Resources: https://piazza.com/hacettepe.edu.tr/fall2026/cmp453/resources

## Dates
| What | When |
|---|---|
| Project group list frozen | **Dec 2 2026** (post @19). Sheet: https://docs.google.com/spreadsheets/d/1vrlRpGHivWesTx0btSBvlJ8FMyxC5RdU/edit — on Dec 2, Sezai (2220765026) was **not** on "Group List" or "Students seeking a group". |
| Submission 1 | **Dec 13 2026, 23:59**, via Submit System (post @13) |
| Presentations / demo | **Dec 23, 26 or 30** (third sheet "Presentation Schedule" in the same file) |
| Submission 2 | **Jan 3 2027, 23:59**, via Submit System |
| Reading assignment (exam material) | 2023 "Comparison of general-purpose and domain-specific modeling languages in the IoT domain", due Dec 9 |

Lectures Nov 25 and Dec 2 are online (13:40–16:00) and recorded: TA sessions on Ecore / Sirius / Xtext with a greenhouse-irrigation example. Session 2 installation video: post @23.

## TA Session 1 guide — Setup, Metamodel, OCL (post @16, `CMP453_Session_1_Student_Guide.pdf`)

### Installation
1. eclipse.org/downloads → Download Packages → **Eclipse IDE for Java and DSL Developers, 2026-09** for your OS. Java is bundled; no separate JDK needed for Eclipse.
2. Extract to a short path with **no spaces / non-ASCII**, not on Desktop or OneDrive (e.g. `~/dev/eclipse`, workspace `~/dev/ws-dsl`).
3. Start Eclipse, choose the workspace.
4. Help → Install New Software → work with the **2026-09** release site. Tick: Sirius Specifier Environment, Sirius Properties Views (Runtime and Specifier), Sirius Samples, **Ecore Diagram Editor (Ecore Tools)**. Do **not** install OCL from this site (Classic OCL SDK has no OCLinEcore editor).
5. Help → Install New Software → Add… Name `OCL`, Location `https://download.eclipse.org/modeling/mdt/ocl/builds/release/latest/` → tick only **OCL Examples and Editors SDK** → Next, accept licenses, trust signers → **Restart Now**.
6. Leave "EMF Compare – Sirius support (Experimental)" unticked.
7. Verify: File → New → Other… shows **Ecore Modeling Project**, a **Sirius** folder, an **Xtext** folder.

### Creating the metamodel (Ecore Tools)
1. File → New → Other… → Eclipse Modeling Framework → **Ecore Modeling Project**.
2. Package properties must be set now (changing later breaks things): Name, Ns Prefix, Ns URI. **Ours: see CLAUDE.md.**
3. Diagram palette: Class / Abstract Class → Attribute (set EType: EString, EInt, EDouble, EBoolean, or an enum); Enumeration → Literal; **Composition** = containment (click owner, then child); **Reference** = pointer (owner, then target); **SuperType** (subclass, then superclass).
4. Lower/Upper Bound in Properties; `-1` = `*`.
5. Save → right-click the `.ecore` → **Validate**; fix all errors.

Design tips from the TA: every element except the root has exactly one container; name references as role nouns (`sensors`, not `hasSensors`), plural for many-valued; **keep design-time data (capacity, IDs, rules) separate from runtime data (current occupancy, temperature)** — runtime values usually don't belong in the metamodel.

Compilation pitfalls: invalid names (space, leading digit, special char) → fix Name; "The typed element must have a type" → set EType; elements can't be saved / "float" → not contained, add a Composition; odd generation errors → always Validate first.

### OCL constraints with OCLinEcore
- Constraints are **invariants inside the `.ecore`** written with OCLinEcore (not Complete OCL).
- Right-click `.ecore` → Open With → **OCLinEcore Editor** (diagram unchanged). First time: answer **Yes** to convert to an OCL project so errors show in Problems.
- Example:
```
class Soil {
    attribute criticalMoisture : ecore::EDouble;
    attribute targetMoisture : ecore::EDouble;
    invariant CriticalBelowTarget: criticalMoisture < targetMoisture;
}
class Controller {
    attribute mode : ControlMode;
    property inputSensors : MoistureSensor[*];
    invariant AutomaticNeedsSensor:
        mode <> ControlMode::AUTOMATIC or inputSensors->notEmpty();
}
```
- Useful: `->size()`, `->notEmpty()`, `->forAll(x | …)`, `->exists(x | …)`, `->isUnique(x | …)`, `->select(x | …)`.
- Some rules are enforced by structure (enums allow only their literals, `1..*` requires one element, containment gives one owner). **The constraint specification must state which kind each rule is.**
- Troubleshooting: no OCLinEcore Editor → install OCL Examples and Editors SDK; red markers → hover (names are case-sensitive); invalid model passes → OCL not installed or invariant broken (check Problems on the `.ecore`).

### Example models (dynamic instances, no code generation needed)
- Route A: in the diagram, palette **Dynamic → Dynamic instance**, click the root class. Route B: right-click `.ecore` → Open With → **Sample Ecore Model Editor** → right-click root class → **Create Dynamic Instance…**
- Choose folder (e.g. `examples`) and file name (e.g. `eng101-valid.xmi`) → Finish. Opens in the Sample Reflective Ecore Model Editor; add elements via right-click → New Child; set values in Properties.
- Right-click root → **Validate**. Valid: "Validation completed successfully." Invalid: lists each violated constraint — take screenshots for the report.
- Troubleshooting: no Create Dynamic Instance → use Sample Ecore Model Editor and right-click a class; `.xmi` opens as XML → Open With → Sample Reflective Ecore Model Editor; model can't find metamodel → keep folder structure, submit whole project; child type not offered → check Compositions.

### Submission 1 checklist (TA version; the Requirements PDF wins on conflict)
- [ ] `.ecore` validates. Export the class diagram: right-click diagram → **Export representations as images**.
- [ ] Metamodel description (responsibility of each element).
- [ ] Relationship specification (multiplicities, containment, design decisions with reasons — e.g. how conditions, actions and temporal conditions are represented).
- [ ] OCL constraint specification: invariants in the `.ecore`, **named after the DC they implement (e.g. `DC08_StartBeforeEnd`)**; note which DCs are enforced by structure instead.
- [ ] Traceability table: each domain concept and DC → metamodel elements or constraints.
- [ ] Valid example (e.g. ENG-101) validating successfully.
- [ ] Invalid example showing validation errors, each labelled with the violated constraint.
- [ ] Submit the **whole Eclipse project as an archive**: File → Export → General → Archive File, tick project (bin can be unticked), e.g. `cmp453-groupXX-submission1.zip`, keep "Save in zip format" + "Create directory structure for files". Test via File → Import → Existing Projects into Workspace → Select archive file, in an empty workspace.

### Git (TA advice)
Git perspective → create repo (or clone) outside the workspace → right-click project → Team → Share Project… → `.gitignore` with `bin/`, `target/`, `*.class` → Git Staging view → Commit and Push (GitHub token as password).

## TA Session 2 guide — From model to simulation (post @20, `CMP453_Session_2_Student_Guide.pdf`)
Two Eclipse windows: **Development Eclipse** (build EMF plug-ins, define the Xtext grammar, edit the Xtend generator) and **Runtime Eclipse** (launched via Run As → Eclipse Application: Sirius diagram, edit model instances, run Java programs).

### EMF editor
1. Open `model/<name>.genmodel` (or File → New → Other → EMF Generator Model, import the Ecore, load it, select package).
2. Right-click GenModel root → **Generate Model Code**, **Generate Edit Code**, **Generate Editor Code** (in that order); let it build.
3. Right-click the `.editor` project → Run As → Eclipse Application.
4. Runtime: create a General Project, Ctrl+N → *<Name> Model*, choose the root class.

### Xtext text editor (what we use for Submission 2)
1. Development: Ctrl+N → **Xtext Project From Existing Ecore Models** → add `<project>/model/<name>.genmodel`, choose the root class as entry rule. Set project name, language name (e.g. `cmp453.practice.text.PracticeText`), file extension.
2. Enable Eclipse plug-in support → Finish. In the `.xtext` file, import the package with an alias so rule return types are `alias::Class`.
3. Grammar style from the example: keyword + braces + assignments, e.g. `'critical' criticalMoisture=EDouble`; numbers via unsigned fragment `INT ('.' INT)?`.
4. **Generate Xtext Artifacts** (or run `Generate<Lang>.mwe2` as MWE2 Workflow) → wait for "Workflow - Done" → close runtime → relaunch from the `.ui` project (Run As → Eclipse Application).
5. Runtime: Java project **without** `module-info.java`; create `src/<file>.<ext>`, accept the Xtext nature prompt, enable Project → Build Automatically.
- Xtend body changes need rebuild + relaunch; grammar changes also need MWE2 generation.

### Xtend generator + Java simulation (TA example pattern)
- `<Lang>Generator.xtend` → `doGenerate`: read root from `resource.contents`, `fsa.generateFile(...)` writes a Java file with `main` (template `«soil.targetMoisture»` inserts values).
- `Simulation.java` in runtime `src`, generated `main` calls it; run with Run As → Java Application.
- A second entry point can read the `.xmi`/model file path from program arguments: Run → Run Configurations → Java Application → Program arguments `"${workspace_loc:/project/file}"`.

### Troubleshooting (Session 2)
- Model wizard `InvocationTargetException` → first Java build error in Problems; `src-gen` contains `<Pkg>Package.java` and is on the build path; check manifest exports/dependencies; adding the base project under Java Build Path → Projects → Classpath in `.edit`/`.editor` fixed it in the lecture. Clean, rebuild, relaunch.
- MWE2 asks for ANTLR / HTTP 500 → place `.antlr-generator-3.2.0-patch.jar` (leading dot) in the MWE2 working directory (verified copy; contains `org/antlr/Tool.class`). Guice/SLF4J warnings are fine if "Workflow - Done".
- Generated file missing/stale → open in Xtext editor, enable Xtext nature + auto build, fix syntax errors, relaunch after generator edits; mark `src-gen` as source folder.
- `src/` missing → compare `build.properties` with real source folders.

### What the TA says the group must demonstrate in Submission 2
1. Concrete syntax via Xtext or Sirius, on EMF/Ecore, Java, JSON. Show how the DSL creates a conforming model, validates it, and executes it. **An interpreter may run model instances directly.**
2. The ENG-101 scenario. **Explain which constraints are checked statically and which need simulation state.** Cover DC-01..DC-15; be ready to run an instructor-provided scenario.
