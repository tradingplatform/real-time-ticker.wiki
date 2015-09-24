# Current high-level overview

![High Level Overview Diagram](https://github.com/tradingplatform/real-time-ticker/blob/c8661f06dab704a917cd6e9918f9247d185fe589/doc/trade-platform-layers.png)

## Notes
As you can see, the WebSockets server is externally dependent on the base ZMQ server. 

Not the best of designs since we now have an extra point of failure from a job scheduling point of view. 

I'm planning to collapse the WebSockets server into the ZMQ server, which will then become more of a universal server which will eventually provide services over ZMQ (as its native service), as well as WebSockets and REST.

#Some Takeaways From 2015-09-23 Meeting (Nishit, Roy, Joe)
- would be great to have some way to interact with tickers
- would be great to have a banner capability (iframe?) embedded into web pages
