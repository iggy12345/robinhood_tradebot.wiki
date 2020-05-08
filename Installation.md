When the program runs for the first time, it tries to create it's own files and directories. This includes creating a folder `~/.robin_trader/`, a sql database, and a temporary directory `/tmp/.robin_trader/` for storing you user authorization key between runs.

To get this set up, you need to first clone the [github repository](https://github.com/iggy12345/robinhood_tradebot) into a directory that you'd like to have the source code stored at (this is temporary, an installer script will be written in the future).

Next you need to provide your login credentials, inside of [settings.py](../settings.py), you need to replace `Your Username/Email Here` with you robinhood email address, and replace `Your Password here` with your robinhood password. 

Once this is done, you need to run [main.py](../main.py) you shouldn't need any prerequisites except for a python interpreter that is at least 3.6+. I've hand written the entire api process, so it only uses built-in libraries.

Once you run the main program for the first time, the folders and files will be populated and a `cli` will be activated in your console, from this interface you can add/remove/edit your managed stocks, or get quotes, or trigger timers, or adjust the system as necessary. See the [CLI](./cli) manual for more information

### Examples

TODO