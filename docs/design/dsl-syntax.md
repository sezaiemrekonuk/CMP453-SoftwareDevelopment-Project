# DSL concrete syntax (Xtext) — proposal

File extension: `.sct` (Smart Classroom Twin). Language name: `cmp453.smartclassroom.dsl.ClassroomDsl`.
The grammar is generated **from the existing Ecore** (Xtext Project From Existing Ecore Models), so every parsed file is an instance of `smartclassroom.ecore`. This is the "DSL models conform to the metamodel" principle.

## ENG-101 in the DSL (target file: `scenarios/eng101.sct`)
```
model EngineeringBuilding

channel FacilityDesk

course CENG301 "Software Engineering" students 95

classroom ENG-101 "Engineering 101" capacity 120 floor 1 {
    equipment {
        projector P1
        light     L1 initially on
        hvac      AC1 mode automatic
    }
    sensors {
        occupancy   OS1 every 5 min
        temperature TS1 every 5 min
        illuminance IS1 every 5 min
    }
    schedule {
        monday 09:00 to 11:00 course CENG301
    }
    rule AutomaticLightingControl {      // R-01
        when occupancy == 0 for 10 min
        then turn off L1
    }
    rule TemperatureControl {            // R-02
        when occupancy > 0 and temperature > 26
        then set AC1 mode cooling
    }
    rule CapacityWarning {               // R-03
        when occupancy% > 90
        then notify FacilityDesk "Classroom occupancy is approaching its capacity limit"
    }
}

simulation ENG101_Monday on ENG-101 {
    day monday start 09:00 duration 120 min step 5 min
    input "eng101-scenario.json"
}
```

## Grammar notes for the implementer
- **Identifiers with hyphens** (`ENG-101`): datatype rule `ClassroomId: ID ('-' INT)?;` (or `STRING`). Cross-reference with `[smartclassroom::Classroom|ClassroomId]`.
- **References by id/code, not by `name`.** Equipment, Classroom and Course are referenced by `id` / `code`, so add a custom `IQualifiedNameProvider` (extend `DefaultDeclarativeQualifiedNameProvider`, with methods `qualifiedName(Classroom)`, `qualifiedName(Equipment)`, `qualifiedName(Course)`) that returns `id` / `code`. Equipment ids are unique only inside their classroom, so scope `DeviceAction.target` to the enclosing classroom's equipment (custom `ScopeProvider`). That also helps DC-13.
- **Time**: `TimeOfDay: hour=INT ':' minute=INT;` (`09` parses as 9).
- **Numbers**: `Number returns ecore::EDouble: INT ('.' INT)?;` (TA pattern). Allow negative values for temperatures if needed: `'-'? INT ('.' INT)?`.
- **Conditions** (precedence: `for` binds tighter than `and`; parentheses allowed):
  ```
  Condition: And;
  And returns Condition: Temporal ({AndCondition.operands+=current} 'and' operands+=Temporal)*;
  Temporal returns Condition: Primary ({TemporalCondition.condition=current} 'for' durationMinutes=INT 'min')?;
  Primary returns Condition: Comparison | '(' Condition ')';
  Comparison: variable=Variable operator=Operator value=Number;
  enum Operator returns ComparisonOperator: EQUAL='==' | GREATER_THAN='>' | LESS_THAN='<';
  enum Variable: OCCUPANCY='occupancy' | OCCUPANCY_PERCENT='occupancy%' | TEMPERATURE='temperature' | ILLUMINANCE='illuminance';
  ```
  Note: `occupancy%` as a single keyword may clash with `occupancy`. If it does, use `occupancyRate` or `occupancy percent`.
- **Actions**: `'turn' 'on' target=[Equipment]`, `'turn' 'off' target=[Equipment]`, `'set' target=[Equipment] 'mode' mode=HVACMode`, `'notify' channel=[NotificationChannel] message=STRING`.
- **Initial equipment state** (optional in syntax): `initially on|off` → `state`, `mode <m>` → HVAC `mode`.
- **Enum keywords** in lowercase (`monday`, `cooling`, …) → mapped to the uppercase literals.

## Validation in the editor (Submission 2: "Semantic validation", 5 pts)
- OCL invariants from the `.ecore` run through EMF validation. **Also** add explicit Xtext `@Check` methods in `ClassroomDslValidator` for every static DC. Use messages that start with the DC id, e.g. `error("DC-10: CENG301 has 130 registered students but ENG-101 capacity is 120", ...)`. These messages are what you show in the demo, and they don't depend on OCL delegates being registered.
- Warnings (not errors): a rule reads a variable that no sensor in the classroom measures; a sensor interval that is not a multiple of the simulation step.
- Keep `scenarios/invalid/*.sct` files, one per DC, each with a comment naming the DC it breaks. These are used for the demo and as tests.

## A second classroom (proves the language is not hard-coded, Spec §10)
Write `scenarios/lab204.sct`: a different capacity, 2 lights, no projector, an illuminance rule (`illuminance < 200 and occupancy > 0 → turn on L2`), a Tuesday schedule with 2 courses, and a heating rule (`temperature < 18 → set AC1 mode heating`).
