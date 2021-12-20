```json5
{
  "mode": "twitch", // required: use game, twitch or spotify
  "status": "dnd", // required: use dnd, idle or online

  "settings": {
    "game": {
      "applicationID": "", follow tuto
      "name": "lol",
      "details": "lol",
      "state": "lol",
      "largeImageKey": "image",
      "largeImageText": "lol",
      "smallImageKey": "",
      "smallImageText": "",
      "startTimestamp": "", // number without quotes
      "endTimestamp": ""
    },
    "spotify": {
      "name": "Spotify",
      "details": "Spotify",
      "largeImage": "spotify:f2ed07272dec9cfc3b6805e9c59eac3391a59bed", // follow spotify api tuto
      "largeImageText": "Spotify",
      "smallImage": "spotify:f2ed07272dec9cfc3b6805e9c59eac3391a59bed",
      "smallImageText": "Spotify",
      "startTimestamp": "",
      "endTimestamp": ""
    },
    "twitch": {
      "applicationID": "",
      "name": "Twitch",
      "details": "Twitch",
      "url": "https://twitch.tv/lolftg", // twitch url
      "largeImageKey": "image",
      "largeImageText": "Twitch",
      "smallImageKey": "image",
      "smallImageText": "Twitch",
      "startTimestamp": "",
      "endTimestamp": ""
    }
  }
}
```