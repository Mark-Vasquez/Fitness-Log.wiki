# Fitness Log App Database Schema

## Tables

---

### `program`

| Column Name     | Data Type      | Details                           |
|-----------------|----------------|-----------------------------------|
| id              | integer        | primary key                       |
| name            | varchar(255)   |                                   |
| schedule_days   | varchar(255)   | e.g., "Su,M,Tu,W,Th,F,Sa"         |
| is_deleted      | boolean        | default: false                    |
| created_at      | timestamp      |                                   |
| updated_at      | timestamp      |                                   |

*Example:* "Push/Pull/Legs Split"

`program` has many `workout_templates`.

---

### `workout_template`

| Column Name     | Data Type      | Details                       |
|-----------------|----------------|-------------------------------|
| id              | integer        | primary key                   |
| name            | varchar(255)   |                               |
| program_id      | integer        | foreign key                   |
| position        | integer        |                               |
| is_deleted      | boolean        | default: false                |
| created_at      | timestamp      |                               |
| updated_at      | timestamp      |                               |

*Example:* "Push Day"

`workout_template` has many `exercise_templates`.

`workout_template` has many `workout_sessions`.

---

### `workout_exercise_template`

| Column Name            | Data Type | Details                  |
|------------------------|-----------|--------------------------|
| id                     | integer   | primary key              |
| workout_template_id    | integer   | foreign key              |
| exercise_id            | integer   | foreign key              |
| position               | integer   |                          |
| created_at             | timestamp |                          |
| updated_at             | timestamp |                          |

Represents the exercises and their position within the associated `workout_template`.

---

### `exercise_template`

| Column Name           | Data Type              | Details               |
|-----------------------|------------------------|-----------------------|
| id                    | integer                | primary key           |
| name                  | varchar(255)           |                       |
| exercise_muscle       | exercise_muscle enum   |                       |
| exercise_resistance   | exercise_resistance enum |                      |
| is_default            | boolean                | default: false       |
| is_deleted            | boolean                | default: false       |
| created_at            | timestamp              |                       |
| updated_at            | timestamp              |                       |

*Example:* "Bench Press Template"

`exercise_template` has many `set_templates`.

`exercise_template` can be part of many `workout_templates`.

---

### `set_template`

| Column Name           | Data Type  | Details                       |
|-----------------------|------------|-------------------------------|
| id                    | integer    | primary key                   |
| exercise_template_id  | integer    | foreign key                   |
| reps                  | integer    |                               |
| weight                | decimal(4,1)|                               |
| position              | integer    |                               |
| created_at            | timestamp  |                               |
| updated_at            | timestamp  |                               |

---

### `workout_session`

| Column Name       | Data Type  | Details                       |
|-------------------|------------|-------------------------------|
| id                | integer    | primary key                   |
| workout_template_id | integer   | foreign key                   |
| is_completed      | boolean    | default: false                |
| duration_minutes  | integer    | default: null                 |
| started_at        | timestamp  | default: null                 |
| completed_at      | timestamp  | default: null                 |
| created_at        | timestamp  |                               |
| updated_at        | timestamp  |                               |

*Example:* "Push Day: Session 8/12/23"

`workout_session` has many `exercise_session_templates`.

---

### `workout_exercise_session`

| Column Name             | Data Type | Details                 |
|-------------------------|-----------|-------------------------|
| id                      | integer   | primary key             |
| workout_session_id      | integer   | foreign key             |
| exercise_template_id    | integer   | foreign key             |
| position                | integer   |                         |
| created_at              | timestamp |                         |
| updated_at              | timestamp |                         |

`workout_exercise_session` has many `exercise_session_sets`.

---

### `exercise_session_set`

| Column Name                  | Data Type  | Details               |
|-----------------------------|------------|-----------------------|
| id                          | integer    | primary key           |
| workout_session_exercise_id | integer    | foreign key           |
| reps                        | integer    |                       |
| weight                      | decimal(4,1)|                       |
| position                    | integer    |                       |
| created_at                  | timestamp  |                       |
| updated_at                  | timestamp  |                       |

---

## Enumerations

### `exercise_muscle`

- abs
- arms
- back
- chest
- legs
- shoulders

---

### `exercise_resistance`

- barbell
- body_weight
- dumbbell
- machine
- other
