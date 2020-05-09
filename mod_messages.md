# Module Message Reference

This page contains a directory of every [Message](https://github.com/iggy12345/robinhood_tradebot/blob/master/tradebot/messaging/message.py) that any module in the [Modules Section](./Modules) can send or receive

## [Vault](#Vault)

### Receives:
- *vault_request*: title
  - *add_stock*: Adds a given `ManagedStock` object to the `ManagedStocks` table
  - *add_stocks*: Adds a list of given `ManagedStock` objects to the `ManagedStocks` table
  - *add_monitor*: Adds a given `Stock` object to the `Stocks` table
  - *add_monitors*: Adds a list of given `Stock` objects to the `Stocks` table
  - *remove_stock*: Takes a `ManagedStock`'s id as a payload and removes it from the `ManagedStocks` table
  - *remove_monitor*: Takes an `acronym` string as the payload and removes the `Stock` from the `Stocks` table
  - *get_stock_names*: Returns a list of all of the acronyms in the `Stocks` table, places the list into the req_out queue for retrieval
  - *get_info*: Takes an `acronym` string as the payload and returns quote information
  - *update_stock*: Takes a `StockUpdateDescriptor` object and updates the given `Stock` to reflect those changes.
  - *update_monitor*: Takes a `Stock` object and updates the contents of the given `Stock` object in the `Stocks` table.
  - *add_transaction*: Takes a `StockTransaction` object and inserts it into the `StockTransactions` table **Warning**: This cannot be undone
  - *add_balance_update*: Takes a `BalanceUpdateDescriptor` and adds it to the `BalanceLedger` table **Warning**: This cannot be undone
  - *add_limit*: Adds a limit to the `StockLimits` table
  - *update_limit*: Replaces the contents of a `LimitDescriptor` int he `StockLimits` table with the given `LimitDescriptor`

### Sends

None

## [Data Monitor](#Data-Monitor)

TODO

## [Trade Controller](#Trade-Controller)

TODO

## [Timer](#Timer)

TODO

### [Market Timer](#Market-Timer)

TODO

### [Timer Relay](#Timer-Relay)

TODO