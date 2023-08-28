# Fitness Log App Database Schema

This documentation outlines the database schema for the Fitness Log app, designed to help users log and track their workouts.

## Table: program

| Column        | Type        | Description                                      |
|---------------|-------------|--------------------------------------------------|
| id (PK)       | integer     | Unique identifier for the workout program.       |
| program_name  | varchar(255)| Name of the workout program.                    |
| schedule_days | varchar(255)| Days when the program is scheduled.             |

## Table: workout_template

| Column        | Type        | Description                                      |
|---------------|-------------|--------------------------------------------------|
| id (PK)       | integer     | Unique identifier for the workout template.      |
| workout_name  | varchar(255)| Name of the workout template.                   |
| program_id    | integer     | Foreign key to associate with a program.         |

## Table: workout_template_exercise

| Column             | Type        | Description                                  |
|--------------------|-------------|----------------------------------------------|
| id (PK)            | integer     | Unique identifier for the template exercise. |
| workout_template_id| integer     | Foreign key linking to workout_template.    |
| exercise_id        | integer     | Foreign key linking to an exercise.         |

## Table: workout_session

| Column         | Type        | Description                                      |
|----------------|-------------|--------------------------------------------------|
| id (PK)        | integer     | Unique identifier for the workout session.       |
| workout_name   | varchar(255)| Name of the workout session.                    |
| program_id     | integer     | Foreign key linking to a program.               |
| is_completed   | boolean     | Indicates if the session is completed. Default: false |
| duration       | integer     | Duration of the session in minutes. Default: null |
| created_at     | timestamp   | Timestamp of session creation. Default: null     |
| completed_at   | timestamp   | Timestamp of session completion. Default: null   |

## Table: workout_session_exercise

| Column               | Type        | Description                                |
|----------------------|-------------|--------------------------------------------|
| id (PK)              | integer     | Unique identifier for the session exercise.|
| workout_session_id   | integer     | Foreign key linking to workout_session.    |
| exercise_id          | integer     | Foreign key linking to an exercise.       |

## Table: exercise

| Column            | Type        | Description                                       |
|-------------------|-------------|---------------------------------------------------|
| id (PK)           | integer     | Unique identifier for the exercise.               |
| exercise_name     | varchar(255)| Name of the exercise.                            |
| exercise_muscle   | exercise_muscle | Enum representing muscle targeted by exercise. |
| exercise_resistance| exercise_resistance | Enum representing exercise resistance type.  |

Enum exercise_muscle values: abs, arms, back, chest, legs, shoulders
Enum exercise_resistance values: barbell, body_weight, dumbell, machine

## Table: exercise_set

| Column        | Type        | Description                                      |
|---------------|-------------|--------------------------------------------------|
| id (PK)       | integer     | Unique identifier for the exercise set.          |
| exercise_id   | integer     | Foreign key linking to an exercise.              |
| reps          | integer     | Number of repetitions in the exercise set.       |
| weight        | decimal(4, 1) | Weight used in the exercise set.                |

* The schema includes tables for workout programs, workout templates, workout template exercises, workout sessions, session exercises, exercises, and exercise sets.
* The workout_template and workout_session tables serve distinct purposes: templates define a pre-defined workout structure, while sessions represent completed workouts.
* The relationships between tables are maintained through foreign key references and allow efficient data retrieval and organization.
* The use of enums for exercise_muscle and exercise_resistance provides a standardized way to categorize exercises by muscle groups and resistance types.

<img width="820" alt="Screenshot 2023-08-28 at 5 47 36 AM" src="https://github.com/Mark-Vasquez/Fitness-Log/assets/77997367/57a040c4-3fd1-49a6-9fe5-eb7aed04d0f9">