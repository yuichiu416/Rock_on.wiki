
# Frontend routes
Our components or organized as follows:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`
* `/`
  * `ProfileSummary` - total portfolio value
  * `PopularCollections`
    * `CategoryItem` - such as *100 Most Popular*, *Technology*
  * `TopMovers` - top 4 items that changed the most
  * `WatchlistComponent`
    * `WatchlistItem` - shows *Name*, *Price*, *Shares* (if applicable) and *Today*
  * `NewsComponent`
    * `NewsItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
    * `ProfileSummary` - *Total Portfolio Value*, *Stocks & Options* and *Cash* value
    * `StocksSummary` - *Name*, *Symbol*, *Shares*, *Price*, *Average Cost*, *Total Return* and *Equity*
* `/collections/:categoryName`
  * `StocklistItem` - *Name*, *Symbol*, *Price*, *Today*, *Market Cap*, *Popularity*, *Analyst Ratings*
* `/stocks/:stockName`
  * `OwnedStockSummary` if owns any shares
  * `StockInfoComponent` - ***Your Equity*** (total value), *Cost*, *Today's Return*, *Total Return*. ***Your Average Cost***, *Shares*, *Portfolio Diversity*, *Cash Held for Exercise*.
  * `NewsComponent`
    * `NewsItem` - *Title*, *Image*, *Description*, *Views*
  * `TransactionComponent` - on the right side of the screen, *buy/sell stock*, *Shares number*, *Market Price*, *Estimated Cost*, *Available Buying Power*
