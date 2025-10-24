This screen functions through `WorkoutScreen()`. Allowing users to access the extensive list of exercises, create and edit workout templates, create custom exercises, and start workouts.
## `workout.jsx` Function List
### `renderItem = ({ item })` (exercise list)
Helper function that renders each item within the `FlatList` component of the exercise list modal. This function grabs the data from `exercises.json` and `schema.json` and renders each exercise as an item within the exercise list.

### `applyFilters = (muscle, equipment)`
This function filters the exercise data that is displayed within the exercise list.

### `renderFilterItem = (filterType)`
Renders each filter option button using `schema.json`

### `displayInstructions = (instructions)`
Takes in the instructions from `schema.json` for a selected exercise and formats and returns it. 

### `renderTemplate = ({ item })`
The `renderTemplate` function takes in a workout template (either preset or custom template) and is responsible for rendering each template within the `SectionList` or `FlatList` depending on whether the user has created any custom workouts. This function parses the data within the template and displays a maximum of three exercises per template within a `TouchableOpacity`. When these templates are pressed, a modal prompt will open asking if the user wants to start the workout.

## `createTemplate.jsx` Function List
### `ExerciseSetComponent = ({ index, itemId })`
Handles the displaying and changing of the individual sets of a workout template.
### `handleAddSets = (itemId)`
Handles the feature of adding sets of an exercise within a users template creation.
### `renderItem = ({ item })` (template creation)
Helper function that renders each exercise within the `FlatList` component of the template creation screen.
## `ongoingWorkout.jsx` 
This file keeps track of if a there is an ongoing workout. Specifically, it saves a boolean value (`isOngoingWorkout`) and the specefic workout template of the ongoing workout.
## `WorkoutModal.jsx` (Component)
`WorkoutModal` is a component that takes a state variable and its setState (`workoutModal` and `setWorkoutModal`), the workout `template` of the ongoing workout, and a `finishWorkout` function that executes when the user finishes a workout.
### `WorkoutModal` Function List
### `startStopwatch`, `pauseStopwatch`, `resetStopwatch`
These functions start, pause, and resets the workout timer.
### `handleSetChange = (exerciseIdx, setIdx, field, value)`
This is a heper function used by the renderItem that updates the weight and rep values inputted by a user during an ongoing workout.
### `renderItem = ({ item, index: exerciseIdx })`
This renderItem used by a `FlatList` renders the exercises and sets from the workout template
### `saveUpdatedWorkout = async ()`
Overrides the workout template with the updated values from a workout
## `exerciseCreationModal.jsx` (Component)
This modal is where the user can create custom exercises. Takes in a state variable and its setState (`visibility` and `setVisibility`).
### `exerciseCreationModal.jsx` Function List
### `saveExercise = async ()`
Saves the user created exercise to the local database when the user finishes creating their custom exercise.

## `editTemplate.jsx`
The `editTemplate` screen is where the user edits their workout template (obviously). After the user finishes editing their template, their changes will overwrite the secificed template within the database.
### `editTemplate.jsx` Function List
### `saveUpdatedWorkout = async ()`
This function creates combines all workout changes into a `newTemplateObj` and saves that object to the database with the original template id.
### `updateWorkoutTemplateInFirestore = async (userId, name, updatedExercises)`
Helper function that takes in the userId, new template name, and the new template data, and saves the edited template to firebase.
### `deleteExercise = (exercise)`
This function takes in the exercise object to be deleted from the workout template. It searches the list of exercises being rendered within the list and once the desired exercise is found, it is deleted.
### `handleAddSets = (exerciseId)`
Updates the rendered and unrendered exercises by searching for the exercise specific to add a set to that exercise.
### `handleWeightInput = (newWeight, exerciseId, setIndex)` and `handleRepsInput = (newReps, exerciseId, setIndex)`
Similar to the previous function, these update the unrendered updated exercise array with the new sets and reps inputted by the user.
### `renderItem = ({ item, drag })`
This function is responsible for rendering each exercise on the screen.

