# State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "ivank@gmail.com"
      },
      2: {
        id: 2,
        email: "juliak@gmail.com"
      }
    },
    movies: {
      1: {
        id: 1,
        title: "Inception",
        description: "A thief who enters people's dreams and steals their secrets",
        year: 2010,
        genre: "Science-fiction"
      },
      2: {
        id: 2,
        title: "Interstellar",
        description: "A team of explorers travel through a wormhole in space in an attempt to ensure humanity's survival.",
        year: 2014,
        genre: "Adventure"
      }
    },
    profiles: {
      1: {
        id: 1,
        username: "Skittles",
        user_id: 5
      },
      2: {
        id: 2,
        username: "Twix",
        user_id: 10
      }
    },
    lists: {
      1: {
        id: 1,
        profile_id: 30
      },
      2: {
        id: 2,
        profile_id: 35
      }
    },
    list_items: {
      1: {
        id: 1,
        list_id: 15,
        movie_id: 25
      },
      2: {
        id: 2,
        list_id: 50,
        movie_id: 75
      }
    }
  },
  session: { currentUserId: 11 },
  ui: {
    modalOpen: false
  },
  errors: {
    sessionErrors: ["Invalid credentials"]
  }
}
```