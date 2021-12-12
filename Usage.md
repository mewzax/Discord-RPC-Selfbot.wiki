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

        "largeImageKey": "", // the 
        "largeImageText": "",

        "smallImageKey": "",
        "smallImageText": "",
        "startTimestamp": "",
        
        "endTimestamp": ""
      },

      "spotify": {
        "details": "",
        "state": "",

        "largeImageKey": "",
        "largeImageText": "",

        "smallImageKey": "",
        "smallImageText": "",

        "startTimestamp": "",
        "endTimestamp": ""
      },

      "twitch": {
        "applicationID": "",
        "name": "",
        "details": "",
        "state": "",
        "link": "",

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