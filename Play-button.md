# Play Button

**The features described on this page are still in developement, and are only partially functional.**

*** 

The Play Button partial is implemented on both the Soundboard and Youtube pages. It is what allows users to send their selected audio to be played over the formbar. The partial displays the name of the selected audio in the red, bolded text, and the required amount of digipogs. When the user clicks the play button (the circular button with a green traingle in the middle), the user's audio request is sent to the formbar.

## Page Implementation

> ## Soundboard

> The soundboard's input is recieved from the last sound the user clicked (the "selectedSound" item in local storage). The storedAudio div is updated with the input's name property. The play button sends a request to play the input's source file to the formbar.

> ## Youtube

> The youtube ripper's input is recieved from the user's last submitted video (the "selectedVideo" item in local storage.) The storedAudio div is updated with the input's title metadata. The video is then converted into a temporary mp3 file. The file can have a maximum length of 3 minutes, and will cut off after that point. The play button sends a request to play the mp3 file to the formbar. After the formbar recives the request, the temporary file is automatically discarded.

> ## Spotify

> The Spotify page has its own queue system, and does not require the partial to function. However, it is likely going to be neccesary to lower the volume of the spotify queue when audio from the play button is played.