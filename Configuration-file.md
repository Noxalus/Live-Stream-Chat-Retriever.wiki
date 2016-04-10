# Configuration file

To get messages from different chat services, you need to enter your personal information in the file called **config.json** at the root folder. A basic structure of this file is given as example into **config.template.json** and looks like that:

```
{
    "host": "http://localhost",
    "port": 4242,
    "whitelisted_ips": [
        "127.0.0.1",
        "::1"
    ],
    "live_data": {
        "youtube": {
            "enabled": true,
            "client_id": "MY_CLIENT_ID",
            "client_secret": "MY_CLIENT_SECRET",
            "redirect_uris": ["http://localhost:4242/youtube/callback"]
        },
        "twitch": {
            "enabled": true,
            "channel": "MY_CHANNEL"
        },
        "hitbox": {
            "enabled": true,
            "channel": "MY_CHANNEL"
        },
        "beam": {
            "enabled": true,
            "username": "MY_USERNAME",
            "password": "MY_PASSWORD"
        },
        "dailymotion": {
            "enabled": true,
            "romm": "MY_ROOM",
            "grosminet_endpoint": "http://dmchat.dailymotion.com:80"
        }
    }
}
```

## Youtube Gaming

Setup the Youtube Gaming part of the configuration file is the most difficult part because you can't access to the chat messages using the officiel [Youtube Data API](https://developers.google.com/youtube/v3/) without be connected using the OAuth 2.0 authentification protocol. This also means that it needs at least one user interaction before to begin to retrieve Youtube Gaming chat messages.

Here is the needed data for Youtube part of the configuration file:

```
"youtube": {
    "enabled": true,
    "client_id": "MY_CLIENT_ID",
    "client_secret": "MY_CLIENT_SECRET",
    "redirect_uris": ["http://localhost:4242/youtube/callback"]
}
```

**client_id** and **client_secret** are generated when you create an application with OAuth 2.0 access like explained in the [Google documentation](https://developers.google.com/youtube/registering_an_application#create_project).

**redirect_uris** is an array that needs to contain exactly the same strings that the ones that you used creating the Google application.

## Twitch

## Dailymotion Games

## Hitbox

## Beam