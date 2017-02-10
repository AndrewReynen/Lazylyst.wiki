Hot variables are variables which directly affect the analysts choice on whether or not to continue processing. Hot variables are made such that they can be returned by functions (which are linked by [Actions](https://github.com/AndrewReynen/Lazylyst/wiki/Actions)) for easy (and potentially fast, depends on function) updates of the [Main windows](https://github.com/AndrewReynen/Lazylyst/wiki/Main-Window) widgets.

Please see the [Main Window](https://github.com/AndrewReynen/Lazylyst/wiki/Main-Window) page for a description and visual on Lazylyst's main windows widgets (which are referenced here).

**Contents**  
 * [Desciptions of hot variables](#descriptions-of-hot-variables)
 * [Skipping an update](#skipping-an-update)
 * [I would like to see this as a hot variable...](#new-hot-variable-requests)

## Descriptions of hot variables  
For a complete description on each hot variable, its accepted data type, check, etc. see [initHotVar](https://github.com/AndrewReynen/Lazylyst/blob/master/HotVariables.py).
 * stream, contains raw trace data from archive for the current pick file  
 * pltSt, contains trace data which is plotted. Defaults to a copy of stream  
 * staSort, station codes present in the stream. Order of staSort defines trace data widget ordering  
 * curPage, current page index  
 * timeRange, time limits on the trace time widget  
 * sourceTag, tag given to the current source  
 * pickDir, pick directory path  
 * pickFiles, the file names contained within the pick directory (in same order as pickFileTimes)  
 * pickFileTimes, the "event" times of all pick files (in same order as pickFiles)
 * curPickFile, filename of the pick file for which pick and trace data is currently loaded  
 * pickSet, the picks assigned to the current pick file. Numpy array containing stationCode,phaseType,timestamp(s)  
 * pickMode, current pick phase in use, determines what type of pick is placed when using the default action PickAdd  
 * tracePenAssign, pen values (color, width, depth) which are assigned to traces data. Uses dictionary to assign channel codes to custom pens. The dictionary key is the pen tag, the value is a list of strings containing all station codes for that key. Allowed to use wild cards in the station code. Example: tracePenAssign['highlight']=['HHE','*Z']  
 * traceBgPenAssign, colors which are assigned to trace data widget backgrounds. Uses dictionary to assign station codes to custom pens. The dictionary key is the pen tag, the value is a list of strings containing all station codes for that key. Allowed to use wild cards in the station code. Example: traceBgPenAssign['highlight']=['STN01','STN02','STN1*']  
 * mapStaPenAssign, colors which are assigned to stations. Uses dictionary to assign station codes to custom pens. The dictionary key is the pen tag, the value is a list of strings containing all station codes for that key. Allowed to use wild cards in the station code. Example: mapStaPenAssign['highlight']=['STN01','STN02','STN1*']  
 * mapCurEve, numpy array containing event locations to be plotted in the foreground of the map station widget, column order goes: ID,X,Y,Z,timestamp(s)  
 * mapPrevEve, numpy array containing event locations to be plotted in the background of the map station widget, column order goes: ID,X,Y,Z,timestamp(s)  
 * archDir, archive directory path  
 * archFiles, the file names contained within the archive directory (in same order as archFileTimes)  
 * archFileTimes, the starting times of all archive files (in same order as archFiles)  
 * curTraceSta, station code of the currently hovered over trace data widget  
 * staFile, station file path  
 * staMeta, station metadata, numpy array containing stationCode,X,Y,Z  
 * curMapSta, last double clicked station on the map sta widget  
 * mainPath, directory which contains Lazylst  

## Skipping an update
When writing functions, it may be of use to only update a portion of the returned hot variables. In order to do this, replace any number of the hot variables return values with the string "$pass". This will skip any checks or updates, thus saving times if the return value is exactly the same as it was prior to calling the action.

## New hot variable requests  
Create an issue with the label "enhancement", and describe what hot variable you would like. Time permitting of course. You will at least get a yes/no response.