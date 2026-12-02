# Metamodel design (recommended starting point)

Status: **approved 2026-12-02** (with `iD` rule + `SingleDay`, see decision-log). Change anything you disagree with, and log it in `decision-log.md`. The Submission 1 "Relationship Specification" has to justify these choices, so each one below has a one-line reason.

Package: `smartclassroom` · nsPrefix `smartclassroom` · nsURI `http://www.hacettepe.edu.tr/cmp453/smartclassroom` (never change after creation)

## Overview (containment tree)
```
ClassroomModel (root)
├── classrooms : Classroom [0..*]
│   ├── equipment : Equipment [0..*]        (abstract → Projector | Light | HVAC)
│   ├── sensors   : Sensor [0..*]
│   ├── schedule  : ScheduleEntry [0..*]  ──course──▶ Course
│   │                 ├── start : TimeOfDay [1]
│   │                 └── end   : TimeOfDay [1]
│   └── rules     : AutomationRule [0..*]
│                     ├── condition : Condition [1]   (abstract → Comparison | AndCondition | TemporalCondition)
│                     └── actions   : Action [1..*]   (abstract → TurnOnAction | TurnOffAction | SetModeAction | NotifyAction)
├── courses : Course [0..*]
├── notificationChannels : NotificationChannel [0..*]
└── simulations : Simulation [0..*]  ──classroom──▶ Classroom
                    └── start : TimeOfDay [1]
```

## Enumerations
| Enum | Literals | Why |
|---|---|---|
| `SensorType` | OCCUPANCY, TEMPERATURE, ILLUMINANCE | DC-06 enforced by structure: no other value can exist. |
| `HVACMode` | HEATING, COOLING, AUTOMATIC, OFF | Spec 3.2; also used by `SetModeAction.mode`. |
| `OperationalState` | ACTIVE, INACTIVE | Spec 3.2 operational state. |
| `DayOfWeek` | MONDAY … SUNDAY | Schedule day and simulation day. |
| `ComparisonOperator` | EQUAL, GREATER_THAN, LESS_THAN | Spec 3.8: required comparison types. |
| `Variable` | OCCUPANCY, OCCUPANCY_PERCENT, TEMPERATURE, ILLUMINANCE | What a condition reads from the twin's state. `OCCUPANCY_PERCENT` = occupancy × 100 / capacity, which expresses R-03 ("> 90 % of capacity") without hard-coding capacity. |

## Classes
| Class | Attributes | References | Notes / reason |
|---|---|---|---|
| **ClassroomModel** (root) | `name : EString` | `classrooms : Classroom [0..*]` ◆, `courses : Course [0..*]` ◆, `notificationChannels : NotificationChannel [0..*]` ◆, `simulations : Simulation [0..*]` ◆ | Single root, as Spec §11 suggests. ◆ = containment. |
| **Classroom** | `id : EString` (iD — only attribute with `iD=true`; Equipment/Sensor ids are unique per classroom only, so never `iD`), `name : EString`, `capacity : EInt`, `floor : EInt` | `equipment` ◆ [0..*], `sensors` ◆ [0..*], `schedule : ScheduleEntry` ◆ [0..*], `rules : AutomationRule` ◆ [0..*] | Rules live **inside** the classroom because OR-03 evaluates "the rules associated with the classroom" and DC-13 needs the classroom's equipment. |
| **Equipment** *(abstract)* | `id : EString`, `state : OperationalState = INACTIVE` | `classroom : Classroom [1]` (container, eOpposite of `equipment`) | `state` is the **initial** state at simulation start (design-time default); the scenario input file may override it. Abstract + 3 subclasses ⇒ DC-07 by structure. |
| **Projector** | — | — | |
| **Light** | — | — | "switched on or off" = state ACTIVE/INACTIVE. |
| **HVAC** | `mode : HVACMode = OFF` | — | Only HVAC has a mode, so a subclass is the natural place for it. |
| **Sensor** | `id : EString`, `type : SensorType`, `measurementInterval : EInt` (minutes) | `classroom : Classroom [1]` (container, eOpposite of `sensors`) | An enum suits sensors because they have no type-specific attributes. Containment + container ref [1] ⇒ DC-05 by structure. |
| **Course** | `code : EString`, `name : EString`, `registeredStudents : EInt` | — | Contained in the root, because the same course could be scheduled in several rooms. |
| **ScheduleEntry** | `day : DayOfWeek` | `course : Course [1]` (non-containment), `start : TimeOfDay [1]` ◆, `end : TimeOfDay [1]` ◆, `classroom : Classroom [1]` (container) | Relationship 4: exactly one course. |
| **TimeOfDay** | `hour : EInt`, `minute : EInt` | — | Makes DC-08/DC-09 comparable in OCL (`hour*60+minute`); readable in the reflective editor and DSL (`09:00`). |
| **AutomationRule** | `name : EString` | `condition : Condition [1]` ◆, `actions : Action [1..*]` ◆, `classroom : Classroom [1]` (container) | DC-12 by multiplicity. "One or more conditions" = one condition tree that can combine many via `AndCondition`. |
| **Condition** *(abstract)* | — | — | Composite pattern. |
| **Comparison** | `variable : Variable`, `operator : ComparisonOperator`, `value : EDouble` | — | Equality / greater-than / less-than. |
| **AndCondition** | — | `operands : Condition [2..*]` ◆ | Logical AND (explicit element, so it is traceable). |
| **TemporalCondition** | `durationMinutes : EInt` | `condition : Condition [1]` ◆ | "Inner condition has been continuously true for ≥ duration" (OR-05, R-01). Wrapping lets any condition, including an AND, be temporal. |
| **Action** *(abstract)* | — | `rule : AutomationRule [1]` (container, eOpposite of `actions`) | |
| **DeviceAction** *(abstract)* | — | `target : Equipment [1]` (non-containment) | Equipment-related actions (DC-13). |
| **TurnOnAction / TurnOffAction** | — | — | Any equipment type may be switched. |
| **SetModeAction** | `mode : HVACMode` | — | DC-14 as an OCL invariant (not by typing `target` as HVAC), so an invalid model can show a readable DC-14 error. |
| **NotifyAction** | `message : EString` | `channel : NotificationChannel [1]` | Relationship 8: "…or the notification service" becomes an explicit reference. |
| **NotificationChannel** | `name : EString` | — | The twin's notification mechanism (e.g. `FacilityDesk`). |
| **Simulation** | `name : EString`, `day : DayOfWeek`, `durationMinutes : EInt`, `intervalMinutes : EInt = 5`, `inputFile : EString [0..1]` | `classroom : Classroom [1]` (non-containment), `start : TimeOfDay [1]` ◆ | Relationship 9. `inputFile` = JSON with initial state + sensor-event timeline (Spec §9: "initial state will be given as an input file"). Default interval 5 (Assumption 2). |

**Required attributes.** String identifiers and names are `[1]` (`lowerBound=1`): `Classroom.id/name`, `Equipment.id`, `Sensor.id`, `Course.code/name`, `AutomationRule.name`, `NotifyAction.message`, `NotificationChannel.name`, `Simulation.name`. A missing id is then a multiplicity error (supports DC-01, DC-03, DC-04). `EInt`/`EDouble`/enum attributes stay `[0..1]`: EMF treats a value equal to its default (`floor = 0`, `day = MONDAY`) as *unset*, so `[1]` would reject valid models.

**Runtime data is not in the metamodel.** Current occupancy, temperature and illuminance, current equipment state and HVAC mode, and the event log all live in the twin (the Java simulator: `ClassroomState`). The TA guide recommends this split explicitly. In the traceability table, map Spec 3.6 / 3.7 / DC-11 to the simulator.

## Constraints — where each DC is enforced
Name OCL invariants `DCxx_ShortName` (TA requirement). "Structure" means the metamodel makes the violation impossible or reports it as a multiplicity error.

| DC | Enforced by | OCLinEcore draft (context class) |
|---|---|---|
| DC-01 | OCL | `ClassroomModel`: `invariant DC01_UniqueClassroomId: classrooms->isUnique(id);` |
| DC-02 | OCL | `Classroom`: `invariant DC02_PositiveCapacity: capacity > 0;` |
| DC-03 | OCL | `Classroom`: `invariant DC03_UniqueEquipmentId: equipment->isUnique(id);` |
| DC-04 | OCL | `Classroom`: `invariant DC04_UniqueSensorId: sensors->isUnique(id);` |
| DC-05 | Structure | `Classroom.sensors` containment + `Sensor.classroom [1]` container. A sensor cannot exist outside a classroom or in two classrooms. |
| DC-06 | Structure | `SensorType` enum. |
| DC-07 | Structure | Abstract `Equipment` with concrete `Projector`, `Light`, `HVAC` only. |
| DC-08 | OCL | `ScheduleEntry`: `invariant DC08_StartBeforeEnd: start.hour * 60 + start.minute < end.hour * 60 + end.minute;` |
| DC-09 | OCL | `Classroom`: `invariant DC09_NoScheduleConflict: schedule->forAll(a, b \| (a <> b and a.day = b.day and a.course <> b.course) implies (a.end.hour*60 + a.end.minute <= b.start.hour*60 + b.start.minute or b.end.hour*60 + b.end.minute <= a.start.hour*60 + a.start.minute));` |
| DC-10 | OCL | `ScheduleEntry`: `invariant DC10_EnrollmentWithinCapacity: course.registeredStudents <= classroom.capacity;` |
| DC-11 | **Runtime** (simulator) | Every occupancy reading is checked: `0 <= occupancy <= capacity` and an integer. A violation is logged as `CONSTRAINT_VIOLATION DC-11` and the reading is rejected. The initial state in the input JSON is checked the same way. |
| DC-12 | Structure + OCL | `condition [1]`, `actions [1..*]`; also `AutomationRule`: `invariant DC12_RuleComplete: condition <> null and actions->notEmpty();` (gives a readable message in the invalid example). |
| DC-13 | Structure + OCL | `target [1]` must exist. `DeviceAction`: `invariant DC13_TargetInRuleClassroom: rule.classroom.equipment->includes(target);`. Type compatibility for SetMode is DC-14; TurnOn/TurnOff accept any equipment. |
| DC-14 | OCL | `SetModeAction`: `invariant DC14_SetModeTargetsHVAC: target.oclIsKindOf(HVAC);` |
| DC-15 | OCL | `Simulation`: `invariant DC15_PositiveParameters: durationMinutes > 0 and intervalMinutes > 0;` |

(In the DC-09 row, `\|` is only Markdown table escaping; the real OCL uses `|`.)

Extra well-formedness rules (not DCs; list them separately in the constraint spec):
- `TimeOfDay`: `invariant ValidTime: hour >= 0 and hour <= 23 and minute >= 0 and minute <= 59;`
- `Course`: `invariant NonNegativeEnrollment: registeredStudents >= 0;` · `ClassroomModel`: `invariant UniqueCourseCode: courses->isUnique(code);`
- `Sensor`: `invariant PositiveMeasurementInterval: measurementInterval > 0;`
- `Classroom`: `invariant UniqueRuleName: rules->isUnique(name);`
- `TemporalCondition`: `invariant PositiveDuration: durationMinutes > 0;`
- `Simulation`: `invariant SingleDay: start.hour * 60 + start.minute + durationMinutes <= 1440;` (one `day` per simulation)
- `ClassroomModel`: `invariant UniqueSimulationName: simulations->isUnique(name);`, `invariant UniqueChannelName: notificationChannels->isUnique(name);`

## How OCL lives in the .ecore file (for the agent writing XMI by hand)
OCLinEcore stores invariants as EAnnotations. The package needs the delegate annotation:
```xml
<ecore:EPackage ... name="smartclassroom" nsURI="http://www.hacettepe.edu.tr/cmp453/smartclassroom" nsPrefix="smartclassroom">
  <eAnnotations source="http://www.eclipse.org/emf/2002/Ecore">
    <details key="invocationDelegates" value="http://www.eclipse.org/emf/2002/Ecore/OCL/Pivot"/>
    <details key="settingDelegates" value="http://www.eclipse.org/emf/2002/Ecore/OCL/Pivot"/>
    <details key="validationDelegates" value="http://www.eclipse.org/emf/2002/Ecore/OCL/Pivot"/>
  </eAnnotations>
```
Each constrained class:
```xml
<eClassifiers xsi:type="ecore:EClass" name="Classroom">
  <eAnnotations source="http://www.eclipse.org/emf/2002/Ecore">
    <details key="constraints" value="DC02_PositiveCapacity DC03_UniqueEquipmentId"/>
  </eAnnotations>
  <eAnnotations source="http://www.eclipse.org/emf/2002/Ecore/OCL/Pivot">
    <details key="DC02_PositiveCapacity" value="capacity > 0"/>
    <details key="DC03_UniqueEquipmentId" value="equipment->isUnique(id)"/>
  </eAnnotations>
  ...
```
(Escape `<` as `&lt;` and `>` as `&gt;` inside XML attribute values.) The safest workflow is to write the invariants in the **OCLinEcore editor** in Eclipse, or have the agent write the XMI and then open it in the OCLinEcore editor to check for red markers.

## Alternatives considered (for the Relationship Specification)
- *Equipment type as enum instead of subclasses* — rejected, because HVAC needs `mode` and subclasses make DC-07 structural.
- *Typing `SetModeAction.target` as HVAC* — would make DC-14 structural, but then the invalid example could not even be built in the reflective editor, and the Xtext error would be a generic linking error. Kept as an OCL rule for clearer validation.
- *Rule-level implicit AND (`conditions [1..*]`)* — rejected in favour of an explicit `AndCondition`, so "Logical AND" traces to a model element and temporal conditions can wrap conjunctions.
- *Runtime state in the metamodel* — rejected (TA design tip: design-time vs runtime separation).
- *Notification without a target* — rejected: Relationship 8 asks for a reference to "the notification service".
