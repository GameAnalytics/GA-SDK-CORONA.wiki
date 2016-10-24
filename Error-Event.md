Used to track custom error events in the game. You can group the events by severity level and attach a message.

To add a custom error event call the following function:
``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.addErrorEvent {
    severity = "Debug",
    message = "Something went bad in some of the smelly code!"
}
```
<br>

Go to [gameanalytics.addErrorEvent()](gameanalytics.addErrorEvent()) for more information on how to send an error event.
 
<br>
> :information_source:  
> For more information on the error event go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Design Event)