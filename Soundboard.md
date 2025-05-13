# Soundboard

> Jukebar's Soundboard is an innovative twist on a tradtional soundboard setup. The Soundboard has mulitple pages of sound effects that users can navigate to using the arrow buttons. Pages are re-rendered when a user searches for a specific sound effect, displaying all sound effects with names that match the serach input.


## Features

> ## Search

The search bar is located within the halfScreen div, a semi-circle that represents the glass viewing screen on a jukebox. In order to search for a sound effect from the list, click on the search bar, and input your desired text, and click the search icon. Sound names that match the input will be re-rendered into new pages and buttons, allowing users to easily locate the correct sound effect.

> ## Pages

Each "page" contains a maximum of eight buttons in classic jukebox red and yellow. The number of pages is generated dynamically. When one page is full, it creates another page for the next set of eight.

### Page Counter

The page counter helps users to keep track of page navigation. It is increased and decreased based upon which page the user is currently on, and displays the total number of pages.

### Pagination controls

The page navigation controls are located in the upper right corner of the buttonFrame div. When a user clicks on the right triangle, the pageCounter increases by one and the next page of buttons is displayed. When the user clickes the left triangle, the pageCounter decreases by one and the previous page of buttons is displayed.

***

> ## Adding new sound effects

To add additional sound effects, you must first upload your mp3 file to the **sfx** folder, located at the following file path:

> GitHub\jukebar\public\sfx

After you've confirmed the file is uploaded to the correct folder, navigate to the sounboard.ejs file. 
Locate the comment at the bottom of the soundList array and add your sound as a new object below it. Add the sound as an object according to the properties below.

### Sound properties: 

#### id
> #### Syntax
> All lowercase. No spaces or special characters.
>
> #### Description
> The value the program uses to locate the correct mp3 file. Should match the file name, not including its extension.

#### name
> #### Syntax
> Any case, spaces and special characters allowed.
>
> #### Description
> The value the program uses when generating button labels.

The object should not have any other properties or values.

**Test the new sound button to ensure it works properly before committing any changes:**
+ Locate the comment block for the "previewSound" function, and remove the multi-line comment slashes to test that the button is linked to the correct mp3 file. Ensure that the sound plays through the browser and your machine's speakers correctly.
+ Ensure that the button has the "highlight" class and that it turns red when selected. 
+ Ensure that the file's name is displayed correctly in the playButton partial. 
+ Ensure that the sound is played over the Formbar speakers when the play button is clicked.