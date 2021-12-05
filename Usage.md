```json5
{
    "mode": "spotify", //choose a mode between spotify, twitch or game
    "status": "dnd", //choose a status between dnd, offline or idle

    "settings": { 

        "game": {

            "applicationID": "Your developer application client id", // required
            "name": "the title", // required
            "details": "First row below title",
            "state": "Second row below title",

            "LargeImageKey": "Large_image_to_the_left_of_content", // required
            "LargeImageText" : "Text_shown_on_large_image_hover",

            "SmallImageKey": "Small_image_to_the_left_of_content",
            "SmallImageText" : "Text_shown_on_large_image_hover",

            "startTimestamp" : "Optional_epoch_start_timestamp_without_quotes",
            "endTimestamp" : "Optional_epoch_end_timestamp_without_quotes"

        },

        "spotify": {

            "details": "",
            "state": "",

            "LargeImageKey" : "spotify:f2ed07272dec9cfc3b6805e9c59eac3391a59bed", //you must use spotify images 
            "LargeImageText" : "", 

            "SmallImageKey" : "spotify:f2ed07272dec9cfc3b6805e9c59eac3391a59bed", //to get spotify images follow tuto
            "SmallImageText" : "",

            "startTimestamp" : "",
            "endTimestamp" : ""

        },

        "twitch": {
                
            "applicationID": "", // required
            "name": "", // required
            "details": "",
            "state": "",
            "link": "THE LINK OF YOUR TWITCH CHANNEL", // required
    
            "LargeImageKey" : "", // required
            "LargeImageText" : "",
    
            "SmallImageKey" : "",
            "SmallImageText" : "",
    
            "startTimestamp" : "",
            "endTimestamp" : ""

        }
  
    }
}
```