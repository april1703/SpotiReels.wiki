# Search
The Search bar is contained in the `Search` page where the user can enter a song/artist/album in the text box. Once the user clicks the search icon on the `sidebar`, they are taken to the `Search` page. This is possible through calling Spotify's API. The page updates depending on each character the user types. Once the user clicks on a song, the player hot bar updates with the song that the user chose. 

## Functionality
* The input field's `onChange` makes sure `q` updates and calls `debouncedSearch` to immediately get new values.
* When there is a break between typing `debouncedSearch` calls `runSearch` to gather results.
* During `runSearch`, the `accessToken` prop from `App.js` is searched for.
* If there is no token, the `status` is set to tell the user to log in first.
* A URL similar to (https://api.spotify.com/v1/search?q=<encoded query>&type=<track|artist|album or comma-list>&limit=12&market=<US or chosen>) is used for the Spotify Web API request.
* Makes a `fetch` request with header `Authorization: Bearer <accessToken>`.
* The results are flattened for simplicity and displayed on cards.

| State Variable | Description |
| -------------- | ----------- |
| q | Text in the input |
| type | What the user is searching for |
| status | Message string for user to debug |
| items | Rendered search results |
| liked | Keys for UI heart state |
| accessToken | Read from `localStorage` to call Spotify's API |