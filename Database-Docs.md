# Fitness Log App Database Schema

## Tables

---

### `program`

| Column Name     | Data Type      | Details                             |
|-----------------|----------------|-------------------------------------|
| id              | integer        | primary key, non-null               |
| name            | varchar(255)   | non-null                            |
| schedule_days   | varchar(255)   | e.g., "Su,Mo,Tu,We,Th,Fr,Sa", non-null |
| is_selected     | boolean        | default: false, non-null            |
| rest_duration_seconds | integer  | default: 90, non-null            |
| created_at      | timestamp      | non-null                            |
| updated_at      | timestamp      | non-null                            |

*Example:* "Bodybuilding Program"

A `program` has many `workout_templates`

---

### `workout_template`

| Column Name     | Data Type      | Details                            |
|-----------------|----------------|------------------------------------|
| id              | integer        | primary key, non-null              |
| name            | varchar(255)   | non-null                           |
| program_id      | integer        | foreign key, non-null              |
| position        | integer        | non-null                           |
| created_at      | timestamp      | non-null                           |
| updated_at      | timestamp      | non-null                           |

*Example:* "Chest Day"

A `workout_template` has many `exercise_templates` through `workout_template_exercise`

---

### `workout_template_exercise`

| Column Name            | Data Type | Details                        |
|------------------------|-----------|--------------------------------|
| [workout_template_id, position]| integer   | composite primary key, non-null  |
| workout_template_id    | integer   | foreign key, non-null          |
| exercise_template_id   | integer   | foreign key, non-null          |
| position               | integer   | non-null                       |
| created_at             | timestamp | non-null                       |
| updated_at             | timestamp | non-null                       |

Represents the template exercises and their position within the associated workout_template

---

### `exercise_template`

| Column Name           | Data Type               | Details                    |
|-----------------------|-------------------------|----------------------------|
| id                    | integer                 | primary key, non-null      |
| name                  | varchar(255)            | non-null                   |
| exercise_muscle       | exercise_muscle enum    | non-null                   |
| exercise_resistance   | exercise_resistance enum| non-null                   |
| is_default            | boolean                 | default: false, non-null   |
| created_at            | timestamp               | non-null                   |
| updated_at            | timestamp               | non-null                   |

*Example:* "Bench Press Template"

`exercise_template` has many `set_templates`

`exercise_template` has many `workout_templates`

*Note:* Make sure to cascade delete the workout_template_exercises and set_templates associated

---

### `set_template`

| Column Name           | Data Type  | Details                        |
|-----------------------|------------|--------------------------------|
| id                    | integer    | primary key, non-null          |
| exercise_template_id  | integer    | foreign key, non-null          |
| goal_reps             | integer    | non-null                       |
| weight_in_lbs         | integer    | non-null                       |
| position              | integer    | non-null                       |
| created_at            | timestamp  | non-null                       |
| updated_at            | timestamp  | non-null                       |

Many `set_templates` belong to an `exercise_template`

---

### `workout_session`

| Column Name       | Data Type  | Details                                |
|-------------------|------------|----------------------------------------|
| id                | integer    | primary key, non-null                  |
| name              | varchar(255) | non-null                              |
| is_completed      | boolean    | default: false, non-null               |
| duration_minutes  | integer    | default: null                          |
| started_at        | timestamp  | default: null                          |
| completed_at      | timestamp  | default: null                          |
| created_at        | timestamp  | non-null                               |
| updated_at        | timestamp  | non-null                               |

*Example:* "Chest Day: Session 8/12/23"

`workout_session` has many `workout_session_exercises`

*Note:* Copies from the workout_template to create an instance of a workout

---

### `workout_session_exercise`

| Column Name       | Data Type  | Details                                |
|-------------------|------------|----------------------------------------|
| id                | integer    | primary key, non-null                  |
| workout_session_id| integer    | foreign key, non-null                  |
| name              | varchar(255) | non-null                              |
| position          | integer    | non-null                               |
| created_at        | timestamp  | non-null                               |
| updated_at        | timestamp  | non-null                               |

Many `workout_session_exercises` belong to a `workout_session`

`workout_session_exercise` has many `workout_session_exercise_sets`

*Note:* Copies from the exercise_template to create an instance of a exercise

---

### `workout_session_exercise_set`

| Column Name                  | Data Type  | Details                    |
|-----------------------------|------------|----------------------------|
| id                          | integer    | primary key, non-null      |
| workout_session_exercise_id | integer    | foreign key, non-null      |
| goal_reps                   | integer    | non-null                   |
| completed_reps              | integer    | default: 0                 |
| weight_in_lbs               | integer    | non-null                  |
| position                    | integer    | non-null                   |
| created_at                  | timestamp  | non-null                   |
| updated_at                  | timestamp  | non-null                   |

Many `workout_session_exercise_sets` belong to a `workout_session_exercise`

*Note:* Copies from the set_template to create an instance of a set

---

## Enums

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

---

## Schema Visualization

<img width="1142" alt="Screenshot 2023-09-01 at 5 24 34 AM" src="https://github.com/Mark-Vasquez/Fitness-Log/assets/77997367/f33bfcf7-a391-40e1-9243-b578f5660165">