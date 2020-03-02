### `users`

| Column Name    |  Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| store_name   | string    |  | (will likely remove)
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* has_one :cart
* has_many :products
* has_many :authored_reviews
* has_many :liked_products


<br>
<br>


### `products`

| Column Name | Data Type | Details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| name        | string    | not null, indexed, unique              |
| description | text      | not null                               |
| price       | decimal   | not null                               |
| seller_id    | integer   | not null, foreign key                  |
| category_id | integer   | not null, indexed, unique, foreign key |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

* belongs_to :category
* belongs_to :seller
* has_many :carts
* has_many :reviews
* has_many :likes, :as => :likeable


<br>
<br>

### ` cart_items `

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, foreign key          |
| quantity    | integer   | not null                       |
| fulfilled   | boolean   | not null 
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* belongs_to :user 
* belongs_to :product


<br>
<br>




### `reviews`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | text      | |
| author_id   | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |
| rating      | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* belongs_to :user 
* belongs_to :product

Note: Reviews on Etsy website do not have titles

<br>
<br>


### `categories` (Bonus)

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* has_many :products


### `taggings` (Bonus) - joins table between product and categories

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| product_id  | integer   |                       |
| category_id | integer   |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


<br>
<br>



### `likes` (Bonus)

| Column Name   | Data Type | Details  |
|---------------|-----------|----------|
| id            | integer   | not null |
| likeable_type | string    | not null |
| likeable_id   | integer   | not null |

* belongs_to :likeable, :polymorphic => true

