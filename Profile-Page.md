This is mostly a page to house the components needed for the profile page. The important components on this page currently are the Profile Icon and the SettingsWheel

# Features

## Profile Icon
This currently opens a modal when pressed but no functionality is implemented for setting up the icon or change the icon.

## Settings Wheel
The settings wheel is a modal that contains general user settings and account buttons

renderMore()
Houses the icon for the settings wheel when it is displaying on the profile page

openSidebar()
Controls animating sideBarTranslateX to bring the modal on screen

closeSidebar()
Controls animating sideBarTranslateX to bring the modal off screen

passResetModal()
view containing input fields to enter old and new pass and to call the password reset function

accountModal()
the view for the buttons pertaining to the user's account, those being 
* Log out
* Delete account
* Re-do onboarding

renderSidebar()
Houses the sidebar itself as well as the input fields within them <br />
This includes <br />
* Settings Wheel Icon<br />
* UserSettingsTab<br />
* UserStatsTab<br />
* UserGoalsTab<br />
* User Sign Out button<br />


## TopTab()
The toptab is imported from a component package called UI Kitten, to initialize it use 

```
<TabView> //Component to initialize the top tab with
    <Tab> //Creates each individual tab inside the <TabView> wrapper
        <Layout> //Works like a View component
            ...your code
        <Layout>
    <Tab>
<TabView>
```


## Calendar
This was imported directly from 'react-native'calendars'
Documentation can be found here: https://wix.github.io/react-native-calendars/docs/Components/Calendar
### onPress(() => {})
-upon pressing a day on the calendar the workout and food inputs logged are fetched and displayed in a modal

## Exercise Goals
This code was re-used from the exercise list that appears on the workout page. The difference in this is that whenever an exercise is clicked
a new modal appears to log weight and reps for that specific exercise.

## weightHistoryLineChart
This was created using a package from 'react-native-gifted-charts'

### fetchWeightHistory()
-The weight history is fetched and filtered to only grab the weights logged this week.
```
.filter()
    -using a defined start and end of week date, only values on and within those two are used
.map():
    -the date and weight are mapped to a new array as { value: weight, label: date } 
```
## Modals & Touchables
```
The different modals opened in the body tab
export const ExmpModal = ({ isVisible, onClose}) => {
    return (
        <Modal>
        
        <Modal>
    )
} 
```

isVisible and onClose are included are constraints so when they're imported into the toptab page they can be opened independently from each other

### Modals for the question marks
-QuestionModal1 -For BodyFat
-QuestionModal2 -For BMI
-QuestionModal3 -For BMR

### Modals for inputting values
-WeightTouchable
-GoalWeightTouchable
-BodyFatTouchable
-BMRTouchable

