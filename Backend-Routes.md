# Backend Routes
## HTML
## API Endpoints

### `users`
* `GET /api/users` - return the user info and/ or cart information 
* `POST /api/users` - sign up users
### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logoout
### `products` 
* `GET /api/products/:id` - getting specific information on a specific product 
* `GET /api/products` - getting specific information on all products by category
### `cart_items`
* `GET /api/cart-items` - getting all items in the cart 
* `POST /api/cart-items` - adding items into the cart  
* `DELETE /api/cart-items/:id` - removing items from cart
* `PATCH/PUT /api/cart-items/:id` - edit the amount on a specific item  
### `reivews`
* `GET /api/product/reivews` - getting all reviews of a product
* `POST /api/product/reivews` - adding a review to a product
* `DELETE /api/product/reivews/:id` - removing reviews from a product
* `PATCH/PUT /api/product/reivews/:id` - edit a review if you are the right user 
  
