# Backend routes
## HTML
* `Get /` `StaticPagesController#root`

## API Endpoints

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `users`
* `GET /api/users` - returns the user information of displayed watchlists for the User Search feature
* `GET api/users/:userId` - display the profile of a certain user (if logged in)
* `POST /api/users/` - sign up

### `collections`
* `GET /api/collections` - get collection infomation
* `GET /api/collections/:categoryName` - get the stock list of a certain category

### `stocks`
* `GET /api/stocks` - get stock infomation
* `POST /api/stocks/:stoakName` - buy/sell a stock