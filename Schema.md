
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

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `stocks`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
name | string | not null, indexed, unique
symbol | string | not null, indexed, unique
price | integer | not null
today | float | not null
popularity | integer | not null
analyst ratings | integer | not null
created_at | datetime | not null
updated_at | datetime | not null

* index on `usernnameame`, unique: true
* index on `symbol`, unique: true

## `watchlists`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
watchlist_id| integer | not null, indexed, unique
user_id | integer | not null, indexed, unique
stock_id | integer | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

* index on `watchlist_id, user_id`, unique: true

## `TODO: figure out how to store watchlist in a database properly`

## `shares`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
user_id | integer | not null, indexed, unique
stock_id | integer | not null, indexed, unique
amount| integer | not null
created_at | datetime | not null
updated_at | datetime | not null

* index on `user_id, stock_id`, unique: true