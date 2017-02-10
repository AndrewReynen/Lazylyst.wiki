A source contains the location of the local archive directory, picks directory, and station metadata file. These folder and file locations can all be updated through use of actions - as they are all hot variables. To change the source open the change source dialog (default key-bind is P).  
![lazylystsourcedialog](https://cloud.githubusercontent.com/assets/25043909/22833905/81f3969a-ef81-11e6-8398-22a9df61155c.png)  

To add a source to the saved sources, fill in the directory and file name paths and hit the Save Source button. To remove a saved source, click on the source in the Saved Sources list and hit delete. To edit a source, double click on the source, update the directory and/or file paths and hit the Save Source button.  

To select a source to use, double click on a Saved Source (or optionally fill in the dialog without saving source) and hit the OK button. Note that if any of the entry lines are blank, or if the directory/file does not exist, updating will be cancelled.

**Archive directory**
Contains all mseed files in the archive, archive files are currently forced to have the format "*_YYYYMMDD.HHMMSS.ffffff.seed" (.mseed and .miniseed also allowed) which contains all stations data from the given time with a total duration of the preference value archiveFileLen. This was done initially for speed and ease of coding, however future revisions may allow the use of any formatted mseed directory as well as FDSN clients.

**Picks directory**
Contains all picks files of the current source. Picks files are in csv format where the columns are: StationCode, PickPhaseType, Timestamp(s).

**Station metadata file**
Contains a csv formatted list of all stations to be used. The columns are: StationCode,X,Y,Z. The projection of the station locations is up to the user, as I am sure everyone has their own preferences (and their own location algorithms to match). The X and Y values are plotted on the map widget. 

