# `CreatePlaylistPopup.jsx` Component

## Overview
This provides and interactive modal for users to **create new Spotify playlists** directly from the SpotiReels application. It connects to Spotify's Web API to create playlists under the user's account using their access token and automatically closes once the playlist is successfully created. 

This popup appears when the user clicks the **"+ New Playlist"** button in the sidebar. 

### Responsibilities
* Render a modal popup interface for playlist creation
* Fetch and store the current Spotify user's ID
* Handle playlist creation through Spotify's Web API
* Display feedback (loading, success, or error message)
* Reset input fields and close after successful creation

|State Variable|Purpose|
|--------------|-------|
|`userId`| Stores the logged-in user's Spotify ID|
|`name`|Playlist name entered by the user|
|`description`|Optional playlist description entered by the user|
|`busy`| Indication of whether the playlist creation is in progress|
|`msg`| Displays status messages (success or errors)|

---

#### Creating a Playlist Form Submission 
When the user submits the form, the component sends a `POST` request to the Spotify API endpoint: `POST https://api.spotify.com/v1/users/{user_id}/playlists`