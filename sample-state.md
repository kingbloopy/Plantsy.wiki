```js
{
  entities: {
    listings: {
      1: {
        id: 1,
        title: 'Kentia Palm',
        body: "Small 6in kentia palm for home decor...",
        authorId: 11,
      },
      2: {
        id: 2,
        title: 'Purple Phalaenopsis Orchid',
        body: "Phalaenopsis orchids are easy to care for and bloom for many months...",
        authorId: 25,
      },
      3: {
        id: 3,
        title: 'Small Succulent Assortment'
        body: "Assortment includes a variety of various succulent types...",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "plant_lover_3000",       
      },
      25: {
        id: 25,
        username: "flower.lady22",
        imgUrl: "insert_profile_photo.jpg"
      }
    },
    favorites: {
        1: {
           id: 1, 
           userId: 2,
           listingID: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    listingForm: ["Listing body cannot be blank", "Title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```