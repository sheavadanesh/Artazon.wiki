# Postgres Database Schema

## `users`
| **column name**    | **data type**   | **details**    |
| --------------- |:-------------:| -----------------------:|
| `id`              | integer       |not null, primary key    |
| `name`        | string        |not null|
| `email`          | string        |not null, indexed, unique|
| `password_digest` | string        |not null                 |
| `session_token`   | string        |not null, indexed, unique|
| `created_at`      | datetime      |not null                 |
| `updated_at`      | datetime      |not null |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `items`
| **column name**   | **data type**    | **details**    |
| --------------- |:-------------:| -----------------------:|
| `id` | integer       |not null, primary key    |
| `title`| string        |not null|
| `artist`| string        |not null|
| `year`| datetime        |not null|
| `description`| string        |not null|
| `style`| string        |not null|
| `type`| string        |not null|
| `price`| float        |not null|
| `seller_id` | integer        |not null, indexed, foreign key|
| `created_at`      | datetime      |not null                 |
| `updated_at`      | datetime      |not null |
* `seller_id` references `users`
* index on `seller_id, unique: true`

## `reviews`
| **column name**    | **data type**     | **details**   |
| --------------- |:-------------:| -----------------------:|
| `id`              | integer       |not null, primary key    |
| `rating`          | integer        |not null|
| `body`        | string        ||
| `user_id`          | integer        |not null, indexed, foreign key|
| `item_id`          | integer        |not null, indexed, foreign key|
| `created_at`      | datetime      |not null |
| `updated_at`      | datetime      |not null |
* `user_id` references `users`
* `item_id` references `items`
* index on `[:user_id, :item_id], unique: true`

## `carts`
| **column name**    | **data type**     | **details**     |
| --------------- |:-------------:| -----------------------:|
| `id` | integer       |not null, primary key    |
| `user_id`| integer  |not null, indexed, foreign key|
| `created_at`      | datetime      |not null                 |
| `updated_at`      | datetime      |not null |
* `user_id` references `users`
* index on `:user_id, unique: true`

## `cart_items`
| **column name**    | **data type**     | **details**     |
| --------------- |:-------------:| -----------------------:|
| `id` | integer       |not null, primary key    |
| `quantity`| integer  |not null|
| `item_id`| integer  |not null, indexed, foreign key|
| `cart_id`| integer  |not null, indexed, foreign key|
| `created_at`      | datetime      |not null              |
| `updated_at`      | datetime      |not null |
* `item_id` references `items`
* `cart_id` references `cart`
* index on `[:item_id, :cart_id], unique: true`
