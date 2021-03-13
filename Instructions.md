# SD Card Setup

Your SD card should be setup with official menu.bin on the root of your SD card.
Your games can be organised in any way you like but for best performance it is best to organise each game in a separate folder. You can follow the instructions from the official menu website before using Satiator Rings.

[https://wiki.satiator.net/getting_started](https://wiki.satiator.net/getting_started)

Satiator Rings determines the images for your games by reading an ID tag from the folder name in the format of [ID] where ID is a number from 0 to 9999.
It then looks in the BOX folders on the CD to find the TGA images for your boxarts. BOX folders have a maximum of 100 images per folder, therefore ID numbers over 100 will be split into different folders 

e.g. 

* [0-99] = BOX (0.TGA to 99.TGA)
* [100-199] = BOX1 (0.TGA to 99.TGA)
* [200-299] = BOX2 (0.TGA to 99.TGA)
* etc...

To make this process simpler, you can use the Satiator Rings Config tool which renames the folders, converts images into the correct format and size and places the TGA files in the correct location in the iso.

# Controls

* Direction Pad - Navigate Menus
* A / C buttons - Confirm Buttons
* B button      - Go backwards / Cancel
* Start button  - Brings up the menu
* X button      - Change game list filter between standard / favourites and recent play history
* Y button      - Add item to favourites from the game list. On Favourites or recent history, this button will delete the item.
* Z button      - Change game list view from text only or include images.
* L / R buttons - Fast scroll lists 