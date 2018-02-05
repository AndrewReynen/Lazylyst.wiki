Preferences are variables which interact with the GUI to enhance the visual appeal, update what variables are accepted (ex. pick types), and change how some default [actions](https://github.com/AndrewReynen/Lazylyst/wiki/Actions) work. In the majority of cases preferences are set and left as is for a while.

Please see the [Main Window](https://github.com/AndrewReynen/Lazylyst/wiki/Main-Window) page for a description and visual on Lazylyst's main windows widgets (which are referenced here).

**Contents**  
* [Available preferences](#available-preferences)
* [How to update a preference](#how-to-update-a-preference)
* [I would like to see this as a preference...](#new-preference-requests)

## Available preferences   
* eveIdGenStyle: Event ID generation style. Upon the creation of a new picks file from the archive event widget, the ID assigned to the new event will either be the maximum ID plus one ("next") or the lowest ID which does not exist ("fill"). 
* eveSortStyle: Event sorting style. The archive list widget can be ordered based of the pick files time ("time") or by the files ID ("id"). This sorting also affects how the hot variable pickFiles is sorted. 
* pickTypesMaxCountPerSta: Maximum number of picks of a given phase type per station. Each trace data widget allows a maximum number of picks to be placed for each phase type, additional manually placed picks beyond the maximum will remove the previous picks (see preference remExcessPicksStyle) from the hot variable pickSet. Any string can be used as a phase name. Format for placing limits goes: "PhaseType1:MaxCount1,PhaseType2:MaxCount2,...". Integer values only, min=1, max=999  
* remExcessPicksStyle: If the number of picks for a given station and phase type exceeds that set in preference pickTypesMaxCountPerSta, this determines the style in which previously placed picks are removed. The options are:  
  * oldest: Picks are removed in the order they have been plotted (top to bottom in the pickSet)  
  * closest: The closest picks to the new pick time are removed  
  * furthest:  The furthest picks to the new pick time are removed  
* mapProj: The projection to be applied to all lat/long pairs when shown on the map widget. Assumes provided xml file uses lat/lon, and the elevation values are in meters asl. The selected projection can then be used inside plugins by calling this preference which contains the forward and inverse projection function.  
![mapproj](https://user-images.githubusercontent.com/25043909/34910920-9ac0b77e-f88c-11e7-822c-ca2c4583ff39.PNG)
  * Simple: Projections which are based off the current station locations
    * None: Stations locations remain untouched. Suggested for large regional and global networks
    * UTM: Projects using Universal Transverse Mercator. The UTM zone which contains the central longitude of the provided stations is used. Suggested for studies where the stations all fall within the same UTM zone
    * AEA Conic: Projects using Albers Equal Area (Conic). The central longitude and latitude of the provided stations gives the origin. Fractions 1/6 and 5/6 of the min/max latitude are used for the intersection latitudes. Suggested for regional studies where the stations span or cross UTM zones. Used by default
  * Custom: The projection you are looking for is likely contained [Here](http://spatialreference.org/ref/epsg/), which uses and EPSG code as reference
* pythonPathAdditions: Extra paths to add to the python path. Will not add/remove paths that already exist during Lazylyst start up. Allows to import from custom directories  
* staPerPage: How many stations (trace data widgets) are displayed per page. Integer values only, min=1, max=30.  
* customPen: Custom pen list. Upon double clicking this preference, a new window to edit the custom pens will appear...  
![lazylystcustompendialog](https://cloud.githubusercontent.com/assets/25043909/22749289/c64a2a26-edfa-11e6-8f4c-80f981827d9d.png)  
which provides a list of all the currently defined pens, this includes their:
  * Tag: The string to be referenced in pen assignments.
  * Color: Color of the item (Double click to edit the color).
  * Width: The width of the pen (used for lines).
  * Depth: The position in/out of the screen the item will be (used for lines and polygons). Positive values push the value out of the screen (towards you).  

  New pens can be added using the insert button, and last selected pen can be removed using the delete button. The pen tagged default can not be removed. Note that no changes will be made to the GUI until this new window has been closed  
* pickPen: Pick pen list, uses same interface as the custom pen. These are used only for the pick lines. The Tag value matches the same phase code used in the pick files  
* basePen: Default widget pen list, uses similar interface as the custom pen. Used to alter the colors of widget backgrounds, archive data availability, etc. Note that not all parameters are used in all cases (ex. depth value for a background color) 
* cursorStyle: Cursor icon to use while hovering over widgets which are plots, either "arrow" or "cross"  

## How to update a preference  
Upon starting Lazylyst, a message in the standard out text display will notify you what key bind is currently being used to initiate the configuration dialog (default is "O"). Press this key. On the left side of the dialog all preferences will be listed. Be aware of the messages sent to the standard out (in the main window) when in any of the dialog windows.  
![lazylystconfig_prefhighlight](https://user-images.githubusercontent.com/25043909/28429839-2ca04d16-6d4c-11e7-8fa4-49c2ca1334b0.png)  
Double click on any of the preferences to change the value. See [Available preferences](#available-preferences) for descriptions of what values are accepted.

## New preference requests  
Create an issue with the label "enhancement", and describe what preference you would like. Time permitting of course. You will at least get a yes/no response.