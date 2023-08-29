# Fitness Log App Schema

## `program`

| Column Name   | Data Type  | Details                           |
|---------------|------------|-----------------------------------|
| id            | integer    | primary key                       |
| name          | string     | not null                          |
| schedule_days | string     | e.g., "Su/M/Tu/W/Th/F/Sa"         |
| created_at    | datetime   | not null                          |
| updated_at    | datetime   | not null                          |

* `program` has many `workout_templates`

---

## `workout_template`

| Column Name   | Data Type  | Details                              |
|---------------|------------|--------------------------------------|
| id            | integer    | primary key                          |
| name          | string     | not null                             |
| program_id    | integer    | not null, foreign key                |
| position      | integer    | for ordering                         |
| created_at    | datetime   | not null                             |
| updated_at    | datetime   | not null                             |

* `workout_template` belongs to a `program`
* `workout_template` has many `workout_sessions`
* `workout_template` has many `exercises` through `workout_template_exercise`

---

## `workout_template_exercise` (Join Table)

| Column Name         | Data Type  | Details                      |
|---------------------|------------|------------------------------|
| id                  | integer    | primary key                  |
| workout_template_id | integer    | not null, foreign key        |
| exercise_id         | integer    | not null, foreign key        |
| created_at          | datetime   | not null                     |
| updated_at          | datetime   | not null                     |

---

## `workout_session`

| Column Name        | Data Type  | Details                              |
|--------------------|------------|--------------------------------------|
| id                 | integer    | primary key                          |
| workout_template_id| integer    | not null, foreign key                |
| is_completed       | boolean    |                                      |
| duration_minutes   | integer    |                                      |
| started_at         | datetime   |                                      |
| completed_at       | datetime   |                                      |
| created_at         | datetime   | not null                             |
| updated_at         | datetime   | not null                             |

* `workout_session` belongs to a `workout_template`
* `workout_session` has many `exercises` through `workout_session_exercise`

---

## `workout_session_exercise` (Join Table)

| Column Name        | Data Type  | Details                      |
|--------------------|------------|------------------------------|
| id                 | integer    | primary key                  |
| workout_session_id | integer    | not null, foreign key        |
| exercise_id        | integer    | not null, foreign key        |
| created_at         | datetime   | not null                     |
| updated_at         | datetime   | not null                     |

---

## `exercise`

| Column Name        | Data Type  | Details                                              |
|--------------------|------------|------------------------------------------------------|
| id                 | integer    | primary key                                          |
| name               | string     | not null                                             |
| exercise_muscle    | enum       | abs, arms, back, chest, legs, shoulders              |
| exercise_resistance| enum       | barbell, body_weight, dumbell, machine               |
| created_at         | datetime   | not null                                             |
| updated_at         | datetime   | not null                                             |

* `exercise` has many `exercise_sets`
* `exercise` can be part of many `workout_templates` and `workout_sessions`

---

## Enums

### `exercise_muscle`

| Value     |
|-----------|
| abs       |
| arms      |
| back      |
| chest     |
| legs      |
| shoulders |

---

### `exercise_resistance`

| Value      |
|------------|
| barbell    |
| body_weight|
| dumbell    |
| machine    |

---

## `exercise_set`

| Column Name        | Data Type  | Details                              |
|--------------------|------------|--------------------------------------|
| id                 | integer    | primary key                          |
| exercise_id        | integer    | not null, foreign key                |
| reps               | integer    |                                      |
| weight             | float      |                                      |
| created_at         | datetime   | not null                             |
| updated_at         | datetime   | not null                             |

* `exercise_set` belongs to an `exercise`

---

## `Schema Visualization`

<img width="1121" alt="Screenshot 2023-08-28 at 6 10 31 PM" src="https://github.com/Mark-Vasquez/Fitness-Log/assets/77997367/eb4c5653-a7df-460f-8902-23e5d948741d">

