# Dev notes: understanding the server configuration file
The REST service port is specified in the server app config file as follows:

`<add key="restServicePort" value="2223"/>`

The client REST api call should refer to this port when making calls.

# Current API

### Quote/{ticker}
Get the most recent quote for the specified ticker.

### Subscribe/{ticker}
Add a ticker to the subscription. This call updates both the ZMQ and WebSocket facets of the server.

## Future methods (in the works)

### Unsubscribe/{ticker}
