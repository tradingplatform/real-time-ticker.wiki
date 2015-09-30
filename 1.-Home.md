# Current high-level overview

![High Level Overview Diagram](https://github.com/tradingplatform/real-time-ticker/blob/c8661f06dab704a917cd6e9918f9247d185fe589/doc/trade-platform-layers.png)

## Notes
The server platform will be provisioning data services over WebSockets and REST calls. Additionally it will support PubSub sockets for clients requiring low latency.

The sole source of data feed is the Yahoo Financial site - over time, we will need to plug in additional data feeds to the system. Some refactoring is required in order to support this, but the intervening layers (`http://`, `ws://`) will not be affected - hence client-facing contracts will remain in good order.

#Some Takeaways From 2015-09-23 Meeting (Nishit, Roy, Joe)
- would be great to have some way to interact with tickers
- would be great to have a banner capability (iframe?) embedded into web pages
