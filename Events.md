## Events

Some event handlers contain the `rawEvent` argument in the callback. This is just to provide you with the raw WebSocket event that Discord gives the actual client.

### ready

````javascript
bot.on('ready', function(rawEvent) { });
````

### message

````javascript
bot.on('message', function(user, userID, channelID, message, rawEvent) { });
````

* **user** : The user's name.
* **userID** : The user's ID.
* **channelID** : The ID of the room where the bot received the message.
* **message** : The chat message.

### presence

````javascript
bot.on('presence', function(user, userID, status, rawEvent) { });
````

* **user** : The user's name.
* **userID** : The user's ID.
* **status** : The user's status. Currently observed: ['online', 'idle', 'offline']

### debug

This event gives you **ANY** websocket message sent to your client. Useful if you want to create custom events for certain actions.

````javascript
bot.on('debug', function(rawEvent) { });
````

### err
````javascript
bot.on('err', function(error) { });
````

* **error** : Logs the backend error (login, connection issues, etc).

### disconnected

````javascript
bot.on('disconnected', function() { });
````