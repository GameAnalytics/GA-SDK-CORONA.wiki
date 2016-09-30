### Overview

Add new progression event. Can first be called after [gameanalytics.initialize()](gameanalytics.initialize()) is called.

Progression events are used to measure player progression in the game. They follow a 3 tier hierarchy structure (world, level and phase) to indicate a player's path or place.


### Syntax

	gameanalytics.addProgressionEvent( options )

#### options <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ Required paramaters: 
* **progressionStatus** ([String](http://docs.coronalabs.com/api/type/String.html)): status of added progression, value must be 'Start', 'Complete' or 'Fail' 
* **progression01** ([String](http://docs.coronalabs.com/api/type/String.html)): 1st progression e.g. world01

Optional parameters: 
* **progression02** ([String](http://docs.coronalabs.com/api/type/String.html)): 2nd progression e.g. level01 
* **progression03** ([String](http://docs.coronalabs.com/api/type/String.html)): 3rd progression e.g. phase01 
* **score** ([Number](http://docs.coronalabs.com/api/type/Number.html)): the player's score


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics'

gameanalytics.addProgressionEvent {
    progressionStatus = "Start",
    progression01 = "world01"
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    score = 100
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Fail",
    progression01 = "world01",
    progression02 = "level01"
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    progression02 = "level01",
    score = 100
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Start",
    progression01 = "world01",
    progression02 = "level01",
    progression03 = "phase01"
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    progression02 = "level01",
    progression03 = "phase01",
    score = 100
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addDesignEvent())