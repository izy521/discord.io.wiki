# Outdated
**This wiki is old and out of date, heavily. Use the documentation link on the Github's front page, please.**


# discord.io
**A library to create clients for [Discord](https://discordapp.com) using Node.js.**

[![forthebadge](http://forthebadge.com/images/badges/ages-12.svg)](http://forthebadge.com)

### Requirements:
**Required**:
* Node.js 0.12.x or greater
* Needle module
* ws module

**Optional**:
* ffmpeg/avconv (and added to PATH)
* node-opus module (required for sending audio streams)

### Getting Started:
`npm install discord.io`

**Token**:
This library requires your Discord OAuth2 bot's token, which you can retrieve from here: https://discordapp.com/developers/docs/intro.

```javascript
var Discord = require('discord.io');
var bot = new Discord.Client({
    autorun: true,
    token: ""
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