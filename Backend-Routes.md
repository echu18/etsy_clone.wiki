## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### Users

* `GET /api/users/:userId` - returns the user profile
* `POST /api/users` - sign up


### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out


### Products
* `GET /api/products` - returns relevant products (filtered by data/params)
* `GET /api/products/:productId` - returns product

### Cart Items
* `GET /api/:userId/cartItems` - returns all of a user's cart items
* `POST /api/:userId/cartItems` - adds item to cart
* `PATCH /api/:userId/cartItems/:productId` - edit item in cart
* `DELETE /api/:userId/cartItems/:productId` - remove a cart item


### Likes (bonus - WIP)
* `POST /api/products/:product_id/likes` - like a product, adds user_id to product's likers
* `DELETE /api/product/:product_id/likes` - unlike a product, remove user_id from product's likers

<br/>
<br/>
Note: likes does not include a GET route because we will have these routes render the api/chirps/show.json.jbuilder view. See Sample State.