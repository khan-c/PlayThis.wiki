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
* `UserFormContainer`
  * `UserForm`

***
## Dashboard / User Profile
* `PlaylistsIndexContainer` / `ProfilesContainer`
  * `PlaylistsIndex` // Can be reused
    * `PlaylistsIndexItem`

***
## Item Search
* `SearchContainer`
  * `SearchForm`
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