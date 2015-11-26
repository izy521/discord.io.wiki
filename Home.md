# discord.io
**A library to create clients for [Discord](https://discordapp.com) using Node.js.**

[![forthebadge](http://forthebadge.com/images/badges/ages-12.svg)](http://forthebadge.com)

### Warning:
There is no official API for Discord as of yet, the developers have been kind enough to allow us to reverse engineer their undocumented API for our libs. Things may break suddenly, simply post an issue (or notify me in a channel) and I'll get to it.

### Requirements:
**Required**:
* Node.js 0.10.40 or greater
* Request module
* ws module

**Optional**:
* ffmpeg/avconv (and added to PATH)
* node-opus module (required for sending audio streams)

### Getting Started:
`npm install discord.io`
```javascript
var DiscordClient = require('discord.io');
var bot = new DiscordClient({
    email: "",
    password: "",
    autorun: true
});

bot.on('ready', function() {
    console.log(bot.username + " - (" + bot.id + ")");
});

bot.on('message', function(user, userID, channelID, message, rawEvent) {
    if (message === "ping") {
        bot.sendMessage({
            to: channelID,
            message: "pong"
        });
    }
});
```