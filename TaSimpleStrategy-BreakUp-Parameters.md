TaSimpleStrategy BreakUp parameters used to configure the part of the strategy's logic, which detects the resistance breaks. 

![BreakUp Parameters](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/TaSimpleStrategy-BreakUpParameters.png)

* **Enable** - allows your strategy to detect resistance breaks. If Enable=true resistance breaks will be detected and corresponding long positions will be open. Otherwise if Enable=false, the strategy will do nothing.
* **EnableStopLoss** - allows the strategy to close the long position if trendline goes down after opening it. This is so-called [StopLoss](https://github.com/ArsenAbazian/CryptoTradingFramework/wiki/StopLoss).
* **StopLossPc** specifies the close price value in percent from open price. **StopLossPc** used only when you check **EnableStopLoss** checkbox. Please refer to the [StopLoss](https://github.com/ArsenAbazian/CryptoTradingFramework/wiki/StopLoss) article for greater details.
* **MinProfitPc** - specifies the value in percent from open price. Used to calculate the close price. For example, a long position opened at $8000. MinProfitPc is 10%. When price reaches 8000 + 8000 * 10 / 100 = 8800, the strategy will close position.
* **AllowTrailing** - allows the strategy to use [Trailing](https://github.com/ArsenAbazian/CryptoTradingFramework/wiki/Trailing) mechanism for the opened position.
* **TrailingStopLossPc** - specifies the value in percent from the highest price after open position. This parameter is used for [Trailing](https://github.com/ArsenAbazian/CryptoTradingFramework/wiki/Trailing).