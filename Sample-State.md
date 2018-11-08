```
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Let it be",
        albumId: 11,
        artistId: 1,
        playlistId: 2
        song_url: 'www.somethinggoeshere.com'
      },
      2: {
        id: 2,
        title: "Otherside",
        albumId: 12,
        artistId: 2,
        playlistId: 3
        song_url: 'www.somethinggoeshere.com'
      },
      3: {
        id: 3,
        title: "Evergreen",
        albumId: 11,
        artistId: 22,
        playlistId: 7
        song_url: 'www.somethinggoeshere.com'
      }
    },
    users: {
      12: {
        id: 12,
        playlistIDs: [20,23]
        username: "obione",
        followedArtistIDs: [1, 3],
        imgUrl: "www.profilePic.com"
      },
      22: {
        id: 22,
        playlistIDs: [22,6]
        username: "obitwo",
        followedArtistIDs: [1, 3],
        imgUrl: "www.profilePic.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```