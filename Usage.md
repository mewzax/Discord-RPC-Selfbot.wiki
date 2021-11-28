```json5
{
    "mode": "spotify", //choose a mode between spotify, twitch or game
    "status": "dnd", //choose a status between dnd, offline or idle

    "settings": { 

        "game": {

            "applicationid": "Your_developer_application_client_id_goes_here", // required
            "name": "the title", // required // required
            "details": "First_row_below_title",
            "state": "Second_row_below_title",

            "largeimage": "Large_image_to_the_left_of_content", // required
            "largeimagetext" : "Text_shown_on_large_image_hover",

            "smallimage": "Small_image_to_the_left_of_content",
            "smallimagetext" : "Text_shown_on_large_image_hover",

            "startTimestamp" : "Optional_epoch_start_timestamp_without_quotes",
            "endTimestamp" : "Optional_epoch_end_timestamp_without_quotes"

        },

        "spotify": {

            "applicationID": "",
            "details": "",
            "state": "",

            "largeimage" : "spotify:f2ed07272dec9cfc3b6805e9c59eac3391a59bed", //you must use spotify images 
            "largeimagetext" : "", 

            "smallimage" : "spotify:f2ed07272dec9cfc3b6805e9c59eac3391a59bed", //to get spotify images follow tuto
            "smallimagetext" : "",

            "startTimestamp" : "",
            "endTimestamp" : ""

        },

        "twitch": {
                
            "applicationID": "",
            "name": "",
            "details": "",
            "state": "",
            "link": "THE LINK OF YOUR TWITCH CHANNEL",
    
            "largeimage" : "",
            "largeimagetext" : "",
    
            "smallimage" : "",
            "smallimagetext" : "",
    
            "startTimestamp" : "",
            "endTimestamp" : ""

        }
  
    }
}
```