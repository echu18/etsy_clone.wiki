### `Users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* Has one cart
* Has one store


### `Products`

| Column Name | Data Type | Details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| name        | string    | not null, indexed, unique              |
| description | text      | not null                               |
| price       | decimal   | not null                               |
| store_id    | integer   | not null, foreign key                  |
| category_id | integer   | not null, indexed, unique, foreign key |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

* Belongs to category
* Belongs to store
* Belongs to seller, through store


### `Store`

| Column Name | Data Type | Details                                |
|-------------|-----------|----------------------------------------|
| id          | integer   | not null, primary key                  |
| name        | string    | not null, indexed, unique, foreign key |
| seller_id   | integer   | not null, indexed, unique, foreign key |
| created_at  | datetime  | not null                               |
| updated_at  | datetime  | not null                               |

* Belongs to seller (user class)


### `Cart Items`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| cart_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, foreign key          |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* Belongs to product
* Belongs to cart


### ` Cart `

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* Belongs to user



### `Category`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


