# Fitness Log App Schema

## `program`

| Column Name     | Data Type      | Details                           |
|-----------------|----------------|-----------------------------------|
| id              | integer        | primary key                       |
| name            | varchar(255)   |                                   |
| schedule_days   | varchar(255)   | e.g., "Su,M,Tu,W,Th,F,Sa"         |
| is_deleted      | boolean        | default: false                    |
| created_at      | timestamp      |                                   |
| updated_at      | timestamp      |                                   |

* `program` has many `workout_templates`
* Example: "Push/Pull/Legs Split"

---

## `workout_template`

| Column Name     | Data Type      | Details                       |
|----------------|----------------|-------------------------------|
| id             | integer        | primary key                   |
| name           | varchar(255)   |                               |
| program_id     | integer        | foreign key                   |
| position       | integer        | for ordering                  |
| is_deleted     | boolean        | default: false                |
| created_at     | timestamp      |                               |
| updated_at     | timestamp      |                               |

* `workout_template` belongs to a `program`
* `workout_template` has many `workout_sessions`
* `workout_template` has many `exercise_templates` through `workout_exercise_template`
* Example: "Push Day"

---

## `workout_exercise_template`

| Column Name           | Data Type    | Details                       |
|-----------------------|--------------|-------------------------------|
| id                    | integer      | primary key                   |
| workout_template_id   | integer      | foreign key                   |
| exercise_id           | integer      | foreign key                   |
| position              | integer      | for ordering                  |
| created_at            | timestamp    |                               |
| updated_at            | timestamp    |                               |

* Represents the exercises and their position within the associated `workout_template`

---

## `exercise_template`

| Column Name           | Data Type          | Details                   |
|-----------------------|--------------------|---------------------------|
| id                    | integer            | primary key               |
| name                  | varchar(255)       |                           |
| exercise_muscle       | exercise_muscle    |                           |
| exercise_resistance   | exercise_resistance|                           |
| is_default            | boolean            | default: false            |
| is_deleted            | boolean            | default: false            |
| created_at            | timestamp          |                           |
| updated_at            | timestamp          |                           |

* `exercise_template` has many `set_templates`
* `exercise_template` can be part of many `workout_templates` through `workout_exercise_template`
* Example: "Bench Press Template"

---

## `set_template`

| Column Name           | Data Type  | Details               |
|-----------------------|------------|-----------------------|
| id                    | integer    | primary key           |
| exercise_template_id  | integer    | foreign key           |
| reps                  | integer    |                       |
| weight                | decimal(4,1)|                       |
| position              | integer    | for ordering          |
| created_at            | timestamp  |                       |
| updated_at            | timestamp  |                       |

* `set_template` belongs to an `exercise_template`

---

## `workout_session`

| Column Name           | Data Type  | Details                       |
|-----------------------|------------|-------------------------------|
| id                    | integer    | primary key                   |
| workout_template_id   | integer    | foreign key                   |
| is_completed          | boolean    | default: false                |
| duration_minutes      | integer    | default: null                 |
| started_at            | timestamp  | default: null                 |
| completed_at          | timestamp  | default: null                 |
| created_at            | timestamp  |                               |
| updated_at            | timestamp  |                               |

* `workout_session` belongs to a `workout_template`
* `workout_session` has many `exercise_templates` through `workout_exercise_session`
* Example: "Push Day: Session 8/12/23"

---

## `workout_exercise_session`

| Column Name           | Data Type  | Details                       |
|-----------------------|------------|-------------------------------|
| id                    | integer    | primary key                   |
| workout_session_id    | integer    | foreign key                   |
| exercise_template_id  | integer    | foreign key                   |
| position              | integer    | for ordering                  |
| created_at            | timestamp  |                               |
| updated_at            | timestamp  |                               |

* Represents the exercises and their position within the associated `workout_session`
* Serves as a bridge between a `workout_session` and the generic `exercise_templates` that are part of that session
* This is where the session sets associated with the specific workout and exercises can be queried from

---

## `exercise_session_set`

| Column Name                   | Data Type  | Details                       |
|-------------------------------|------------|-------------------------------|
| id                            | integer    | primary key                   |
| workout_session_exercise_id   | integer    | foreign key                   |
| reps                          | integer    |                               |
| weight                        | decimal(4,1)|                               |
| position                      | integer    | for ordering                  |
| created_at                    | timestamp  |                               |
| updated_at                    | timestamp  |                               |

* Represents the actual sets done during a workout session for a specific exercise
* The sets are based on the template but are the actual reps and weights used

---

## Enumerations

### `exercise_muscle`

- Chest
- Back
- Legs
- Shoulders
- Arms
- Core
- Cardio

### `exercise_resistance`

- Free Weights
- Machines
- Bodyweight
- Bands
- Cardio Machines

