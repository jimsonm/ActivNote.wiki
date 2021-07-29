# Backend Routes

## API Routes

### Users

* POST `/api/users` - user sign up
* PUT `/api/users/:id` -updates a user's information
* GET `/api/users/:id` - returns a user
* DELETE `/api/users/:id` - delete a user

### Exercises

* POST `/api/exercise` - create an exercise
* GET `/api/exercise/all/:userId` - returns all exercises
* PUT `/api/exercise/:id` - edits an exercise
* GET `/api/exercise/:id` - returns a specific exercise
* DELETE `/api/exercise/:id` - delete an exercise

### Exercise Details

* POST `/api/activity` - create details for a exercise
* GET `/api/activity/:id` - returns the details an exercise
* PUT `/api/activity/:id` - edits the details of an exercise
* DELETE `/api/activity/:id` - delete the details of an exercise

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