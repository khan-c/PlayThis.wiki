# Component Hierarchy
## General
* `App`
  * `NavBar`
  * `MainPage`
  * `PlayBar`
***
## Splash Page / Session Form
* `Splash`
* `SessionFormContainer`
  * `SessionForm`

***
## Dashboard / Profile
* `PlaylistsIndexContainer` / `ProfilesIndexContainer`
  * `PlaylistsIndex` // Can be reused
    * `PlaylistsIndexItem`

***
## Item Search
* `SearchResultsIndexContainer` // This could just initially just go with the playlist container
  * `SearchResultsIndex`
    * `SearchResultsIndexItem`

***
## Playlist Show
* `PlaylistShowContainer`
  * `SongsIndex`
    * `SongsIndexItem`

***
## Playlist Form
* `PlaylistFormContainer`
  * `PlaylistForm`

***
## Playback
* `PlaybackContainer`
  * `Playback`