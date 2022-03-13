```js

{
  entities: {
    products: {
      1: {
        id: 1,
          title: 'Kentia Palm',
          description: "Small 6in kentia palm for home decor...",
          price: 299.99,
          category: 'houseplant',
          photoUrl: 'insert-link-here',
          quantity: 2,
          sellerId: 11,
          reviews: []
      },
      2: {
        id: 2,
          title: 'Purple Phalaenopsis Orchid',
            description: "Phalaenopsis orchids are easy to care for and bloom for many months...",
            price: 29.99,
            category: 'orchid',
            photoUrl: 'insert-link-here',
            quantity: 4,
            sellerId: 25,
            reviews: []
      },
      3: {
        id: 3,
          title: 'Small Succulent Assortment',
          description: "Assortment includes a variety of various succulent types...",
          price: 12.00,
          category: 'succulent',
          photoUrl: 'insert-link-here',
          quantity: 3,
          sellerId: 11,
          reviews: [1]
      }
    },
    users: {
      11: {
        id: 11,
          name: "Aliah Smith",
          email: 'aliyay@gmail.com',     
          favorites: [2],
          favoriteShops: [25]
      },
      25: {
        id: 25,
          name: "Luke Pinheart",
          email: 'plantlover3000@yahoo.com',
          imgUrl: "insert_profile_photo.jpg", // not sure to implement yet
          favorites: [1, 3],
          favoriteShops: []
      }
    },
    cart: {
      1: {
        id: 11,
        userId: 1,
        productId: 2,
        quantity: 2
      }
    },
    favorites: {
      1: {
        id: 1,
          userId: 2,
          productID: 1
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
        productID: 3,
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
    login: ["Invalid credentials, please try again"],
    checkoutError: ["Please sign in to checkout your items"],
    productForm: ["Listing description cannot be blank", "Title cannot be blank"],
    reviewForm: ["Rating cannot be blank", "Please sign in to review this item"],
    productError: ["Sorry, we cannot find the item you are looking for..."]

  },
  session: { currentUserId: 25 }
}
```