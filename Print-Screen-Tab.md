This page should contain information on how to use the Print Screen Tab of the application

![Print Screen Tab](https://github.com/IAmMyOnlyEnemy/ScreenPrintENhancedTool/blob/master/Teste/Print%20Screen%20Tab.jpg)

# Interface components:
* entry with path where the images will be saved. It is stored in settings.txt file
* button for working folder selection
* label with image name, with next format: `nA_name_m` where:
  1. `n` - number from 1 to 25, from at least 2 digits (ex: 5 will be 05)
  2. `A` - upper case letter from A to Z
  3. `name` - name of the content of the print screen
  4. `m` - number from 1 to 25, from at least 2 digits (ex: 5 will be 05)
* the image name label is black if there is no image with that name in the working folder and is red otherwise
* label with print screen dimensions and monitor resolution. The print screen dimensions is taken from settings.txt file according to TSO option
* four checkboxes for incrementing the the name. The values are stored in settings.txt file
* radio button to switch between print screen dimensions options. The value is stored in settings.txt file
* "Stay on top" checkbox, if checked, will put the app over all other applications
* three scroll boxes + a list for image name composition. The elements in the list are stored in settings.txt file
* the print screen button that makes the "magic" go wow!
* three buttons for managing the list elements (move up selected element, move it down or delete it)
* entry for inserting new element in list by writing it and pressing enter
* status label with some information of what happens
* "Copy" checkbox that enables or disables coping the print screen to clipboard