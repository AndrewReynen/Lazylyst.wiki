![penguinwelcome 1](https://user-images.githubusercontent.com/25043909/32578022-b059b354-c4a9-11e7-9c9e-e4483f8d3e1b.png)   
(Alpha - Version 0.6.0)  

**Introduction**  
Lazylyst was created for review of time series, with a focus on seismic event review. It is intended to be extremely flexible with regards to work flow changes, and the addition of new modules or functions. Lazylyst lives in a world of plugins, where the functions are imported through the GUI which take in and return a set of variables ("Hot Variables") which then automatically updates the GUI. 

Lazylyst is intended to promote the community to share plugins, as the capability of Lazylyst is highly dependent on the variety and complexity of the plugins which are created for it.

I plan on actively maintaining this repository up until August of 2018, after which I will judge Lazylyst's usefulness again.

**Contents**  
* [Overview and Framework](#overview-and-framework)
* [Required Packages](#required-packages)
* [Installation](#suggested-installation-procedure)
* [Getting Started](#getting-started)
* [Main Window](https://github.com/AndrewReynen/Lazylyst/wiki/Main-Window)
* [Hot Variables](https://github.com/AndrewReynen/Lazylyst/wiki/Hot-Variables)
* [Preferences](https://github.com/AndrewReynen/Lazylyst/wiki/Preferences)  
* [Actions](https://github.com/AndrewReynen/Lazylyst/wiki/Actions)
* [Sources](https://github.com/AndrewReynen/Lazylyst/wiki/Sources)

## Overview and Framework
The inspiration for the creation of Lazylyst came from the creation of previous "closed-loop" GUIs, where the inner workings of the scientific processes and formats are far disconnected from the user. Any new addition or change to the functionality and capability of the program would create a fair amount of work for the coder. Often times the person(s) requesting a feature already had some code which worked and wanted a visual aspect, yet did not have the time or expertise to create a GUI. Thus, Lazylyst was formed for the lazy coder (myself), and the lazy analyst (user) - neither of which who wanted to edit/reformat the others code.  

A simplified version of Lazylysts scheme  

![lazylyst overview](https://cloud.githubusercontent.com/assets/25043909/24428912/f638ece6-13dd-11e7-8bca-0f3583614c41.png)  
Almost all variables which interact with the GUI are contained as either a [preference](https://github.com/AndrewReynen/Lazylyst/wiki/Preferences) or [hot variable](https://github.com/AndrewReynen/Lazylyst/wiki/Hot-Variables). Preferences are variables such as the color of the background or the number of stations to show at any given time, and are not applicable when considering how the data should be further processed. Hot variables however, such as the raw time series, pick times, or the station locations are values which can affect an analysts choice on whether or not to continue processing the data. As hot variables are required by the user, these are set up to be used as inputs to a plugin (function) or as a return from the plugin to then update the GUI. Hot variables are called "hot" as they are passed between Lazylyst and plugins (hot potatoe reference).  

Great, so we have these variables built into Lazylyst which update specific visuals on the GUI, but a link is required to collect the wanted inputs, send to the function, and finally check and accept the returns. These links are referred to as [Actions](https://github.com/AndrewReynen/Lazylyst/wiki/Actions), and can be customized through the GUI. Actions have a trigger (a key-bind, or another action) which then calls the actions function and deals with the specified inputs/checks/returns.  

As each project typically has different trace data, station metadata, and or events - a variable which saves and stores this information was created, called a [source](https://github.com/AndrewReynen/Lazylyst/wiki/Sources). 
Currently trace data is loaded through use of any local mseed directory, the initial archive loading may take while depending on the archive size and directory structure, future loading makes use of a cached file. If any archive file has been edited, added, or removed - these specific files will be checked again. Depending on future requests, archives which point to FDSN clients may be implemented.

## Required Packages
* Python 2.7+ (less testing has been done in Python 3.5)
* PyQt5
* [pyqtgraph 0.10.0](https://github.com/pyqtgraph/pyqtgraph)
* [Obspy](https://github.com/obspy/obspy)  
* scandir 1.4+ (if using Python 2.7)
* pyproj (using 1.9.5.1, other versions may work)

## Suggested Installation Procedure
If you would like to watch me install Lazylyst, click [here](https://www.youtube.com/watch?v=E7S1uytOPmQ) for a video on youtube.

Go to the [Anaconda](https://www.continuum.io/downloads) website and download it for your operating system. Then open up the command prompt and enter the commands below.
* conda create -n newEnvironment python=2.7.12
* source activate newEnvironment (just "activate newEnvironment" on Windows)
* conda install pyqtgraph=0.10.0
* set PYTHONIOENCODING=UTF-8 (Windows only)
* conda install -c conda-forge obspy
* conda install pyproj
* conda install scandir  

Note: There is currently a library conflict if using Python 3 (2017 May 31), to fix run:
* conda install 'libxslt=1.1.29'

If one of the above commands fail due to "package missing in current yourOperatingSystemHere", try using the "anaconda search -t conda failedPackageName" command to find an appropriate repository to get the package from.

## Getting Started
After all packages have been installed, you can go to the directory where Lazylyst is in a command prompt, activate the custom environment if you made one ("source activate newEnvironment"), and then enter "python Lazylyst.py". The first time starting Lazylyst will be a bit slower as it has to compile all of the scripts.  

Press "P" when the GUI has opened up to add a [source](https://github.com/AndrewReynen/Lazylyst/wiki/Sources). All of the files required the create a sample source are located in the ExampleSource folder in Lazylyst's main directory. From here you can play around with Lazylyst's capabilities. To scout through the built-in actions either press "O" to open the configuration dialog or go to the [action wiki page](https://github.com/AndrewReynen/Lazylyst/wiki/Actions).