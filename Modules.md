This document is going to breakdown the following figure

![object_model](https://github.com/iggy12345/robinhood_tradebot/blob/master/docs/images/Domain_Model_Diagram.png)

As you can see, there are a lot of moving parts in this project, so I'm going to break it down into several steps, first, though, if you haven't read the article on how all of these modules operate, you should probably start [there](./messages):

1. [The Database and the Vault](#The-Database)
2. [Trade Controller](#Trade-Controller)
3. [Data Monitor](#Data-Monitor)
4. [Timers](#Timers)
5. [CLI Override](#CLI)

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

# [Controllers](#Controllers)

There are a number of modules in this project that all work together to accomplish the target goal of trading stocks, their interactions look like this:

![controller_architecture](https://github.com/iggy12345/robinhood_tradebot/blob/master/docs/images/controller_architecture.png)

## [The Vault](#The-Vault)

The Vault object is a singleton, that monitors and wraps the functionality of the SQL database. You can send `Message` objects to it in order to execute SQL queries. [[source]](https://github.com/iggy12345/robinhood_tradebot/blob/master/tradebot/controllers/stock_vault.py)

## [Trade Controller](#Trade-Controller)

The Trade Controller is a module that controls, you guessed it, trading, it monitors the account balance and takes triggers from the `DataMonitor` to either buy or sell target stock, it generates `StockTransaction`s which are documented by the `Vault`. [[source]](https://github.com/iggy12345/robinhood_tradebot/blob/master/tradebot/controllers/tradecontroller.py)

## [Data Monitor](#Data-Monitor)

The Data Monitor is a module that monitors stock quotes and updates ask/bid prices and sizes as they change, it also monitors stock limits and triggers the `Trade Controller` when stocks need to be bought or sold. [[source]](https://github.com/iggy12345/robinhood_tradebot/blob/master/tradebot/controllers/monitor.py)

## [Timers](#Timers)
 
 There are 3 things you should be aware of when it comes to timers, these classes control how often the `StockMonitor` checks the prices of stocks,
  and can be used for other purposes as well, as you see fit. These are their interactions and inheritance

![timer_architecture](https://github.com/iggy12345/robinhood_tradebot/blob/master/docs/images/timer_architecture.png)
  
 ### [Timer](https://github.com/iggy12345/robinhood_tradebot/blob/master/tradebot/controllers/timer.py)
 
 This is your average, everyday timer, it sends out a `Message` once every `interval` seconds.
 
 ### [MarketTimer](https://github.com/iggy12345/robinhood_tradebot/blob/master/tradebot/controllers/timer.py)
 
 This is an extension of the `Timer` class, it automatically pauses during aftermarket hours and on weekends.
 
 ### [TimerRelay](https://github.com/iggy12345/robinhood_tradebot/blob/master/tradebot/adapters/timer_relay.py)
 
 This baby is important, it allows you transform a `Timer` `Message` into a different `Message`. Quite handy.
 
## [CLI](#CLI)

The Command Line Interpreter (CLI) allows you to override just about any of the autonomous bits of the system, while also allowing you to add and remove stocks from the database, and update limit types. Eventually there will be a gui, but for now, this is what you get. For more information on how to use the cli see [its wiki page](./cli)