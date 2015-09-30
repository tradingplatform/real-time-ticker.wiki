# Overview
WebSocket communications with the MarketData server is fairly straightforward.

The javascript code for opening a websocket connection to the MarketData server looks essentially like this:
<pre>
var wsConnection = window.WebSocket || window.MozWebSocket;
window.ws = new wsConnection('ws://10.1.102.72:**2222**/'); // <--- REMEMBER THE PORT, LOL!
</pre>

// when the server sends messages down to the client, this is called
ws.onmessage = function (evt) {
    var quote = JSON.parse(evt.data);
    buildTickerHtml(quote);
};

// when the connection is established, this is called
ws.onopen = function () {
    // perform any actions relevant to post-connection tasks
};

// when the connection is closed, this is called
ws.onclose = function () {
    // perform any actions relevant to post-closure tasks
}
</pre>

### Considerations
The `evt` parameter passed in the `onmessage()` callback contains the `data` member which will be formatted by the MarketData server as a JSON format string. Refer to the `Quote` class contract in the `Infusion.Trading.MarketData.Models` project for the JSON contract.