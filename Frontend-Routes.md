Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (Main Component)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/productListing`
  * `ProductIndex`
    * `ProductIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `ShoppingCartComponent`
    * `ProductIndex`
      * `ProductIndexItem`
* `/items/:itemId`
  * `ItemShow`
* `/reviews/:reviewId/edit`
  * `ReviewForm`
* `/carts/:cartId`
  * `CartShow`

