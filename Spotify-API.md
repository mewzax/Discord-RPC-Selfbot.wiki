- Connect to a spotify account on browser and create a playlist with the image you want
- Go to https://developer.spotify.com/console/get-playlist-images/
- Open your playlist in browser and copy the ID next https://open.spotify.com/playlist/
- Put your ID in https://developer.spotify.com/console/get-playlist-images/
- Push GET TOKEN button
- Autorize the app to get your token
- Push TRY IT button
- Copy the end of the URL like here:

![test](https://cdn.discordapp.com/attachments/899706411355881524/934768476906721280/Capture_decran_2022-01-23_121553.png)

- Use it in the config file: 
```json5
largeImageKey: "spotify:YOUR-URL"
```