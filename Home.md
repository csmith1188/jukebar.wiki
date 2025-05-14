# Jukebar

> Jukebar is a Formbar.js plugin/app that allows users to play audio. When Formbar.js is running on a Rasberry Pi, audio requests play over connected speakers. It allows users to request audio using three different methods: from a pre-installed Soundboard (designed to look like a Jukebox), by extracting audio from a Youtube URL, and playing entire songs via Spotify API. Jukebar utilizes JavaScript and node.js. It is optimized for Google Chrome, but works in all modern browsers.

## Features

***
> ## Login
In order to login to Jukebar, users must have a Formbar account. Upon opening the site for the first time, or after logging out, users will be immediatly redirected to the Formbar OAuth page. After logging in with your Formbar account, users are brought to Jukebar's homepage. 

Note that users running Formbar locally may be unable to use Jukebar's features as intended, as they may conflict with other Formbar instances. Be sure to log out of other Formbar instances before running Jukebar.

***

> ## Home Page
After logging in, both teachers and students will see a header with 6 options: Jukebar, Soundboard, Youtube, Spotify, Logout, and LM/DM.

### Home Page Options
The Jukebar button will take the user to the home page.

**Soundboard** brings users to the page featuring a soundboard that is designed to look like a Jukebox. Here, users can select an audio file from a list of pre-installed sounds. 

**Youtube** brings users to the page with a Youtube ripper. Users can enter a Youtube video URL to preview their video from the video player. Using the "Play" button will download a temporary mp3 file containing the video's audio, which is then sent to be played over the Formbar. A list of previously played videos is updated dynamically for easy access.

**Spotify** brings users to the page with a Spotify Player, made utilizing Spotify API. Users can search for any song on Spotify, and preview their selected song. Using the "Add to Queue" button will add the song to the queue list. Songs from the queue are automatically sent to be played with Formbar. Details about the queue and the currently playing song are updated dynamically as each song plays.

**Logout** does what it says.

**LM/DM** switches between Light Mode and Dark Mode.