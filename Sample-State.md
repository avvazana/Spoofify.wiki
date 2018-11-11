```
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Let it be",
        albumId: 11,
        artistIds: [1,22]
        song_url: 'www.somethinggoeshere.com'
      },
      2: {
        id: 2,
        title: "Otherside",
        albumId: 12,
        artistIds: [2,8]
        song_url: 'www.somethinggoeshere.com'
      },
      3: {
        id: 3,
        title: "Evergreen",
        albumId: 11,
        artistIds: [17]
        song_url: 'www.somethinggoeshere.com'
      }
    },
    users: {
      12: {
        id: 12,
        playlistIDs: [20,23],
        username: "obione",
        followingUserIDs:[1,4,6],
        followingArtistIDs:[14,34,44],
        followedByCount: 12,
        imgUrl: "www.profilePic.com"
      },
      22: {
        id: 22,
        playlistIDs: [22,6],
        username: "obitwo",
        followingUserIDs:[2,5,7],
        followingArtistIDs:[1,4,14],
        followedByCount: 9, 
        imgUrl: "www.profilePic.com"
      }
    }
    playlists: { 
      1: { 
         id: 1,
         user_id: 7, 
         title: "Chill Vibes",
         songIDs: [1,4,6,250,800]
      }
      6: { 
         id: 1,
         user_id: 88, 
         title: "Snooze Time",
         songIDs: [212,4123,6342]
      }
    }
    artists: { 
      1: { 
         id: 1
         name: "Red Hot Chili Peppers", 
         image_url: "www.whataniceface.com",
         followedByCount: 1,000,
         albumIDs:[1,4,5,8]
      }
      7: { 
         id: 7
         name: "Yebba", 
         image_url: "www.whataniceface.com",
         followedByCount: 22,000,
         albumIDs:[2,5,8,12]
      }
    }
    albums: { 
      2: { 
         id: 2
         title: "The Best Album", 
         image_url: "www.whataniceface.com",
         songIDs: [11,14,16,25,80]
      }
      12: { 
         id: 12
         title: "The Better Album", 
         image_url: "www.whataniceface.com",
         songIDs: [12,43,65,77,900]
      }
    }
  },
  ui: {
    loading: true/false,
    currentSongID: 8875
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```