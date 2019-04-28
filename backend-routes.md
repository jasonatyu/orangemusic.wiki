# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints 

### `users`

* `GET /api/users/:id` - returns user profile page 
* `GET /api/users/:id/songs` - returns users's songs 
* `POST /api/users/:user_id/songs/:id` - add a song to a User's library
* `DELETE /api/users/:user_id/songs/:id` - remove a song from a User's library
* `GET /api/users/:id/albums` - returns users's albums
* `GET /api/users/:id/artists` - returns users's artists
* `GET /api/users/:id/playlists` - returns users's playlists 
* `POST /api/users` - sign up 

### `session`

* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### `songs`

* `GET /api/songs` - returns relevant songs (filtered by data) 
* `GET /api/songs/:id` - returns a song 

### `playlists`

* `GET /api/playlists` - returns relevant playlists (filtered by data) 
* `GET /api/playlists/:id` - returns a playlist  
* `POST /api/playlists/` - create a playlist 
* `PATCH /api/playlists/:id` - edit a playlist (if user is playlist owner)
* `DELETE /api/playlists/:id` - remove a playlist (if user is playlist owner)
* `GET /api/playlists/:id/songs` - returns songs from a playlist 
* `POST /api/playlists/:playlist_id/songs/:id` - add song to playlist 
* `DELETE /api/playlists/:playlist_id/songs/:id` - remove song from playlist 

### `albums`

* `GET /api/albums` - returns relevant albums (filtered by data)
* `GET /api/albums/:id` - returns an album  
* `GET /api/albums/:id/songs` - returns songs from album 

### `artists`

* `GET /api/artists` - returns relevant artists (filtered by data)
* `GET /api/artists/:id` - returns an artist  
* `GET /api/artists/:id/songs` - returns relevant songs from artist 
* `GET /api/artists/:id/albums` - returns relevant albums from artist 






