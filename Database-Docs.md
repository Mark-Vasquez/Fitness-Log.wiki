Table program { // Example: "Push/Pull/Legs Split"
  id integer [primary key]
  program_name varchar (255)
  schedule_days varchar (255) // Su/M/Tu/W/Th/F/Sa
}
Ref: program.id < workout_template.program_id
// program has many workouts

Table workout_template { // Example: "Push Day"
  id integer [primary key]
  workout_name varchar (255)
  program_id integer
}
// workout_template has many exercises

Table workout_template_exercise {
  id integer [primary key]
  workout_template_id integer
  exercise_id integer
}
Ref: workout_template.id < workout_template_exercise.workout_template_id
Ref: exercise.id < workout_template_exercise.exercise_id


Table workout_session { // Example: "Push Day 8/12/23"
  id integer [primary key]
  workout_name varchar (255)
  program_id integer
  is_completed boolean [default: false]
  duration integer [default: null]
  created_at timestamp [default: null]
  completed_at timestamp [default: null]
}
// workout_session has many exercises

Table workout_session_exercise {
  id integer [primary key]
  workout_session_id integer
  exercise_id integer
}
Ref: workout_session.id < workout_session_exercise.workout_session_id
Ref: exercise.id < workout_session_exercise.exercise_id


Table exercise { // Exmaple: "Bench Press"
  id integer [primary key]
  exercise_name varchar (255)
  exercise_muscle exercise_muscle
  exercise_resistance exercise_resistance
}
Ref: exercise.id < exercise_set.exercise_id
// exercise has many exercise_set
// exercise has many workouts

enum exercise_muscle {
  abs
  arms
  back
  chest
  legs
  shoulders
}

enum exercise_resistance {
  barbell
  body_weight
  dumbell
  machine
}

Table exercise_set {
  id integer [primary key]
  exercise_id integer
  reps integer
  weight decimal (4, 1)
}

