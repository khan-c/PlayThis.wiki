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
## Browse
* `PlaylistsIndexContainer`
  * `PlaylistsIndex` // Can be reused
    * `PlaylistsIndexItem`

***

## User Profile
* `Profile Container`
  * `Profile`
    * `PlaylistsIndex`
      * `PlaylistsIndexItem`
    * `UserIndex`
      * `UserIndexItem`

***
## Item Search
* `SearchContainer` // unneeded?
  * `SearchForm`
  * `SearchResults`
    * `PlaylistIndex`
      * `PlaylistIndexItem`
    * `UserIndex`
      * `UserIndexItem`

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