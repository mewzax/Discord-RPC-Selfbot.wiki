- Connect to a spotify account on browser and create a playlist with the image you want
- Go to https://developer.spotify.com/console/get-playlist-images/
- Open your playlist in browser and copy the ID next https://open.spotify.com/playlist/
- Put your ID in https://developer.spotify.com/console/get-playlist-images/
- Push GET TOKEN button
- Autorize the app to get your token
- Push TRY IT button
- Copy the URL you obtain in:
```
[
  {
    "height": null,
    "url": "YOUR URL",
    "width": null
  }
]
```
- Use in the config file: 
```json5
largeimage: "spotify:YOUR-URL"
```