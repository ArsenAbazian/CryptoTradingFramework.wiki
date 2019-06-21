TaSimpleStrategy BreakUp parameters used to configure the part of the strategy's logic, which detects the resistance breaks. 

![BreakUp Parameters](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/TaSimpleStrategy-BreakUpParameters.png)

* **Enable** - allows your strategy to detect resistance breaks. If Enable=true resistance breaks will be detected and corresponding long positions will be open. Otherwise if Enable=false, the strategy will do nothing.
* **EnableStopLoss** - allows the strategy to close the long position if trendline goes down after opening it.
* **StopLossPc** specifies the value in percent position's close price from open price. For example, the strategy opens a long position at $8000. The **StopLossPc** = 2, then the price goes below 8000 - 8000 * 2 / 100 = **7840** the strategy closes long position. **StopLossPc** used only when you check **EnableStopLoss** checkbox.
* **MinProfitPc** - specifies the value in percent from open price. Used to calculate the close price. For example, a long position opened at $8000. MinProfitPc is 10%. When price reaches 8000 + 8000 * 10 / 100 = 8800, the strategy will close position.
* **AllowTrailing** - allows the strategy to use trailing for the opened position. If trailing enabled, then the strategy will follow the price after open position and will update the close price according to the highest price after position open, and the value specified in **TrailingStopLossPc**. For example, TrailingStopLossPc = 2%, the highest price is 8500, then the close price = highest_price - highest_price * TrailingStopLossPc / 100 = 8500 - 8500 * 2 / 100 = 8330. When trendline after going up (common situation when trendline breaks resistance) changes its direction and goes below 8330, the position will close.
* **TrailingStopLossPc** - specifies the value in percent from the highest price after open position. The picture below shows the trailing mechanism in action (green line is the current price, the red one is the close price updated by trailing mechanism):

![Trailing](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/TaSimpleStrategy_TrailingInAction.png)
You can refer to the [Trailing](https://github.com/ArsenAbazian/CryptoTradingFramework/wiki/Trailing) article.