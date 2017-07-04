### Overview

Add new design event. Can first be called after [gameanalytics.initialize()](gameanalytics.initialize()) is called.

Used to track any type of design event that you want to measure i.e. GUI elements or tutorial steps. Custom dimensions are not supported for design events.


### Syntax

	gameanalytics.addDesignEvent( options )

#### options <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ Required paramaters: 
* **eventId** ([String](http://docs.coronalabs.com/api/type/String.html)): The event string can have 1 to 5 parts. The parts are separated by ':' with a max length of 64 each. e.g. `"world1:kill:robot:laser"` 

Optional parameters: 
* **value** ([Number](http://docs.coronalabs.com/api/type/Number.html)): number value of event


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.addDesignEvent {
    eventId = "design:event"
}
gameanalytics.addDesignEvent {
    eventId = "design:event",
    value = 10
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addErrorEvent())