

### Tracks
```json
{
  "tracks": {
     "byId": {
        "track1": {
           "id": 1,
           "albumId": 14,
           "name": "House of Self Undoing",
           "file": ""musicfiles/tracks/track1.mp3",
           "duration": 180,
        },
        "track2": {
           "id": 1,
           "albumId": 14,
           "name": "Machine Learning Experiments",
           "file": "musicfiles/tracks/track2.mp3",
           "duration": 203,
        },
        "track3": {
           "id": 1,
           "albumId": 14,
           "name": "Pain",
           "file": ""musicfiles/tracks/track3.mp3",
           "duration": 201,
        },
    },
    "allIds": ["track1", "track2", "track3"]
  },
```

### Reviews

```json
  "reviews": {
     "byId": {
        "review1": {
           "id": 1,
           "userId": 1,
           "albumId": 2,
           "review": "This is a great album.",
           "stars": 5,
        },
        "review2": {
           "id": 2,
           "userId": 2,
           "albumId": 2,
           "review": "I liked it!",
           "stars": 5,
        },
        "review3": {
           "id": 3,
           "userId": 3,
           "albumId": 2,
           "review": "The vinyl arrived in pieces...",
           "stars": 1,
        },
    },
    "allIds": ["review1", "review2", "review3"]
  },
```

### Purchases

```json
  "purchases": {
     "byId": {
        "purchase1": {
           "id": 148,
           "userId": 1,
           "albumId": 2,
           "quantity": 1,
        },
        "purchase2": {
           "id": 149,
           "userId": 2,
           "albumId": 2,
           "quantity": 1,
        },
        "purchase3": {
           "id": 150,
           "userId": 3,
           "albumId": 1,
           "quantity": 2,
        },
    },
    "allIds": ["purchase1", "purchase2", "purchase3"]
  },
```

### Wishlist

```json 
  "wishlist": {
     "byId": {
        "wishlist1": {
           "id": 5,
           "userId": 1,
           "albumId": 18,
        },
        "wishlist2": {
           "id": 6,
           "userId": 1,
           "albumId": 39,
        },
        "wishlist3": {
           "id": 7,
           "userId": 1,
           "albumId": 8,
        },
    },
    "allIds": ["wishlist1", "wishlist2", "wishlist3"]
  },
```

### Shopping Cart
```json  
  "shoppingCart": {
     "byId": {
        "shoppingCart1": {
           "id": 1,
           "userId": 1,
           "albumId": 14,
        },
        "shoppingCart2": {
           "id": 2,
           "userId": 1,
           "albumId": 39,
        },
        "shoppingCart3": {
           "id": 3,
           "userId": 1,
           "albumId": 8,
        },
    },
    "allIds": ["shoppingCart1", "shoppingCart2", "shoppingCart3"]
  },
}
```
### Albums


```json
  "albums": {
     "byId": {
        "album1": {
           "id": 1,
            "userId": 1,
            "artist": "Pink Floyd"
            "title": "The Dark Side of the Moon",
            "type": "Vinyl",
            "coverImageUrl": "www.image.com",
            "description": "The Dark Side of the Moon is the eighth studio album by the English rock band Pink Floyd",
            "producer": "Capitol Records",
            "tags": ["Stoner Rock", "Classic Rock"],
            "price": 9.99,
            "stock": 123,
        },
        "album2": {
           "id": 2,
            "userId": 2,
            "artist": "2Pac"
            "title": "All Eyez On Me",
            "type": "CD",
            "coverImageUrl": "www.image.com",
            "description": "This classic gives us an idea of what the media was doing with Pac’s life. At this moment, all eyes in the music 
             world were on him due to the intrigue around his release from prison, signing with the notorious Death Row Records, as well as 
             the 2Pac/Death Row/West Coast vs. Biggie/Bad Boy/East Coast beef.",
            "producer": "Interscope Records",
            "tags": ["Hip Hop", "Gangsta Rap", "G-funk"],
            "price": 9.99,
            "stock": 420,
        },
        "track3": {
           "id": 3,
            "userId": 3,
            "artist": "Massive Attack"
            "title": "Blue Lines",
            "type": "Digital",
            "coverImageUrl": "www.image.com",
            "description": "Inspired by the reggae music of the Caribbean diaspora in their native Bristol as much as by nascent UK rap, DJ 
             and MC collective Massive Attack forged a new aesthetic by mixing remarkable clarity with the paranoid fug of weed smoke.",
            "producer": "Wild Bunch; Virgin",
            "tags": ["Soul Music", "Trip Hop"],
            "price": 11.50,
            "stock": 500,
        },
    },
    "allIds": ["album1", "album2", "album3"]
  }
}
```

### Users

```json
users: {
  byId: {
    "user1": {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "password",
      "bio": "Loves music and coding.",
      "website": "http://johnsmith.com",
      "spotify": "johnsmith_spotify",
      "instagram": "johnsmith_insta",
      "facebook": "johnsmith_fb",
      "profileImageUrl": "http://example.com/profile1.jpg",
      "bannerImageUrl": "http://example.com/banner1.jpg",
      "backgroundImageUrl": "http://example.com/background1.jpg"
    },
    "user2": {
      "firstName": "Jane",
      "lastName": "Doe",
      "email": "jane.doe@gmail.com",
      "username": "JaneDoe",
      "password": "password123",
      "bio": "Digital artist and photographer.",
      "website": "http://janedoe.com",
      "spotify": "janedoe_spotify",
      "instagram": "janedoe_insta",
      "facebook": "janedoe_fb",
      "profileImageUrl": "http://example.com/profile2.jpg",
      "bannerImageUrl": "http://example.com/banner2.jpg",
      "backgroundImageUrl": "http://example.com/background2.jpg"
    },
    "user3": {
      "firstName": "Alice",
      "lastName": "Johnson",
      "email": "alice.johnson@gmail.com",
      "username": "AliceJohnson",
      "password": "mypassword",
      "bio": "Tech enthusiast and blogger.",
      "website": "http://alicejohnson.com",
      "spotify": "alicejohnson_spotify",
      "instagram": "alicejohnson_insta",
      "facebook": "alicejohnson_fb",
      "profileImageUrl": "http://example.com/profile3.jpg",
      "bannerImageUrl": "http://example.com/banner3.jpg",
      "backgroundImageUrl": "http://example.com/background3.jpg"
    }
  },
  allIds: ["user1", "user2", "user3"]
};
```