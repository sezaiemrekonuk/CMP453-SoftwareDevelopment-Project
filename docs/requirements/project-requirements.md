# CMP453 Course Project — Smart Classroom Twin: Project Requirements (v1.0)

> Transcribed from `1._Smart_Classroom_Twin-Project_Requirements.pdf` (in this folder). The PDF is the authority.
> Title: *Design and Implementation of a Domain-Specific Language for Smart Classroom Modeling.*

## 1. Overview
A smart classroom is a cyber-physical system: physical space, equipment, sensors, software-controlled devices. Sensors provide environment data; automation rules trigger actions based on it.
We design and implement a **DSL** to describe smart classrooms and their operational behavior (configurations, equipment, sensors, schedules, automation rules). DSL models are **executed in a simulation environment** to demonstrate a basic classroom **digital twin**.
Focus: **Model-Driven Software Development** — metamodeling, language definition, model validation, model execution.

## 2. Objectives
- Represent a domain with a metamodel; design it from the predefined domain analysis.
- Define a textual or graphical DSL conforming to the metamodel.
- Implement creation and validation of DSL models.
- Execute DSL models in a simulated digital-twin environment.
- Show how a DSL simplifies modeling smart classroom systems.

## 3. Scope
**In scope:** classroom structure and capacity; equipment; environmental and occupancy sensors; courses and schedules; occupancy; automation rules; device states and actions; simulation of classroom behavior over time.
**Out of scope:** campus-wide infrastructure; student identification / personal data; real-time IoT hardware; transportation/parking; energy generation/distribution; AI and predictive analytics; physical building control.

## 4. Organization — two submissions

### Submission 1 — Metamodel Design (25 pts) — due **Dec 13 2026, 23:59** (Submit System)
Design a metamodel for the domain in the Domain Analysis Specification (classroom configurations, equipment, sensors, schedules, automation rules, simulation settings).

Activities:
1. Analyze the concepts and requirements in the Domain Analysis Specification.
2. Identify the metamodel elements required.
3. Define classes, attributes, data types, enumerations.
4. Define relationships, multiplicities, containment structures.
5. Represent domain constraints and well-formedness rules.
6. Validate the metamodel using example instances.

Deliverables:
1. **Metamodel Diagram** — Ecore representation.
2. **Metamodel Description** — concise explanation of elements and their responsibilities.
3. **Relationship Specification** — multiplicities, containment, important design decisions.
4. **Constraint Specification (in OCL)** — structural and semantic constraints.
5. **Traceability table** — maps 2–4 (elements, relationships, constraints) to the concepts and requirements of the Domain Analysis Specification.
6. **Example Models** — at least one valid and one invalid model.

Grading: metamodel completeness & correctness **10**, relationships & constraints **10**, traceability table **5** → **25**.

### Submission 2 — DSL Implementation and Digital Twin Prototype (40 pts) — due **Jan 3 2027, 23:59**
Implement an operational DSL based on the Submission 1 metamodel; define smart classroom models and execute them in simulation.

Activities:
1. Design the concrete syntax.
2. Define the grammar or equivalent (Xtext grammar, or Sirius viewpoint for a graphical DSL).
3. Implement a parser or model-creation mechanism.
4. Map DSL descriptions to metamodel instances.
5. Implement model validation.
6. Implement execution of automation rules.
7. Develop a simulation mechanism for sensor data and classroom states.
8. Model and execute the **Engineering Building (ENG-101)** scenario from the Domain Analysis Specification.

The DSL must support: classroom + capacity; equipment; environmental and occupancy sensors; course schedules; automation rules with conditions and actions; simulation duration and time intervals.

Digital twin prototype must at minimum:
- maintain the current digital state of the classroom;
- receive or generate simulated sensor readings;
- update classroom state from readings;
- evaluate the DSL's automation rules;
- execute the corresponding simulated actions;
- present results via a UI, dashboard, logs, or console output.
(No real IoT connection or 3D visualization required.)

Deliverables:
1. DSL syntax and grammar specification
2. Working parser or equivalent model-creation mechanism
3. Metamodel-conforming model generation
4. Model validation mechanism
5. Simulation and rule execution mechanism
6. DSL source file describing the required example scenario
7. Demonstration of the executed digital twin
8. Technical documentation and project presentation
9. Project files and a README detailing how to run the project

Grading: syntax & grammar **10**, semantic validation **5**, simulation & rule execution **20**, testing & documentation **5** → **40**.

## 5. Required technologies
- Eclipse **EMF / Ecore**
- **Xtext or Sirius** (we use Xtext — see docs/design/decision-log.md)
- **Java**
- **JSON**
Main requirement: clearly show the relationship between the **metamodel, DSL models, and execution environment**.

## 6. Design and implementation principles
1. DSL designed specifically for the Smart Classroom domain.
2. Metamodel (abstract syntax) defined independently of the concrete syntax.
3. DSL models conform to the metamodel.
4. Validation covers **all DC-01 to DC-15**: static ones for model validation, runtime ones (e.g., DC-11) in the simulator.
5. Automation rules have well-defined execution semantics.
6. The same DSL is reusable for different classroom configurations.
7. Working end-to-end modeling and execution process.
Metamodel changes after Submission 1 must be documented and justified (not re-graded).

## 7. Final demonstration (presentation dates: Dec 23, 26 or 30 — schedule TBA)
Each group must: explain the metamodel; show how a classroom is described in the DSL; show how a DSL model is validated; execute the Engineering Building scenario; show the automation rule results; explain the metamodel ↔ DSL ↔ twin relationship.
**The instructor may ask the group to run an additional scenario on the spot.**

## 8. Learning outcomes
Analyze a domain and identify modeling concepts; design a domain metamodel; define and implement a DSL; create and validate conforming models; implement model execution and simulation; apply MDSD to a realistic problem.
