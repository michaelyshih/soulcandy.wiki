
## `users`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many carts`


## `cart_items`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign_key
`product_id` | integer | not null, foreign_key
`amount` | integer |
`created_at` | datetime | not null
`updated_at` | datetime | not null

* foreign key on `user_id`
* foreign key on `product_id`
* `belongs_to users`
* `belongs_to products`


## `products`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`name` | string | not null
`price`  | float | not null
`color` | string | not null
`details` | string | not null
`wired` | boolean | not null 
`gaming` | boolean | not null 
`headset` | boolean | not null 
`accessory` | boolean | not null 
`created_at` | datetime | not null
`updated_at` | datetime | not null

* has_many reviews
* has_many cart_items
* has_many product_category
* has_many categories through product_category


## `reviews`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`name` | integer | not null
`body` | text | not null
`rating` | integer | not null 
`product_id` | integer | not null, foreign_key
`user_id` | integer | not null, foreign_key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* rating between min:1 max:5
* foreign key `user_id`
* foreign key `product_id`
* `belongs_to users`
* `belongs to products`


## `product_categories`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`product_id` | integer | not null, foreign_key
`category_id` | integer | not null, foreign_key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* foreign key `product_id`
* foreign key `category_id`



## `categories`

column name | data type | details
-- | -- | --
`id` | integer | not null, primary key
`name` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* has_many product_category
* has_many products through product category
* `belongs_to products`
