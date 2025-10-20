SpotiReels communicates with a backend server to maintain the correct access control and save user preferences. The backend's job is to communicate with the different SQL containers in order to keep data up to date, and ensure users have proper authentication. This page goes into each function in the backend, what it expects, what it does, and what it returns.

## Spotify API Authentication and Health Check
<>

## User Management POST Calls
This section discusses the different functions that work with requests to the "users" database.

### Registration
```
Params: username:String, spotifyUsername:String, email:String, password:String
Return: HTTP confirmation with a status and message  
```
The registration function creates a new entry into the "users" database, and inserts the new user's data into it's own table. The function will also establish a unique 12-character salt and a hash for the password using Crypto and BCrypt, respectively. All preferences on registration are set to default (ie. isDarkMode = False, isExplicit = False). If this is done successfully, a 200 status is returned.

### Login
```
Params: username:String, password:String
Return: HTTP confirmation with a status and message
```
The login function searches the SQL database for an existing user, and retrieves that user's unique salt and hashed password. Then, the function recreates the password by concatenating the salt with the entered password and the server's pepper, and compares the resulting hash to the one in the database. If they match, a 200 status is returned. 

### Change Password
```
Params: username:String, currentPassword:String, proposedPassword:String
Return: HTTP confirmation with a status and message
```
The change password function searches the SQL database for a user, and retrieves that user's unique salt and hashed password. Similarly to the login function, the password is recreated by concatenating the user's salt with the entered password and the server's pepper, and the resulting hash is compared to the one in the database. If these match, a new 12-character salt is created for the user, and the user's previous salt and hashed password are replaced by the new salt and the resulting hash of the new salt concatenated with the new password and the server's pepper. If no errors occur and the replacement is successful, a 200 status is returned.

### Change Explicit
```
Params: username:String, isExplicitRequest:String(TRUE|FALSE)
Return: HTTP confirmation with a status and message
```
The change explicit function changes the boolean value of the user's "isExplicit" field. If this is successful, a 200 status is returned.

### Change Lighting Mode
```
Params: username:String, isLightingModeRequest:String(TRUE|FALSE)
Return: HTTP confirmation with a status and message
```
The change lighting mode function changes the boolean value of the user's "isDarkMode" field. If this is successful, a 200 status is returned.

## Other Functions
This section discusses the different private helper functions in the backend

### Regex Check
```
Params: listOfItems:String[]
Return: Boolean
```
The check regex function takes in an array of strings and checks them for any instances of symbols/punctuation that may cause issues in the SQL database. If nothing untoward is found, the function returns false. If a string is found to contain such a symbol, the function returns true.