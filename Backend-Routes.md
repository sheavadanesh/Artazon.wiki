## HTML
* `GET /` `StaticPagesController#root` 
## API Endpoints
### `users`
* `GET /` `/api/users/:id` - returns the user information
* `POST /` `/api/users` - sign up
### `session`
* `POST /` `/api/session` - login
* `DELETE /` `/api/session` - logout
### `items`
* `GET /` `/api/items` - returns relevant items
* `GET /` `/api/item/:id` - returns a item
### `reviews`
* `POST /` `/api/items/:item_id/reviews` - creates a review for an item
* `PATCH /` `/api/reviews/:id` - edits a review 
* `DELETE /` `/api/items/:item_id/reviews/:id` - deletes a review for an item
### `carts`
* `GET /` `/api/cart` - returns a shopping cart for a user

