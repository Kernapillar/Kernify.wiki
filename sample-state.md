```javascript
{
  entities: {
    users: {
        1: {
            id: 1,
            username: "alex_k",  
            email: "alex@alex.com"
             
        },
    },
    playlist: {
        1: {
            id: 1,
            title: "Happy Songs",
            description: "for the good days", 
            pictureUrl: "{picture file url}",
            userId: 1
        
        },
        2: {
            id: 2,
            title: "Sad Songs",
            description: "for the not so good days", 
            pictureUrl: "{picture file url}", 
            userId: 1
        },
        3: {
            id: 3,
            title: "Classic Rock",
            description: "cool dad music", 
            pictureUrl: "{picture file url}", 
            userId: 1
        }
    },
    artists: {
        1: {
            id: 1,
            name: "Red Hot Chili Peppers",  
            bio: "some real cool fellows made a band and stuff...",
            pictureUrl: "{picture file url}", 
        },
    },
    albums: {
        1: {
            id: 1,
            title: "Californiacation",  
            year: 1999
            pictureUrl: "{picture file url}", 
            artistId: 1
        },
    }
    tracks: {
        1: {
            id: 1,
            title: "Scar Tissue",  
            audioUrl: "{audio file url}",
            audio
            albumId: 1
            artistId: 1
        },
    },
    playlistItems: {
        1: {
            id: 1,
            playlistId: 2,
            trackId: 1, 
            position: 1
        },
    },
    likes: {
        1: {
            id: 1,
            trackId: 2, 
            userId: 4,
        },
    },
    follows: {
        1: {
            id: 1,
            artistId: 1, 
            userId: 7,
        },
    },
  }
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
} 
```