Components organized as follows: 

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer:

* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/user/:userId` 
   * `Profile Component`
      * `PlaylistsIndex`
         * `PlaylistsIndexItem`
* `/user/:userId/songs` (User's Library)
   * `SongsIndex`
      * `SongsIndexItem`
* `/user/:userId/albums` (User's Library)
   * `AlbumsIndex`
      * `AlbumIndexItem`
* `/user/:userId/artists` (User's Library)
   * `ArtistsIndex`
      * `ArtistsIndexItem`      
* `/user/:userId/playlists`
   * `PlaylistsIndex`
      * `PlaylistsIndexItem`
* `/playlists/:playlistId`
   * `PlaylistsShow`
* `/albums/:albumId`
   * `AlbumsShow`
* `/songs/:songId`
   * `SongsShow`
* `/artists/:artistId`
   * `ArtistShow`
      * `/artist/:artistId/albums/`
         * `AlbumsIndex`
            * `AlbumsIndexItem`
      * `/artist/:artistId/songs/`
         * `SongsIndex`
            * `SongsIndexItem`

          
