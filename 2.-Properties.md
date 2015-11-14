Once initialized, the bot contains all the information you'll need to start coding:

## Example:

```javascript
{
    "username": "Sera32",
    "id": "76137916358729728",
    "email": "email@provider.com",
    "discriminator": "7504",
    "avatar": "6d80d8f2ee45ff84ef37487bc9981944"
    "verified": true,
    "presenceStatus": "online",
    "connected": true,
    "internals": {
        ...
     },
    "directMessages": {
        ...
    },
    "servers": {
        ...
    }
}
```

### username

The client's username.

### id

The client's ID.

### email

The client's email.

### discriminator

The client's username discriminator.

### avatar

The client's avatar hash, can be used to get the avatar url.

`Example: https://cdn.discordapp.com/avatars/[userID]/[hash].jpg`

### verified

The client's verification status. Since this library doesn't allow account-less clients, this should always be `true` unless there's an issue.

### presenceStatus

The client's presence. Currently only `online` and `idle`, as observed by Discord.

### connected

The client's connection status to Discord.

### internals

Internal information, may not exist later...
```javascript
{
    "token": "...", //The client's authentication token.
    "gatewayUrl": "...", //The client's hub gateway connection.
    "settings": { //The client's client settings, only relative to the Discord client, but provided.
        ...
    },
    "sequence": 0 //The client's WebSocket event sequence number.
}
```

### directMessages

The client's direct messages. The reference IDs are the same as the user ID it's messaging, but if you need the channel ID, it's within as the `id` property.

```javascript
{
    "66186356581208064": { //The reference ID, same as the userID
        "recipient": { //User object for the recipient
            "username": "izy521",
            "id": "66186356581208064",
            "discriminator": "6805",
            "avatar": "473e1aa916687b4551894ea295ab1c38"
        },
        "last_message_id": "....", //Last message ID
        "is_private": true, //Discord relative
        "id": "...." //The channel ID
    },
    ...
}
```

### servers

The client's list of connected servers. Contains some not updated properties that I'm too lazy to remove, so only the useful ones are listed.

```javascript
{
    "81384788765712384": { //Server ID as property
        "name": "Function & Arg", //Server name
        "id": "66192955777486848" //Server ID
        "owner_id": "66186356581208064", //Owner's ID
        "region": "london", //Voice/Creation region
        "icon": null, //Icon hash
        "joined_at": "2015-08-04T00:56:48.041000+00:00", //Date the client joined
        "large": false, //If server is over 100 members
        "afk_timeout": 300, //Seconds it takes for you to marked as idle
        "afk_channel_id": null //Voice channel you're moved to, should you go idle
        "roles": { //Channel roles
            "66192955777486848": { //Role ID as property
                "position": -1, //Position on the roles menu
                "permissions": 36953089, //Bit-packed permissions
                "name": "@everyone", //Role name
                "managed": false, //Currently unknown
                "id": "66192955777486848", //Role ID
                "hoist": false, //Should users with this role appear above other online members
                "color": 0 //Base16 colors converted to Base10, 0 if no color set.
            },
            ...
        },
        "channels": {
            "66192955777486848": { //Channel ID as reference
                "type": "text", //Channel type
                "topic": "Landing site", //Channel topic
                "position": 0, //Channel position on the list
                "permission_overwrites": [ //Permissions overrides
                    {
                        "type": "role", //The type, either 'role' or 'member'
                        "id": "66192955777486848", //The ID
                        "deny": 0, //Deny values
                        "allow": 0 //Allow values
                    }
                ],
                "name": "general", //Chanel name
                "last_message_id": "108588796747997184", //Last channel message ID
                "id": "66192955777486848" //Channel ID
            },
            ...
        },
        "members": {
            "76137916358729728": { //User ID as reference
                "user": { //Everything else is similar to the bot properties
                    "username": "Sera32",
                    "id": "76137916358729728",
                    "discriminator": "7504",
                    "avatar": "6d80d8f2ee45ff84ef37487bc9981944"
                },
            },
            ...
        },
    },
    ...
}
```