The most common case when you use CryptoTraderAuto is working with strategies. These can be predefined strategies (and not finished) created by me or strategies, created by you, based on predefined. Strategies window can be navigated through **Strategies** MenuItem from the main toolbar.

![Strategies Menu Item](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/CryptoTraderAuto-StrategiesMenuItem.png)

Here is the most common look of this window.

![Strategies Collection](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/CryptoTraderAuto-StrategiesCollectionAtGlance.png)

Strategies Collection window has the following toolbar.

![Strategies Collection Toolbar](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/CryptoTraderAuto-StrategiesCollectionToolbar.png)

* **Add** MenuItem allows you to add new strategy and configure its parameters.
* **Remove Selected** MenuItem allows you to remove (unable to recover) selected strategies from strategies list.
* **Edit** MenuItem allows you to edit the selected strategy's parameters. Please do not press this button when strategies Run in real-time.
* **Run!** MenuItem runs strategies in real-time for trading. This is serious :). Please press this button when you sure about all the parameters and strategies configuration. This is your money :)
* **Stop** MenuItem stops all strategies from execution (working). This is needed when you want, for example, to change the strategy's parameters.
* **Simulation** MenuItem create for backtesting. After you configure strategy, you can test it on historical data and show/review strategy execution results. Really nice game :)
* **Optimize Params** MenuItem allow you to run backtesting many times for strategy's specified parameters and find parameters for maximum profit. (under development)
* **Show Log** MenuItem shows strategy working log history.
* **Settings** MenuItem shows Settings Window in which you can control Simulation parameters. Right now it contains only one parameter - **Days count**. This parameter affected on historical data. For example, if you specify 30 days, the application will download historical data for the latest 30 days (and then will update it once every day) for simulation.