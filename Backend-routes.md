# Backend routes
## HTML
* `Get /` - redirect to `StaticPagesController#root`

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
* `GET /api/stocks` - get all stocks' list
* `GET /api/stocks/:stockName` - get information of a certain stock
* `POST /api/stocks/:stockName/:myWatchlistId` - add a stock to my watchlist or remove it from a watchlist
* `POST /api/stocks/:stockName/:myWatchlistId/:transactionAmount` - buy/sell a stock. If the stock is not in the watchlist, the watchlistId should be filled with `0`