This document is going to breakdown the following figure

![object_model](https://github.com/iggy12345/robinhood_tradebot/blob/master/docs/images/Domain_Model_Diagram.png)

As you can see, there are a lot of moving parts in this project, so I'm going to break it down into several steps, first, though, if you haven't read the article on how all of these modules operate, you should probably start [there](./messages):

1. [The Database and the Vault](#The-Database)
2. Trade Controller
3. Data Monitor
4. Timers
5. CLI Override

## [The Database](#The-Database)

The database structure looks like this

![db_architecture](https://github.com/iggy12345/robinhood_tradebot/blob/master/docs/images/db_architecture.png)

There are 7 tables in total, each of these tables had a descriptor class, which are in the [objects](https://github.com/iggy12345/robinhood_tradebot/tree/master/tradebot/objects) directory. Each `Descriptor` object has static methods for creating its corresponding SQL table.

- **Stocks**: Describes a list of quoted stocks and their ask/bid price/sizes, but it does not include information about how many stocks the user owns. Its properties include:
  - *acronym*: string
  - *ask_price*: float
  - *bid_price*: float
  - *ask_size*: int
  - *bid_size*: int
- **ManagedStocks**: Describes a list of managed stocks, that the user owns, or would like managed, unlike the *Stocks* table, this includes the number of shares. There can be multiple Managed Stocks of the same acronym, which is why it is its own table. Its properties include:
  - *id*: int
  - *stock_acronym*: string
  - *shares*: int
  - *last_price*: float
- **StockUpdates**: This table describes the changes that have been made to the monitors, tracking them over time. Its properties include:
  - *acronym*: string
  - *ask_price*: float
  - *bid_price*: float
  - *ask_size*: int
  - *bid_size*: int
  - *date*: date
- **StockTransactions**: This table documents transactions as they occur. Its properties include:
  - *id*: int
  - *managed_stock_id*: int
  - *buy_sell*: bool
  - *price*: float
  - *shares*: int
  - *date*: date
- **StockLimits**: This table describes the limits that are implemented on each *Managed Stock*
  - *managed_stock_id*: int
  - *type*: string
  - *upper*: float
  - *lower*: float
- **BalanceLedger**: This table describes changes in the account balance over time.
  - *balance*: float
  - *date*: date

### [The Vault](#The-Vault)

The Vault object is a singleton, that monitors and wraps the functionality of the SQL database. You can send `Message` objects to it in order to execute SQL queries. [`source`](https://github.com/iggy12345/robinhood_tradebot/blob/master/tradebot/controllers/stock_vault.py)