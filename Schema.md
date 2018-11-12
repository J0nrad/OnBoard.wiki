# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `price               | integer   | not null                       |
| `seller_id`          | integer   | not null, indexed, foreign key |
| `lat`                | float     | not null                       |
| `lng`                | float     | not null                       |
| `sold`               | boolean   | not null,                      |
| `catagory`           | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `seller_id` references `users`
+ index on `seller_id`
+ index on `location` 
+ index on `catagory` 

## `products_rental`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `product_id`         | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `price`              | integer   | not null                       |
| `start_date`         | integer   | not null, indexed, foreign key |
| `end_date`           | integer   | not null, indexed, foreign key |
| `user_id`            | integer   | not null, indexed, foreign key |
| `status`             | boolean   | not null,                      |
| `catagory`           | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |


## `messages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `product_id`      | integer   | not null, indexed, foreign key |             
| `message_body`    | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`
+ `product_id` references `products`
+ index on [:product_id, :catagory, :author_id] 

## `favorites` aka likes
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `product_id`        | integer | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `product_id` references `products`
+ index on `user_id, unique: true`
+ index on `product_id` 
+ index on [:product_id, :user_id], unique: true

## `reviews` 
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   | not null, indexed, foreign key |
| `rating`          | integer   | not null                       |
| `body` .          | string    | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`  
+ index on `author_id, unique: true` 

## `chats` 
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `message_id`      | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `message_id` references `messages`
+ index on [:author_id, :message_id], unique: true` 

// We don't need a separate index for `chirp_id` because the first index adds it for us.
