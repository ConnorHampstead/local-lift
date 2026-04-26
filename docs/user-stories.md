# Local Lift User Stories

"User can..."

## v1

### Workout execution
- Start a workout from blank state
- Start a workout from a saved routine
- Add new exercises to current workout
- Rearrange exercises in current workout
- Remove exercises from current workout
- Add sets to an exercise in current workout
- Reorder sets within an exercise during a workout
- Delete a set during a workout
- Copy a previous set's values as a starting point (duplicate set)
- Mark a set as complete during a workout
- Mark a completed set as uncomplete during a workout
- Edit a completed set's values during a workout
- Designate set as one of: warmup, normal, dropset, failure
- Designate exercise as one of: normal, superset
- Add supersets to current workout
- Reorder exercises within a superset or break an exercise out of a superset
- Add a rest timer after finishing a set
- Add/remove time from rest timer as it is ticking down
- Add tempo (x-x-x-x notation) to a set
- Set tempo for all sets within an exercise in a workout
- Pause/resume workout timer
- View previous session's performance for the same exercise during a workout
- Add note to a full workout
- Add note to an exercise within a workout
- Add note to a set within a workout
- Name their workout
- Mark a workout as complete
- Discard a workout in progress

### Exercise library
- Create new exercises
- Edit an existing exercise
- Archive/hide an exercise (soft delete)
- Delete an existing exercise (hard delete with confirmation)
- Name exercises
- Add descriptions to exercises
- Add muscles to exercise
- Add muscle groups to exercise
- Add/edit muscle roles (primary/secondary/stabiliser)
- Specify whether an exercise is unilateral by default
- Specify equipment type (barbell, dumbbell, cable, machine, bodyweight, kettlebell, band, other)
- Add custom equipment types
- Set default laterality per exercise
- Set default input mode per exercise
- Set default rest timer per exercise
- Set default tempos for exercises
- Set default set type per exercise
- Search exercises by name
- Filter exercises by muscle when browsing
- Filter exercises by muscle group when browsing
- Mark exercises as favourites

### Routines
- Create and save a workout routine consisting of exercises
- Edit an existing routine
- Delete a routine
- Duplicate a routine
- Name their routine
- Reorder exercises within a routine
- Duplicate an exercise within a routine
- Add sets to an exercise in a routine
- Set default set/reps/weight targets per exercise in a routine
- Set default rest timer per exercise in a routine
- Organise routines into programs, folders, or tags

### History and stats
- View workout history
- View past workout in detail
- Edit a completed workout
- Delete a past workout
- Duplicate a past workout as a new session
- Search/filter workout history by date, exercise, name, program, routine tag, or folder
- View total volume per workout in history list
- View exercise history
- View exercise stats within any timeframe (default to all-time)
- View PRs per exercise
- View volume over time per exercise
- View volume over time per muscle group
- View volume over time per muscle
- View frequency stats (muscles, muscle groups, exercises, routines)

### Data management
- Export all data as CSV
- Import data from CSV
- Choose to overwrite or skip matching data during import
- Export a single workout
- Undo a recent delete for routines, workouts, or exercises
- Clear all data (factory reset with confirmation)
- Set automatic backup period (CSV file saved to device files every x period, or every workout, or every x workouts...)
- Set retention rules for backups

### Settings
- Set weight unit (kg/lbs)
- Set distance unit (km/miles/meters)
- Set default rest timer for all exercises
- Set default input mode (totalLoad/perSide) globally
- Set default set type globally
- Toggle dark/light mode or follow system
- Set 3 UI colours (primary, secondary, accent)
- Set 2 text colours (primary, secondary)
- Toggle rest timer sound
- Toggle rest timer vibration

## v2

- Generate a heatmap for their body based on volume
- Generate a symmetric-strength-style heatmap based on strength standards and bodyweight
- Enter their bodyweight
- Enter their sex
- Import CSVs from other workout apps to get exercise history

## v3

- Generate a 'wrapped' summary for a particular timeframe
- Generate a shareable image showing workout data (PRs, exercises, total weight lifted, etc.)

## Intentionally out of scope (forever)

- Connecting to Apple Health
- Any data storage on a server
- Any user account management
- Social features, sharing, leaderboards
- Ads, in-app purchases, paywalls