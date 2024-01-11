# Postgres Database Schema 

## `users`
| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| **`id`**              | bigint    | not null, primary key     |
| **`username`**        | string    | not null, indexed, unique |
| **`email`**           | string    | not null, indexed, unique |
| **`password_digest`** | string    | not null                  |
| **`session_token`**   | string    | not null, indexed, unique |
| **`created_at`**      | datatime  | not null                  |
| **`updated_at`**      | datatime  | not null                  |

* index on username, email, session_token, unique: true
* has_many :reviews 


## `reviews` 

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| **`id`**         | bigint    | not null, primary key          |
| **`body`**       | string    | not null                       |
| **`rating`**     | float     | not null                       |
| **`user_id`**    | integer   | not null, indexed, foreign key |
| **`trail_id`**   | integer   | not null, indexed, foreign key |
| **`created_at`** | datatime  | not null                       |
| **`updated_at`** | datatime  | not null                       |

* user_id references users 
* trail_id references trail
* index on user_id 
* belongs_to :user
* belongs_to :trail


## `trails` 
 column name         | data type | details                       |
|--------------------|-----------|--------------------------------|
| **`id`**           | bigint    | not null, primary key         |
| **`name`**         | string    | not null                      |
| **`description`**  | string    | not null                      |
| **`location`**     | string    | not null                      |
| **`difficulty`**   | string    | not null                      |
| **`length`**       | float     | not null                      |
| **`created_at`**   | datatime  | not null                      |
| **`updated_at`**   | datatime  | not null                      | 

* has_many :reviews 

