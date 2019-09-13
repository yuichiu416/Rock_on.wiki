# Backend routes
## HTML
* `Get /` - redirect to `StaticPagesController#root`

## API Endpoints
### `session`
* `POST api/session` - log in
* `DELETE api/session` - log out

### `users`
* `POST users` - sign up

### `deposits`
* `POST /deposits` - Make a deposit or withdraw
* `GET /deposits/:user_id` - display all deposit infomation of a certain user

### `transactions`
* `POST /transactions` - Make a transaction
* `GET /transactions/:user_id?ticker=:ticker` - display all transaction information of a certain user buying/selling a certain stock