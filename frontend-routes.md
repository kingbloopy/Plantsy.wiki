1.  /
    * Home
   * ProductsIndex

2. /login or /signup
   * SessionForm

3. /users/:userId
   * UserShow
   * FavoritesIndex
   * ProfileComponent

4. /users/:userId/:cartId
   * UserCartShow

5. /users/:userId/:cartId/:order
   * UserOrderStatusShow

6. /products
   * ProductsIndex

7. /products/:productId
   * ProductShow
   * ReviewForm (can only submit if logged in)
   * ReviewIndex

8. /product/new
   *  ProductForm

9. /cart?show_cart=:cartId
   * Cart component
   * CartItemComponent

10. /category
   * CategoryIndex

11. /category/:categoryId
   * CategoryShow


--------
_components are organized as follows:_

* Root
   * App
      * Header
         * Logo
         * Search Bar
         * Sign In
         * Shopping Cart
      * [main components]
      * Footer