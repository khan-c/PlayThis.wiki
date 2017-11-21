# PlayThis Routes
## Frontend Routes
* `/splash`
* `/login`
* `/signup`
* `/browse`
* `/user/:userId`
* `/playlist/:playlistId`
* `/search`

***
## API Endpoints
### `users`
* `GET /api/users` - returns users information
* `GET /api/user/:userID` - returns specific user info
* `POST /api/users` - sign up
### `playlists`
* `GET /api/playlists` - returns playlists for browse, and user profiles
* `GET /api/playlists/:playlistID` - returns specific playlist with songs
* `POST /api/playlists` - create a playlist
* `PATCH /api/playlists/:playlistId` - update a playlist
* `DELETE /api/playlists/:playlistId` - delete a playlist
### `follows`
* `POST /api/follows` - follow a playlist or user
* `DELETE /api/follows/:followId` - unfollow
### `search`
* `GET /api/search` - returns search results