
## HTML
* GET / - StaticPagesController#root
-----------

## API Endpoints

### Users

* POST /api/users - sign up
* GET /api/users - returns the user information of displayed cart and for the User Search feature

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Products
* GET /api/products - landing page where user will first see all of the products
* GET /api/products/:id - returns a particular product, along with reviews
* POST /api/products/:id/reviews/new - post a new review for a particular product
* POST /api/products/:id/favorites/new - favorite a particular product

### Cart
* GET /api/cart_item/:id - returns all cart items
* or GET /api/cart_item - returns all items in the cart
* POST /api/cart_items - adds new item to the shopping cart
* UPDATE /api/cart_items/:id - updates item quantity in the shopping cart
* DELETE /api/cart_items/:id - removes an item from the shopping cart

### User
* GET /api/users/:id - profile page for user

_may have these nested inside of user json:_
* GET /api/users/:id/favorites - displays all of users favorite products
* GET /api/users/:id/favoriteShops - displays all of users favorite shops

### Cart
* GET /api/cart_item/index
* GET /api/listing/listingId - redirects when you click on cart item

### Search
* GET /api/search - sends the user to a page that has the entire list of products based on the search string the user selected in the search bar result