# Frontend Routes

Components organized as follows: 

* `Root`
  * `App`
    * `NavBar`
       * `Music Player Component`
       * `Search Bar Component` 
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer:

* `/`
   * `Splash`
   * `Library Nav Component` (Authenticated)
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/users/:userId` 
   * `Profile Component`
      * `PlaylistsIndex`
         * `PlaylistsIndexItem`   
* `/users/:userId/songs` (User's Library)
   * `SongsIndex`
      * `SongsIndexItem`
* `/users/:userId/albums` (User's Library)
   * `AlbumsIndex`
      * `AlbumIndexItem`
* `/users/:userId/artists` (User's Library)
   * `ArtistsIndex`
      * `ArtistsIndexItem`      
* `/users/:userId/playlists`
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
      * `/artists/:artistId/albums/`
         * `AlbumsIndex`
            * `AlbumsIndexItem`
      * `/artists/:artistId/songs/`
         * `SongsIndex`
            * `SongsIndexItem`

          
