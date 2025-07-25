# Barcode Scanner

This screen functions through `BarcodeScannerScreen()`. Allowing users to scan product barcodes to retrieve nutritional information from the FatSecret API and add it to their daily nutrition log.

## Feature List

### `handleBarcodeScanned()` 

Handles barcode scanning using expo-cameras barcode scanning feature by reading any barcodes in the camera view. The barcode is taken in as the list of numbers corresponding to the barcode scanned, it's barcode type is read to check for non EAN-13 format barcodes and then converted to the EAN-13 format required by the FatSecret API to perform a barcode search. Works alongside `searchFatSecretByBarcode()` and `getFoodDetails()` which retrieves the access token for a FatSecret API call to send an authenticated request to the API, returning the food's details and information in json format and printing to the logs. 

If a barcode scan does not pull any data in the request to the API, the user is given the option to either manually search the database for a food item or manually enter the food's nutrition information themselves to be added to their food log. The manual database search is performed by `searchFatSecretByName()` similarly to the barcode search. The manual entry of a food routes the user to the Modal within the nutrition screen.

### `insertIntoDailyLog()`

Responsible for inserting the nutrition information gathered from a barcode scan into the users daily nutrition log database. The function grabs the first serving listed of a food's different servings, with plans to add the option of choosing which serving the user would like to add in the near future. After inserting into the users daily log, `loadDailyTotals()` is called to display to the user all logged information within the users daily nutrition log through the use of a Modal. The Modal can then be exited, `resetScanner()` is called, and a new scan can be performed.

### `handleSignOut()`

Allows the user on press to sign out of their account and routes to the login screen.