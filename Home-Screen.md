# Home Screen
When the user initially logins to their spotify account they are redirected to the **Home Screen**, which serves as the main dashboard. This page displays the user's playlists and includes two constant components across the entire app, the **Side Navigation Bar** and the **Bottom Player Bar**. 

## React Implementation
The **Home** component is responsible for fetching and displaying the user's playlists from Spotify API and showing the navigation and player bars.

### Key Functions
* **Spotify API Fetching:** Retrieves playlists using 'fetch' and `data.next`.
* **State Management:** Tracks playlists, loading states and errors using `useState`.
* **Dynamic Popups:** Opens a playlist content popup `PlaylistContentPopup` on click.
* **Token Handling:** Uses `useMemo` to ensure stable headers when the Spotify token changes.

### Responsibilities
* Fetch and display user playlists via Spotify Web API
* Control playlist selection and popup interactions
* Provide playback data to audio player (`setTrackUri`)
* Handle errors and loading states

|State Variable|Description|
|--------------|-----------|
|`playlists`| Stores the user's fetched Spotify playlists |
|`loading`| Controls the loading during fetch requests |
|`err`| Holds error messages related to Spotify API requests |
|`openId`| Tracks the currently selected playlist ID for when opening the popup|

#### Example UI Flow

> User logs in 
> > Home component
> > > useEffect fetches playlists
> > > > Playlists render in home grid
> > > > > User clicks a playlist
> > > > > > PlaylistContentPopup opens
> > > > > > > User plays a track (using setTrackUri)

---
# Side Navigation Bar
The `Sidebar` component serves as the **main navigation** of the application. It is a fixed vertical menu to the left side of the screen and uses **React** for transitions between pages without reloading. The sidebar allows users to navigate between features such as playlists, liked songs, reels, search, and settings. 

## Responsibilities
* Provide navigation between main sections of the application
* Maintain a consistent UI across pages
* Modal actions such as creating a new playlist

| Navigation Button|React Icon| Description |
| -----------------|----|-------------|
|`Home`|FaHome| User's main dashboard displaying playlists |
|`Search`|FaSearch| Search for tracks, albums, or artists with Spotify API|
|`Playlist`|FaPlus| Displays popup to create new playlists|
|`Liked Songs`|FaHeart| Displays users liked songs |
|`Reels`|FaFilm| Displays and upload music reels|
|`Settings`|FaCog| Manage user profile and app preferences|

### Navigation Function
Navigation is handled through brower's history to have flexible page control. It updates the current URL and manually sends a `popstate` event, so the app detects and responds to the navigation event. 
```
const go = (path) => () => { 
   window.history.pushState({}, '', path);
   window.dispatchEvent(new PopStateEvent('popstate'));
  };
```
---
# Player Bar
The `Player` component provides the playback controls and song information interface at the bottom of the application. It integrates directly with **Spotify's Web Playback SDK** through the `react-spotify-web-playback` library, allowing authenticated users to play, pause, and control songs from within the app. It also ensures playback when users select tracks from search results, playlists or reels. 

## Responsibilities
* Render a constant music player bar across all pages
* Control playback of Spotify tracks using the **Web Playback SDK**
* Keep track of the currently playing track URI
* Provide a quick `Add to Playlist` feature
* Sync the player's internal state (`isPlaying`, `track.uri`) with React State

| Button | Function |
| -------| ---------|
|`Song Info`| Displays the current song title and artist |
|`Controls`| Play/Pause/Skip forward/Backward |
|`Volume Control`| Adjusts playback volume |
|`Song Progress`| Displays current playback time and total duration |

---
_Owner: April Gauthreaux_