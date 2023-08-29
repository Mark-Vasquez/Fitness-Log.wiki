# Fitness Log App Schema

## Table: program
This table stores the primary programs that users create, like "Push/Pull/Legs Split".

- `id`: Primary key.
- `name`: The name of the program.
- `schedule_days`: The days the program is scheduled for, e.g., "Su/M/Tu/W/Th/F/Sa".
- `created_at`: The timestamp when the program was created.
- `updated_at`: The timestamp of the last update to the program.

Relationships:
- A `program` has many `workout_templates`.

---

## Table: workout_template
This table represents the different templates users can set for a program, like "Push Day".

- `id`: Primary key.
- `name`: The name of the workout template.
- `program_id`: Foreign key referencing the program this template belongs to.
- `position`: A number to order the templates.
- `created_at`: The timestamp when the workout template was created.
- `updated_at`: The timestamp of the last update to the workout template.

Relationships:
- A `workout_template` belongs to a `program`.
- A `workout_template` has many `workout_sessions`.
- A `workout_template` has many `exercises` through `workout_template_exercise`.

---

## Table: workout_template_exercise
A join table to associate `workout_template` with `exercise`.

- `id`: Primary key.
- `workout_template_id`: Foreign key referencing the associated workout template.
- `exercise_id`: Foreign key referencing the associated exercise.
- `created_at`: The timestamp when the association was created.
- `updated_at`: The timestamp of the last update to the association.

---

## Table: workout_session
This table records individual workout sessions users have, like "Push Day 8/12/23".

- `id`: Primary key.
- `workout_template_id`: Foreign key referencing the template this session is based on.
- `is_completed`: A boolean indicating if the session was completed.
- `duration_minutes`: Duration of the workout in minutes.
- `started_at`: Timestamp when the session started.
- `completed_at`: Timestamp when the session was completed.
- `created_at`: Timestamp when the session was created.
- `updated_at`: Timestamp of the last update to the session.

Relationships:
- A `workout_session` belongs to a `workout_template`.
- A `workout_session` has many `exercises` through `workout_session_exercise`.

---

## Table: workout_session_exercise
A join table to associate `workout_session` with `exercise`.

- `id`: Primary key.
- `workout_session_id`: Foreign key referencing the associated workout session.
- `exercise_id`: Foreign key referencing the associated exercise.
- `created_at`: The timestamp when the association was created.
- `updated_at`: The timestamp of the last update to the association.

---

## Table: exercise
This table contains individual exercises, like "Bench Press".

- `id`: Primary key.
- `name`: The name of the exercise.
- `exercise_muscle`: The primary muscle group targeted by the exercise.
- `exercise_resistance`: The type of resistance used in the exercise, e.g., barbell.
- `created_at`: The timestamp when the exercise was created.
- `updated_at`: The timestamp of the last update to the exercise.

Enumerations:
- `exercise_muscle`: abs, arms, back, chest, legs, shoulders.
- `exercise_resistance`: barbell, body_weight, dumbell, machine.

Relationships:
- An `exercise` has many `exercise_sets`.
- An `exercise` can be part of many `workout_templates` and `workout_sessions`.

---

## Table: exercise_set
This table defines the sets for exercises, including reps and weights.

- `id`: Primary key.
- `exercise_id`: Foreign key referencing the associated exercise.
- `reps`: Number of repetitions for this set.
- `weight`: Weight to be used for this set.
- `created_at`: The timestamp when the set was defined.
- `updated_at`: The timestamp of the last update to the set.

Relationships:
- An `exercise_set` belongs to an `exercise`.