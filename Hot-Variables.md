Hot variables are variables which directly affect the analysts choice on whether or not to continue processing. Hot variables are made such that they can be returned by functions (which are linked by [actions](https://github.com/AndrewReynen/Lazylyst/wiki/Actions)) for simple updates of the main windows widgets.

Please see the [Main Window](https://github.com/AndrewReynen/Lazylyst/wiki/Main-Window) page for a description and visual on Lazylyst's main windows widgets (which are referenced here).

**Contents**  
 * [Desciptions of hot variables](#descriptions-of-hot-variables)
 * [Skipping an update](#skipping-an-update)
 * [I would like to see this as a hot variable...](#new-hot-variable-requests)

## Descriptions of hot variables  
For a complete description on each hot variable, its accepted data type, check, etc. see [initHotVar](https://github.com/AndrewReynen/Lazylyst/blob/master/lazylyst/HotVariables.py)
 * stream: Contains raw trace data from archive for the current pick file  
 * pltSt: Contains trace data which is plotted. Defaults to a copy of stream  
 * staSort: Network.Station.Location (ex. NX.STN01.01) codes present in the stream. Order of staSort defines trace data widget ordering  
 * curPage: Current page index  
 * timeRange: Time limits on the trace time widget  
 * yTraceRanges: y-limits on the trace data widgets. Numpy array with dimensions (staPerPage,2) where each row contains the lower and upper bounds of the currently plotted trace data widgets
 * sourceTag: Tag given to the current source  
 * pickDir: Pick directory path  
 * pickFiles: File names contained within the pick directory (in same order as pickFileTimes)  
 * pickFileTimes: "Event" times of all pick files (in same order as pickFiles)
 * curPickFile: Filename of the pick file for which pick and trace data is currently loaded. Accepts only files which are already present in pickDir. To add new pick files update the hot variable pickFiles instead 
 * pickSet: Picks assigned to the current pick file. Numpy array containing Network.Station.Location codes,phaseType,timestamp(s)  
 * pickMode: Current pick phase in use, determines what type of pick is placed when using the default action PickAdd  
 * tracePenAssign: Pen values (color, width, depth) which are assigned to traces data. Uses dictionary to assign channel codes to custom pens. The dictionary key is the pen tag, the value is a list of strings containing all station codes for that key. Allowed to use wild cards in the station code. Example: tracePenAssign['highlight']=['HHE','*Z']  
 * traceBgPenAssign: Colors which are assigned to trace data widget backgrounds. Uses dictionary to assign Network.Station.Location codes to custom pens. The dictionary key is the pen tag, the value is a list of strings containing all station codes for that key. Allowed to use wild cards in the station code. Example: traceBgPenAssign['highlight']=['NX.STN01.00','NX.STN02.00','NX.STN1*.00']  
 * mapStaPenAssign: Colors which are assigned to stations. Uses dictionary to assign Network.Station.Location codes to custom pens. The dictionary key is the pen tag, the value is a list of strings containing all station codes for that key. Allowed to use wild cards in the station code. Example: mapStaPenAssign['highlight']=['NX.STN01.00','NX.STN02.00','NX.STN1*.00']  
 * mapCurEve: Numpy array containing event locations to be plotted in the foreground of the map widget, column order goes: ID,Lon,Lat,Elevation(m asl),timestamp(s)  
 * mapPrevEve: Numpy array containing event locations to be plotted in the background of the map widget, column order goes: ID,Lon,Lat,Elevation(m asl),timestamp(s)  
 * mapPolygon: Numpy array containing Lon,Lat pairs relating to the vertices of the map polygon. This variable can be edited interactively within the map widget, or through use of actions. To manually add/remove the polygon, right click on the map widget. To add a vertice, left click on any side of a the polygon. To remove a vertice, right click on it. If wanting to find points inside/outside the polygon, try using [shapely](https://github.com/Toblerity/Shapely)  
 * archDir: Archive directory path  
 * archFiles: Full path names contained within the archive directory (in same order as archFileTimes)  
 * archFileTimes: Earliest start time and latest end time contained in each of the archive files (in same order as archFiles)  
 * curTraceSta: Network.Station.Location code of the currently hovered over trace data widget  
 * curTracePos: Mouse position [X,Y] of the currently hovered over trace data widget  
 * staFile: Station file path  
 * staXml: Obspy Inventory object, read from the staFile path. **NOTE** This variable is not copy protected, so can be edited in a plugin
 * staLoc: Stores projected station locations. Numpy array containing stationCode,Lon,Lat,Elevation (m asl)
 * curMapSta: Last double clicked station (Network.Station.Location) on the map widget  
 * curMapPos: Last double clicked position on the map widget  
 * image: Dictionary containing information of the currently plotted image on the image widget. The dictionary contains the keys:  
    * data (required): 2-dimensional numpy array of all image pixel values (colored based off cmapPos and cmapRGBA)
    * t0 and tDelta (required): Leftmost side of the image (timestamp in seconds), and image pixel spacing along the time axis 
    * y0 and yDelta (optional): Bottommost side of the image, and image pixel spacing along the y-axis
    * label (optional): y-axis label to accompany the image
    * cmapPos (optional): 1-dimensional numpy array of colormap positions relating to colors in cmapRGBA
    * cmapRGBA (optional): 2-dimensional numpy array of RGBA values (either 0-255, or 0.0-1.0)
    * **Example of cmapPos and cmapRGBA**: the values cmapPos=(0.0,5.0), cmapRGBA=((0,255,0,255),(0,0,255,255)) would indicate that all pixels with value 0 or below would be colored green, 5 or above would be blue, and values between would be colored a mixture of green and blue (linear gradient between positions)
 * mainPath: Directory which contains Lazylst  
 * customDict: Dictionary containing arbitrary variables. Useful for when passing information between actions when the variables are not captured by Lazylyst. Does not interact the with GUI. **NOTE** This variable is not copy protected, so can be edited in a plugin  
 * sourceDict: Dictionary containing values relating to the current source. Useful for storing source-specific values. Along with editing this variable through plugins, also able to manually edit these values in the change source dialog.
 * afkTime: Time in seconds since the last button was pressed by user. 

## Skipping an update
When writing functions, it may be of use to only update a portion of the returned hot variables. In order to do this, replace any number of the hot variables return values with the string "$pass". This will skip any checks or updates, thus saving time if the return value is exactly the same as it was prior to calling the action.

## New hot variable requests  
Create an issue with the label "enhancement", and describe what hot variable you would like. Time permitting of course. You will at least get a yes/no response. If the variable is not GUI sensitive, use the hot variable customDict to pass the wanted values between actions.