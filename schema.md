### Users

| column name | data type | details |
| ----------- | --------- | ------- |
| `id`          | integer   | not null, primary key |
|`name`|	string |	not null, indexed, unique
|`email` |	string |	not null, indexed, unique
|`password_digest` |	string |	not null
|`session_token` |	string	| not null, indexed, unique
|`created_at` |	datetime	| not null
|`updated_at` |	datetime	| not null

* index on `email`, unique: true
* index on `session_token`, unique: true

### Products

|column name | data type | details |
| ---------- | --------- | -------|
| `id`         | integer   | not null, indexed, unique |
| `title` | string | not null, indexed|
| `category` | string | not null, indexed |
| `description` | text | not null |
| `price` | decimal | not null |
| `seller_id` | integer | not null, indexed, foreign key |
|`created_at` |	datetime	| not null|
| `updated_at` |	datetime|	not null|

* `seller_id` references `users`
* index on `seller_id`
* index on `title`

### Cart

|column name |	data type |	details |
| ----------| ---------- | ------------|
| `id`  |    integer | not null, indexed, primary key|
| `user_id` | integer | not null, foreign key |
| `product_id` | integer | not null, indexed, foreign key|
| `quantity`  | integer | not null |
|`created_at` |	datetime	| not null|
| `updated_at` |	datetime|	not null|
* index on `user_id` and `product_id`
* index on `[user_id, product_id], unique: true`
* `user_id` references a `user`
* `product_id` references a `product`

### Reviews

|column name |	data type |	details |
| --------- | ---------- | ------------|
|`id`	|integer|	not null, primary key|
|`user_id`|	integer|	not null, indexed, foreign key|
|`product_id`|	integer|	not null, indexed, foreign key|
| `rating` | integer | not null |
| `content` | text |  |
| `helpful` | boolean | not null, default: false |
|`created_at`|	datetime|	not null|
|`updated_at`|	datetime	|not null|

* `user_id` references `users`
* `product_id` references `products`
* index on [:product_id, :user_id], unique: true

----------

_not sure if favorites and favorites shops will be needed:_

### Favorites

|column name |	data type |	details |
| --------- | ---------- | ------------|
|`id`	|integer|	not null, primary key|
|`user_id`|	integer|	not null, indexed, foreign key|
|`listing_id`|	integer|	not null, indexed, foreign key|
|`created_at`|	datetime|	not null|
|`updated_at`|	datetime	|not null|

* `user_id` references `users`
* `listing_id` references `listings`
* index on [:listing_id, :user_id], unique: true
* belongs_to `listing`
* belongs_to `user`

### Favorite Shops

|column name |	data type |	details |
| --------- | ---------- | ------------|
|`id`	|integer|	not null, primary key|
|`user_id`|	integer|	not null, indexed, foreign key|
|`created_at`|	datetime|	not null|
|`updated_at`|	datetime	|not null|

* `user_id` references `users`
* index on [:user_id], unique: true
* belongs_to `user`