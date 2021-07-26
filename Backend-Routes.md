# Backend Routes

## API Routes

### Users

* POST `/api/users` - user sign up
* PUT `/api/users/:id` -updates a user's information
* GET `/api/users/:id` - returns a user
* DELETE `/api/users/:id` - delete a user

### Exercise List

* POST `/api/exerciseList` - create an exercise in the exercise list
* GET `/api/exerciseList` - returns the exercise list
* PUT `/api/exerciseList/:id` - edits an exercise in the exercise list
* GET `/api/exerciseList/:id` - returns a specific exercise from the exercise list
* DELETE `/api/exerciseList/:id` - delete an exercise from the exercise list

### Exercises

* POST `/api/exercise` - create an exercise for your workout
* GET `/api/exercise/:id` - returns an exercise in a workout
* PUT `/api/exercise/:id` - edits an exercise in a workout
* DELETE `/api/exercise/:id` - delete an exercise from a workout

### Workouts

* POST `/api/workout` - create a workout consisting of various exercises
* GET `/api/workout/:id` - returns a workout
* PUT `/api/workout/:id` - edits a workout
* DELETE `/api/workout/:id` - delete a workout

### Tracks

* POST `/api/tracks` - create a track for a workout
* GET `/api/tracks/:id` - returns a track
* PUT `/api/tracks/:id` - edits a track
* DELETE `/api/tracks/:id` - delete a track