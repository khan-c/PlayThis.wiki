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
## Playlist Show
* `PlaylistShowContainer`
  * `SongsIndex`
    * `SongsIndexItem`

***
## Playlist Form
* `PlaylistFormContainer`
  * `PlaylistForm`

***
## Item Search // Could initially just coincide with the PlaylistContainer
* `SearchResultsIndexContainer`
  * `SearchResultsIndex`
    * `SearchResultsIndexItem`

***
## Playback
* `PlaybackContainer`
  * `Playback`