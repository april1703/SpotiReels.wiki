# Settings
The settings component manages user preferences, account settings, and password changes. It provides functionality for updating the app's theme (dark/light mode), changing the user's password, and logging out and clearing authentication data. 

The React component handles both UI and backend logic for user perferences and password management. 

## Key Features
1. Password Management
  * Allows users to change their current password.
  * Validates password inputs i.e. matching confirmation, non-empty fields
  * Sends a `POST` resquest to `/changePassword`
2. Theme Management
  * Toggles between dark and light themes.
  * Sends a `POST` request to `/changeLightingMode` to sync preference with the backend
3. Logout
  * Provides a logout button
  * Calls `logout()` to clear tokens and reset the app state.

### Default Settings
```
const defaultSettings = {
    theme: "dark",
    allowExplicit: true,
    autoplayPreview: true,
};
```

### Dependencies
* React-Hooks: `useState`, `useEffect`, and `useMemo`
* React-Bootstrap - for layout and UI components 
* Custom backend API endpoints:
  * `POST /changePassword`
  * `POST /changeLightingMode`

### Functions
* `readSettings()` - Reads and parses stored settings from `localStorage`. 
  * If no settings exists or parsing fail, it goes back to default.
* `writeSettings(data) - Writes user settings to `localStorage
* `logout()` - Clears all authentication tokens and user data, then redirects to the login page. 

### Event Handlers 
`handleSubmit(event)`
* Prevents form default submission
* Validates user input for the password fields.
* Sends `POST` request to `htttp://localhost:3001/changePassword`
* Handles response codes (200, 403, 404, 500)

`onChange(event)`
* Updates the `formData` variable as user types in the input fields.

`handleThemeChange(event)`
* Updates the app theme based on user selection

`useEffect`
* Updates user's lighting mode in the backend whenever the theme changes. 

`onSave(event)`
* Writes updated settings to `localStorage` and provides confirmation feeback.

`onReset()`
* Restores all settings to their default values.

---

| Variables | Description |
|-----------|-------------|
| `settings`| Stores the current data for settings|
|`saved`| Boolean to show save confirmation feedback|
|`formData`| Holds input data for the password change form|
|`msg`| Displays messages for password change results|
|`theme`| Tracks the theme mode (dark/light|
