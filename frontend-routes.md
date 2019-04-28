# Frontend Routes

Components organized as follows: 

* `Root`
  * `App`
    * `NavBar`
         * `Music Player Component` (authenticated)
         * `Search Bar Component` (authenticated) 
    * (main component goes here) 
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer:

* `/` (not authenticated)
   * `Splash`
* `/` (authenticated)
   * `Library Navigation Component`
   * Relevant `Index`, `IndexItem`, and `Show` Components
* `/browse` (authenticated)
   * Relevant `Index`, `IndexItem`, and `Show` Components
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

          
