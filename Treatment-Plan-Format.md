# Treatment Plan Format

A treatment plan is what the doctor prescribes. In code it's a `TreatmentPlan` with two lists: **exercises** and **medications**.

Working examples are in `SamplePlans.kt`: `SamplePlans.kneeArthritis()` and `SamplePlans.lowerBack()`.

*******

## TreatmentPlan

| Field | Type | Required | Example |
| :--- | :--- | :--- | :--- |
| `physicianName` | String | Yes | `"Dr. Garcia"` |
| `createdOn` | LocalDate | Yes | `LocalDate.of(2026, 10, 28)` |
| `exercises` | List&lt;PrescribedExercise&gt; | Yes | see below |
| `medications` | List&lt;Medication&gt; | Yes (can be empty) | see below |
| `version` / `isActive` | Int / Boolean | No | Set automatically by `addPlan()` |

*******

## PrescribedExercise

| Field | Type | Required | Example |
| :--- | :--- | :--- | :--- |
| `name` | String | Yes | `"Knee bends"` |
| `sets` + `reps` | Int | One of these two | `2` sets, `10` reps |
| `durationMinutes` | Int | One of these two | `15` |
| `days` | Set&lt;DayOfWeek&gt; | No (default: every day) | `setOf(MONDAY, WEDNESDAY, FRIDAY)` |
| `instructions` | String | No | `"Hold a chair for balance."` |

**Rule:** each exercise needs `sets` + `reps` **or** `durationMinutes`.

Only enter the **full** prescription. The app builds the other options itself:

| Option | How it's built |
| :--- | :--- |
| Full plan | Exactly as prescribed |
| Gentle | Half the sets (min 1), half the minutes (min 5) |
| Rest day | Light stretching, 5 min |

*******

## Medication

| Field | Type | Required | Example |
| :--- | :--- | :--- | :--- |
| `name` | String | Yes | `"Medicine A"` |
| `dose` | String | Yes | `"1 tablet"` |
| `type` | MedicationType | Yes | `SCHEDULED` or `AS_NEEDED` |
| `times` | List&lt;LocalTime&gt; | Only for `SCHEDULED` | `listOf(LocalTime.of(8, 0), LocalTime.of(20, 0))` |
| `notes` | String | No | `"With food"` |

**Rule:** `SCHEDULED` needs at least one time. `AS_NEEDED` has no times.

*******

## Example

```kotlin
TreatmentPlan(
    physicianName = "Dr. Garcia",
    createdOn = LocalDate.of(2026, 10, 28),
    exercises = listOf(
        PrescribedExercise(name = "Knee bends", sets = 2, reps = 10),
        PrescribedExercise(
            name = "Leg raises", sets = 2, reps = 8,
            days = setOf(DayOfWeek.MONDAY, DayOfWeek.WEDNESDAY, DayOfWeek.FRIDAY)
        ),
        PrescribedExercise(name = "Walk", durationMinutes = 15)
    ),
    medications = listOf(
        Medication(
            name = "Medicine A", dose = "1 tablet", type = MedicationType.SCHEDULED,
            times = listOf(LocalTime.of(8, 0), LocalTime.of(20, 0)), notes = "With food"
        ),
        Medication(
            name = "Medicine B", dose = "1 tablet", type = MedicationType.AS_NEEDED,
            notes = "Only when pain is high"
        )
    )
)
```

*******

## Adding a plan

```kotlin
AppContainer.patientRepository.addPlan(SamplePlans.kneeArthritis())
```

`addPlan()` makes the new plan active and keeps old plans for history.