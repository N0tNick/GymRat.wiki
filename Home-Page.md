
This screen functions through `HomeScreen()`. Being the first page users see upon logging in, it showcases the users current daily tasks, any logged nutrition, and a weekly calendar to showcase any previous logged days.

## Feature List

### `handleAddEvent()` 

Does the handling of data when a user presses the `Add Task` button under their daily tasks. This function will create a newEvent containing the date, name, and time of the event after the user has inputted the required information into the `Add Task` Modal. This new task will then be displayed under your daily tasks chronologically to the day's time.

### `loadTotalsForDate(date)`

This function calls the database to load any totals of the inputted date for the macros of calories, protein, carbs, and fats from the dailyNutritionLog table. This data is used to display the current days logged foods in the Nutrition Rundown as well as displaying previous days nutrition logs for the weekly calendar.

### Daily Tasks

Displays the users daily tasks by first requesting access to the users Calendar data through `expo-calendar` and the request `Calendar.requestCalendarPermissionsAsync()`. This functions both on IOS and Android to take any data within the users primary calendar app, store them in a constant labelled todaysEvents, and display the title of the task as well as the time of the task within the table. This feature streamlines the user experience so they can stay on top of their daily goals.

### Nutrition Rundown

Uses the values of the users dailyTotals from progressing through the nutrition splash screen along with the total values of the macros taken from `loadTotalsForDate(date)` when the days date is inputted and computes the according percentage of grams per macro in accordance to the users total calories. These values then fill up a percentage of bars to visually display to the user how close they are to reaching their nutrition goals for the day.

### Weekly Calendar

The weekly calendar shows interactable days, matching to the days of the week and their correct dates, that when tapped will display any previously logged food or workout for that day in the week. If data was logged on a day the calendar will also show an indicator (green dot) for the user to see that they did log nutrition or a workout (red dot) on that day. If no food was logged on a day, the indicator will not be visible as well as tapping on a day will show a message displaying "No food logged this day". Similarly, if a workout was not logged or finished on a day, it will display "No workout logged today."

### Nutrition Summary

Displays the users' current calories for the day and a button that will bring up the same modal from nutrition page to add custom food. 

### `const allModules`

Contains some styles and logic for Nutrition Rundown, Tasks, Weekly, and Nutrition Summary. Also contains the rendering for each draggable item

### `DraggableFlatList`

Allow for a press and hold feature to move modules on home screen. 

### Customize Modal

Modal on the bottom left of the home screen will allow a modal to select / deselect any modules