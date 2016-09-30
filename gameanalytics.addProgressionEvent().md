### Overview

Add new progression event. Can first be called after [gameanalytics.initialize()](gameanalytics.initialize()) is called.

Progression events are used to measure player progression in the game. They follow a 3 tier hierarchy structure (world, level and phase) to indicate a player's path or place.


### Syntax

	gameanalytics.addProgressionEvent( options )

#### options <small>(required)</small>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ Required paramaters: **progressionStatus** (status of added progression, value must be 'Start', 'Complete' or 'Fail', [String](http://docs.coronalabs.com/api/type/String.html)) and **progression01** (1st progression e.g. world01, [String](http://docs.coronalabs.com/api/type/String.html)). Optional parameters: **progression02** (2nd progression e.g. level01, [String](http://docs.coronalabs.com/api/type/String.html)), **progression03** (3rd progression e.g. phase01, [String](http://docs.coronalabs.com/api/type/String.html)) and **score** (the player's score, [Number](http://docs.coronalabs.com/api/type/Number.html)).


## Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics'

ga.addProgressionEvent {
    progressionStatus = "Start",
    progression01 = "world01"
}
ga.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    score = 100
}
ga.addProgressionEvent {
    progressionStatus = "Fail",
    progression01 = "world01",
    progression02 = "level01"
}
ga.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    progression02 = "level01",
    score = 100
}
ga.addProgressionEvent {
    progressionStatus = "Start",
    progression01 = "world01",
    progression02 = "level01",
    progression03 = "phase01"
}
ga.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    progression02 = "level01",
    progression03 = "phase01",
    score = 100
}
``````