**Isaiah **

### This page is documentation for the Playerbar (part that plays music)

- Had to create a way to make Spotify API calls to retrieve client tokens
- each user's Spotify account has a unique clientid and clientsecret
- using this clientID and clientsecret, I can retrieve an accessToken from Spotify using Spotify's API calls.
- this accessToken is the code used for nearly all of Spotify's core features (song playback, search, etc.)
- once the accessToken is retrieved it can be used for Playback

- Playback is shown in the playerbar, a hotbar at bottom of all screens that follows as you navigate pages
- handles play, pause, skip, rewind, volume control, external speaker connectivity (for some reason, it came with the API calls) 
- handles playback through all page navigation without refreshing or pausing song.


<img width="1886" height="913" alt="image" src="https://github.com/user-attachments/assets/345a3cc6-8b05-4818-b1f4-6008e6b2c2d3" />



