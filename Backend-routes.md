# Backend routes
## HTML
* `Get /` - redirect to `StaticPagesController#root`

### `account`
* `GET /account` - display the profile of a certain user (if logged in)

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
