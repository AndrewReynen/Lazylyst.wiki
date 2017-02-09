**Contents**
  * [Action basic description](#action-basic-description)
  * [Types of actions](#types-of-actions)
  * [Default actions](#default-actions)
  * [Removing actions](#removing-actions)
  * [Adding actions](#adding-actions)
  * [It would be great if this action existed...](#new-action-requests)

## Action basic description  
Almost all operations done within Lazylyst use actions. An action links a specific trigger, either a key-bind or another action; to a specific function. The action is set to pass a combination of hot variables and or preferences to the function, and then accept the return values from the functions. All returned values must be one of the currently defined hot variables.  

## Types of actions  
Hot variables are either active, or passive. Active actions require a key bind to be activated, any key press, ex. A, ctrl+A, shift+A, shift+B, etc. are accepted. Passive actions are triggered by one more many active actions, they can be set to go either before or after the triggering action. As many passive actions could potentially link to the same active action, the order in which they are executed can be set by dragging the action tag up/down in the configuration dialog. 

## Default actions  
As clicking has different operations depending on which widget is present, all actions with clicking triggers cannot be edited, aside from their tag. 

##Removing actions  
Some default actions cannot be removed, as they are seen as a vital component in time series review.   

##Adding actions  

## New action requests
You would like a new action? Cool! Make one. 

But be sure to upload it to Lazylysts "Plugins/YourNameOrTag/..." Scout through the current actions, and the plugin directory for examples.