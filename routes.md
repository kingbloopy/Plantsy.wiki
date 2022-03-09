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


-----------------------

## HTML
* GET / - StaticPagesController#root

## API Endpoints

### Users

* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Listings
* GET /api/chirps - returns relevant chirps (filtered by data/params)
* GET /api/chirps/:id - returns chirp
* POST /api/chirps - creates a chirp
* PATCH /api/chirps/:id - edit a chirp
* DELETE /api/chirps/:id - remove a chirp

### Favorites
* POST /api/likes - like a chirp
* DELETE /api/likes/:id - unlike a chirp

_Note: likes does not include a GET route because we will have these routes render the api/chirps/show.json.jbuilder view. See Sample State._