![BreakDown Parameters](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/TaSimpleStrategy-BreakDownParameters.png)

Well, this is the so-called BreakDown part of strategy logic. It allows you to detect the following situation (I like to call it "Red Waterfall"): 
![BreakDown](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/TaSimpleStrategy-BreakDownInAction.png)

Most of the parameters used to control the BreakDown algorithm are identical to the parameters used for BreakUp: These are

* **Enable**
* **AllowedDepositPc**
* **EnableStopLoss**
* **StopLossPc**
* **MinProfitPc**
* **AllowTrailing**
* **TrailingStopLossPc**
* **DCAStartPercent**
* **DCAStartAmountFraction**
* **DCAEndPercent**
* **DCAEndAmountFraction**
* **DCALevelCount**

So please refer to the [BreakUp Parameters](https://github.com/ArsenAbazian/CryptoTradingFramework/wiki/TaSimpleStrategy-BreakUp-Parameters) article to understand what these parameters do.

The only one specific parameter is the **MinSupportBreakValue**. 