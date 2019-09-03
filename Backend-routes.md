# Backend routes
## HTML
* `Get /` - redirect to `StaticPagesController#root`

### `account`
* `GET /account` - display the profile of a certain user (if logged in)
* `GET /account/banking` - display banking component of profile
* `GET /account/history` - display history component of profile
* `GET /account/documents` - display documents component of profile
* `GET /account/freestocks` - display freestocks component of profile
* `GET /account/settings` - display account settings of profile

## API Endpoints

### `session`
* `POST api/session` - log in
* `DELETE api/session` - log out

### `users`
* `POST users/` - sign up

### `stocks`
* `GET stocks` - get all stocks' list
* `GET stocks/:stockName` - get information of a certain stock
* `POST stocks/:stockName` - buy/sell a stock
* `POST stocks/:stockName/watchlist` - add a stock to the user's watchlist
* `DELETE stocks/:stockName/watchlist` - remove a stock from the user's watchlist
