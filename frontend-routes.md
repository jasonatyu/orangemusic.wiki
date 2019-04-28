# Frontend Routes

Components organized as follows: 

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer:

* `/` (not authenticated)
   * `Splash`
* `/` (authenticated)
   * `Library Navigation`
   * `Music Player Component`
   * `Search Bar Component` 
   * `Search Result Component`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/users/:userId` 
   * `Profile Component`
      * `PlaylistsIndex`
         * `PlaylistsIndexItem`   
* `/library/songs` (User's Library)
   * `SongsIndex`
      * `SongsIndexItem`
* `/library/albums` (User's Library)
   * `AlbumsIndex`
      * `AlbumIndexItem`
* `/library/artists` (User's Library)
   * `ArtistsIndex`
      * `ArtistsIndexItem`      
* `/library/playlists` (User's Library)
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

          
