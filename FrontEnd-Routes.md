Components are organized as follows:

* `Root`
  * `App`
    * `NavBar` (Logo, categories, user profile/login, search bar)
    * (main component)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
    * `ProductIndexItem`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/search`
  * `SearchResultComponent`
    * `ProductIndexItem`

* `/users/:userId`
  * `UserProfileComponent`
  * `LikedProductsComponent`
    * `ProductIndexItem`

* `/products/:productId`
  * `ProductInfoComponent`
  * `CartSidebarComponent`

* `/users/:userId/cart`
  * `CartItemsComponent` (display all cart items, price, qty, checkout)

* `/category/:categoryId`
  * `SearchResultComponent`
    * `ProductIndexItem`

