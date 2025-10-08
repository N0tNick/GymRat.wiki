# `(tabs)/_layout.jsx`
This layout file contains the logic used for the navigation bar which is rendered above the rest of the main app screens. This file contains a custom navigation bar using `MaterialTopTabNavigator` to achieve the swipeable effect.

## Function List
### `TabBarIcon({ focused, selected, unselected })`
The `TabBarIcon` function rendered each icon within the navigation bar which takes in a boolean value to check whether the screen corresponding to the icon is selected or not. The paths to each unselected and selected icon are also parameters.

### `CustomTabBar({ state, descriptors, navigation })`
The `CutomTabBar` function takes in the props of the `MaterialTopTabBar`, and controls the actual rendering of the navigation bar and its icons.

### `TabLayout()`
The `TabLayout` function is what controls the execution of the functions specified above. This function returns the `Tab.Navigator` with each `Tab.Screen` being its children.