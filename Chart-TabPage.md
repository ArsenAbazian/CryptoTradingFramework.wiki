This tab page contains a chart, visualizing all the data that the strategy receives and produces. Candlesticks, indicators, signals e.t.c.

![Chart](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/SimulationWindow-Chart.png)

What data will be shown and how it will be organized depends on the strategy. This article describes data visualization produced by TaSimpleStrategy.

For this strategy data organized into two panes. On the first pane candlesticks, support and resistance levels and signals are shown. The second pane shows your available deposit, current loss and earned money.

Signals are visualized like **tooltip** on the chart. They are related to the candlesticks. Tooltips are interactive. If you click on it the tooltip will be shown, which contains information about all the opened and closed positions for selected candlestick. Almost always there are pair of tooltips. One for the open position and one for the close. When you **click** on one of them, the second tooltip also will be highlighted, like on the picture below.

![ToolTip](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/Chart-OpenedPosition-ToolTip.png)

**Note** that on the picture tooltips background is **green**. This means that the long position opened for this candlestick was closed with profit. If the position closed by stop-loss (of course if you enable stop-loss) then tooltips background is **pink**.

![Red Tooltip](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/Chart-OpenedPosition-ToolTip-Red.png)

And finally, tooltips showed for [https://github.com/ArsenAbazian/CryptoTradingFramework/wiki/DCA](positions opened by DCA) has an orange background.

![ToolTip Orange](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/Chart-OpenedPosition-ToolTip-Orange.png)

When you **click** on open position tooltip and for this position also DCA positions were opened, all the corresponding tooltips will be highlighted.

When you make **double-click** on the tooltip the window with opened position history will be shown on the screen.
![DetailChart](https://github.com/ArsenAbazian/CryptoTradingFramework/blob/master/Help/Chart-ShowDetailChart.gif)
