This page houses alternative displays for showing user's current daily nutrition as well as custom food inputs and a log of previously logged food

# Feature List

## `viewMode`
This allows the user to switch between different displays when button is enabled. By calling `{viewMode === 'bars/macros/pie' &&...` the display will change from below the title of the screen to one of three display: Progress Bars, Macros, or Pie Charts

## `progressBar`
The `total.Calories` are made by calling the database and grabbing and summing all calories in daily nutrition and using these values to create a progress bar that uses `totalCalories` / `cals` that was calculated on the nutrition splash screen. The total protein, carbs, and fats is inputted and computes the according percentage of grams per macro in accordance to the users total calories. Below the 4 main nutrients are the progress bars for all minerals and vitamins when the 'see more' button is toggled. 

## `macros`
Simply displays the totals of the user's Calories, Protein, Cars, Fats, and Sugars for the day. 
Below the ones stated above is Fiber, Iron, Potassium, Vitamins A, B6, B12, C, D, and E.

## `PieChart`
The functions `arcPath` and `PieChart` are called to set up how the pie chart will be displayed in terms of y and x axis. In `PieChart` the size as well as the values that are used can be modified. There is one pie chart that pulls the user's `totalCalories` as well as `totalFat`, `totalSugar`, and `totalCarbs' by converting grams to kcals and comparing the values using the constant `slices` inside `PieChart`. There are corresponding labels for each of the slices of the pie chart as well as numerical values under each label. There is also a caption at the top with a key for the pie chart.

## `saveManualEntry`
This function is called when the Add Food button is pressed on the modal on bottom right of the screen. This modal pulls up a text input field for the Food Name and then an Add Value button. This modal contains a series of drop downs for nutrition values. Whatever values arent specified in these drop downs are inputted as zero into `dailyLog` and `historyLog` for later use. 

## `historyLog`
The database table historyLog is called to pull food items that the user has previously inputted through `barcodeScanner` or `saveMaunalEntry` and sorts these foods by date inputted. Within the modal that is pulled up upon pressing the button on the bottom left of the screen are cards that display the previously logged foods as well as the calories, protein, and carbs that correspond with it. 

## `foodhistorydetails`
When food history cards are pressed, a modal will appear showing every nutrient value that was logged for that food item. This includes all val ues scanned by barcode and custom foods in an organized format with "Main Nutrients", "Minerals", and "Vitamins".

## `clearDailyIfNeeded`
This is called every new day that the user logs into he app. When called, `dailyLog` will be cleared. This acts as a clear every 24hrs for daily trackers on nutrition and home screen. 