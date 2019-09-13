

# Frontend routes
Our components are organized as follows:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`
* `/`
  * RootNavBar - *Home icon*, *Search bar*, *Free Stock*, *Home*, *Notifications*, *Account*
  * PageContainer
    * ProfileOverviewContainer
      * ProfileOverviewComponent - shows *total value*, *change*, display in *1D*, *1W*, *1M*, *3M*, *1Y*, *ALL*
    * WatchlistContainer
      * WatchlistComponent - watchlist list
        * WatchlistItem - shows *Name*, *Price*, *Shares* (if applicable) and *Today*

* `/login`
  * PageContainer
    * SessionForm

* `/signup`
  * PageContainer
    * SessionForm

* `/stocks/:stockName`
  * PageContainer
    * OwnedStockSummaryComponent if owns any shares
    * AboutComponent - *Your Equity* (total value), *Cost*, *Today's Return*, *Total Return*. *Your Average Cost*, *Shares*, *Portfolio Diversity*, *Cash Held for Exercise*.
    
    * TransactionContainer
      * TransactionComponent - floating on the right side of the screen, *buy/sell stock*, *Shares number*, *Market Price*, *Estimated Cost*, *Available Buying Power*
