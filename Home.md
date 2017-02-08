# Welcome to the Lazylyst Wiki  
(Alpha - Version 0.0.1)  

**Introduction**  
Lazylyst was created for review of time series, with a focus on seismic event review. It is intended to be extremely flexible with regards to work flow changes, and the addition of new modules or functions. Lazylyst lives in a world of plugins, where functions are imported through the GUI which take in and return a set of variables ("Hot Variables") which then automatically updates the GUI. 

Lazylyst is intended to promote the community to share plugins, as the capability of Lazylyst is highly dependent on the variety and complexity of the plugins which are created for it.

**Contents**  
* [Overview and Framework](#overview-and-framework)
* [Required Packages](#required-packages)
* [Installation](#installation)
* [Hot Variables](https://github.com/AndrewReynen/Lazylyst/wiki/Hot-Variables)
* [Preferences](https://github.com/AndrewReynen/Lazylyst/wiki/Preferences)  
* [Actions](https://github.com/AndrewReynen/Lazylyst/wiki/Actions)

## Overview and Framework
The inspiration for the creation of Lazylyst came from the creation of previous "closed-loop" GUIs, where the inner workings of the scientific processes and formats are far disconnected from the user. Any new addition or change to the functionality and capability of the program would create a fair amount of work for the coder. Often times the person(s) requesting a feature already had some code which worked and wanted a visual aspect, yet did not have the time or expertise to create a GUI. Thus, Lazylyst was formed for the lazy coder (myself), and the lazy analyst (user) - neither of which who wanted to edit/reformat the others code.  

A simplified version of Lazylysts scheme
![frameWorkImage](https://cloud.githubusercontent.com/assets/25043909/22743178/6e8e72dc-ede7-11e6-98ab-2919ec994d94.png)

## Required Packages
* Python 2.7 
* PyQt 4.11.4
* [pyqtgraph 0.10.0](https://github.com/pyqtgraph/pyqtgraph)
* [Obspy](https://github.com/obspy/obspy)  

## Installation
As Lazylyst is dependent on pyqtgraph, which is actively in development and subject to major changes - it is suggested to create a custom environment with the required packages. After all packages have been installed, you can go to the directory where Lazylyst in a command prompt, and enter "python Lazylyst.py" to begin.