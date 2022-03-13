```js

{
  entities: {
    listings: {
      1: {
        id: 1,
          title: 'Kentia Palm',
            body: "Small 6in kentia palm for home decor...",
              authorId: 11,
              reviews: []
      },
      2: {
        id: 2,
          title: 'Purple Phalaenopsis Orchid',
            body: "Phalaenopsis orchids are easy to care for and bloom for many months...",
              authorId: 25,
              reviews: []
      },
      3: {
        id: 3,
          title: 'Small Succulent Assortment',
        body: "Assortment includes a variety of various succulent types...",
          authorId: 11,
        reviews: [1]
      }
    },
    users: {
      11: {
        id: 11,
          username: "plant_lover_3000",     
          favorites: [2],
          favoriteShops: [25]
      },
      25: {
        id: 25,
          username: "flower.lady22",
            imgUrl: "insert_profile_photo.jpg",
            favorites: [1, 3],
            favoriteShops: []
      }
    },
    favorites: {
      1: {
        id: 1,
          userId: 2,
            listingID: 1
      }
    },
    favoriteShops: {
      3: {
        id: 3,
        userId: 25
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 2,
        listingID: 3,
        rating: 5,
        body: "Great plant, would buy again!"
      }
    }
  },
  ui: {
    loading: true / false,
      modal: true / false
  },
  errors: {
    login: ["Incorrect username/password combination"],
      listingForm: ["Listing body cannot be blank", "Title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```