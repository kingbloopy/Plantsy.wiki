1.  /
    * Splash

2. /login
   * SessionForm

3. /signup
   * SessionForm

4. /feed
   * ListingsIndex
   * ListingIndexItem

5. /users/:userId
   * ProfileComponent
   * ListingsIndex
   * ListingIndexItem

6. /listing/new
   *  ListingForm

7. /listing/:listingId
   * ListingShow
   * /listings/:listingId/edit
   * ListingForm

8. /listing/:listingId/review/new
   * reviewForm

9. /user/:userId/cart
   * cartIndex
   * listings/listingId


-----------------------

## HTML
* GET / - StaticPagesController#root

## API Endpoints

### Users

* GET /api/users - returns the user information of displayed listings and for the User Search feature
* POST /api/users - sign up

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Listings
* GET /api/listings - returns relevant listings (filtered by data/params)
* GET /api/listings/:id - returns listing
* POST /api/listings - creates a listing
* PATCH /api/listings/:id - edit a listing
* DELETE /api/listings/:id - remove a listing

### Favorites
* POST /api/favorites - favorite a listing
* DELETE /api/favorites/:id - unfavorite a listing

### Cart
* GET /api/cart/index
* GET /api/cart/listing/listingId

_Note: favorites does not include a GET route because we will have these routes render the api/listings/show.json.jbuilder view.