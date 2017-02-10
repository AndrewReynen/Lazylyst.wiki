Hot variables are variables which directly affect the analysts choice on whether or not to continue processing. Hot variables are made such that they can be returned by functions (which are linked by [Actions](https://github.com/AndrewReynen/Lazylyst/wiki/Actions)) for easy (and potentially fast, depends on function) updates of the [Main windows](https://github.com/AndrewReynen/Lazylyst/wiki/Main-Window) widgets.

**Contents**  
 * [Desciptions of hot variables](#descriptions-of-hot-variables)
 * [Skipping an update](#skipping-an-update)
 * [I would like to see this as a hot variable...](#new-hot-variable-requests)

## Descriptions of hot variables  
 * 
 * 

## Skipping an update
When writing functions, it may be of use to only update a portion of the returned hot variables. In order to do this, replace any number of the hot variables return values with the string "$pass". This will skip any checks or updates, thus saving times if the return value is exactly the same as it was prior to calling the action.

## New hot variable requests  
Create an issue with the label "enhancement", and describe what hot variable you would like. Time permitting of course. You will at least get a yes/no response.