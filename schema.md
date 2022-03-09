### Users

| column name | data type | details |
| ----------- | --------- | ------- |
| `id`          | integer   | not null, primary key |
|`username`|	string |	not null, indexed, unique
|`email` |	string |	not null, indexed, unique
|`password_digest` |	string |	not null
|`session_token` |	string	| not null, indexed, unique
|`created_at` |	datetime	| not null
|`updated_at` |	datetime	| not null

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* has_many `posts`
* has_many `favorite_items`
* has_many `favorite_shops`
* has_many `reviews`


### Posts

|column name | data type | details |
| ---------- | --------- | -------|
| `id`         | integer   | not null, indexed, unique |
| `images` | array | |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
|`created_at` |	datetime	| not null|
| `updated_at` |	datetime|	not null|

* `author_id` references `users`
* index on `author_id`
* belongs_to `author`
