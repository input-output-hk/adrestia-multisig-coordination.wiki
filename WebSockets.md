Socket IO v3 is used to implement the notification service.

In order to connect a client to the MCS via WebSockets, you must consider the following:

- Be aware of [Socket IO protocol](https://github.com/socketio/socket.io-protocol)
- In case of using Socket IO, you must use v3. Due to several breaking changes, a v2 client will not be able to connect to a v3 server.
- By default, the client will try to establish a WebSocket connection, and fall back to XHR/JSONP polling.

## Socket IO Client

### Client initialization

To initialize client and connect you must provide:

- URL (MCS)
- Path: `/notifications`

Default options should be enough to connect but consider `forceNew` option for troubleshooting

### Client subscription

To subscribe to MCS notifications you should emit a `subscribe` event with a channelId

> client.emit('subscribe', {"channelId": 'CE57D8BC990447C7EC35557040756DB2A9FF7CDAB53911F3C7995BC6BF3572CDA8C94FA53789E523A680DE9921C067F6717E79426DF467185FC7A6DBEC4B2D57'})

You will receive a response `subscribe` event with subscription confirmation and corresponding events like `new_message` for new messages, so you should listen to those events:

> client.on('subscribe', (event) => {...})

- `subscribe` response will include a confirmation message

> client.on('new_message', (event) => {...})

- `new_message` events will include the message content

## WebSockets Client

In case you are not using Socket IO client, be aware of [Socket IO protocol](https://github.com/socketio/socket.io-protocol) to understand how to send/receive events and keep connection alive.

### Keep Connection Alive

On connection you will receive a message like this:

> 0{"sid":"WPp-hx2iUUYvXicCAAAu","upgrades":[],"pingInterval":25000,"pingTimeout":5000}

To keep connection alive, you must respond to ping event/message before ping timeout (which you received on connection) with a pong event/message.

- Ping event is "2"
- Pong event is "3"

### Send or receive messages

Message/Event format is:

> 42["eventName", data]

So, for subscribing to MCS you should send a message like:

> '42["subscribe",{"channelId": chanellId}]'

And you will receive messages like:

> '42["subscribe",{"message":"Subscribed to channel: channelId"}]'