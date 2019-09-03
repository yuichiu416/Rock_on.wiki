

# Database Schema

## `users`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## `stocks`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
name | string | not null, indexed, unique
symbol | string | not null, indexed, unique
price | integer | not null
today | float | not null
popularity | integer | not null
analyst_ratings | integer | not null
CEO | string | not null
employees | integer | not null
headquarters | string | not null
founded | integer | not null
market_cap | float | not null
price-earnings_ratio | float | not null
dividended_yield | float | not null
average_volume | float | not null
created_at | datetime | not null
updated_at | datetime | not null

* index on `name`, unique: true
* index on `symbol`, unique: true

## `watchlists`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
user_id | integer | not null, indexed
stock_id |integer |not null, indexed
created_at | datetime | not null
updated_at | datetime | not null

* index on `user_id, stock_id`, unique: true

## `shares`
column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
user_id | integer | not null, indexed
stock_id | integer | not null, indexed
amount| integer | not null
created_at | datetime | not null
updated_at | datetime | not null

* index on `user_id, stock_id`, unique: true

## `transactions`
column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
user_id | integer | not null, indexed
stock_id | integer | not null, indexed
amount| integer | not null
created_at | datetime | not null
updated_at | datetime | not null

* index on `user_id, stock_id`

## `portfolio`
The information in portfolio can be calculated from other information.
Will utilize Alpha Vantage API (IEX) later.