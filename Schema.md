# Postgres Database Schema 

## Users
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
* has_many :ratings 

## Reviews 

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| **`id`**         | bigint    | not null, primary key          |
| **`body`**       | string    | not null                       |
| **`user_id`**    | integer   | not null, indexed, foreign key |
| **`trail_id`**   | integer   | not null, indexed, foreign key |
| **`created_at`** | datatime  | not null                       |
| **`updated_at`** | datatime  | not null                       |

* user_id references users 
* trail_id references trail
* index on user_id 
* belongs_to :user
* belongs_to :trail
* has_many :rating

## Ratings 

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| **`id`**         | bigint    | not null, primary key          |
| **`user_id`**    | integer   | not null, indexed, foreign key |
| **`trail_id`**   | integer   | not null, indexed, foreign key |
| **`review_id`**  | integer   | not null, indexed, foreign key |
| **`rating`**     | float     | not null, indexed              |
| **`created_at`** | datatime  | not null                       |
| **`updated_at`** | datatime  | not null                       |

* user_id references users
* trail_id references reviews
* both index on user_id, trail_id and review_id
* belongs_to :user 
* belongs_to :review 
* belongs_to :trail
* index on rating

## Trails 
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
* has_many :ratings
