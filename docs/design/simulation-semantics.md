# Digital twin / simulator — execution semantics and architecture

Simulation & rule execution is worth **20 of 40 points** in Submission 2. The semantics must be well-defined (Principle 5) and must reproduce the ENG-101 outcomes **exactly**.

## Pipeline (metamodel ↔ DSL ↔ twin)
```
eng101.sct ──Xtext parser──▶ EMF model (instance of smartclassroom.ecore)
          ──validation (OCL + Xtext @Check: static DCs)──▶
          ──generator (on save)──▶ src-gen/eng101.xmi   (metamodel-conforming model)
                                                        │
eng101-scenario.json (initial state + sensor timeline) ─┤
                                                        ▼
                       cmp453.smartclassroom.sim  (Java 21, Maven)
                       ModelLoader (EMF, dynamic: loads .ecore + .xmi) → runtime objects
                       ScenarioLoader (Jackson JSON) → initial state + events
                       Engine (tick loop) → ClassroomState, RuleEvaluator, ActionExecutor
                       EventLog → console timeline + out/event-log.json (+ optional out/report.html)
```
- The simulator loads the model with **EMF** (dynamic loading: register the `.ecore` EPackage by nsURI, then load the `.xmi`). No generated code is needed, so it runs headless with plain Maven (`org.eclipse.emf:org.eclipse.emf.ecore`, `org.eclipse.emf.ecore.xmi`, `org.eclipse.emf.common` from Maven Central). This keeps the metamodel → execution link explicit and testable from the command line.
- `ModelLoader` maps metaclasses to small runtime classes (records). The engine never touches EMF directly, so it is easy to unit-test.
- In the runtime Eclipse, the Xtext generator can also emit a launcher (`RunSimulation.java`, TA pattern) or the group runs the simulator jar with the generated `.xmi` path.

## Input JSON (`scenarios/eng101-scenario.json`) — proposed schema
```json
{
  "classroom": "ENG-101",
  "initialState": {
    "occupancy": 0,
    "temperature": 24.0,
    "illuminance": 450,
    "equipment": {
      "P1":  { "state": "INACTIVE" },
      "L1":  { "state": "ACTIVE" },
      "AC1": { "state": "ACTIVE", "mode": "AUTOMATIC" }
    }
  },
  "events": [
    { "time": "09:00", "sensor": "OS1", "value": 95,  "note": "Class begins" },
    { "time": "09:30", "sensor": "TS1", "value": 27,  "note": "Temperature rises" },
    { "time": "10:00", "sensor": "OS1", "value": 110, "note": "More students arrive" },
    { "time": "10:30", "sensor": "OS1", "value": 0,   "note": "All students leave" }
  ]
}
```
- `initialState` overrides the metamodel's design-time defaults (`Equipment.state`, `HVAC.mode`). Missing fields fall back to the model defaults.
- The 10:40 outcome is **not** an input event. It must emerge from the temporal condition.
- The instructor may bring a scenario in their own format, so keep the loader tolerant (unknown fields ignored, clear error messages) and document the schema in the README.

## Tick algorithm
```
t := simulation.start; end := start + durationMinutes; step := intervalMinutes
validate model statically (fail fast with DC-xx messages)
load initial state; check DC-11 on initial occupancy; log INITIAL_STATE
while t <= end:
    # OR-01: generate readings
    for each sensor s with (t - start) % s.measurementInterval == 0:
        value := latest scripted event for s with time <= t, else current state value (hold last value)
        reading := (timestamp t, sensor s.id, s.type, value); log SENSOR_READING
        # DC-11 runtime check for occupancy readings
        if s.type == OCCUPANCY and (value < 0 or value > capacity or not integer):
            log CONSTRAINT_VIOLATION "DC-11 ..." ; skip this reading (keep previous state)
            continue
        # OR-02: update digital state; log STATE_CHANGE only if the value changed
    # OR-03: evaluate all rules of the classroom ONCE per tick, after all readings of that tick
    for each rule r (declaration order):
        sat := eval(r.condition, t)                  # see temporal semantics below
        if sat and not r.active:                     # edge-triggered (Assumption 7)
            log RULE_TRIGGERED r
            for each action a: execute (OR-04); log ACTION_EXECUTED / NOTIFICATION; log STATE_CHANGE for equipment
            r.active := true
        else if not sat:
            r.active := false
    t := t + step
print summary: which rules fired when; final equipment states; violations
```

### Condition semantics
- `Comparison`: compare the current state value of `variable` with `value`. `OCCUPANCY_PERCENT` = occupancy × 100 / capacity. Equality on doubles uses a small epsilon (occupancy is an integer anyway).
- `AndCondition`: all operands true.
- `TemporalCondition(inner, d)`: each temporal node keeps `trueSince` (simulation time). When `inner` is true at tick t and `trueSince` is unset, set `trueSince := t`. When `inner` is false, clear `trueSince`. The node is satisfied when `t - trueSince >= d` (Assumption 6: elapsed simulation time).
  - ENG-101: occupancy hits 0 at 10:30 → trueSince = 10:30; 10:35 → 5 min; **10:40 → 10 min → R-01 fires** ✔
- **Edge triggering**: a rule fires once per continuous satisfied period and can fire again after its condition becomes false and then true again.

### Expected ENG-101 trace (golden test)
| Time | Readings / state | Rule outcome |
|---|---|---|
| 09:00 | occupancy 95, temp 24, lux 450 | none (R-02: temp ≤ 26; R-03: 79 %) |
| 09:30 | temperature 27 | **R-02 → AC1 mode COOLING** |
| 10:00 | occupancy 110 (91.7 %) | **R-03 → notification** (R-02 still true, so it does not fire again) |
| 10:30 | occupancy 0 | R-02 becomes false (reset); R-01's temporal condition starts |
| 10:40 | occupancy 0 for 10 min | **R-01 → L1 INACTIVE (off)** |
| 11:00 | end | final: AC1 COOLING, L1 off, 1 notification, R-01/R-02/R-03 each fired exactly once |

Write this table as a JUnit test **before** writing the engine (TDD). Add more tests: re-trigger after false → true; DC-11 rejection (occupancy 130 in a 120 room); AND with one false operand; temporal reset when occupancy goes 0 → 5 → 0; a sensor with a 10-min interval when the step is 5.

## Output
- Console: a timeline table like the one above, with `[READING] [STATE] [RULE] [ACTION] [NOTIFY] [VIOLATION]` tags, plus a final "Evidence" section listing R-01/R-02/R-03 with timestamps. This is the "sufficient evidence" the spec asks for.
- `out/event-log.json`: an array of `{time, type, source, details}`.
- Optional (good for the demo): `out/report.html`, a single static page with a timeline and the equipment state per tick.

## Static vs runtime DCs (say this in the demo)
Static (validator before run): DC-01..DC-10, DC-12..DC-15. Runtime (simulator): **DC-11**. The simulator re-runs the static checks before executing, so a bad model never runs.
