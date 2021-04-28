![Satiator Rings](http://files-ds-scene.net/retrohead/satiator/logo.png)

# SD Card Setup

Your SD card should be setup with official menu.bin on the root of your SD card. If you would like to autoboot into Satiator Rings then the iso should be installed as autoboot.iso on the root of your SD card and you should use at least v65 of the official menu. There is a method to reset back to Satiator Rings after launching a game using A+B+C+Start but you currently need to do this using the [satiator-rings-arpatch](https://github.com/retrohead/satiator-rings-arpatch/releases/tag/2.0) installed on an Action Replay device.

Your games can be organised in any way you like but for best performance you should organise each game in a separate folder. You can follow the instructions from the official menu website before using Satiator Rings.

[https://wiki.satiator.net/getting_started](https://wiki.satiator.net/getting_started)

Satiator Rings determines the images for your games by reading a BOX.TGA file from the selected directory. If it doesn't exist you will see the default boxart image.

# Image Format

* Images should be TGA format and should be 8bit uncompressed RGB.
* Japanese boxes should be 80px * 80px.
* USA and PAL boxes should be 64px * 100px.

To make this process simpler, you can use the [Satiator Rings Config Tool](https://github.com/retrohead/satiator-rings-config/releases) which converts images into the correct format and size and places the TGA files in the correct location on your SD card.

# Controls

* Direction Pad - Navigate Menus
* A / C buttons - Confirm Buttons
* B button      - Go backwards / Cancel
* Start button  - Brings up the menu
* X button      - Change game list filter between standard / favourites and recent play history
* Y button      - Add item to favourites from the game list. On Favourites or recent history, this button will delete the item.
* Z button      - Change game list view from text only or include images. Hold down during the splash screen to immediately boot the last played game.
* L / R buttons - Fast scroll lists 

# Themes

Themes are located in the /satiator-rings/themes directory each in their own folders. The name of the theme is determined by the folder name. There is a theme editor in the Satiator Rings Config tool which can be used to make creating new themes easier.

Themes consist of 5 main elements:

* A RINGS.TGA file which contains the Satiator Rings Logo shown at the top right of all menus. (128px * 16px)
* A series of .TGA files which are the graphics used for the headings at the top of the screen on the menus. (128px * 16px)
* A CORNER.TGA file used for the box corners. (8px * 8px)
* A SHDW.TGA which is used for the thumbnail shadow (80px * 8px)
* A theme.ini file which contains the colours used in the theme in RGB format (0-255)

Example theme.ini

***IMPORTANT***
**Make sure you do not add any additional white space between the commas or at the end of the line**

`[START]`  
`font=255,0,0`  
`bg=255,0,0`  
`selector=251,221,221`  
`boxbg=255,255,255`  
`[END]`  

RGB colour numbers can be found using the color picker here:

https://www.w3schools.com/colors/colors_picker.asp
![Example](http://files-ds-scene.net/retrohead/satiator/images/rgb.png)