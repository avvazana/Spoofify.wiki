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
        playlistIDs: [20,23]
        username: "obione",
        followingIDs:[1,4,6]
        followedByCount:12
        imgUrl: "www.profilePic.com"
      },
      22: {
        id: 22,
        playlistIDs: [22,6]
        username: "obitwo",
        followingIDs:[12,41,16]
        followedByCount:9        
        imgUrl: "www.profilePic.com"
      }
    }
    playlists: { 
      1: { 
         id: 1,
         user_id: 7, 
         title: "Chill Vibes"
      }
      6: { 
         id: 1,
         user_id: 88, 
         title: "Snooze Time"
      }
    }
    artists: { 
      1: { 
         id: 1
         name: "Red Hot Chili Peppers", 
         image_url: "www.whataniceface.com"
      }
      7: { 
         id: 7
         name: "Yebba", 
         image_url: "www.whataniceface.com"
      }
    }
    albums: { 
      2: { 
         id: 2
         title: "The Best Album", 
         image_url: "www.whataniceface.com"
      }
      12: { 
         id: 12
         title: "The Better Album", 
         image_url: "www.whataniceface.com"
      }
    }
  },
  ui: {
    loading: true/false,
    currentSong: "Africa"
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```