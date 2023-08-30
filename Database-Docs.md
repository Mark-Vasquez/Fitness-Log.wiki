# Fitness Log App Database Schema

## Tables

---

### `program`

| Column Name     | Data Type      | Details                             |
|-----------------|----------------|-------------------------------------|
| id              | integer        | primary key, non-null               |
| name            | varchar(255)   | non-null                            |
| schedule_days   | varchar(255)   | e.g., "Su,M,Tu,W,Th,F,Sa", non-null |
| is_deleted      | boolean        | default: false, non-null            |
| created_at      | timestamp      | non-null                            |
| updated_at      | timestamp      | non-null                            |

*Example:* "Bodybuilding Program"

* `program` has many `workout_templates`

---

### `workout_template`

| Column Name     | Data Type      | Details                            |
|-----------------|----------------|------------------------------------|
| id              | integer        | primary key, non-null              |
| name            | varchar(255)   | non-null                           |
| program_id      | integer        | foreign key, non-null              |
| position        | integer        | non-null                           |
| is_deleted      | boolean        | default: false, non-null           |
| created_at      | timestamp      | non-null                           |
| updated_at      | timestamp      | non-null                           |

*Example:* "Chest Day"

`workout_template` has many `exercise_templates` through `workout_exercise_templates`

`workout_template` has many `workout_sessions`

---

### `workout_exercise_template` (Join Table)

| Column Name            | Data Type | Details                        |
|------------------------|-----------|--------------------------------|
| id                     | integer   | primary key, non-null          |
| workout_template_id    | integer   | foreign key, non-null          |
| exercise_id            | integer   | foreign key, non-null          |
| position               | integer   | non-null                       |
| created_at             | timestamp | non-null                       |
| updated_at             | timestamp | non-null                       |

Represents the exercises and their position within the associated `workout_template`.

---

### `exercise_template`

| Column Name           | Data Type               | Details                    |
|-----------------------|-------------------------|----------------------------|
| id                    | integer                 | primary key, non-null      |
| name                  | varchar(255)            | non-null                   |
| exercise_muscle       | exercise_muscle enum    | non-null                   |
| exercise_resistance   | exercise_resistance enum| non-null                   |
| is_default            | boolean                 | default: false, non-null  |
| is_deleted            | boolean                 | default: false, non-null  |
| created_at            | timestamp               | non-null                   |
| updated_at            | timestamp               | non-null                   |

*Example:* "Bench Press Template"

`exercise_template` has many `set_templates`.

`exercise_template` can be part of many `workout_templates`.

---

### `set_template`

| Column Name           | Data Type  | Details                        |
|-----------------------|------------|--------------------------------|
| id                    | integer    | primary key, non-null          |
| exercise_template_id  | integer    | foreign key, non-null          |
| reps                  | integer    | non-null                       |
| weight                | decimal(4,1)| non-null                       |
| position              | integer    | non-null                       |
| created_at            | timestamp  | non-null                       |
| updated_at            | timestamp  | non-null                       |

---

### `workout_session`

| Column Name       | Data Type  | Details                                |
|-------------------|------------|----------------------------------------|
| id                | integer    | primary key, non-null                  |
| workout_template_id | integer   | foreign key, non-null                  |
| is_completed      | boolean    | default: false, non-null               |
| duration_minutes  | integer    | nullable                               |
| started_at        | timestamp  | nullable, default: null                |
| completed_at      | timestamp  | nullable, default: null                |
| created_at        | timestamp  | non-null                               |
| updated_at        | timestamp  | non-null                               |

*Example:* "Push Day: Session 8/12/23"

`workout_session` has many `exercise_session_templates`.

---

### `workout_exercise_session` (Join Table)

| Column Name             | Data Type | Details                          |
|-------------------------|-----------|----------------------------------|
| id                      | integer   | primary key, non-null            |
| workout_session_id      | integer   | foreign key, non-null            |
| exercise_template_id    | integer   | foreign key, non-null            |
| position                | integer   | non-null                         |
| created_at              | timestamp | non-null                         |
| updated_at              | timestamp | non-null                         |

`workout_exercise_session` has many `exercise_session_sets`.

---

### `exercise_session_set`

| Column Name                  | Data Type  | Details                    |
|-----------------------------|------------|----------------------------|
| id                          | integer    | primary key, non-null      |
| workout_session_exercise_id | integer    | foreign key, non-null      |
| reps                        | integer    | non-null                   |
| weight                      | decimal(4,1)| non-null                   |
| position                    | integer    | non-null                   |
| created_at                  | timestamp  | non-null                   |
| updated_at                  | timestamp  | non-null                   |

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