Commands are used to adjust the list of items to grab from containers when pressing the TAB key.

##### /grab
This simply shows your current item list. 

##### /grab &lt;item[,item2[,item3]]&gt;
This allows you to specify a list of items by numeric ID or name ID (generally the regular name of the item but with _ instead of spaces). Example: /grab beacon,35:3,sand will grab beacons, light blue wool, and both normal and red sand from chests.

##### /grab held
This sets your item list to a single item without regard to data values, the item you are holding in your hand.

##### /grab meta
This sets your item list to a single item with regard to data values, the item you are holding in your hand.

##### /grab presets
Lists all current presets.

##### /grab &lt;preset&gt;
Loads &lt;preset&gt; as one of the presets from the list in /grab presets. This will set your item list to the items specified in the preset.

##### /grab clear
Clears your grab item list

##### /grab reload
This reloads the presets file .minecraft/liteconfig/common/ItemSorterPresets.txt. Use this when you have changed and saved the presets file to see the changes ingame.

##### /grab help
Shows an ingame help page with these commands and the keybindings.