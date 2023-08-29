# Fitness Log App Schema

## `program`

| Column Name   | Data Type  | Details                           |
|---------------|------------|-----------------------------------|
| id            | integer    | primary key                       |
| name          | varchar(255)| not null                         |
| schedule_days | varchar(255)| e.g., "Su,M,Tu,W,Th,F,Sa"         |
| created_at    | timestamp  | not null                          |
| updated_at    | timestamp  | not null                          |

* `program` has many `workout_templates`
* Example: "Bodybuilding Split"

---

## `workout_template`

| Column Name   | Data Type  | Details                              |
|---------------|------------|--------------------------------------|
| id            | integer    | primary key                          |
| name          | varchar(255)| not null                             |
| program_id    | integer    | not null, foreign key                |
| position      | integer    | for ordering                         |
| created_at    | timestamp  | not null                             |
| updated_at    | timestamp  | not null                             |

* `workout_template` belongs to a `program`
* `workout_template` has many `workout_sessions`
* `workout_template` has many `exercises` through `workout_template_exercise`
* Example: "Chest Day Template"

---

## `workout_template_exercise` (Join Table)

| Column Name         | Data Type  | Details                      |
|---------------------|------------|------------------------------|
| id                  | integer    | primary key                  |
| workout_template_id | integer    | not null, foreign key        |
| exercise_id         | integer    | not null, foreign key        |
| position            | integer    | not null, foreign key        |
| created_at          | timestamp  | not null                     |
| updated_at          | timestamp  | not null                     |

* When an exercise is added to the workout template
* Represents the exercises and their position within the associated template

---

## `workout_session`

| Column Name        | Data Type  | Details                              |
|--------------------|------------|--------------------------------------|
| id                 | integer    | primary key                          |
| workout_template_id| integer    | not null, foreign key                |
| is_completed       | boolean    | default: false                       |
| duration_minutes   | integer    | default: null                        |
| started_at         | timestamp  | default: null                        |
| completed_at       | timestamp  | default: null                        |
| created_at         | timestamp  | not null                             |
| updated_at         | timestamp  | not null                             |

* `workout_session` belongs to a `workout_template`
* `workout_session` has many `exercises` through `workout_session_exercise`
* Example: "Chest Day: 8/12/22"

---

## `workout_session_exercise` (Join Table)

| Column Name        | Data Type  | Details                      |
|--------------------|------------|------------------------------|
| id                 | integer    | primary key                  |
| workout_session_id | integer    | not null, foreign key        |
| exercise_id        | integer    | not null, foreign key        |
| position           | integer    | not null, foreign key        |
| created_at         | timestamp  | not null                     |
| updated_at         | timestamp  | not null                     |

* When an exercise is added to the workout_session
* Represents the exercises and their position within the associated session

---

## `exercise`

| Column Name        | Data Type        | Details                                  |
|--------------------|------------------|------------------------------------------|
| id                 | integer          | primary key                              |
| name               | varchar(255)     | not null                                 |
| exercise_muscle    | enum             | exercise_muscle                          |
| exercise_resistance| enum             | exercise_resistance                      |
| is_default         | boolean          | default: false                           |
| created_at         | timestamp        | not null                                 |
| updated_at         | timestamp        | not null                                 |

* `exercise` has many `exercise_sets`
* `exercise` can be part of many `workout_templates` and `workout_sessions` through `workout_template_exercise` and `workout_session_exercise`, respectively
* `is_default = true` are popular exercises that cannot be deleted by users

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
| dumbbell   |
| machine    |
| other      |

---

## `exercise_set`

| Column Name        | Data Type  | Details                              |
|--------------------|------------|--------------------------------------|
| id                 | integer    | primary key                          |
| exercise_id        | integer    | not null, foreign key                |
| reps               | integer    | default: 0                           |
| weight             | decimal(4,1)| default: 0.0                         |
| created_at         | timestamp  | not null                             |
| updated_at         | timestamp  | not null                             |

* `exercise_set` belongs to an `exercise`

---

## Schema Visualization

![Schema](https://github.com/Mark-Vasquez/Fitness-Log/assets/77997367/eb4c5653-a7df-460f-8902-23e5d948741d)
