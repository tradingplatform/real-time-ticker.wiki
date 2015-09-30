#Step 1: Run the MarketData Server
Unpack the rar file `marketdata-server.rar` (found in `trade-platform\batch-test`) into a folder on the local drive, and run the following executable: `Infusion.Trading.MarketData.Server.exe`

The EXE is preconfigured to poll & publish a set of stock tickers. You can modify this by opening up the `Infusion.Trading.MarketData.Server.exe.config` file, and modifying this key:

    <add key="startupTickers" value="MSFT,GOOG,AAPL,GS"/>

#Step 2: Run the test HTML page:
Under the folder `trade-platform\batch-test` you should find the file `websocket-listener.html`. Open this in Chrome or Firefox (not sure if IE works since I haven't heard if IE supports websockets...) and confirm that the real-time updates in JSON text are being displayed properly.

There is also another sample html file: `stock-ticker.html` which can also be used.