# **Database Schema**

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| email           | string    | not null, unique          |
| card_added           | boolean      | not null          |
| balance           | integer      | not null, default=0          |
| hashed_password | varchar   | not null                  |


## `payment_methods`

| column name  | data type | details                 |
|--------------|-----------|-------------------------|
| id           | integer   | not null, primary key   |
| user_id         | integer    | not null, foreign key     |
| last_4_digits         | string    |     allow null            |
| exp_date         | string    |   allow null             |
| payment_method_id         | integer    | *If I use Stripe*                |
| created_at   | datetime  | not null                |

* `user_id` references `users.id` on `users` table


## `transactions`

| column name  | data type | details                 |
|--------------|-----------|-------------------------|
| id           | integer   | not null, primary key   |
| sender_id         | integer    | not null, foreign key     |
| recipient_id         | integer    | not null, foreign key     |
| amount         | integer    | not null    |
| created_at   | datetime  | not null                |

* `sender_id` references `user.id` on `users` table
* `recipient_id` references `user.id` on `users` table


## `comments`

| column name    | data type | details                 |
|----------------|-----------|-------------------------|
| id           | integer   | not null, primary key   |
|transaction_id         | integer   | not null, foreign key   |
|content         | string   | not null   |
| created_at   | datetime  | not null                |

* `transaction_id` references `transaction.id` on `transactions` table