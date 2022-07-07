# Backend Routes

## HTML 
+ `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `playlists`
+ `GET /api/playlists` - returns a user's playlists
+ `GET /api/playlists/:id` - returns a specific playlist
+ `POST /api/playlists` - creates a new playlist
+ `PATCH /api/playlists/:id` - updates an existing playlist
+ `DELETE /api/playlists/:id` - removes a user's playlist

### `playlistItems`
+ `POST /api/playlistItems` - adds a track to a playlist
+ `DELETE /api/playlistItems` - removes a track to a playlist

### `artists`


### `albums`

### `tracks`

### `likes`

### `follows`