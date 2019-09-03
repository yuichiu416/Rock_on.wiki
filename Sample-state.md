
```
{
    entities: {
        stocks: {
            1: {
                id: 1,
                "Name": "AMD",
                "Owned Shares": 33,
                "Current Price": 30.46,
                "Change": 2.51,
                "Your Equity": 1021.85,
                "Cost": 1002.53,
                "Today's Return": -15.84,
                "Total Return": 18.82
                "Your Average Cost": 30.38,
                "Shares": 33,
                "Portfolio Diversity": 15.77,
                "Cash Held for Exercise": 0.00,
                "CEO": "Lisa T.su",
                "Employees": 10100,
                "Headquarters": "Santa Clara, California",
                "Founded": 1969,
                "Market Cap": "34.14B",
                "Price-Earnings Ratio": 178.49,
                "Dividend Yield": 0,
                "Average Volume": "53.39M",
                "High Today": 31.14,
                "Low Today": 30.68,
                "Open price": 30.9,
                "Volume": "23.00M",
                "52 Week High": 35.55,
                "52 Week Low": 16.03

            },
            2: {
                id: 2,
                "Name": "MSFT",
                "Owned Shares": 0,
                "Current Price": 135.50,
                "Change": -1.2,
                "CEO": "Satya Nadella",
                "Employees": 144000,
                "Headquarters": "Redmond, Washington",
                "Founded": 1975,
                "Market Cap": "1.05T",
                "Price-Earnings Ratio": 27.19
                "Dividend Yield": 1.37,
                "Average Volume": "22.25M",
                "High Today": 172.2,
                "Low Today": 135.85,
                "Open price": 136.52,
                "Volume": "8.61M",
                "52 Week High": 141.68,
                "52 Week Low": 93.96
            }
        },
        watchlist: {
            id: 1,
            user_id: 1,
            stock_ids: [2, 3, 42, 89],
        },
        transaction:{
            id: 1,
            user_id: 1,
            stock_id: 2,
            amount: -20,
        },
        portfolio:{
            "Total Portfolio Value" :{
                "Stocks & Options": 920,
                "Cash": 80,
                total: 1000
            },
            "Stocks":{
                1: {
                    "Name": "Microsoft",
                    "Symbol": "MSFT",
                    "Shares": 15
                    "Price": 136.47,
                    "Average Cost": 136.39,
                    "Total Return": 1.35,
                    "Equity": 2046.75
                },
                2: {
                    "Name": "Vanguard Total Stock Market ETF",
                    "Symbol": "VTI",
                    "Shares": 9
                    "Price": 147.85,
                    "Average Cost": 148.39,
                    "Total Return": -4.35,
                    "Equity": 1311.64
                }
            }  
        }
    }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        buying: ["Amount can't be 0"],
        selling: ["Amount can't be 0"],
        searching: ["The stock doesn't exist"]
    },
    session: { 
        user: {
            id: 11,
            username: "roger",    
            imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
        },
}
```