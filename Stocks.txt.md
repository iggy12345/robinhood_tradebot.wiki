### [Stocks.txt](#Stocks_txt)
#### Deprecated: Please use the [cli](./cli) instead

The format of [stocks.txt](./stocks.txt) is as follows

```
acronym shares [[type] upper_sell lower_buy]
```

Where:
- *acronym* is the acronym of the stock
- *shares* is the number of shares you'd like to have managed
- *upper_sell lower_buy* are the points, in percentage, that you'd like to auto-trade your stocks. By default this is +/- 5%
    - *type* is the type of auto-trade you'd like to do, by default this is `%`:
        - `$` specifies a hard set limit to sell and buy at, that is the exact price to buy and sell is stated.
        - `%` specifies a percentage limit to sell and buy at, that is when the price goes above a set percentage, it is sold, and when it goes below one, it is bought.
        - `#` specifies a dollar difference, when the price goes a certain dollar amount above, or below, it is bought, or sold
    
    For example:
    ```
    AAPL 10 % 1.10 0.95
    ```
    will manage 10 shares of Apple and auto sell when the current bid price is 10% above the current price, and auto buy when the ask price falls back down to 95% of what it is now.
    
    Or for another example:
    
    ```
    AAPL 10 # 1.10 0.95
    ```
    
    Means that 10 shares of Apple will be sold when the bid price goes up by $1.10, and bought when the ask price goes below by $0.95.
    
    And finally, one last example:
    ```
    AAPL 10 $ 1.10 0.95
    ```
  
    Means that you have 10 shares of Apple and you'd like to sell them once they go over $1.10 and buy when they go below $0.95.
    
    The `lower_buy` needs to be less than `upper_sell`.
    
    You can also specify specific dollar amounts to trade at by placing a `$` before the number.
    