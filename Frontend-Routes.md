## Overview 

* Root
 * App
   * NavBar (Albums, Artists, Songs, Playlists, New Playlist button)
   * SideBar (Search, Home, Library)
   * (Main Component)
   * MusicPlayer

## User Auth
* /
  * Splash
* /login
  * SessionForm (via LoginFormContainer)
* /signup
  * SessionForm (via SignUpFormContainer)

## Main Component (collection, browse, search)

* /collection/
  * /collection/albums
    * AlbumIndex
  * /collection/artists
    * ArtistIndex
  * /collection/songs
    * SongIndex
  * /collection/playlists
    * PlaylistIndex

* /browse/
  * /browse/albums
    * AlbumIndex
  * /browse/artists
    * ArtistIndex
  * /browse/songs
    * SongIndex
  * /browse/playlists
    * PlaylistIndex

* /search/
  * /search/albums
    * AlbumIndex
  * /search/artists
    * ArtistIndex
  * /search/songs
    * SongIndex
  * /search/playlists
    * PlaylistIndex

## Show Pages 
* /artists/:artistId
  * ArtistPage 
    * ArtistHeader (artist image, follow button)
    * AlbumIndex 
    * SongIndex
* /albums/:albumId
  * AlbumPage 
    * AlbumHeader (album image, follow button)
    * SongIndex
* /playlists/:playlistId
  * PlaylistPage 
    * PlaylistHeader (playlist image, follow button)
    * SongIndex
* /users/:userId
  * UserPage
    * UserHeader (profile image, info)
    * PlaylistIndex   