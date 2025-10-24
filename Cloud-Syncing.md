Cloud syncing is a created component titled `syncUser.jsx`. It is imported into the login screen where upon user login, if they are an existing user in the firebase it will import any non-existing values in the local SQLite database from the firebase database. This feature is important for users who need their data fetched onto a new device or uninstalling the app.

## Sync Firestore to SQLite

This function within the `syncUser.jsx` file takes in the logged in users `firestoreUserId`, creates a collection of all of the collections stored for a firebase user:
```
const collectionsToSync = [
    'customExercises',
    'historyLog',
    'userStats',
    'workoutLog',
    'workoutTemplates',
    'userStreaks',
  ];
```
then runs through each collection checking if an entry in the firebase exists in the SQLite. If an entry does not, the data for that firebase entry will be copied over to the SQLite database for the user to use within their app.

Example usage:

```
for (const col of collectionsToSync) {
    case 'customExercises': {
        const exists = await db.getFirstAsync(
        'SELECT id FROM customExercises WHERE name = ? AND user_id = ?',
         [data.name, userId]
    );
    if (!exists) { .... add it }

for each collection (table in firebase)
```

