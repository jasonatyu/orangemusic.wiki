## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints 

### `users`

* `GET /api/users/:id` - returns user profile page 
* `GET /api/users/:id/songs` - returns users's songs 
* `GET /api/users/:id/albums` - returns users's albums
* `GET /api/users/:id/playlists` - returns users's playlists 
* `POST /api/users` - sign up 

### `session`

* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### `songs`

* `GET /api/songs` - returns relevant songs (filtered by data) 
* `GET /api/songs/:id` - returns a song 

### `playlists`

* `GET /api/playlists/:id` - returns a playlist  
* `POST /api/playlists/` - create a playlist 
* `PATCH /api/playlists/:id` - edit a playlist
* `DELETE /api/playlists/:id` - remove a playlist 

### `albums`

* `GET /api/albums` - returns relevant albums (filtered by data)
* `GET /api/albums/:id` - returns an album  

### `artists`

* `GET /api/artists` - returns relevant artists (filtered by data)
* `GET /api/artists/:id` - returns an artist  





