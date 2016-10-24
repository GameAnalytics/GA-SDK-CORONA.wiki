### Overview

Add new error event. Can first be called after [gameanalytics.initialize()](gameanalytics.initialize()) is called.

Used to track custom error events in the game. You can group the events by severity level and attach a message.


### Syntax

	gameanalytics.addErrorEvent( options )

##### options <sup>(required)</sup>
_[Table](http://docs.coronalabs.com/api/type/Table.html)._ Required paramaters: 
* **severity** ([String](http://docs.coronalabs.com/api/type/String.html)): severity of error, value must be 'Critical', 'Debug', 'Error', 'Info' or 'Warning' 

Optional parameters: 
* **message** ([String](http://docs.coronalabs.com/api/type/String.html)): error message


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.addErrorEvent {
    severity = "Critical",
    message = "This is a message!!"
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setEnabledInfoLog())