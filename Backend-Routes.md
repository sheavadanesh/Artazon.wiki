## HTML
* `GET /` `StaticPagesController#root` 
## API Endpoints
### `users`
* `GET /` `/api/users` - returns the user information
* `POST /` `/api/users` - sign up
### `session`
* `GET /` `/api/session` - login
* `DELETE /` `/api/session` - logout
### `items`
* `GET /` `/api/items` - returns relevant items
* `GET /` `/api/item/:id` - returns a item
* `POST /` `/api/items` - creates an item
* `PATCH /` `/api/items/:id` - edits an item
* `DELETE /` `/api/items/:id` - deletes an item
### `reviews`
* `GET /` `/api/items/:item_id/reviews` - returns reviews for an item
* `GET /` `/api/review/:id` - returns a review
* `POST /` `/api/items/:item_id/reviews` - creates a review for an item
* `PATCH /` `/api/reviews/:id` - edits a review 
* `DELETE /` `/api/items/:item_id/reviews/:id` - deletes a review for an item
### `shopping cart`
* `GET /` `/api/users/:user_id/shopping_cart/:id` - returns a shopping cart for a user

