```json5
{
    "mode": "", // choose a mode between game, spotify or twitch - required
    "status": "", // choose a status between online, dnd or idle

    "settings": {

      "game": {
        "applicationID": "", // your app id (https://discord.com/developers/applications) - required
        "name": "", // your app name - required
        "details": "", // first row below title
        "state": "", // second row below title

        "largeImageKey": "", // the large icon key (https://discord.com/developers/applications)
        "largeImageText": "", // the large icon text

        "smallImageKey": "", // the small icon key (https://discord.com/developers/applications)
        "smallImageText": "", // the small icon text

        "startTimestamp": "", // use a number without quotes
        "endTimestamp": "" // same
      },

      "spotify": {
        "details": "",
        "state": "",

        "largeImageKey": "spotify:f2ed07272dec9cfc3b6805e9c59eac3391a59bed", // use a spotify image like this
        "largeImageText": "",

        "smallImageKey": "spotify:f2ed07272dec9cfc3b6805e9c59eac3391a59bed", // follow https://github.com/slowwdev/Discord-Selfbot-RPC/wiki/Spotify-API
        "smallImageText": "", // text

        "startTimestamp": "",
        "endTimestamp": ""
      },

      "twitch": {
        "applicationID": "",
        "name": "",
        "details": "",
        "state": "",
        "link": "https://twitch.tv/slowtv___", // your twitch profile link

        "largeImageKey": "",
        "largeImageText": "",

        "smallImageKey": "",
        "smallImageText": "",

        "startTimestamp": "",
        "endTimestamp": ""
      }
    }
  }
```