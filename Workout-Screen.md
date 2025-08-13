This screen functions through `WorkoutScreen()`. Allowing users to access the extensive list of exercises and create workout templates.
## `workout.jsx` Function List
### `renderItem = ({ item })` (exercise list)
Helper function that renders each item within the `FlatList` component of the exercise list modal. This function grabs the data from `exercises.json` and `schema.json` and renders each exercise as an item within the exercise list.
### `applyFilters = (muscle, equipment)`
This function filters the exercise data that is displayed within the exercise list.
### `renderFilterItem = (filterType)`
Renders each filter option button using `schema.json`
### `displayInstructions = (instructions)`
Takes in the instructions from `schema.json` for a selected exercise and formats and returns it. 
## `createTemplate.jsx` Function List
### `ExerciseSetComponent = ({ index, itemId })`
Handles the displaying and changing of the individual sets of a workout template.
### `handleAddSets = (itemId)`
Handles the feature of adding sets of an exercise within a users template creation.
### `renderItem = ({ item })` (template creation)
Helper function that renders each exercise within the `FlatList` component of the template creation screen.
