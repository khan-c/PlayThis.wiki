# Component Hierarchy
## General
* `App`
  * `NavBar` - contains links to various pages (browse, currentUser profile, search)
  * `MainPage` - main page (playlist index, user profile, search, new playlist form)
  * `PlayBar` - contains playback info (current song, playback status, volume, current time of song)

***
## Splash Page / Session Form
* `Splash`
* `SessionFormContainer` - contains conditional that checks path if it's /login or /signup as formType
  * `SessionForm` - modular form (contains conditional that renders form according to formType)

***
## Browse
* `PlaylistsIndexContainer` - map playlists (all or selected?) to props
  * `PlaylistsIndex`
    * `PlaylistsIndexItem`

***

## User Profile
Would it be easier to have separate playlist index here instead of trying to make a modular playlist index? 
* `Profile Container`
  * `Profile` - contains user info (username, photo, num follows?, num followers?)
    * `PlaylistIndexContainer` -map playlists that belong to user (using a selector) to props
      * `PlaylistsIndex`
        * `PlaylistsIndexItem`
    * `UserIndexContainer` -map the followed users per the user's slice of state to props
      * `UserIndex`
        * `UserIndexItem`

***
## Item Search
* `Search` - contains a form that sets input to component state, uses state to query database
  * `SearchResults` - queried database results

***
## Playlist Show
* `PlaylistShowContainer` - maps the playlist songs to state
  * `SongsIndex`
    * `SongsIndexItem`

***
## Playlist Form
* `PlaylistFormContainer` - map dispatch / thunk action creator of creating a playlist to props
  * `PlaylistForm`

***
## Playback
* `PlaybackContainer` - map current song and playlist (as an array of song ids)
  * `Playback`